# 2. Project Setup and Structure

## Prerequisites, Required Tools & Installation Commands

To set up, install, and run this NestJS project structure from scratch, use the following tools and installation commands:

### 1. Prerequisites & Global Tools
- **Node.js** (v18.x or v20+ LTS)
- **Nest CLI** (for running the app with `nest start --watch` and building):
  ```bash
  npm install -g @nestjs/cli
  ```

### 2. Install Project Dependencies
If you have cloned or downloaded this project folder:
```bash
# Install all required dependencies listed in package.json
npm install
```

### 3. Step-by-Step Installation Commands for All Libraries
If you were installing every package used in this project manually:
```bash
# Production Runtime Dependencies:
# Core NestJS framework and Express HTTP adapter
npm install @nestjs/core @nestjs/common @nestjs/platform-express

# Reflection metadata and RxJS (reactive extensions used by NestJS)
npm install reflect-metadata rxjs

# Environment variable management (.env support)
npm install @nestjs/config

# DTO validation and object transformation
npm install class-validator class-transformer

# Developer & Tooling Dependencies:
npm install -D @nestjs/cli @nestjs/schematics @nestjs/testing
npm install -D typescript ts-node tsconfig-paths @types/node @types/express
npm install -D jest ts-jest supertest @types/jest @types/supertest
npm install -D eslint prettier eslint-config-prettier eslint-plugin-prettier typescript-eslint globals
```

## The npm scripts that run this project

Open `package.json` and look at the `scripts` block:

```json
"scripts": {
  "build": "nest build",
  "start": "nest start",
  "start:dev": "nest start --watch",
  "start:debug": "nest start --debug --watch",
  "start:prod": "node dist/main",
  "lint": "eslint \"{src,apps,libs,test}/**/*.ts\" --fix",
  "test": "jest",
  "test:e2e": "jest --config ./test/jest-e2e.json"
}
```

As a beginner, the two you will use constantly are `npm run start:dev` and `npm run test`.

`npm run start:dev` runs `nest start --watch`. The `nest` command comes from the `@nestjs/cli` package (a dev dependency). `--watch` means the process keeps running and automatically restarts the server every time you save a file, so you do not have to stop and re-run it manually while developing.

`npm run build` compiles all your TypeScript files in `src` into plain JavaScript inside a `dist` folder. `npm run start:prod` then runs the compiled JavaScript directly with plain Node (`node dist/main`), which is what you would actually deploy, since production servers do not need to compile TypeScript on the fly.

`npm run test` runs Jest against every file that matches `*.spec.ts` (this is configured inside the `jest` block of `package.json`). `npm run test:e2e` runs a separate configuration (`test/jest-e2e.json`) meant for end to end tests that spin up the whole application. Both are covered fully in [17-testing-in-nestjs.md](17-testing-in-nestjs.md).

## Dependencies versus devDependencies

Look at the two blocks in `package.json`.

