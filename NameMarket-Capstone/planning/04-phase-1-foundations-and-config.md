# Phase 1: Foundations and Config

## Goal

An empty NestJS app that is already production shaped: it refuses to start with bad config, talks to Postgres through migrations, logs properly, returns errors in one shape, and runs its tests in CI on every push. No features yet.

## What you'll learn

Nest bootstrap and modules, `ConfigModule` with validation, TypeORM 0.3 `DataSource` and migrations, global pipes and filters, middleware, Docker Compose, GitHub Actions.

## Endless reference

1. Notes: root `02-high-level-architecture-and-bootstrap.md`, `03-configuration-and-secrets.md`, `04-database-typeorm-and-repositories.md`, `05-logging-and-observability.md`.
2. Code: `src/main.ts`, `src/app.module.ts`, `src/app-env-validation.ts`, `src/data-source.ts`, `src/components/marketplacev2/config/chain-config.loader.ts`.

## Scope

1. `nest new namemarket-api`, `strict: true` in `tsconfig`.
2. `docker-compose.yml` with two Postgres services: `db` (port 5432) and `db_test` (port 5433, tmpfs storage so it's always fresh).
3. A typed config loader: reads every key once, validates each (present, right format, e.g. `DATABASE_URL` is a URL, `JWT_ACCESS_SECRET` at least 32 chars), throws one error listing every bad key, and exposes a typed object through a provider. No `process.env` anywhere else in `src`.
4. `.env.example` listing every key, and a unit test that fails if `.env.example` and the loader disagree (the check Endless forgot, roadmap note 08).
5. TypeORM `DataSource` in `src/database/data-source.ts` used by both the app and the CLI. Scripts: `migration:generate`, `migration:run`, `migration:revert`. One first migration: create the `citext` extension.
6. Global `ValidationPipe` with `whitelist`, `forbidNonWhitelisted`, `transform`.
7. A request id middleware (reuse an incoming `x-request-id` or create one), a logging interceptor (method, path, status, duration, request id), JSON logs when `NODE_ENV=production`.
8. A global exception filter producing `{ statusCode, code, message, requestId }`, mapping unknown errors to 500 without leaking stack traces.
9. `GET /health`: checks the database with `SELECT 1`, returns `{ status, db }`.
10. GitHub Actions: install, lint, typecheck, unit tests on every push.
11. Optional early deploy: push the app to any free host (Render, Railway) so "it runs somewhere else" is true from week one.

## Acceptance criteria

1. Removing any required key makes `npm run start` exit with a message naming that key, before Nest finishes booting.
2. `npm run migration:run` creates the extension; `migration:revert` removes it.
3. A request with an unknown body field returns 400 with your error shape.
4. A thrown `new Error('boom')` in a test route returns 500 with `code: 'INTERNAL'` and no stack trace, and the log line has the same request id.
5. CI is green on the first commit and turns red when you break a test on purpose.

## Tests to write

1. Config loader: valid config passes; each missing or malformed key fails with its name in the message; the `.env.example` parity test.
2. Exception filter: `HttpException`, validation errors and unknown errors all map to the one shape.
3. e2e: `GET /health` returns 200 against `db_test`.

## Compare with Endless

Endless loads secrets from AWS Secrets Manager at startup (note 03) and has no `.env` in production. Write down what changes in your loader if its values came from Secrets Manager instead of the environment, and keep that in mind for phase 10. Also note: Endless's pipe uses `whitelist` without `forbidNonWhitelisted`; write one sentence on what that cost the History page.

## Stretch

Graceful shutdown: `app.enableShutdownHooks()` and a test proving the app finishes in flight requests on `SIGTERM` (ECS sends it on every deploy).
