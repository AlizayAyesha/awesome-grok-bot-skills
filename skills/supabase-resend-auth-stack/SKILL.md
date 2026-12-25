---
name: "supabase-resend-auth-stack"
description: "Blueprint for wiring Supabase Auth (Google PKCE, password, server-owned email codes), Supabase Postgres through Prisma (schemas, roles, RLS, pooling, migrations) and Resend transactional email, with environment and safety guards."
---
# Supabase Auth + Postgres/Prisma + Resend

## 1. Decide who sends email
- **Provider-sent mail:** Supabase Auth sends magic links, OTP and signup confirmations. Delivery depends on Supabase custom SMTP (for example Resend SMTP) configured in the Supabase dashboard, not in code.
- **App-sent codes (recommended for branded OTP):**
  1. The server generates a 6-digit code with a CSPRNG.
  2. It stores only a salted HMAC bound to the attempt id, plus expiry and counters, inside an encrypted attempt record.
  3. It sends the code through the Resend HTTPS API (`POST /emails`) with an `Idempotency-Key` per (attempt, send number).
  4. On a correct code, it calls the Supabase admin `generate_link` (`type: magiclink`), which returns `hashed_token` and sends no mail.
  5. It redeems the token server-side with `POST /verify {type, token_hash}`.
  6. It feeds the session into the same completion path as OAuth, so users, identities, sessions and cookies are identical.
- Keep the Supabase Email provider ON if any password login depends on it. Anyone holding the publishable key can still call `/otp` directly, so keep custom SMTP valid and the Supabase email rate limit low.

## 2. Supabase Auth rules
- The browser never holds authority. Use server-side `@supabase/ssr` cookie clients with `__Host-` cookies that are `HttpOnly`, `Secure` and `SameSite=Lax`. Read only the expected cookie prefix and reject duplicates.
- Verify access tokens locally against the project JWKS. Allow asymmetric algorithms only (ES256/RS256) and require a `kid`. Check `iss`, `aud=authenticated`, a UUID `sub`, a UUID `session_id` and `exp`. Cache the JWKS, and reject unknown `kid`s without refetching, to protect provider rate limits.
- Treat provider outages as 502/503, never as 401.
- OAuth uses PKCE. Bind the callback with a short-lived state/binding cookie, and check that the authorize URL belongs to the configured project.
- Google/OAuth, password and email-code sign-ins all end in one verified session. Only then create or load the app profile.
- Admin step-up uses Supabase TOTP MFA (aal2), not email codes.
- Keys:
  - The publishable key is browser-safe.
  - The secret/service key is server-only and used only for admin calls (generate_link, getUserById, signOut).
  - Never put secrets in `NEXT_PUBLIC_*` or `VITE_*`.

## 3. Sessions and profile sync
- Create the app profile on first sign-in with INSERT … ON CONFLICT DO NOTHING (`createMany` + `skipDuplicates`), keyed by the Supabase user id.
- Confirm the email through the admin API (`email_confirmed_at`), never from user-editable token metadata.
- Never set roles during bootstrap.
- Optionally add an FK from `profiles.id` to `auth.users(id)` ON DELETE RESTRICT.
- Enforce server-side session lifetime. Supabase refresh tokens do not expire, so check that the `auth.sessions` row still exists and apply max-age and idle limits. Do this through a narrow SECURITY DEFINER function, because the app role must not read the `auth` schema.
- Optionally add a Custom Access Token Hook that refuses refreshes of ended device sessions. It does nothing until enabled in the dashboard.
- Desktop: PKCE through the system browser with a loopback or pasted code. The backend consumes the approved attempt atomically and mints a fresh Supabase session with admin generate_link + verifyOtp, checking that the user id matches. Store tokens in OS secure storage.

## 4. Postgres + Prisma
- Prisma 7 uses `prisma.config.ts` for the datasource URL and the `@prisma/adapter-pg` driver adapter. Cap the pool with a `DB_POOL_MAX`-style setting, and raise interactive transaction timeouts for lock-heavy paths.
- Keep app tables in one dedicated schema (for example `app`) declared in `schemas = [...]`. Prisma must not manage `auth`, `storage` or `realtime`.
- Connections:
  - `DATABASE_URL`: runtime, least-privilege role.
  - `MIGRATE_DATABASE_URL`: owner, used by `migrate deploy`, role grants and schedules. Falls back to `DATABASE_URL`.
  - `TEST_DATABASE_URL`: admin connection for throwaway test databases.