`dependencies` are packages needed while the app is actually running: `@nestjs/common`, `@nestjs/core`, `@nestjs/platform-express` (the core framework), `@nestjs/config` (for environment variables), `class-validator` and `class-transformer` (for validating incoming data), `reflect-metadata` (required internally by NestJS's decorator and dependency injection system), and `rxjs` (Reactive Extensions for JavaScript, used internally by NestJS for things like guards that can return an `Observable`).

`devDependencies` are packages only needed while developing: the CLI, TypeScript itself, ESLint and Prettier (code style tools), and Jest plus Supertest (testing tools).

## `nest-cli.json` and `tsconfig.json`

`nest-cli.json` tells the Nest CLI where your source code lives:

```json
{
  "sourceRoot": "src",
  "compilerOptions": { "deleteOutDir": true }
}
```

`sourceRoot: "src"` is why every feature lives inside the `src` folder. `deleteOutDir: true` means every time you build, the old `dist` folder is wiped first so stale compiled files never linger around.

`tsconfig.json` configures the TypeScript compiler itself. Two settings matter a lot for how NestJS works under the hood:

```json
"emitDecoratorMetadata": true,
"experimentalDecorators": true
```

These two flags are what make decorators like `@Injectable()` and `@Controller()` possible at all. `experimentalDecorators` turns on decorator syntax support in TypeScript. `emitDecoratorMetadata` makes TypeScript also emit type information about constructor parameters into the compiled JavaScript, which is exactly how NestJS's dependency injection knows what class to inject into a constructor without you writing any extra configuration. This connects directly to [07-dependency-injection.md](07-dependency-injection.md), so keep this in the back of your mind.

## The folder structure of `src`

Here is what actually exists in this repo's `src` folder, grouped by what it demonstrates:

Root level files: `main.ts` (entry point), `app.module.ts` (root module), `app.controller.ts` and `app.service.ts` (the default "Hello World" feature that ships with every new Nest project).

Feature folders that are full standalone modules (each with its own `*.module.ts`): `category`, `customer`, `employee`, `student`. These are the "properly modularized" examples.

Feature folders registered directly on the root `AppModule` instead of having their own module file: `product`, `user`, `myname`, `user-roles`, `exception`, `database`, `ev`. These exist to keep some examples simple while you are still learning, and to show you that a module is not strictly mandatory for a tiny controller/service pair (though in real projects you almost always give every feature its own module, see [04-modules.md](04-modules.md) for why).

Cross cutting concern folders, meaning code that is not tied to one feature but applies across many: `common/pipes/uppercase` (a custom pipe), `filters/http-exception` (a custom exception filter), `guards/auth` and `guards/roles` (two different guard examples), `middleware/logger` (a custom middleware).

## The entry point: `main.ts`

Every NestJS application starts execution here:

```ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { ValidationPipe } from '@nestjs/common';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true
  }))
  await app.listen(process.env.PORT ?? 3000);
  app.enableShutdownHooks();
}
bootstrap();
```

Reading this line by line, in plain language:

`NestFactory.create(AppModule)` builds the entire application. It reads `AppModule`, discovers everything it imports (other modules, controllers, providers), builds the dependency injection container, and hands you back an `app` object representing the whole running application. This is the single most important line in any NestJS app, because it is the trigger that turns your `@Module`, `@Controller`, and `@Injectable` classes from plain TypeScript into a running, wired up web server.

`app.useGlobalPipes(new ValidationPipe({...}))` registers a pipe that runs on every single incoming request across the whole app (as opposed to a pipe applied to just one route). `whitelist: true` means any property on an incoming request body that is not declared in your DTO gets silently stripped out. `forbidNonWhitelisted: true` goes further: instead of silently stripping unknown properties, it rejects the request with an error if it contains any property you did not declare. This is explained fully in [10-validation-and-pipes.md](10-validation-and-pipes.md).

`app.listen(process.env.PORT ?? 3000)` starts the actual HTTP server. `process.env.PORT` reads an environment variable named `PORT`; if it is not set, `?? 3000` (the nullish coalescing operator) falls back to port 3000. This is your first taste of environment variables, expanded on in [15-environment-variables-and-config.md](15-environment-variables-and-config.md).

`app.enableShutdownHooks()` tells NestJS to actually call your lifecycle shutdown hooks (like `onApplicationShutdown`) when the process receives a termination signal (for example when you press Ctrl+C, or a hosting platform stops the container). Without this line, methods like the one in `src/database/database.service.ts` would never run. Full detail in [14-lifecycle-events.md](14-lifecycle-events.md).

`bootstrap()` at the very bottom is just calling the function you just defined, kicking the whole process off. `bootstrap` is only a name, by convention, not a special keyword.

## What to do next

Read [03-architecture-overview.md](03-architecture-overview.md) next. It zooms out from `main.ts` and explains, at a conceptual level, how a request actually travels through a NestJS app once it is running, and how the pieces you saw scattered across the `src` folder relate to each other.


---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. Explain the internal execution flow of `src/main.ts` and what `NestFactory.create(AppModule)` does behind the scenes.
**Answer:**
`main.ts` is the application entry point. When `NestFactory.create(AppModule)` executes:
1. **Module Graph Construction:** NestJS loads the root `AppModule`, recursively parses its `imports` array, builds a Directed Acyclic Graph (DAG) of all modules, and verifies there are no unresolvable circular dependencies.
2. **IoC Container Resolution:** It scans all `providers` and `controllers`, reads their constructor metadata (`reflect-metadata`), instantiates providers in topological dependency order (dependencies before dependents), and caches them as singletons.
3. **Route Discovery & Registration:** It inspects each controller's `@Controller('prefix')` and route method decorators (`@Get`, `@Post`), and registers them as route handlers on the underlying HTTP platform adapter (Express by default).
4. **Pipeline Binding:** Any global pipes, filters, guards, and interceptors declared via `app.useGlobal*()` are bound to the routing pipeline.
5. **Server Binding:** Finally, `await app.listen(port)` instructs the underlying HTTP server (e.g., Express's `http.createServer`) to bind to the network socket and accept connections.

#### Q2. Why is `app.enableShutdownHooks()` not enabled by default in NestJS, and what does it do?
**Answer:**
- **What it does:** It registers listeners on operating system process termination signals (`SIGTERM`, `SIGINT`, etc.). When a signal is caught, instead of the process exiting immediately, NestJS executes teardown lifecycle hooks (`onModuleDestroy`, `beforeApplicationShutdown`, `onApplicationShutdown`) on all providers in reverse dependency order.
- **Why not enabled by default:** Shutdown hooks consume system event listeners and increase memory overhead slightly. In environments like serverless functions (AWS Lambda, Google Cloud Functions), containers are frozen or spun down instantly by the cloud runtime without standard Unix signal handling, so automatic shutdown hooks can interfere with serverless lifecycles. For long-running servers and microservices in Docker/Kubernetes, you must explicitly enable them.

#### Q3. What is the practical difference between `whitelist: true` and `forbidNonWhitelisted: true` in `ValidationPipe`?
**Answer:**
- **`whitelist: true`:** When set to `true`, the `ValidationPipe` strips away any incoming property from the request body that does not have an explicit validation decorator in the corresponding DTO. It silently ignores undeclared properties without throwing an error.
- **`forbidNonWhitelisted: true`:** When combined with `whitelist: true`, if a client sends even a single property not declared in the DTO, `ValidationPipe` halts execution immediately and throws an HTTP `400 Bad Request` with an informative error message (e.g., `"property [extraField] should not exist"`).
- **Security Impact:** Using both prevents **Mass Assignment Vulnerabilities**, where an attacker attempts to send malicious payload fields like `{"role": "admin", "isVerified": true}` on registration endpoints.

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. Why do production backend systems strictly separate runtime `dependencies` from `devDependencies`, and how does this impact container security and deployment speed?
**Answer:**
- **Dependencies (`dependencies`):** Code required for the application to function in production (e.g., database drivers, HTTP frameworks, utility algorithms).
- **Development Dependencies (`devDependencies`):** Tools required only to build, lint, format, type-check, and test the source code (e.g., TypeScript compiler, Jest, ESLint, Prettier, nodemon).

**Engineering Impacts:**
1. **Container Image Size & Cold Starts:** Multi-stage Docker builds prune `devDependencies` (via `npm prune --production` or installing only production dependencies in the runtime stage). This shrinks production Docker images from 1GB+ down to 100MB-200MB, significantly speeding up container image pulls in Kubernetes and CI/CD pipelines.
2. **Attack Surface Reduction:** Development tools often include deep dependency trees with known Common Vulnerabilities and Exposures (CVEs). Excluding build tools from the final production container prevents attackers from exploiting vulnerabilities in dev tools in production environments.

#### Q2. What is Graceful Shutdown in distributed systems, and what real-world failures happen if a process is terminated abruptly?
**Answer:**
Graceful shutdown is the process by which a server stops accepting new incoming traffic while allowing in-flight requests and background transactions to complete cleanly before the process exits.

**Catastrophic Failures of Abrupt Termination (`kill -9` or missing signal handling):**
1. **In-Flight Data Loss:** An HTTP request in the middle of executing a bank transfer or writing an order record to a database is terminated midway, leaving data in an inconsistent or orphaned state.
2. **Database Connection Pool Exhaustion:** Database servers maintain connection pools with TCP keep-alives. If a backend node dies abruptly without sending TCP FIN/RST or closing database connections cleanly, the database server holds those connection slots open until a timeout (e.g., 10-30 minutes), potentially exhausting connection limits for other healthy backend nodes.
3. **Message Queue Non-Acknowledgment:** A background worker pulling a message from RabbitMQ/Kafka gets terminated before acknowledging the message, causing redundant reprocessing or delayed dead-lettering.

#### Q3. What is the difference between an application's Initialization Phase and its Request Execution Phase?
**Answer:**
- **Initialization Phase (Bootstrapping):**
  - Executes once when the application starts up.
  - Synchronous or heavy asynchronous operations: reading configuration files, parsing environment variables, establishing database connection pools, compiling route trees, and setting up the IoC dependency graph.
  - High CPU and memory spike allowed during startup; failure here should crash fast (`fail-fast principle`) before the service registers as healthy to the load balancer.
- **Request Execution Phase (Hot Path):**
  - Executes millions of times per day for incoming network requests.
  - Must be strictly optimized for low latency and zero unnecessary allocation overhead.
  - Heavy initializations, file reads, or connection setups should **never** happen during the hot path.
