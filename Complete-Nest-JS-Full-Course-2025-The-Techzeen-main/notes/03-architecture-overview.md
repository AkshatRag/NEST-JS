# 3. Architecture Overview

## Prerequisites, Required Tools & CLI Commands

To understand, scaffold, and interact with the 6 architectural components of NestJS (Client, Controller, Service, Provider, Module, DI), you need the following tools and commands:

### 1. Essential Tools & Clients
- **NestJS CLI**: Needed to generate and scaffold each architectural component automatically:
  ```bash
  npm install -g @nestjs/cli
  ```
- **API Client (for testing the "Client" piece)**:
  - Postman, Thunder Client (VS Code extension), Insomnia, or command line `curl`.

### 2. Core Libraries
These architectural building blocks rely on the core NestJS decorators provided by:
```bash
npm install @nestjs/common @nestjs/core reflect-metadata
```

### 3. Nest CLI Generator Commands for Architecture Components
Instead of manually creating files and wiring them, the Nest CLI provides generator commands:
```bash
# Generate a Module (the container):
nest generate module <name>       # shorthand: nest g mo <name>

# Generate a Controller (the waiter/routing layer):
nest generate controller <name>   # shorthand: nest g co <name>

# Generate a Service/Provider (the kitchen/business logic):
nest generate service <name>      # shorthand: nest g s <name>

# Generate a full end-to-end CRUD resource (Module + Controller + Service + DTOs):
nest generate resource <name>     # shorthand: nest g res <name>
```

This note is the map you should keep coming back to. Once these six pieces click, everything else in this course is just detail on top of them.

## The restaurant analogy

The `slides/Modules in Nest JS.pdf` deck uses a restaurant picture, and it is genuinely the clearest way to hold this in your head.

A NestJS module is like a restaurant building. Inside that one building you have a waiter and a kitchen. The waiter is the controller: they take your order (the incoming HTTP request) and bring you back your food (the HTTP response), but they never cook anything themselves. The kitchen is the service: it does the actual work (the business logic, the cooking) but it never talks to the customer directly. The waiter and the kitchen only exist because the restaurant (the module) organizes and contains them.

## The six pieces, one at a time

### 1. Client (the user)

The client is whoever or whatever sends the request: a browser, a mobile app, another server, or a tool like Postman. In this repo, if you send a `GET` request to `http://localhost:3000/student`, you are acting as the client. The client triggers everything else by hitting an endpoint, in this example the endpoint is `/student`.

### 2. Controller

The controller receives that incoming HTTP request and decides which piece of logic should handle it. Look at `src/student/student.controller.ts`:

```ts
@Controller('student')
export class StudentController {
    constructor(private readonly studentService: StudentService){};

    @Get()
    getAll(){
        return this.studentService.getAllStudents();
    }
    ...
}
```

`@Controller('student')` says "every route in this class starts with `/student`". `@Get()` on the `getAll` method says "when a `GET` request arrives at `/student`, run this method". Notice the method itself does almost nothing: it immediately calls `this.studentService.getAllStudents()` and returns whatever comes back. The controller is deliberately thin. It is the receptionist, not the worker. Full detail in [05-controllers.md](05-controllers.md).

### 3. Service

The service holds the actual logic: fetching data, running calculations, applying business rules. Look at `src/student/student.service.ts`:

```ts
@Injectable()
export class StudentService {
    private students = [
        { id: 1, name: 'Farzeen', age: 23 },
        { id: 2, name: 'Ali', age: 25 },
    ];

    getAllStudents(){
        return this.students;
    }
    ...
}
```

The service does not know anything about HTTP. It does not know about status codes, headers, or request objects. It just works with plain data. That separation is the entire point: if tomorrow you swap this app from a REST API to a GraphQL API, or to a command line tool, `StudentService` would not need to change at all, only the controller layer around it would. Full detail in [06-services-and-providers.md](06-services-and-providers.md).

### 4. Provider

"Provider" is the general NestJS term for any class that can be registered with, and handed out by, the dependency injection system. Every service is a provider, but not every provider has to be called a "service". You could have a provider called `Logger`, or `EncryptionHelper`, or `DatabaseConnection`, none of which are strictly "business logic" in the traditional sense, but all of which get created once and reused wherever they are injected. In this repo, `CategoryService`, `CustomerService`, `EmployeeService`, `StudentService`, `ProductService`, `DatabaseService`, and `EvService` are all providers.

### 5. Module

