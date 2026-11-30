# Phase 9: Files, Email and Hardening

## Goal

The pieces every real backend has: file uploads that never pass through your server, email that is sent reliably, and protection against abuse.

## What you'll learn

S3 presigned URLs, IAM least privilege, transactional email, the outbox idea, rate limiting, security headers, CORS, structured logs you can actually search.

## Endless reference

1. Notes: cluster 10 `04-infra-health-provider-aws-ipfs.md`, `06-shared-utilities-retry-http-mail-events.md`; cluster 12 `14-marketplace-v2-email-notifications.md`; cluster 01 `04-email-verification.md`; root `05-logging-and-observability.md`; the rate limiting finding in root `02`.
2. Code: `src/components/aws/`, the mail module, `main.ts` (helmet, throttler).

## Scope

1. **Avatars.** `POST /files/avatar-url` returns a presigned `PUT` URL for `avatars/<userId>/<uuid>.webp`, limited to image types and 2 MB. `PATCH /users/me` accepts the key only if it starts with that user's prefix and the object exists (`HeadObject`). The bucket is private; serve through presigned `GET` URLs or CloudFront later.
2. **Email.** A `MailService` with templates for: verify your email, your name sold, transfer your name (and a reminder after 24 hours). Use Resend, SendGrid or SES sandbox. Write emails to an `outbox` table in the same transaction as the event that caused them, and send from a small job that marks rows sent, so a failed send is retried and a rolled back transaction sends nothing.
3. **Email verification.** `POST /auth/verify-email/send`, `POST /auth/verify-email/confirm { token }`, with a hashed single use token and a 24 hour expiry.
4. **Rate limits** with `@nestjs/throttler`: strict on `/auth/login`, `/auth/signup`, `/wallets/nonce` and `/users/username-available`; a default for everything else; keyed by IP and user.
5. **Headers and CORS**: helmet, CORS allowing only your frontend origins, a body size limit.
6. **Logs**: every log line has the request id and user id; no tokens, passwords, signatures or emails in logs (add a redaction step and a test for it).

## Acceptance criteria

1. An avatar uploads straight from the browser to S3, and a user can't attach another user's key.
2. Killing the mail provider (wrong API key) loses no emails: they send once the key is fixed.
3. The 11th login attempt in a minute returns 429 while other routes keep working.
4. A search of your logs for a password or JWT finds nothing.

## Tests to write

Unit: key prefix checks, outbox processing (send, fail, retry, never twice), redaction. e2e: throttling on login, CORS rejection of an unknown origin.

## Compare with Endless

Root note 02 (corrected in the October update) and note 07 discuss where Endless's rate limiting really applies, and note 07's late October findings include an unthrottled search route. Check your routes against the same mistakes.
