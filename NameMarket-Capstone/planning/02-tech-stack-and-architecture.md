# Tech Stack and Architecture

## Stack

| Layer | Choice | Why (and the Endless equivalent) |
|---|---|---|
| Framework | NestJS 11 | Endless runs NestJS 10; the differences you'll meet are tiny. |
| Language | TypeScript, `strict: true` | Endless isn't strict; you should be. |
| Database | PostgreSQL 16 in Docker | Same database as Endless. |
| ORM | TypeORM 0.3 with a `DataSource` and migrations | Same as Endless. `synchronize` is never on, even locally. |
| Validation | class-validator, class-transformer, global `ValidationPipe` with `whitelist` and `forbidNonWhitelisted` | Endless only whitelists, which silently drops unknown params. You saw that bite the History page. |
| Config | `@nestjs/config` plus a typed loader that validates every key | Endless validates with Joi and has a typed loader in `marketplacev2/config/chain-config.loader.ts`. |
| Auth | `@nestjs/jwt`, `passport-jwt`, bcrypt for passwords, argon2 for refresh token hashes | Same split as Endless. |
| Web3 | ethers v6 | Same as Endless after its v6 migration. |
| Scheduling | `@nestjs/schedule` | Same as Endless. |
| Logging | Nest `Logger` backed by pino or winston, JSON in production | Endless uses winston to CloudWatch. |
| Tests | Jest, supertest, a real Postgres for e2e | Endless has ~190 spec files but CI doesn't run them; yours will. |
| Payments | Stripe test mode | Endless integrates Stripe too (cluster 11). |
| Files | AWS S3 presigned URLs | Endless uploads to S3. |
| Infra | Docker, AWS ECS Fargate, RDS, Secrets Manager, CloudWatch, Terraform | Same family as Endless (`terraform/`, note 06). |
| CI | GitHub Actions | Endless uses CodeBuild; the ideas are the same. |
| Frontend | Next.js pages router, TypeScript, SCSS modules, RTK Query, wagmi | Exactly what you use at work. |

## Repository layout

Two repos (or one with two folders): `namemarket-api` and `namemarket-web`.

```
namemarket-api/
├── src/
│   ├── main.ts                 # bootstrap: pipes, filters, helmet, CORS, logger
│   ├── app.module.ts
│   ├── config/                 # typed config loader + validation
│   ├── database/               # data-source.ts, migrations/
│   ├── common/                 # filters, interceptors, decorators, guards, utils
│   └── modules/
│       ├── auth/               # phase 2
│       ├── users/              # phase 2
│       ├── wallets/            # phase 3
│       ├── domains/            # phase 4
│       ├── watchlist/          # phase 4
│       ├── orders/             # phase 5
│       ├── history/            # phase 6
│       ├── chain/              # phase 7: provider, poller, event handlers
│       ├── payments/           # phase 8: stripe, webhooks, settlement
│       ├── files/              # phase 9
│       ├── mail/               # phase 9
│       └── admin/              # small, grows each phase
├── test/                       # e2e specs and helpers
├── docker-compose.yml          # postgres for dev, postgres for tests
├── Dockerfile
└── infra/                      # terraform, phase 10
```

One module per feature, each with `controller`, `service`, `dto/`, `entities/`, and its own specs beside the code.

## Conventions (decide once, keep forever)

1. **Money** is USDT in minor units (6 decimals) stored as `numeric(78,0)` and carried as a string in JSON, like Endless's `priceUsdt`. Never a float. Fee math is integer basis points (250 = 2.5%), fee rounded down.
2. **Time** is `timestamptz` everywhere, UTC in the database and the API, ISO strings in JSON. Endless note 06 found a `timestamp` column causing cursor bugs; don't repeat it.
3. **Addresses** are stored lowercase and compared lowercase.
4. **Errors** have one JSON shape: `{ statusCode, code, message, requestId }`. `code` is a stable string the frontend can branch on (`NOT_OWNER`, `WALLET_NOT_VERIFIED`, `ALREADY_LISTED`), like Endless's reject codes.
5. **Responses** are `{ result }` for single items and `{ result: { data, page or cursor, total } }` for lists, so your frontend can share one wrapper (like `callBackend` at work).
6. **Every list endpoint has a maximum `limit`** and a stable sort with a tie breaker on `id`. Endless's history API has neither a page maximum nor a tie breaker (note 07); yours has both.
7. **Every write that can happen twice is idempotent**: unique constraints plus `ON CONFLICT DO NOTHING`, never "check then insert".

## Request path

Every request goes: middleware (request id, logging) → guards (JWT, roles, verified wallet) → `ValidationPipe` (DTO) → controller → service → repository → database, and errors bubble to one global exception filter. Draw this on paper in phase 1 and keep it next to you.

## The frontend track

Build the frontend alongside each phase, thin and functional, with the patterns you use at work (RTK Query, one API wrapper, hooks per feature). It exists to prove each backend phase from the user's side, not to win a design award.

| Phase | Frontend work |
|---|---|
| 2 | Sign up, log in, silent refresh, protected pages |
| 3 | Connect wallet (wagmi), sign the nonce, show "verified" |
| 4 | Browse with filters, infinite scroll on the cursor feed, name page, watchlist |
| 5 | List and cancel flow: sign typed data, show errors by code |
| 6 | History page with tabs, date range, summary card |
| 8 | Buy with Stripe Checkout, "transfer your name" banner for sellers |
| 9 | Avatar upload with a presigned URL |