A module is the container that groups a set of related controllers and providers together, plus it declares which other modules it needs. Look at `src/category/category.module.ts`:

```ts
@Module({
  controllers: [CategoryController],
  providers: [CategoryService]
})
export class CategoryModule {}
```

This says "the `category` feature consists of exactly one controller and one provider, bundle them together as a unit called `CategoryModule`". Every NestJS app has at least one module, the root module, which in this project is `AppModule` in `src/app.module.ts`. Full detail in [04-modules.md](04-modules.md).

### 6. Dependency Injection (DI)

Dependency Injection is the mechanism that connects controllers to services (and services to other providers) without you ever writing `new SomeService()` by hand. Look again at `StudentController`'s constructor:

```ts
constructor(private readonly studentService: StudentService){};
```

You never see `this.studentService = new StudentService()` anywhere in this file. NestJS reads the type of the constructor parameter (`StudentService`), looks it up in its internal registry, creates it (only once, by default) or reuses an already created instance, and hands it to `StudentController` automatically the moment that controller is created. Full detail in [07-dependency-injection.md](07-dependency-injection.md).

## Decorators, the glue that makes all of this possible

Every single piece above is only recognizable to NestJS because of a decorator. `@Module()`, `@Controller()`, `@Injectable()`, `@Get()`, `@Post()`, `@Body()`, `@Param()` and so on are all decorators. A decorator is a function, written with an `@` symbol directly above a class, method, or property, that attaches metadata to that thing, or in some cases wraps it with extra behavior. NestJS reads all of that metadata during startup (inside `NestFactory.create(AppModule)`, mentioned in the previous note) to figure out how everything should be wired together.

You will see this pattern constantly:

```ts
@Injectable()
export class ProductService { ... }
```

`@Injectable()` does not change what the class does. It just marks the class as something that can participate in dependency injection, meaning it is allowed to be injected into other classes' constructors, and it is allowed to have its own dependencies injected into it.

## Putting the whole picture together

Here is the full path a single request takes, described in words first, then you will see the same path again, expanded with every additional layer (guards, pipes, middleware, filters), in [18-request-lifecycle-recap.md](18-request-lifecycle-recap.md) once you have learned all of those pieces individually.

A client sends an HTTP request, for example `GET /student/1`. NestJS's underlying HTTP server (Express, by default) receives it. Any registered middleware runs first (see [12-middleware.md](12-middleware.md)). NestJS then finds which module owns the matching route, and inside that module, which controller and which method matches `/student/1`. Before the method body actually runs, any guards attached to that route run to decide whether the request is even allowed through (see [11-guards-and-authorization.md](11-guards-and-authorization.md)). Then any pipes transform or validate the incoming data, like turning the string `"1"` from the URL into the number `1` (see [10-validation-and-pipes.md](10-validation-and-pipes.md)). Only after all of that does the controller method itself run, which typically just calls a method on an injected service. The service does the real work and returns a plain value. That value flows back up through the controller, gets turned into an HTTP response, and is sent back to the client. If anything throws an error anywhere along this path, an exception filter catches it and turns it into a clean, consistent error response instead of crashing the server (see [13-exception-filters.md](13-exception-filters.md)).

## Key terms recap

Module: a container grouping related controllers and providers.

Controller: receives HTTP requests and delegates to services.

Service (a kind of provider): holds business logic, has no knowledge of HTTP.

Provider: the general term for any injectable class.

Dependency Injection: NestJS automatically creating and supplying the objects a class needs, instead of that class creating them itself.

Decorator: an `@` prefixed function that attaches metadata or behavior to code, which NestJS reads to know how to wire the app together.


---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. Trace the complete journey of a request across the six core architectural pieces of NestJS.
**Answer:**
1. **Client:** Sends an HTTP request (e.g., `GET /student/1`) across the network.
2. **Underlying Adapter (Express/Fastify):** Sits on the network socket, receives raw TCP packets, parses HTTP headers and body, and hands the request to NestJS.
3. **Module Container:** NestJS identifies which Module registered the matching route prefix (`/student`). The Module encapsulates the controller and provider dependencies needed to handle the request.
4. **Controller:** The route handler (`@Get(':id') getOne()`) receives the parsed and validated arguments. The controller handles transport concerns (URL parameters, status codes) and delegates domain logic immediately to the injected service.
5. **Provider (Service):** The `StudentService` instance (injected via Dependency Injection) receives pure data types, runs business rules, queries the persistence layer, and returns plain domain models or objects.
6. **Response Pipeline:** The return value from the service passes back up through the controller. NestJS serializes the return value into JSON by default, applies appropriate HTTP status codes (`200 OK`, `201 Created`, etc.), and writes the HTTP response back to the client.

