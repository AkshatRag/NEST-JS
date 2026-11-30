# 15. Environment Variables and Config

## Prerequisites, Required Tools & Installation Commands

Before managing configuration and `.env` files in NestJS, install the official config package and review the relevant CLI commands:

### 1. Required Libraries to Install
Install the official NestJS configuration module:
```bash
npm install @nestjs/config
```
*(Under the hood, `@nestjs/config` uses `dotenv` to parse `.env` files and `dotenv-expand` to expand variables).*

### 2. Optional Environment Validation Libraries
In production apps, you can validate that all required environment variables are present on startup using `joi`:
```bash
npm install joi
npm install -D @types/joi
```

### 3. Nest CLI Generator Command
To generate a service that reads environment variables (such as `EvService` in this repo):
```bash
nest generate service ev
# Shorthand:
nest g s ev --no-spec

nest generate controller ev --no-spec
```

## What an environment variable is, and why hardcoding values is a problem

An environment variable is a named value that lives outside your code, in the environment the process is running in, rather than being written directly into a source file. The slide deck's definition: "used to store values that change depending on the environment (development, production, testing), like database URLs, API keys, secrets, etc."

Imagine you hardcoded your real database password directly into a `.ts` file: `const dbPassword = "sup3rS3cret";`. Two problems immediately follow. First, if that file is ever committed to a public GitHub repository (a shockingly common real-world mistake), your production database password is now public. Second, the moment you need to run this same code against a different database, for testing, for a staging environment, for a different developer's local machine, you would have to go edit the source code itself and hope nobody accidentally commits their personal value over the real one. Environment variables solve both problems: the value lives outside the code entirely, is different per machine/environment, and never needs to be committed to version control at all.

## Why `.env` files are gitignored

Open `.gitignore` in the root of this project and you will find:

```
.env
.env.development.local
.env.test.local
.env.production.local
.env.local
```

This is why, if you clone this repository, there is no `.env` file sitting in it. `.env` files are meant to be created locally by each developer (or generated during deployment), containing that specific environment's actual secret values, and they are deliberately excluded from git so secrets never get committed to source control. In a real team, you would typically find an `.env.example` file (which is safe to commit, since it only lists variable names with placeholder or blank values) showing new developers exactly which variables they need to define locally.

## Wiring up `@nestjs/config`

