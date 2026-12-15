# PortSwigger – Authentication: Common Fixes

Across every auth lab, the same handful of root causes keep showing up.
Fix these at the design level and most of these vulns disappear at once.

## 1. Enforce identity & state server-side — never trust client input to decide them
The recurring mistake: letting the client decide *who* they are or *what's allowed*.
- Derive the acting user from the **authenticated session** (or a validated token),
  never from a request field — no `username` param, no `verify` cookie.
- Don't build security-sensitive URLs from client-controlled headers
  (`Host`, `X-Forwarded-Host`). Use a **fixed, server-configured canonical domain**.
- Validate the `Host` header against an allowlist; ignore `X-Forwarded-*` unless it
  comes from your own trusted proxy.
> Labs: reset broken logic, reset poisoning, 2FA verify-cookie, brute-force via password change.

## 2. Rate-limiting / brute-force protection done in the right place
The recurring mistake: limits tied to the session, or only on /login.
- Count failures **per account, server-side**, in a way that **survives re-login
  and new sessions** — a fresh login must not reset the counter.
- Apply protection to **every** auth-checking endpoint: login, 2FA, password change,
  password reset — not just the main login form.
- Prefer **IP/device throttling + exponential backoff + CAPTCHA** over per-account
  lockout, because lockout itself can reveal that an account exists.
> Labs: 2FA brute-force, brute-force via password change, username enum via account lock.

## 3. Uniform responses — give attackers no oracle
The recurring mistake: behaviour that varies by what's valid.
- Identical **message, status code, response length, and timing** for:
  valid vs invalid username, correct vs wrong password, locked vs not locked.
- Never surface which field failed, whether the account exists, or an
  account-specific "locked" message.
- Same discipline everywhere usernames leak: registration, password reset, errors.
> Labs: username enumeration (all variants), brute-force via password change.

## 4. Multi-factor must be enforced, not optional
- After the first factor, keep the session in a **pending-2FA** state that can ONLY
  reach the 2FA endpoint — not /my-account or anything else.
- Promote to fully authenticated **only** after the second factor verifies.
- Gate every protected route on `mfa_complete`, server-side. The browser never decides.
> Labs: 2FA simple bypass.

## 5. Token & cookie hygiene
- Remember-me / reset tokens: **random, high-entropy (CSPRNG), single-use,
  short-lived, account-bound.** Validate fully: exists, matches account,
  unused, unexpired.
- **Never put a password or any password-derived value (even hashed) in a cookie.**
  Use an opaque random token looked up server-side (selector + validator).
- Cookies: `HttpOnly`, `Secure`, `SameSite`. Invalidate sessions/tokens on
  logout and password change.
> Labs: stay-logged-in cookie brute-force, offline password cracking, reset labs.

## 6. Strong password storage & policy (the "assume breached" backstop)
- Hash with **argon2id / bcrypt / scrypt** + a unique salt per user.
  **Never MD5/SHA-1** — they crack offline at GPU speed.
- Enforce strong passwords and **block known-breached passwords**.
- Prevent XSS (output encoding + strict CSP) so auth cookies can't be stolen
  and cracked offline.
> Labs: offline password cracking, stay-logged-in cookie.

---
### The two sentences that cover almost all of it
1. **Decide identity and limits on the server, from the session — never from
   anything the client can set** (cookie, parameter, or header).
2. **Make every auth response look the same regardless of what's valid, and
   apply real per-account rate-limiting to every endpoint that checks a secret.**