# Phase 2: Accounts and Auth

## Goal

Real accounts with safe passwords, short lived access tokens, rotating refresh tokens that detect theft, and role based guards.

## What you'll learn

Hashing, JWT signing and verification, Passport strategies, custom guards and decorators, refresh token rotation and reuse detection, transactions in TypeORM, unique constraint errors.

## Endless reference

1. Notes: cluster 01 `01-password-login-and-jwt-tokens.md`, `05-rbac-and-guards.md`, `06-frontend-to-fullstack-bridge.md`; cluster 02 `01-user-entity-and-account-lifecycle.md`.
2. Code: `src/components/auth/`, `src/components/user/`, `src/@core/utils/password-validation.util.ts`.

## Scope

1. `users` and `refresh_tokens` tables (see [03-data-model.md](03-data-model.md)).
2. `POST /auth/signup` `{ email, password }`: password rule (length, mix), bcrypt with cost 12, returns tokens. Duplicate email returns 409 `EMAIL_TAKEN` by catching the unique violation, not by checking first.
3. `POST /auth/login`: same message and timing for "no such email" and "wrong password" (hash a dummy password when the user doesn't exist).
4. Access token: 15 minutes, claims `sub`, `role`. Refresh token: 30 days, opaque random string or a JWT with `jti`, stored only as an argon2 hash.
5. `POST /auth/refresh`: in one database transaction, verify the token, revoke it, issue a new one in the same family. If a revoked token is presented again, revoke the whole family and return 401 `TOKEN_REUSED`.
6. `POST /auth/logout` and `POST /auth/logout-all`.
7. Refresh token in an `httpOnly`, `secure`, `sameSite=lax` cookie scoped to `/auth`; access token in the response body.
8. `JwtAuthGuard` global by default with an `@Public()` decorator to opt out, `RolesGuard` with `@Roles('admin')`, and a `@CurrentUser()` decorator.
9. `GET /users/me`, `PATCH /users/me` (display name, username), `GET /users/username-available?u=` (rate limited later).

## Acceptance criteria

1. Passwords are never logged, returned, or stored in plain text (grep your logs).
2. An expired access token returns 401 `TOKEN_EXPIRED`; a tampered one returns 401 `TOKEN_INVALID`.
3. Using a refresh token twice revokes the family: both the stolen and the legitimate session must log in again.
4. A user route rejects an admin only route with 403, and an admin passes.
5. Two simultaneous sign ups with the same email produce one user and one 409.

## Tests to write

1. Unit: password rule, token service (sign, verify, expiry), rotation logic including reuse.
2. e2e: sign up, log in, refresh, reuse attack, log out everywhere, role guard, the concurrent sign up race (fire two requests with `Promise.all`).

## Compare with Endless

Read how Endless stores and rotates refresh tokens (argon2) and how its access token later gained wallet claims. List one thing it does that you didn't think of and one gap your version closes. Then read cluster 01 note 06 again; it connects this phase to the login code you already use on the frontend.

## Frontend

Sign up and log in pages, an RTK Query base query that refreshes once on 401 and retries, protected routes. This is the same logic as the app's auth at work, now you see both ends.

## Stretch

Google login with `passport-google-oauth20`, linking to an existing account by verified email (cluster 01 note 02).
