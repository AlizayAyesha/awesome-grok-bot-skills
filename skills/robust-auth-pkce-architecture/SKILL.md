---
name: "robust-auth-pkce-architecture"
description: "Design, build or review a robust login architecture for desktop, web and API apps: browser-handoff sign-in with PKCE, safe token storage, device and session binding, revocation, database-backed admin roles with OTP/MFA step-up, and tightly scoped test-user or owner grants. Use when building auth, adding desktop sign-in, adding admin access or admin OTP, or creating test accounts safely."
---
# Robust auth and PKCE architecture

## Principles
- The client never handles the user's password. The system browser signs in; the app receives a one-use code.
- The identity provider proves identity and issues tokens. The backend owns profiles, roles, status, devices and which sessions are still alive.
- Roles and permissions come from the database on every request, never from token claims, cookies or client input.
- Secrets (tokens, verifiers, codes, OTPs, TOTP seeds) never reach the UI layer, logs or error messages.

## Desktop sign-in with PKCE (browser hand-off)
1. App creates a PKCE verifier (32 random bytes, base64url), `challenge = BASE64URL(SHA256(verifier))`, plus random `state` and `nonce`.
2. App opens a loopback listener on `127.0.0.1` only, on a system-picked port, at one fixed callback path.
3. App starts an attempt on the backend with the challenge, state, nonce, callback URI and self-description. The backend returns an attempt id and sign-in URL.
4. App opens the sign-in URL in the system browser, only if it is on the configured sign-in origin.
5. The signed-in web page shows what the app *claims* about itself (name, OS, version) for the person to check; claimed values are never trusted. Approval happens only on an explicit same-origin confirmation.
6. The browser redirects to the loopback with `code` and `state`. The listener accepts only GET on the exact path, compares `state` in constant time, checks the code's shape, lets the first good callback win, and ignores bad requests without ending the attempt.
7. App exchanges `{attemptId, code, codeVerifier}` once. The backend recomputes the challenge from the verifier.
8. Fallback: if the loopback cannot open, the page shows a code to paste into the app (slightly longer lifetime).

### Server rules for attempts and codes
- Attempt lifetime about 5 minutes; code lifetime about 60 seconds (about 120 for pasted codes).
- Accept exactly one callback URI shape (loopback IP, allowed port range, fixed path). Reject `localhost` and other hosts or paths.
- Store codes hashed. Approve and consume with one conditional update (`WHERE status = 'pending' AND expires_at > now`) so concurrent requests produce exactly one winner.
- A wrong verifier consumes nothing, so the real app can still finish.
- Return one generic error for wrong, used or unknown codes; reveal "expired" only to the holder of the right code and verifier.
- Rate-limit the open sign-in routes per IP.
- Do the exchange in one transaction: check code, verifier and expiry; consume; check account active; register the device (enforce device limit) before minting; mint the client's own session; bind session to device; write a login event. Any failure rolls back.

## Token custody on the client
- Keep tokens only in the privileged process (for example Electron main), encrypted with OS-backed storage.
- If encryption is unavailable, do not save and do not sign in.
- A file that fails to decrypt or parse means signed out; remove it.
- Keep a stable installation id per install; if it exists but cannot be read, error instead of minting a new one (which would register a duplicate device).
- Refresh one at a time, shortly before expiry. A 4xx other than 429 ends the session; offline, 5xx and 429 keep the tokens.
- Sign-out order: release paired helpers while the token still works, provider logout (best effort), then delete tokens.

## Account isolation
- Prepare the account's own local state before publishing "signed in", including when restoring a kept session at start.
- On sign-out, expiry, revocation or account change, drop everything belonging to that account so nothing leaks to the next one.
- Store each account's local data in its own folder keyed by profile id.

## Request authentication on the backend (in order)
1. Verify the bearer token locally against published asymmetric keys (check issuer, audience, algorithm). Reject unknown key ids immediately. If keys cannot be loaded, answer "unavailable", not "invalid".
2. Check the session still exists and is within max age and idle limits.
3. Load the profile: missing means not provisioned; not active means refused.
4. Refuse sessions ended as replaced or revoked, and revoked devices.
5. If a device header is sent: it must be the caller's device, not revoked, and bound to this token's session. A device id alone proves nothing.
6. Admin routes: require the database role plus a verified admin OTP/MFA session (step-up).
- Use one generic 401 message for all token failures.

## Devices and sessions
- One account, many clients: web and desktop each hold their own session; signing out one does not end the other.
- Cap active devices per plan; lock the profile row so concurrent registrations cannot both take the last slot.
- Make device registration idempotent on the installation id.
- Bind each device to one session; binding a new one ends the old as "replaced".
- Revoking a device ends its session and notifies other clients.
- If the provider cannot revoke a session directly, enforce ended sessions on every request and block refresh of ended sessions with a provider hook.

## Admin access & Admin OTP / MFA setup
- No separate admin login. Admin is a role on the profile.
- The first admin is seeded from configuration using the real identity-provider user id (the person signs in once first).
- Later admins are promoted by an existing admin, with a reason, and audited.
- An admin cannot change their own role; the last active admin cannot be removed.
- The UI uses the role only to decide what to show; the server enforces it.

