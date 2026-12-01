# 18. Request Lifecycle Recap

## Prerequisites, Toolkit & Generator Commands Summary

Here is the complete reference of tools, libraries, and CLI commands powering every stage of the request lifecycle:

### 1. Complete Project Installation Commands
```bash
# Global CLI
npm install -g @nestjs/cli

# Core Runtime Framework & Reflection
npm install @nestjs/core @nestjs/common @nestjs/platform-express reflect-metadata rxjs

# Environment & Configuration (ConfigModule / ConfigService)
npm install @nestjs/config

# DTO Validation & Transformation (ValidationPipe)
npm install class-validator class-transformer

# Testing Tools (Jest, Supertest, TestingModule)
npm install -D @nestjs/testing jest ts-jest supertest @types/jest @types/supertest

# Tooling, Types & Linter
npm install -D typescript ts-node tsconfig-paths @types/node @types/express eslint prettier
```

### 2. Nest CLI Generators for Each Lifecycle Layer
```bash
# Step 1: Middleware
nest generate middleware middleware/logger

# Step 2: Guards
nest generate guard guards/auth
nest generate guard guards/roles

# Step 4: Pipes
nest generate pipe common/pipes/uppercase

# Step 5: Controllers & Services
nest generate controller student
nest generate service student

# Step 8: Exception Filters
nest generate filter filters/http-exception
```

You now know every individual piece. This note puts them back together in the exact order they run, using a single, concrete example request, and then gives you a table mapping every folder in `src` back to the note that explains it, so this file can double as a map of the whole project.

## The exact order things run, in a real NestJS app

For any incoming HTTP request, NestJS runs things in this order:

1. Middleware, registered globally or for matching routes. In this project, `LoggerMiddleware` (see [12-middleware.md](12-middleware.md)) runs here, for every single route, because `AppModule` applies it with `forRoutes('*')`.
2. Guards, attached to the matched route or controller. In this project, `AuthGuard` and `RolesGuard` (see [11-guards-and-authorization.md](11-guards-and-authorization.md)) run here, but only on the specific routes that used `@UseGuards(...)`.
3. Interceptors (before the handler runs). This repo does not use any custom interceptors, so this step is mentioned here only for completeness, interceptors are a related but separate mechanism from guards and pipes, letting you run code both before and after a route handler, useful for things like transforming a response's shape or measuring how long a request took.
4. Pipes, applied to individual parameters (`@Param`, `@Body`, `@Query`) or globally. In this project, the global `ValidationPipe` (see [10-validation-and-pipes.md](10-validation-and-pipes.md)) runs here for every route, alongside any route-specific pipes like `ParseIntPipe` or the custom `UppercasePipe`.
5. The route handler itself, meaning your actual controller method (see [05-controllers.md](05-controllers.md)), which almost always just calls straight into a service method (see [06-services-and-providers.md](06-services-and-providers.md)).
6. Interceptors again (after the handler runs, transforming the outgoing response), again not used in this repo.
7. The response is sent back to the client, unless something threw an error anywhere in steps 1 through 5, in which case control jumps straight to step 8.
8. Exception filters, which only run if an error was thrown somewhere along the way. In this project, `HttpExceptionFilter` (see [13-exception-filters.md](13-exception-filters.md)) runs here, but only for routes on `ExceptionController`, where it was applied with `@UseFilters(...)`. Everywhere else in this app, NestJS's own default exception handling formats the error response instead.

## Walking through one real request from this repo, start to finish

Take `GET /exception/hello/abc`, hitting `src/exception/exception.controller.ts`.

The request arrives at the server. `LoggerMiddleware` runs first (because it applies to `'*'`), printing `[GET] - [/exception/hello/abc]` to the console, then calling `next()` to let the request continue.

NestJS matches the URL to `ExceptionController`'s `getHello` method. This route has no `@UseGuards(...)` attached, so no guard logic runs, the request moves straight through this stage.

The global `ValidationPipe` has nothing to check here (there is no DTO-typed body on this route), so it passes through with no effect. Then the parameter-specific pipe kicks in: `@Param('id', ParseIntPipe)` tries to convert the string `"abc"` into a number. It cannot, so `ParseIntPipe` throws a `BadRequestException` right here, and `getHello`'s method body never actually executes.

