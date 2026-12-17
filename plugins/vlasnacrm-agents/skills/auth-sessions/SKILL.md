---
name: auth-sessions
description: How long a login lasts in an app behind a sign-in (Supabase Auth) — 7 days at most and 24 hours without activity by default, set in the Supabase Dashboard on the Pro plan or by a pg_cron job on the Free plan. Load when a project gets authentication, when login, logout, 2FA or session rules change, or when reviewing an app with a login.
---

# Session lifetime

## Why

Supabase sessions **never end by default**. The access token lives an hour, but the client refreshes it silently, so one login = access forever, also for a lost laptop or a stolen refresh token. With 2FA the code is asked once per device and never again. The silent refresh itself is normal: keep it, and keep the 1-hour token. What is missing is an end date, and nothing in the code shows that.

## The standard

| Limit | Default | Policy key |
|-------|---------|------------|
| Maximum session length | 7 days | `auth.sessionMaxDays` |
| No activity | 24 hours | `auth.sessionIdleHours` |

- **The client decides.** Tell the user the default in one line and suggest agreeing it with their client; don't block the build on it. Record the answer in `policy.json` and the decision log.
- Some businesses need another rule: everyone out at the end of the shift, a shorter limit on shared computers (24 h / 1 h). That replaces the default only when the client asks for it. A shift-end logout deletes the same `auth.sessions` rows on its own event or schedule (in the project's timezone, pg_cron runs in UTC); keep the 7 days / 24 hours as the backstop.
- "Activity" = the last token refresh, not mouse movement. An app left open on the screen stays active; the maximum length ends it.
- The limit lives on the **server**. A timer in the browser is only a courtesy: a stolen token never runs it.

## Which way: by the Supabase plan

Find out the plan (the user, or `get_organization` via MCP). Unknown → use pg_cron: it works on every plan. Never set up both.

**Pro and up** — Dashboard → Authentication → Sessions: *Time-box user sessions* = 168 hours, *Inactivity timeout* = 24 hours. This is a manual step: put it in the deploy checklist and in your summary. `supabase/config.toml` (`[auth.sessions]`) configures the local stack only.

**Free** — a pg_cron job every 10 minutes, as a migration (the two intervals come from `policy.json`):

```sql
create extension if not exists pg_cron;
create schema if not exists private;

create or replace function private.expire_sessions() returns integer
language plpgsql security definer set search_path = '' as $$
declare v_count integer;
begin
  delete from auth.sessions s
  where s.created_at < now() - interval '7 days'
     or coalesce(s.refreshed_at, s.created_at at time zone 'utc')
        < (now() at time zone 'utc') - interval '24 hours';
  get diagnostics v_count = row_count;
  return v_count;
end $$;
revoke all on function private.expire_sessions() from public, anon, authenticated;

select cron.schedule('expire-sessions', '*/10 * * * *', 'select private.expire_sessions()');
```

- `refreshed_at` is a timestamp **without** time zone in UTC, `created_at` has one: compare them as above, or the limit shifts by the server's offset. It is null until the first refresh, hence the `coalesce`.
- Refresh tokens are deleted with the session (cascade). An access token already issued works until it expires, up to an hour; the Pro setting has the same delay.
- Moving to Pro later: set the Dashboard limits, then `select cron.unschedule('expire-sessions');`.

**Rollout in a live app:** the first run signs out everyone over the limits within 10 minutes. Count them first (`select count(*) …` with the same `where`), apply outside working hours, together with other login changes (2FA), and warn the users. Agents write the migration; applying it to production is the user's step.

## In the app

- When the session ends, the user lands on the login page and returns to the same screen after signing in (`from`, validated as an internal path).
- `onAuthStateChange`: react to a change of **user**, not to every event. `TOKEN_REFRESHED` and a repeated `SIGNED_IN` must not reset the cache or a half-filled form.
- Long forms filled in the field keep a local draft per user, so a forced login doesn't lose the work.
- Deactivating an employee ends their access at once (RLS checks the active flag, the auth user is banned); it must not wait for these limits.

## Tests

A DB test with a rollback (see `e2e-crud`): sessions inside both limits stay; one over the maximum and one idle too long go, with their refresh tokens; a new session with `refreshed_at` null stays; `anon` and `authenticated` can't execute the function. Run it in a time zone other than UTC too.

## Audit (reviewer)

Applies to projects with a login. Only a human or the DB can confirm the Dashboard, so report what you could not see instead of assuming it is set.

| Check | Severity |
|-------|----------|
| no server-side limit found: no migration deletes from `auth.sessions` (`grep -rniE "delete\s+from\s+auth\.sessions" --include=*.sql .`) and neither the decision log nor the deploy checklist says the Dashboard limits are set | WARN — report to the user with the two ways above |
| the cleanup function exists but no active `cron.schedule` calls it | BLOCKER |
| limits differ from `policy.json` → `auth.*` | BLOCKER |
| the limit exists only in client code (a timer calling `signOut()`) | BLOCKER |
| `private.expire_sessions()` executable by `anon` / `authenticated` | BLOCKER |
| `refreshed_at` compared with `now()` without `at time zone 'utc'` | BLOCKER |
| `autoRefreshToken: false` or a longer JWT expiry used as a "session limit" | WARN |