#### Q2. Why should NestJS Controllers always remain "thin"? What happens if business logic leaks into a controller?
**Answer:**
A controller's single responsibility is **HTTP transport handling**:
- Mapping route paths and HTTP verbs (`@Get`, `@Post`).
- Extracting parameters (`@Param`, `@Body`, `@Query`).
- Returning HTTP status codes and headers (`@HttpCode`, `@Header`).

**Consequences of "Fat Controllers":**
1. **Zero Reusability:** If business calculations or database queries live inside a controller, you cannot reuse that logic if your application needs a microservice interface (gRPC/Kafka/RabbitMQ), a scheduled cron job, or a WebSocket gateway.
2. **Testing Friction:** Testing business logic trapped in a controller requires mocking HTTP requests, route contexts, and response streams instead of passing simple JavaScript arguments into a service method.
3. **Violating SRP:** The controller changes when HTTP route signatures change *and* when business calculation rules change, doubling bug vulnerability.

#### Q3. What is the precise distinction between a "Service" and a "Provider" in NestJS?
**Answer:**
- **Provider:** The broad, overarching NestJS concept. A provider is **any class** annotated with `@Injectable()` that can be registered in a module's `providers` array and managed by the IoC container. Providers can be repositories, database connection factories, logging utilities, encryption helpers, or configuration services.
- **Service:** A specific semantic sub-category of a Provider. Services are providers whose designated responsibility is holding application business logic, domain rules, and orchestrating data persistence. All services are providers, but not all providers are services.

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. Explain Layered Architecture (N-Tier Architecture) from first principles and why it dominates backend system design.
**Answer:**
Layered architecture organizes code into horizontal layers, where each layer has a dedicated responsibility and only depends on layers beneath it:
1. **Presentation / Transport Layer (Controllers, Resolvers, RPC Handlers):** Understands protocols (HTTP status codes, REST paths, JSON, WebSockets, gRPC). Unaware of database engines or business math.
2. **Business / Domain Logic Layer (Services, Domain Models):** Contains core business algorithms, validations, workflows, and state transitions. Agnostic to transport (doesn't care if called via HTTP, CLI, or test script) and persistence (doesn't care if stored in Postgres or MongoDB).
3. **Data Access / Persistence Layer (Repositories, ORM/ODM Models):** Executes SQL queries, document lookups, cache checks (Redis), and manages database connections.

**Core Benefit:** Decoupled evolution. You can replace Express with Fastify, or Postgres with DynamoDB, without touching a single line of business calculation logic in the domain layer.

#### Q2. Why must enterprise business domain logic remain completely agnostic to the network transport layer?
**Answer:**
Software systems evolve transport interfaces far more frequently than core business rules:
- An e-commerce service might start as a REST API (`POST /checkout`).
- Months later, high-frequency checkout calls might be migrated to a gRPC binary interface for internal microservices.
- A scheduled cron worker may need to auto-checkout recurring subscription orders at midnight.
- A Kafka event consumer may process checkout requests emitted from an asynchronous queue.

If checkout business rules (checking stock, charging credit cards, deducting loyalty points) are tightly coupled to HTTP `req.body` or Express `res.status(200).json()`, none of the non-HTTP callers can use that code. Transport-agnostic services ensure domain logic can be invoked anywhere with native programming language arguments.

#### Q3. What is the Dependency Inversion Principle (the "D" in SOLID), and how does it prevent architectural rot?
**Answer:**
- **Definition:**
  1. High-level modules (business policies) should not depend on low-level modules (database drivers, file storage, email providers). Both should depend on abstractions (interfaces).
  2. Abstractions should not depend on details. Details should depend on abstractions.
- **Without Dependency Inversion:** `OrderService` directly creates a `MySQLDatabaseConnection` with `new`. `OrderService` is now tightly bound to MySQL. If you switch to PostgreSQL or write an in-memory test double, you have to rewrite `OrderService`.
- **With Dependency Inversion:** `OrderService` depends on an abstract `OrderRepository` interface. At runtime, the IoC container injects a concrete implementation (`PostgresOrderRepository` or `MockOrderRepository`). The high-level business policy dictates the interface, and the infrastructure adapts to it.
