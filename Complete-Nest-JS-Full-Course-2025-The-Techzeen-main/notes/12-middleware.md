# 12. Middleware

## Prerequisites, Required Tools & Generator Commands

Before writing middleware, review the required dependencies and CLI commands:

### 1. Required Packages & Type Definitions
NestJS middleware uses the Express request, response, and next function signatures. Ensure you have the core packages and Express types installed:
```bash
# Core framework
npm install @nestjs/common @nestjs/core

# Express TypeScript type definitions (for Request, Response, NextFunction)
npm install -D @types/express
```

### 2. Nest CLI Generator Command for Middleware
To generate a middleware class (like the `LoggerMiddleware` in this repo):
```bash
nest generate middleware middleware/logger
# Shorthand:
nest g mi middleware/logger --no-spec
```

## What middleware is

Middleware is a function (or, in NestJS, often a class) that runs before a request reaches its controller. The slide deck's definition is exactly right: "Middleware runs before the request reaches the controller." This concept did not originate with NestJS; it comes straight from Express, and NestJS's middleware system is built directly on top of it, which is why the shape of a NestJS middleware class should look familiar if you have ever used Express.

## Building the `LoggerMiddleware`

`src/middleware/logger/logger.middleware.ts`:

```ts
import { Injectable, NestMiddleware } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';
@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    console.log(`[${req.method}] - [${req.originalUrl}]`)
    next();
  }
}
```

`implements NestMiddleware` requires this class to have a `use` method with exactly this signature: `(req, res, next)`. These three parameters are the classic Express middleware signature. `req` is the incoming request object (you can read its method, URL, headers, body from here). `res` is the response object (you could end the response early from here if you wanted to, for example to block a request). `next` is a function that you must call when your middleware is done, to signal "pass control forward to whatever should run after me."

The actual logic here is small but genuinely useful: `console.log(`[${req.method}] - [${req.originalUrl}]`)` prints something like `[GET] - [/student/1]` to the server console for every single request that comes in, which is an extremely common real-world use for middleware, request logging. Then `next()` is called, letting the request continue on its way to whatever comes next (eventually, a guard, then a pipe, then the controller).

The one detail that trips people up the most: if you forget to call `next()`, the request simply hangs forever. The client's browser or HTTP client will sit there waiting for a response that never comes, because nothing downstream ever got the signal to continue.

## Registering middleware: `configure()` and `MiddlewareConsumer`

Unlike guards and pipes, which get attached with decorators (`@UseGuards`, `@UsePipes`) directly above a controller or route, middleware is registered in a different place entirely: inside a module class, by implementing the `NestModule` interface. Look at `src/app.module.ts` again:

```ts
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer.apply(LoggerMiddleware).forRoutes('*');
  }
}
```

`implements NestModule` requires `AppModule` to have a `configure(consumer: MiddlewareConsumer)` method. `MiddlewareConsumer` is an object NestJS gives you specifically for wiring up middleware. `consumer.apply(LoggerMiddleware)` says "I want to use `LoggerMiddleware`," and `.forRoutes('*')` says "apply it to every route in the entire application." `'*'` is a wildcard meaning "match everything." You could instead pass a specific string like `'student'` to only log requests to routes under `/student`, or even pass a specific controller class to scope it to just that controller's routes.

Because this is registered on `AppModule`, and `AppModule` is the root module that pulls in every other module, `LoggerMiddleware` genuinely runs on every single request this application ever receives, no matter which controller or module ultimately handles it.

## Middleware's use cases, and why each one fits here specifically

The slide deck lists five common use cases for middleware, and it is worth connecting each one to why middleware, specifically, is the right tool, rather than a guard or a pipe:

Logging incoming requests, exactly what `LoggerMiddleware` does here, is a good fit for middleware because you want it to run unconditionally, for every request, regardless of which controller or route eventually handles it, and you do not need any route-specific decision-making, you just want a side effect (writing a log line) to happen.