### Admin OTP / Step-Up MFA (choose TOTP or Email OTP)
1. **Authenticator app TOTP (recommended, RFC 6238):**
   - Admin clicks "Set up MFA" after normal sign-in. Server generates a random 160-bit secret, encrypts it at rest with a server key, and returns an `otpauth://` QR URI once.
   - Admin enters one 6-digit code to confirm enrollment; only then mark MFA `enabled = true`.
   - Generate 8–10 single-use recovery codes, show them once, and store only their hashes.
   - On verify, allow at most ±1 time step (30 s window) and record the last used time step so the same 6-digit code cannot be replayed.
2. **Email OTP (simpler fallback when no authenticator app is used):**
   - Generate a cryptographically random 6-digit code (`crypto.randomInt(0, 1_000_000)` padded to 6 digits) with a 5–10 minute expiry.
   - Store only `HMAC-SHA256(serverPepper, code)` in an `admin_otp_challenges` table bound to `{user_id, session_id, purpose, expires_at, attempts, used_at}`.
   - Invalidate any prior unused challenge for the same `{user_id, purpose}` when issuing a new one.
   - Consume with one conditional update (`WHERE used_at IS NULL AND expires_at > now AND attempts < 5`) and compare hashes in constant time.
3. **Step-up enforcement & hardening (applies to both):**
   - Admin middleware checks `profile.role === 'admin'` AND a fresh `mfa_verified_at` on the server-side session (e.g., valid for 12 hours for read-only admin views, re-prompt within 15–30 minutes for destructive, role-change, or billing actions).
   - Rate-limit both OTP send (e.g., 3 per 15 min) and OTP verify (e.g., 5 attempts per challenge, then lock/invalidate) per user and per IP.
   - Never reveal whether an email is an admin on unauthenticated routes; require normal sign-in first.
   - Audit every OTP issued, verified, failed, recovery code used, and MFA reset. Resetting a locked-out admin's MFA requires another active admin (or out-of-band break-glass procedure), never self-reset over email alone.
   - Never log raw OTP codes, TOTP secrets, or recovery codes.

## Test users and owner test grants
- **Owner test grant (production-capable, tightly scoped):**
  - A server-side policy document pinned by exact SHA-256; closed schema; reject duplicate keys; no fallback.
  - Bound to environment, project and issuer, and to the canonical user id and provider account id. Email is never authority.
  - Time-bounded (`issued_at` to `expires_at`), with `status` active or revoked.
  - Grants test-only plan access; never creates payments, credits or financial permissions.
  - Admin activation requires verified MFA and qualified staff approval; otherwise the admin assignment stays inactive.
  - Supplied only through protected server configuration, never public client config or source control. Missing policy grants nobody; malformed policy blocks startup.
  - Revoke by publishing a pinned revision with `status: revoked` or removing the configuration, then redeploy and verify denial.
  - The web view of the grant is read-only, same-origin only, and re-validates the returned shape and expiry.
- **Dev-only plan grant:** a CLI that writes a test subscription. It runs only when the environment is development or test (unset counts as production) and the database is local or the designated dev project; it explicitly refuses the live project. It writes an audit row and refuses users with a real paid subscription.
- **Offline fixtures:** keep test fixtures in standalone files that production code never reads.

## Older browser PKCE storage pattern (optional hardening)
- Store only hashes (browser, state, binding, authorization, callback, receipt) plus sealed payloads.
- Enforce one-way status transitions (pending, exchanging, confirmed, retired) with a database trigger; forbid deletes so tombstones remain.
- Make bindings immutable; retire expired rows by destroying sealed secrets.
- Enable and force row-level security; grant no browser access.

## Failure modes this design prevents
| Threat | Control |
| --- | --- |
| Token leak to UI | Tokens only in privileged process, encrypted |
| Stolen authorization code | PKCE verifier required |
| CSRF or fake callback | Random state, constant-time compare, fixed loopback path |
| Code or OTP replay | One-use hashed codes, conditional updates, TOTP last-step tracking |
| OTP brute force | Max 5 attempts per challenge, short TTL, per-user + per-IP rate limits |
| Hijacked admin session | Step-up OTP/MFA required on server session; short window for sensitive actions |
| Stale session across accounts | Account-scoped state cleared on every session end |
| Privilege escalation | Role read from database; no self-change; last-admin guard |
| Test access in production | Environment and project binding, pinned digest, expiry, dev-only guards |
| Revoked device keeps working | Per-request session and device checks, refresh hook |
| Clock and expiry abuse | Server-side expiry checks on attempts, codes, grants and sessions |

## Review checklist
- [ ] PKCE S256, random state and nonce, verifier never logged
- [ ] Loopback on 127.0.0.1, fixed path, one-use listener
- [ ] Codes hashed, one-use, short-lived, rate-limited
- [ ] Tokens encrypted in privileged process only
- [ ] Account state isolated and cleared on sign-out
- [ ] Role from database; admin change rules enforced
- [ ] Admin OTP/MFA (TOTP or hashed Email OTP) enforced server-side with step-up window, attempt cap, replay block, and audit log
- [ ] Test grants pinned, scoped, expiring, revocable, audited
- [ ] Dev grants refuse production
- [ ] Login and OTP events recorded