This project uses the official `@nestjs/config` package (listed in `package.json`'s dependencies) to read environment variables cleanly, instead of reaching directly for Node's raw `process.env` everywhere. It is registered in `src/app.module.ts`:

```ts
imports: [EmployeeModule, CategoryModule, StudentModule, CustomerModule, ConfigModule.forRoot({
  isGlobal: true,
})],
```

`ConfigModule.forRoot({...})` sets up the configuration system for the whole app. By default, it automatically looks for a `.env` file in your project's root directory and loads every key/value pair inside it into a form your app can read through `ConfigService`.

`isGlobal: true` is the option worth understanding precisely. Normally in NestJS, if `CustomerModule` wanted to use something exported by `ConfigModule`, it would need to explicitly `import` `ConfigModule` itself, inside `customer.module.ts`, following the exact same import chain rules explained in [04-modules.md](04-modules.md). `isGlobal: true` skips that requirement entirely: once `ConfigModule` is registered as global anywhere (here, in the root `AppModule`), its exported `ConfigService` becomes available for injection into any provider, anywhere in the app, without that module needing to import `ConfigModule` itself.

## Reading a variable with `ConfigService`

`src/ev/ev.service.ts`:

```ts
import { Injectable } from '@nestjs/common';
import {ConfigService} from '@nestjs/config';
@Injectable()
export class EvService {
    constructor(private configureService: ConfigService){}

    getDbUrl(){
        return this.configureService.get<string>('DATABASE_URL')
    }
}
```

`ConfigService` is injected through the constructor exactly the same way `CategoryService` was injected into `CategoryController` (see [07-dependency-injection.md](07-dependency-injection.md)), because thanks to `isGlobal: true`, NestJS can supply it here without `EvService`'s own module needing to import `ConfigModule` directly.

`this.configureService.get<string>('DATABASE_URL')` reads the environment variable named `DATABASE_URL`. The `<string>` is a TypeScript generic telling `ConfigService` (and your editor) what type to expect back, purely for type safety on your end, it does not change what value is actually returned. If a `.env` file existed in this project's root containing a line like:

```
DATABASE_URL=mongodb://localhost:27017/mycourse
```

then `getDbUrl()` would return that exact string. If no `.env` file exists at all, or that specific key is missing from it, `get()` returns `undefined` instead (you can also pass a default value as a second argument, `get('DATABASE_URL', 'some-fallback-value')`, though this project's code does not do that here).

This is exposed through `src/ev/ev.controller.ts`:

```ts
@Controller('ev')
export class EvController {
    constructor(private readonly evService: EvService){}
    @Get()
    getUrl(){
        return this.evService.getDbUrl();
    }
}
```

`GET /ev` returns whatever `DATABASE_URL` currently resolves to. Since this repo has no `.env` file committed (by design, as explained above), running this project fresh and hitting this route would return an empty response, because the variable is genuinely undefined. To actually see this work, you would create a `.env` file yourself in the project root and add a `DATABASE_URL=...` line to it.

## `process.env` directly: the other place you have already seen this

Environment variables do not always need `@nestjs/config`. You already saw the plain Node.js way in `main.ts`:

```ts
await app.listen(process.env.PORT ?? 3000);
```

`process.env` is a plain JavaScript object (provided by Node.js itself, no package required) containing every environment variable currently set for this process. `process.env.PORT` reads a variable named `PORT` directly. `@nestjs/config`'s `ConfigService` is essentially a more structured, dependency-injection-friendly wrapper around this same underlying mechanism, plus the convenience of automatically loading a `.env` file into `process.env` for you at startup. Both approaches read from the exact same underlying source.

## Why this is genuinely important beyond just "keeping secrets"

The slide deck's "Why We Use Them" points map directly onto real workflows: securing sensitive info means your database password or a third party API key never appears in your git history at all. Easily switching between dev/staging/prod environments means the exact same compiled code can run against a completely different database or configuration just by changing which `.env` values are present on that machine, with zero code changes. Keeping the codebase clean and configurable means a value like a port number, or a feature flag, does not need a code change and a redeploy just to be tweaked.

## Key terms recap

Environment variable: a configuration value supplied outside the source code, through the operating environment the process runs in.

`.env` file: a plain text file of `KEY=value` pairs, typically excluded from version control, used to supply environment variables during local development.

`ConfigModule.forRoot({ isGlobal: true })`: sets up `@nestjs/config`, loading `.env` values and making `ConfigService` injectable anywhere in the app without needing to re-import `ConfigModule` in every module.

`ConfigService.get<T>('KEY')`: reads a specific environment variable in a type-safe way.

`process.env`: Node.js's own raw object holding every currently set environment variable, which `@nestjs/config` builds on top of.


---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. How does `@nestjs/config` operate, and what is the exact purpose of `isGlobal: true`?
**Answer:**
`@nestjs/config` internally wraps the `dotenv` and `dotenv-expand` libraries:
1. **At Startup:** It locates the `.env` file (by default in the project root), parses the key-value pairs, and loads them into Node's runtime `process.env`.
2. **`ConfigService` Wrapper:** It wraps raw `process.env` in an injectable provider (`ConfigService`) that offers type casting, default fallbacks, and validation.
3. **`isGlobal: true`:**
   In NestJS, a module's exported providers are private to modules that explicitly import it. If you have 20 feature modules and need configuration in all of them, you would normally have to write `imports: [ConfigModule]` in all 20 modules. Setting `isGlobal: true` in `ConfigModule.forRoot()` registers the module in the global scope once in `AppModule`, allowing any service anywhere in the application to inject `ConfigService` without re-importing `ConfigModule`.

#### Q2. How can you enforce strict environment variable validation at application startup so NestJS refuses to boot if a required variable is missing?
**Answer:**
NestJS supports schema validation via libraries like `Joi`:
1. Install `joi`: `npm install joi`.
2. Pass a validation schema to `ConfigModule.forRoot`:
   ```typescript
   import * as Joi from 'joi';

   ConfigModule.forRoot({
     isGlobal: true,
     validationSchema: Joi.object({
       NODE_ENV: Joi.string().valid('development', 'production', 'test').default('development'),
       PORT: Joi.number().default(3000),
       DATABASE_URL: Joi.string().required(), // App will crash immediately on boot if missing!
       JWT_SECRET: Joi.string().min(32).required(),
     }),
   })
   ```
If an operator deploys the container without setting `DATABASE_URL`, NestJS halts with a descriptive error before opening network ports, preventing silent runtime crashes later when user traffic hits database code.

#### Q3. Why is injecting `ConfigService` vastly superior to accessing raw `process.env.KEY` directly across your codebase?
**Answer:**
1. **Type Safety & Generics:** `process.env.KEY` always returns `string | undefined`. `configService.get<number>('PORT')` returns a typed value, and with custom config namespaces, provides full autocomplete.
2. **Fallback Defaults:** `configService.get('TIMEOUT', 5000)` allows clean in-code fallbacks.
3. **Unit Test Isolation:** If a service reads `process.env.DATABASE_URL` directly, testing that service requires mutating global Node process environment state (`process.env.DATABASE_URL = 'mock'`), which leaks across parallel test runners. With `ConfigService`, you simply pass a mock config object into the constructor (`new MyService(mockConfigService)`).
4. **Namespace Organization:** `@nestjs/config` allows grouping related settings into nested configuration factories (`registerAs('database', () => ({ ... }))`).

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. Explain Factor III of the Twelve-Factor App methodology ("Config: Store config in the environment") from first principles.
**Answer:**
- **The Core Rule:** An application's source code should be completely agnostic to the environment it runs in. The exact same built binary or Docker image should run in Development, Staging, and Production without modifying a single line of code or recompiling.
- **What is Config?**
  Everything that varies between deployments:
  - Database, Redis, and message queue connection URLs.
  - Third-party API credentials (Stripe, Twilio, AWS keys).
  - Canonical hostnames and port numbers.
- **Litmus Test:** Could the application source code be made open-source on public GitHub this afternoon without compromising any credentials? If the answer is no, configuration is leaked into code.
- **Why Environment Variables:** Environment variables are language-agnostic, OS-agnostic, supported by every container runtime (Docker, Kubernetes), and isolated from source code repositories.

#### Q2. What is the critical distinction between "Build-Time Configuration" and "Runtime Configuration" in CI/CD pipelines?
**Answer:**
- **Build-Time Configuration (Bake-In):**
  - Evaluated during the compile/build step (e.g., `npm run build` or `docker build`).
  - Values are permanently embedded into the compiled JavaScript bundle or container image layers.
  - *Catastrophic Flaw for Backends:* If database URLs or secrets are baked in during build, you have to build separate container images for staging and production, which violates the immutability of artifacts and permanently leaks secrets into Docker image layers inspectable via `docker history`.
- **Runtime Configuration (Environment Injection):**
  - Injected when the container is executed (`docker run -e DB_URL=...` or Kubernetes `SecretKeyRef`).
  - The application reads these values from the host OS environment at the instant of process startup.
  - *Benefit:* The exact same verified Docker image tested in staging is promoted directly to production; only the injected runtime environment variables change.

#### Q3. Why are plain `.env` files forbidden in production enterprise environments, and how do Secret Management engines replace them?
**Answer:**
- **Why `.env` Files Fail in Production:**
  1. **Persistence on Disk:** `.env` files live on the server file system. If a server is compromised via local file inclusion (LFI) or a backup disk snapshot is exposed, all production secrets are leaked in plain text.
  2. **Zero Audit Trails:** Anyone with SSH access can read a `.env` file without leaving a log. There is no record of who accessed which secret or when.
  3. **No Automatic Rotation:** If an API key is compromised, changing a `.env` file requires manually logging into every server, updating the file, and restarting processes.
- **Enterprise Secret Management (AWS Secrets Manager, HashiCorp Vault, GCP Secret Manager):**
  1. **Encryption at Rest & in Transit:** Secrets are encrypted using Hardware Security Modules (HSM) with KMS keys.
  2. **Dynamic In-Memory Fetching:** The backend queries the secret manager API at startup using authenticated IAM roles without writing anything to disk.
  3. **Automated Secret Rotation:** The engine rotates database passwords automatically every 30 days without downtime.
  4. **Strict Audit Logs:** Every single access to a secret emits an immutable audit event (AWS CloudTrail) recording the identity, IP, and timestamp.