Authentication tokens (checking a JWT) often start in middleware because decoding a token and attaching the resulting user information onto the request object is a generic operation useful to almost every route, though the actual allow/deny decision based on that decoded information is typically then handled by a guard, which runs after middleware and has access to more specific, route-level context (like the `@Roles()` metadata seen in [11-guards-and-authorization.md](11-guards-and-authorization.md)).

Request transformation, blocking or redirecting requests, and setting headers are all naturally "before anything else happens" concerns, which is exactly what middleware is positioned for, since it runs earliest in the whole pipeline.

## Middleware versus Guard, precisely

The slide deck's comparison table is worth committing to memory because it is a very common point of confusion for beginners, and a common interview question:

Middleware runs before the controller and is meant for common, generic tasks unrelated to any specific route's authorization rules, like logging or decoding a token into a usable shape.

A guard runs specifically to decide whether a route can be accessed, based on authentication or authorization (role checks), and it runs after middleware, with access to much richer, route-specific context through `ExecutionContext` and `Reflector` (see [11-guards-and-authorization.md](11-guards-and-authorization.md)), which plain Express-style middleware does not have.

The practical rule of thumb: if the logic applies broadly and does not need to know which specific controller method is about to run, middleware is usually the simpler choice. If the logic is "should this specific request be allowed to reach this specific route," a guard is the correct tool, because it can inspect route-level metadata that middleware fundamentally cannot.

## Key terms recap

Middleware: a function or class that runs before a request reaches its controller, following the classic `(req, res, next)` signature.

`NestMiddleware`: the interface a middleware class implements, requiring a `use(req, res, next)` method.

`next()`: the function a middleware must call to pass control forward; forgetting to call it hangs the request.

`MiddlewareConsumer`: the object passed to a module's `configure()` method, used to wire up which middleware applies to which routes.

`forRoutes('*')`: applies the middleware to every route in the application; you can also target a specific path string or controller class instead.


---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. How is Middleware registered in NestJS? Why can't it be registered inside the `@Module()` decorator's metadata object?
**Answer:**
Unlike controllers and providers, middleware cannot be listed directly inside the `@Module({ ... })` configuration object. Instead, the module class must implement the `NestModule` interface and implement its `configure(consumer: MiddlewareConsumer)` method:
```typescript
@Module({ ... })
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer
      .apply(LoggerMiddleware)
      .exclude({ path: 'health', method: RequestMethod.GET })
      .forRoutes('*'); // or pass controller classes: .forRoutes(CustomerController)
  }
}
```
- **Why this design?**
  Middleware often requires granular configuration: attaching to specific HTTP methods, applying path wildcards, excluding health-check endpoints, or scoping to specific controller classes. The fluent `MiddlewareConsumer` builder API provides the expressive flexibility needed for route matching.

#### Q2. Can NestJS Middleware participate in Dependency Injection? Compare Class Middleware with Functional Middleware.
**Answer:**
- **Class-Based Middleware (`implements NestMiddleware`):**
  - Fully decorated with `@Injectable()`.
  - Can inject any provider from the module's dependency container via constructor injection (e.g., injecting `ConfigService` or a `LoggingService`).
  - Required when the middleware needs configuration values, database access, or external utility services.
- **Functional Middleware:**
  - A plain JavaScript function with the signature `(req: Request, res: Response, next: NextFunction) => void`.
  - Cannot inject dependencies.
  - Extremely lightweight with zero instantiation overhead.
  - Ideal for trivial, self-contained operations (like basic headers or simple timing logs).
  - Can be registered globally via `app.use(myFunctionalMiddleware)` in `main.ts`.

