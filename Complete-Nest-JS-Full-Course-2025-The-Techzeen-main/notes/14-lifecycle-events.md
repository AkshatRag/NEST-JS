# 14. Lifecycle Events

## Prerequisites, Required Tools & Generator Commands

Before implementing lifecycle hooks, review the required tools and commands:

### 1. Required Packages
All lifecycle interfaces (`OnModuleInit`, `OnApplicationBootstrap`, `OnModuleDestroy`, `OnApplicationShutdown`) are built into `@nestjs/common` with zero external dependencies needed:
```bash
npm install @nestjs/common @nestjs/core
```

### 2. Nest CLI Generator Command
To generate a service or provider that implements lifecycle hooks (such as `DatabaseService` in this repo):
```bash
nest generate service database
# Shorthand:
nest g s database --no-spec
```

### 3. Activating OS Signal Listeners in `main.ts`
Remember that shutdown hooks require `app.enableShutdownHooks()` to be called in `main.ts` so the Node process listens for termination signals (`SIGINT`, `SIGTERM`).

## What a lifecycle hook is

A NestJS application does not just spring into existence fully formed and then run forever unchanged. It goes through distinct stages: modules and their providers get created and initialized, the app finishes bootstrapping and starts accepting requests, and eventually the app shuts down. A lifecycle hook is a specially named method that NestJS will automatically call for you at one of these specific stages, if your class implements the matching interface. The slide deck's summary is exactly right: these are "special methods/hooks provided by NestJS, automatically called at different stages of a module/service/component's life, used to perform actions during creation or destruction."

## The lifecycle hooks the slides list, and what triggers each one

`onModuleInit()`, called once this module (and its dependencies) have been fully initialized.

`onModuleDestroy()`, called just before this module is torn down.

`onApplicationBootstrap()`, called once the entire application, all modules included, has finished initializing and is fully ready.

`onApplicationShutdown(signal?: string)`, called when the application is shutting down, and it receives the actual OS signal that triggered the shutdown (for example `'SIGINT'`, sent when you press Ctrl+C in the terminal).

Each of these corresponds to an interface you can implement on any provider: `OnModuleInit`, `OnModuleDestroy`, `OnApplicationBootstrap`, `OnApplicationShutdown`. Implementing the interface (which, structurally, just means having a method with the matching name) is what tells NestJS to actually call that method at the right time.

## Why you would ever need this: the `DatabaseService` example

This is the clearest real use case, and this repo has a working example of exactly this pattern, `src/database/database.service.ts`:

```ts
import { Injectable, OnModuleInit, OnApplicationShutdown } from '@nestjs/common';

@Injectable()
export class DatabaseService {
    private isConnected = false;

    onModuleInit(){
        this.isConnected = true;
        console.log('Database Connected!');
    }

    onApplicationShutdown(signal: string){
        this.isConnected = false;
        console.log(`Database Disconnected duw to app shutdown. Signal ${signal}`)
    }

    getStatus(){
        return this.isConnected ? 'Connected' : 'Disconnect';
    }
}
```

`implements OnModuleInit, OnApplicationShutdown` is not actually written here (notice the class does not literally say `implements OnModuleInit`), but the method names, `onModuleInit` and `onApplicationShutdown`, still match exactly what NestJS looks for, and NestJS calls lifecycle hooks based on whether a matching method exists on the class, not strictly on whether the `implements` keyword was written. Writing `implements OnModuleInit` is still considered good practice because it gets TypeScript to check that your method signature is correct, but functionally, having the correctly named method is what actually matters at runtime.

This service simulates a database connection with a simple boolean flag, `isConnected`, since this teaching project does not wire up a real database (see [16-mongodb-and-nosql-intro.md](16-mongodb-and-nosql-intro.md)). `onModuleInit()` runs the moment this module has finished initializing, flipping `isConnected` to `true` and logging `Database Connected!` to the console, exactly the point in a real app where you would actually open a real database connection. `onApplicationShutdown(signal)` runs when the whole application is shutting down, flipping `isConnected` back to `false` and logging the shutdown along with which signal caused it, exactly the point in a real app where you would cleanly close that real database connection so you do not leak resources or leave a connection hanging when the process exits.