- Pooling (Supabase Supavisor):
  - Session mode on port 5432 is safe for everything.
  - Transaction mode on port 6543 multiplexes connections. It suits many short-lived clients and supports interactive transactions, row locks and transaction-scoped advisory locks (`pg_advisory_xact_lock`).
  - Never run migrations through the transaction pooler. Keep migrations on the direct or session URL.
  - On the pooler the username is `<role>.<project-ref>`.
- Put rules Prisma cannot express in SQL migrations: CHECK constraints, partial indexes, append-only triggers, RLS.
- Roles and RLS:
  - Enable RLS on every app table and add no policies for `anon`/`authenticated`. Revoke those roles.
  - Create a dedicated runtime role that is NOSUPERUSER and owns nothing. BYPASSRLS is acceptable for a server-only role.
  - Revoke UPDATE/DELETE on append-only tables.
  - Set default privileges so future migrations inherit the grants.
- Use `$transaction` with `SELECT … FOR UPDATE` for counters and balances, and conditional `updateMany` for one-time consumption.
- Schedule housekeeping with pg_cron when available, and degrade gracefully when it is not.

## 5. Resend transactional email
- Call the HTTPS API directly or use the SDK. Send `from`, `to`, `subject`, `text`, `html`, `tags` and an `Idempotency-Key`, with a short timeout (about 4 s).
- The sender must be on a domain verified in Resend (SPF/DKIM). Set `reply_to` only if replies are handled.
- Map responses to `sent`, `rejected` (invalid recipient) or `unconfirmed` (timeout or other failure). Never throw raw provider errors to users, and never log codes or full addresses (mask them).
- Limits:
  - Code TTL about 5 min.
  - Resend gap about 60 s, with a small max sends per attempt.
  - A max number of verification attempts, counted under a row lock.
  - Per-address, per-IP and per-email windows.
- No automatic retries on send. Rely on idempotency plus user-driven resend.
- If delivery tracking is needed, add a signed Resend webhook (Svix signature verification) for delivered, bounced and complained events. Skip it if not needed, but document that it is absent.

## 6. Environment and safety guards
- Separate projects per environment (dev, test/QA, staging, production). Pin the expected project ref, issuer and runtime role in protected config, and refuse mismatches at startup.
- Refuse the dev project on the production web deployment. Require https for the Supabase URL in production. Forbid dev auth stubs in production.
- Dev-only commands must check `NODE_ENV` and refuse any database URL that names the live project.
- Enable email sign-in only when both the mail key and the Supabase secret key are present. Otherwise answer "unavailable" and leave other sign-in methods working.
- Dev/test must never email real users. Inject a fake sender or fetcher in tests, use provider test addresses, or require an explicit allow-list outside production.
- Rotate any key that was exposed in logs, docs or chat.

## 7. Checklist
- [ ] Token verification is local via JWKS, asymmetric only, with iss/aud/sub/session_id/exp checks.
- [ ] Cookies are `__Host-`, HttpOnly, Secure, SameSite=Lax, and set only by the server.
- [ ] Email codes are stored only as salted HMACs. Supabase sends no sign-in mail in the app-owned flow.
- [ ] generate_link + verify happens server-side, and the user id is checked.
- [ ] The profile is created idempotently, email confirmation is checked via admin, and no role is set.
- [ ] Session liveness, max age and idle limits are enforced.
- [ ] Prisma manages only the app schema. Migrations use the owner URL, and the runtime uses the least-privilege role.
- [ ] RLS is on, anon/authenticated are revoked, and append-only tables are protected by privilege.
- [ ] The pooler mode is chosen deliberately, and migrations never go through the transaction pooler.
- [ ] Resend uses a verified sender domain, idempotency keys, timeouts, masked logs and rate limits.
- [ ] Dev/test mail cannot reach real users. Webhook status is documented.
- [ ] Environment pinning and production guards are tested.