#### Q3. What happens if a middleware function neither calls `next()` nor sends an HTTP response (`res.send()` / `res.json()`)?
**Answer:**
The request lifecycle **hangs indefinitely**.
- The client connection remains open waiting for response bytes.
- After a long delay (typically 30 to 120 seconds, depending on the client, gateway, or reverse-proxy settings), the upstream client or reverse proxy (e.g., NGINX, Cloudflare, AWS ALB) will drop the connection and return an HTTP `504 Gateway Timeout`.
- On the server, the socket descriptor, buffer memory, and event listeners remain allocated until the OS or server socket timeout kicks in, causing memory leaks and socket pool starvation under high traffic.

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. Explain the Chain of Responsibility design pattern and how it powers web server request-response pipelines.
**Answer:**
- **The Pattern:** A behavioral design pattern that passes a request along a chain of potential handlers. Upon receiving a request, each handler decides either to process the request and pass it to the next handler in the chain, or to halt the chain (short-circuit) and produce a response directly.
- **In Web Middleware Pipelines:**
  ```text
  Client Request ──► [ CORS ] ──► [ RateLimiter ] ──► [ RequestID ] ──► [ Auth ] ──► Route Handler
                           ▲                │
                           └─ Blocks early ─┘ (e.g., 429 Too Many Requests)
  ```
- **Benefits:**
  1. **Decoupled Handlers:** Each middleware unit is small, isolated, and completely ignorant of what handlers precede or follow it.
  2. **Configurable Ordering:** The behavior of the entire system can be altered dynamically by rearranging the chain order in configuration.
  3. **Short-Circuiting:** Invalid or unauthenticated requests are stopped immediately at the perimeter before expensive downstream compute occurs.

#### Q2. What are "Cross-Cutting Concerns" in software architecture, and why is scattering them through domain handlers catastrophic?
**Answer:**
- **Definition:** Functions or features that span multiple system layers and modules, rather than belonging to a single domain entity (e.g., logging, distributed tracing, security headers, compression, request metrics, transaction management).
- **Catastrophic Failure of Scattering:**
  If every route handler manually writes 10 lines of code to log the request, check a rate limit, record latency to Prometheus, and set CORS headers:
  1. **Code Bloat & Obfuscation:** 80% of every method is boilerplate infrastructure, obscuring the actual 2 lines of core business logic.
  2. **Inconsistent Enforcement:** Developers will inevitably forget to copy-paste rate limiting or security logging onto new endpoints, opening critical security and audit holes.
  3. **High Maintenance Cost:** If the tracing header format changes (e.g., migrating from Zipkin to W3C Trace Context), every single controller file across hundreds of routes must be manually refactored.
Middleware centralizes these concerns into a single reusable pipeline location.

#### Q3. How do backend middleware pipelines implement Distributed Tracing (Correlation IDs / W3C Trace Context) in microservice architectures?
**Answer:**
In modern distributed architectures, a single user click might trigger requests across 15 microservices, asynchronous queues, and database systems.
- **The Correlation ID / Traceparent Pattern:**
  1. **Perimeter Ingestion:** An incoming request hits the entry API gateway. A middleware inspects the headers for an existing `traceparent` (W3C standard) or `x-correlation-id`.
  2. **Generation:** If absent, the middleware generates a cryptographically random UUID or distributed trace ID (combining timestamp, node ID, and sequence).
  3. **Context Propagation:** The middleware attaches this Trace ID to the request context (or asynchronous thread-local storage / `AsyncLocalStorage` in Node.js) and sets it on the outgoing response header (`X-Correlation-ID`) so the client can reference it.
  4. **Log Enrichment:** Every logger statement executed throughout that request automatically prefixes the log message with `[TraceID: 8f3a9c...]`.
  5. **Downstream Forwarding:** Whenever the service calls external HTTP microservices or publishes to a message broker (Kafka), an outgoing HTTP interceptor injects the same Trace ID into downstream headers.
  - *Result:* When an error occurs, an engineer can query a log aggregator (Elasticsearch, Datadog) by that single Trace ID and view the complete, chronological distributed timeline across all 15 servers.