`getStatus()` is a normal method with no lifecycle meaning at all, it simply reports the current value of `isConnected`, and it is exposed through `src/database/database.controller.ts`:

```ts
@Controller('database')
export class DatabaseController {
    constructor(private readonly databaseService: DatabaseService){}

    @Get('status')
    getStatus(){
        return {
            status: this.databaseService.getStatus(),
        }
    }
}
```

If you started this app and immediately requested `GET /database/status`, you would see `{"status": "Connected"}`, proving `onModuleInit` already ran before your request even had a chance to arrive, since module initialization always happens during startup, before the server starts accepting any traffic at all.

## The missing piece that makes shutdown hooks actually fire: `enableShutdownHooks()`

Go back to `main.ts`:

```ts
async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  ...
  await app.listen(process.env.PORT ?? 3000);
  app.enableShutdownHooks();
}
```

This line is easy to miss, but it is required for `onApplicationShutdown` to ever be called at all. By default, NestJS does not automatically listen for OS-level termination signals. `app.enableShutdownHooks()` tells NestJS to start listening for signals like `SIGINT` (Ctrl+C) and `SIGTERM` (the signal most hosting platforms send when stopping a container), and when one arrives, to run every registered `onApplicationShutdown` hook across the whole app before the process actually exits. If this line were removed from `main.ts`, `DatabaseService`'s `onApplicationShutdown` would simply never run, no matter how the process was stopped, and you would lose the chance to do any clean shutdown work (closing database connections, finishing in-flight logs, and so on).

## When you would reach for each hook, practically

`onModuleInit`: the most commonly used hook. Good for anything that must be ready before the module starts actually handling requests, opening a database connection, warming a cache, loading configuration that requires an asynchronous call.

`onApplicationBootstrap`: less common, useful when you specifically need to know that every single module in the whole app (not just this one) has already finished its own initialization, for example if your logic depends on another, unrelated module having already set something up.

`onModuleDestroy` / `onApplicationShutdown`: for graceful cleanup, closing connections, flushing buffered logs, letting in-flight requests finish, so that stopping your app does not corrupt data or lose work silently.

## Key terms recap

Lifecycle hook: a specially named method NestJS automatically calls at a specific stage of a module's or the application's life.

`onModuleInit`: runs once a module (and what it depends on) has finished initializing.

`onApplicationShutdown`: runs when the application is shutting down, receiving the OS signal that triggered it.

`enableShutdownHooks()`: the call in `main.ts` required for shutdown-related lifecycle hooks to actually be triggered at all.


---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. Detail the exact chronological sequence of NestJS lifecycle hooks during startup and shutdown.
**Answer:**
NestJS executes lifecycle hooks in two distinct phases:

**Phase 1: Application Bootstrapping (Startup)**
1. **Module Discovery & Instantiation:** The IoC container instantiates providers in topological dependency order.
2. **`onModuleInit()`:** Called on every provider/controller/module immediately after its host module's dependencies have resolved.
3. **`onApplicationBootstrap()`:** Called once **all modules** have completely initialized and all `onModuleInit` calls across the entire app have finished. The app is now ready to receive network traffic.
4. **Server Listen:** `await app.listen(port)` starts the underlying HTTP listener.

**Phase 2: Application Teardown (Shutdown - requires `enableShutdownHooks()`)**
1. **Signal Interception:** Node receives an OS signal (`SIGTERM`, `SIGINT`).
2. **`onModuleDestroy()`:** Called on providers/modules to stop accepting new work.
3. **`beforeApplicationShutdown(signal?: string)`:** Called right after all `onModuleDestroy` handlers finish. Connections are still alive.
4. **Listener Close:** Nest closes the underlying HTTP server so no new incoming connections can be established.
5. **`onApplicationShutdown(signal?: string)`:** Final cleanup hook. Closing database pools, flushing logs to disk, and closing message broker connections.
6. **Process Termination:** The Node.js runtime exits cleanly with status code `0`.

#### Q2. What is the practical architectural difference between `onModuleInit()` and `onApplicationBootstrap()`?
**Answer:**
- **`onModuleInit()`:**
  - Scoped to the module boundary.
  - Ideal for local provider setup that does not depend on other modules having finished their initialization (e.g., initializing an in-memory cache map, compiling internal schemas, or testing a local database connection).
  - *Risk:* If Module A tries to call a method on Module B inside `onModuleInit()`, Module B might not have finished its own setup yet.