Because an exception was thrown, execution jumps to exception filter handling. `ExceptionController` has `@UseFilters(HttpExceptionFilter)` on it, so this specific custom filter catches the error, builds its own response shape (`statusCode`, `timestamp`, `path`, `message`), and sends that back to the client as the final HTTP response.

Now take a second example, `POST /customer` with a valid body `{"name": "Zara", "age": 22}`, hitting `src/customer/customer.controller.ts`.

`LoggerMiddleware` runs and logs the request. There is no guard on this route, so that step is skipped. The global `ValidationPipe` inspects the body against `CreateCustomerDto`, confirms `name` is a string and `age` is an integer, and lets it through, converting the plain object into a real `CreateCustomerDto` instance in the process (see [08-dto-and-interfaces.md](08-dto-and-interfaces.md) and [10-validation-and-pipes.md](10-validation-and-pipes.md)). `addCustomer(createCustomerDto)` runs, calling straight into `this.customerService.addCustomer(createCustomerDto)`, which generates an `id`, pushes the new customer onto its in-memory array, and returns the newly created customer object. That object flows back up through the controller and becomes the JSON response sent to the client, with a `201 Created` status by default (NestJS's default status code for a successful `POST`).

## A map of every folder in `src` to the concept it teaches

| Folder / file | Concept | Note |
|---|---|---|
| `main.ts` | Application bootstrap, global pipe, port, shutdown hooks | [02](02-project-setup-and-structure.md) |
| `app.module.ts` | Root module, imports, middleware configuration | [04](04-modules.md), [12](12-middleware.md) |
| `app.controller.ts` / `app.service.ts` | Basic controller/service pair | [05](05-controllers.md), [06](06-services-and-providers.md) |
| `category/` | Full feature module, controller delegating to service | [04](04-modules.md), [06](06-services-and-providers.md) |
| `customer/` | Feature module, DTO with `class-validator`, interface, in-memory storage | [08](08-dto-and-interfaces.md), [07](07-dependency-injection.md) |
| `employee/` | Minimal module, and an example of a controller *not* using its service (a pattern to avoid) | [05](05-controllers.md) |
| `student/` | Complete REST CRUD example, all five HTTP verbs, `NotFoundException` | [09](09-rest-api-and-http-methods.md) |
| `product/` | `AuthGuard` in use, service and controller with basic unit tests | [11](11-guards-and-authorization.md), [17](17-testing-in-nestjs.md) |
| `user/`, `myname/` | Simple controllers; `myname` also shows a custom pipe on a single field | [10](10-validation-and-pipes.md) |
| `user-roles/` | `RolesGuard` plus a custom `@Roles()` decorator in use | [11](11-guards-and-authorization.md) |
| `guards/auth/` | A basic token-checking `CanActivate` guard | [11](11-guards-and-authorization.md) |
| `guards/roles/` | Role enum, `SetMetadata`-based custom decorator, `Reflector`-based guard | [11](11-guards-and-authorization.md) |
| `middleware/logger/` | A `NestMiddleware` implementation | [12](12-middleware.md) |
| `filters/http-exception/` | A custom `ExceptionFilter` | [13](13-exception-filters.md) |
| `exception/` | Controller using the custom filter plus `ParseIntPipe` | [13](13-exception-filters.md), [10](10-validation-and-pipes.md) |
| `common/pipes/uppercase/` | A custom `PipeTransform` implementation | [10](10-validation-and-pipes.md) |
| `database/` | `OnModuleInit` / `OnApplicationShutdown` lifecycle hooks | [14](14-lifecycle-events.md) |
| `ev/` | `ConfigService` reading an environment variable | [15](15-environment-variables-and-config.md) |
| `*.spec.ts` files throughout `src` | Unit tests | [17](17-testing-in-nestjs.md) |
| `test/app.e2e-spec.ts` | End to end test | [17](17-testing-in-nestjs.md) |

## Where to go from here

At this point you have a complete map of NestJS's core building blocks, grounded entirely in a real, working codebase. The most useful next step is not reading more, it is breaking things on purpose. Try adding a `DELETE` route to `CustomerController` and its matching method in `CustomerService`. Try adding a `Roles(Role.User)` restricted route to `UserRolesController`. Try writing your own custom pipe that rejects negative numbers. Try adding an actual `.env` file with a `DATABASE_URL` value and confirming `GET /ev` returns it. Every one of those exercises reuses a pattern that already exists somewhere in this same codebase, which is exactly why this project is structured as many small, repeated examples rather than one large app: the pattern is what you are really here to learn, not any single feature.


---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. Recite the exact, end-to-end chronological pipeline of a request in NestJS from network ingress to egress.
**Answer:**
When an HTTP request hits a NestJS application, it travels through this strict, deterministic pipeline:
1. **Global Middleware:** Registered via `consumer.apply()` or `app.use()`.
2. **Module / Route-Specific Middleware:** Bound to specific paths.
3. **Global Guards:** Registered via `app.useGlobalGuards()` or `APP_GUARD`.
4. **Controller Guards:** Bound via `@UseGuards()` at class level.
5. **Route Guards:** Bound via `@UseGuards()` at method level.
6. **Global Interceptors (Pre-Controller Phase):** Execute logic before the route handler runs.
7. **Controller Interceptors (Pre-Controller Phase).**
8. **Route Interceptors (Pre-Controller Phase).**
9. **Global Pipes:** Registered via `app.useGlobalPipes()` (e.g., `ValidationPipe`).
10. **Controller Pipes.**
11. **Route Pipes.**
12. **Route Parameter Pipes:** (e.g., `@Param('id', ParseIntPipe)`).
13. **Route Handler (Controller Method):** Executes and invokes injected Service providers.
14. **Service Layer (Domain Logic):** Queries database/repositories and returns domain data.
15. **Route Interceptors (Post-Controller Phase):** Transform or map outgoing response data via RxJS operators (`map`, `tap`).
16. **Controller Interceptors (Post-Controller Phase).**
17. **Global Interceptors (Post-Controller Phase).**
18. **Response Serialization:** NestJS serializes output to JSON, sets HTTP status code, and sends response headers.
19. **Exception Filters (Triggered on any error along the pipeline):**
    - If **any** stage (middleware, guard, pipe, controller, service) throws an error, execution breaks immediately and jumps to:
    - Route Filter $\rightarrow$ Controller Filter $\rightarrow$ Global Filter $\rightarrow$ Default Framework Filter.

#### Q2. What are the key architectural differences between Middleware, Interceptors, and Guards in NestJS?
**Answer:**
| Feature | Middleware | Guard | Interceptor |
| :--- | :--- | :--- | :--- |
| **Execution Point** | First (Before routing) | Second (After routing) | Third (Surrounds handler execution) |
| **Context Awareness** | Dumb (raw `req, res, next`) | Smart (`ExecutionContext`) | Smart (`ExecutionContext` + CallHandler) |
| **Can inspect handler metadata?** | No | Yes (via `Reflector`) | Yes (via `Reflector`) |
| **Primary Use Case** | Protocol/transport concerns (CORS, body parsing, raw logs) | Authentication & Authorization decisions | Modifying return values, caching, measuring latency, timeout handling |
| **Can wrap response stream?** | No (only via monkey-patching `res.send`) | No | Yes (native RxJS `Observable` pipeline) |

#### Q3. How do Interceptors wrap execution using RxJS `CallHandler`, and what can they accomplish that pipes or guards cannot?
**Answer:**
Interceptors implement `NestInterceptor` and receive an `ExecutionContext` and a `CallHandler`:
```typescript
@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const now = Date.now();
    // Pre-handler logic executes HERE
    return next.handle().pipe(
      // Post-handler logic executes HERE
      tap(() => console.log(`Execution time: ${Date.now() - now}ms`)),
      map((data) => ({ data, timestamp: new Date() })), // Transform response envelope!
    );
  }
}
```
- By invoking `next.handle()`, the interceptor triggers the downstream controller handler.
- Because it returns an RxJS stream, the interceptor can mutate the outgoing response body (e.g., wrapping all responses in a standard `{ success: true, data: [...] }` envelope), add global response timeouts (`timeout(5000)`), cache responses in Redis, or retry failed requests.

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. Explain the "Russian Doll" (Onion Architecture) model of Web Server Request-Response pipelines from first principles.
**Answer:**
In modern web architectures, a request pipeline is structured as concentric layers wrapping the core handler:
```text
┌────────────────────────────────────────────────────────┐
│ 1. Network / Transport Middleware (CORS, Compression) │
│   ┌────────────────────────────────────────────────────┤
│   │ 2. Security & Auth Perimeter (Token verify, IP)    │
│   │   ┌────────────────────────────────────────────────┤
│   │   │ 3. Observability & Profiling (Latency timers)  │
│   │   │   ┌────────────────────────────────────────────┤
│   │   │   │ 4. Validation & Deserialization (Pipes)   │
│   │   │   │   ┌────────────────────────────────────────┤
│   │   │   │   │        5. CORE BUSINESS DOMAIN         │
│   │   │   │   └────────────────────────────────────────┤
│   │   │   │ 4. Outgoing Data Serialization             │
│   │   │   └────────────────────────────────────────────┤
│   │   │ 3. Log Request Metrics & Latency Record        │
│   │   └────────────────────────────────────────────────┤
│   │ 2. Security Headers (HSTS, CSP)                    │
│   └────────────────────────────────────────────────────┤
│ 1. Response Compression (Gzip / Brotli byte encode)    │
└────────────────────────────────────────────────────────┘
```
- **The Inward Pass (Ingress):** Unpacks, authenticates, validates, and narrows data until pure domain logic runs.
- **The Outward Pass (Egress):** Formats, enriches, logs, compresses, and writes data out to the network socket.
- **Symmetry:** Every layer has the power to inspect the request *on the way in* and inspect/mutate the response *on the way out*.

#### Q2. What is a "Latency Budget" in backend microservices, and how does each pipeline layer contribute to Time-To-First-Byte (TTFB)?
**Answer:**
- **Latency Budget:** The maximum allowable duration allocated for a service to process a request and emit the first byte of response to meet a Service Level Objective (e.g., $99.9\text{th}$ percentile latency $< 100\text{ms}$).
- **Pipeline Breakdown:**
  1. **Transport / TLS Handshake:** $10\text{ms}-30\text{ms}$ (if connection not reused).
  2. **Middleware (JSON parsing & CORS):** $0.5\text{ms}-2\text{ms}$.
  3. **Authentication (JWT verification or Redis session lookup):** $1\text{ms}-5\text{ms}$.
  4. **Validation (Schema check):** $0.5\text{ms}-2\text{ms}$.
  5. **Domain Processing & Database I/O:** $10\text{ms}-50\text{ms}$ (The primary consumer).
  6. **Serialization & Interceptors:** $1\text{ms}-3\text{ms}$.
- **Engineering Principle:**
  If the perimeter pipeline (layers 1-4) is inefficient, bloated with synchronous file reads or excessive reflection, it burns through 40% of the latency budget before domain code even executes. Every layer must be strictly monitored for allocation and processing overhead.

#### Q3. What is the difference between Ingress Pipeline Processing and Egress Pipeline Processing in high-throughput backend services?
**Answer:**
- **Ingress Processing (Inward Flow):**
  - **Objective:** Threat detection, contract enforcement, and preparation.
  - **Tasks:**
    - Reject malformed byte streams.
    - Decrypt and verify cryptographic signatures (JWT / HMAC).
    - Enforce rate limits.
    - Deserialize raw strings into typed domain objects.
    - Enforce security whitelists.
  - **Design Rule:** Fail as early and cheaply as possible.
- **Egress Processing (Outward Flow):**
  - **Objective:** Standardization, security hardening, and transport optimization.
  - **Tasks:**
    - Filter and sanitize sensitive fields (stripping internal IDs, password hashes).
    - Attach defensive HTTP headers (`Strict-Transport-Security`, `X-Content-Type-Options: nosniff`).
    - Attach caching directives (`ETag`, `Cache-Control: max-age=...`).
    - Serialize objects to compact JSON or Protobuf byte buffers.
    - Stream compressed chunks over the network.
  - **Design Rule:** Ensure consistent data contracts and zero data leakage.