- **`onApplicationBootstrap()`:**
  - Global application-level barrier.
  - Guaranteed to execute only after **every single module and provider** in the entire application has successfully completed `onModuleInit()`.
  - Ideal for cross-module coordination: pre-warming system caches, running database migration checks, initializing background cron workers, or sending a "Service Ready" notification to a service registry (Consul/Eureka).

#### Q3. Why is calling `await app.close()` essential in integration tests and script executions?
**Answer:**
When writing integration or E2E tests with `Test.createTestingModule()`, if you simply let the test file finish without calling `await app.close()`:
1. Active TCP connections (database connection pools, Redis clients, RabbitMQ channels) remain open in the background.
2. The Node.js event loop detects active handles and refuses to exit, causing Jest to hang indefinitely with the warning: `"Jest did not exit one second after the test run has completed. This usually means that there are asynchronous operations that weren't stopped in your tests."`
3. Calling `await app.close()` triggers all destruction hooks (`onModuleDestroy`, `onApplicationShutdown`), cleanly terminating all open socket connections and allowing the test runner to exit immediately.

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. Why is connection pre-warming and connection pool management performed during startup rather than lazily on the first user request?
**Answer:**
- **Lazy Initialization (Cold First Request Anti-Pattern):**
  - The application opens database connections or establishes TLS handshakes only when the first user request arrives.
  - *Consequences:* The first user experiences massive latency spikes (TCP handshake + TLS negotiation + database authentication can easily add 500ms-2000ms). If multiple requests arrive simultaneously at startup, they trigger a "thundering herd" of parallel connection requests to the database, potentially overwhelming database connection limits.
- **Eager Initialization (Pre-Warming in Lifecycle Startup):**
  - During the bootstrap lifecycle, the backend pre-allocates a connection pool (e.g., 20 warm TCP connections).
  - Validates credentials and schema access before opening network ports.
  - If the database is unreachable or credentials are bad, the service crashes immediately (`Fail-Fast`) during deployment before registering as healthy with the load balancer, preventing user traffic from ever hitting a broken instance.

#### Q2. How do Kubernetes Lifecycle Probes (Liveness, Readiness, Startup) coordinate with backend application lifecycle hooks?
**Answer:**
In modern container orchestrators (Kubernetes):
1. **Startup Probe:** Probes `/health/startup`. Kubernetes waits until this returns `200` before evaluating other probes. Gives slow-starting apps time to boot without being killed prematurely.
2. **Readiness Probe:** Probes `/health/ready`. Checks if the service is ready to accept user traffic (database connections connected, caches warmed up). If this fails or during shutdown, Kubernetes immediately removes the pod IP from the Service's endpoint routing pool so zero new requests are routed to this pod.
3. **Liveness Probe:** Probes `/health/live`. Checks if the process is deadlocked or in an unrecoverable infinite loop. If it fails, Kubernetes kills and restarts the container.
4. **Graceful Teardown Flow:**
   - Kubernetes sends `SIGTERM` to the container and simultaneously removes the pod from endpoints.
   - The container's shutdown hook intercepts `SIGTERM`.
   - The app waits a brief grace period (e.g., 5 seconds) to finish handling in-flight requests that were already in the network pipe, closes database connections, and exits.

#### Q3. What is a "Zombie Process" and a "Resource/File Descriptor Leak" when backend lifecycle cleanup is neglected?
**Answer:**
- **File Descriptor (FD) Leak:**
  In Unix systems, everything is a file: open network sockets, database connections, log files, and pipes each consume a kernel File Descriptor. If an application continuously opens connections without closing them on shutdown or error, the OS reaches the process limit (`ulimit -n`, typically 1024 or 65535).
  - *Result:* The server crashes with `EMFILE: too many open files` and cannot accept any new incoming HTTP requests.
- **Zombie Process:**
  When a child process spawned by the application (e.g., a background worker, PDF generator, or shell command) terminates, it remains in the OS process table as a "zombie" until the parent process reads its exit status (`waitpid()`). If the parent neglects process lifecycle management, zombie processes accumulate, exhausting the OS Process Identification (PID) table and preventing the server from launching any new processes.
