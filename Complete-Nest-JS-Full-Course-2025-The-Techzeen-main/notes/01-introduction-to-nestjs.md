# 1. Introduction to NestJS

## Prerequisites, Required Tools & Installation Commands

Before diving into NestJS, you need to install the Node.js runtime and the official NestJS CLI tool.

### 1. Required System Tools
- **Node.js**: Version 18.x or 20.x+ LTS (download from [nodejs.org](https://nodejs.org/))
- **npm** (comes with Node.js) or another package manager (yarn / pnpm)
  Verify installation in your terminal:
  ```bash
  node -v
  npm -v
  ```

### 2. Install NestJS CLI Globally
The Nest CLI allows you to create projects and scaffold controllers, modules, and services with single commands:
```bash
npm install -g @nestjs/cli
```
Verify the CLI is installed:
```bash
nest --version
```

### 3. Create a Brand-New NestJS Project
To create a new NestJS application from scratch:
```bash
nest new my-nest-app
```
(Choose `npm` when prompted for the package manager.)

Navigate into your new project:
```bash
cd my-nest-app
```

### 4. Core Libraries Installed Behind the Scenes
When a NestJS app is created, the CLI installs these core packages:
```bash
# Core framework and default HTTP platform (Express adapter)
npm install @nestjs/core @nestjs/common @nestjs/platform-express

# Required dependencies for decorator metadata and reactive programming (Observables)
npm install reflect-metadata rxjs
```

## What problem are we even solving

Before touching NestJS, it helps to know what it is replacing. Node.js by itself is just a JavaScript runtime, it does not know anything about HTTP servers, routes, or requests. Most people's first backend framework is Express, which is very minimal. In Express, you write something like this:

```js
app.get('/products', (req, res) => {
  res.send('list of products');
});
```

That is fine for a small app, but once your app grows to dozens of routes, services, database calls, and validation rules, a plain Express app turns into a pile of loosely organized functions in a few giant files. There is no enforced structure, no built in way to separate "business logic" from "routing logic", and no standard pattern for wiring pieces together. Every developer on a team ends up organizing things differently.

## What NestJS is

NestJS is a progressive Node.js framework for building efficient and scalable server side applications. It is built with TypeScript (so you get type safety) and it borrows its architectural style heavily from Angular, the frontend framework. That is why NestJS uses the same ideas as Angular: decorators, modules, and dependency injection.

Concretely, NestJS is a layer on top of Node.js (and, underneath, on top of Express by default, see `@nestjs/platform-express` in `package.json`) that gives you:

1. A required project structure, so every NestJS app looks similar and any NestJS developer can jump into any NestJS codebase and immediately understand where things live.
2. A dependency injection system, so classes do not need to manually create the other classes they depend on.
3. Decorators, small annotations like `@Controller()` or `@Get()` that tell NestJS how to treat a class or a method, without you writing manual wiring code.
4. First class TypeScript support, catching mistakes at compile time instead of at runtime.

## Why we need NestJS specifically

From the slides in `slides/Nest JS Introduction.pdf`, the pitch for NestJS boils down to three things:

1. It simplifies backend development by giving you modern, opinionated architecture instead of a blank page.
2. It gives you a structured way to build applications that are both scalable (can grow without turning into spaghetti) and testable (each piece can be tested in isolation).
3. It solves the organizational limitations of a raw Express app by forcing you to split code into modules, controllers, and services from day one.

## Benefits, translated into plain English

The slide deck lists these benefits: full TypeScript support, a built in dependency injection system, easy integration with databases/WebSockets/GraphQL/microservices, a scalable and maintainable codebase, and an active community. In practice, here is what that means for you as a learner:

Full TypeScript support means the editor will warn you the moment you pass the wrong type into a function, before you even run the code. Look at `src/customer/interfaces/customer.interface.ts` in this repo: it defines exactly what shape a `Customer` object must have (`id`, `name`, `age`). If you tried to return an object missing `age`, TypeScript would refuse to compile.

Built in dependency injection means when `CustomerController` needs to talk to `CustomerService`, you never write `new CustomerService()` yourself. NestJS creates it and hands it to the controller automatically. This is covered in full detail in [07-dependency-injection.md](07-dependency-injection.md).

Easy integration with databases and other systems means there are official packages (like `@nestjs/config` used in this repo, see `src/ev/ev.service.ts`) that plug straight into NestJS's module system, instead of you gluing third party libraries together by hand.

## How this maps to the code in this repo

This project is a teaching repo, so it deliberately contains many small, independent examples rather than one large production app. As you go through these notes you will see the same shape repeated over and over: a `*.module.ts` file, a `*.controller.ts` file, and a `*.service.ts` file, for features like `category`, `customer`, `employee`, `student`, `product`, and more. That repetition is intentional. Once the pattern clicks for one feature, it clicks for all of them, because NestJS is fundamentally the same handful of building blocks arranged over and over.

The very first file to actually run when you start this project is `src/main.ts`. That is where the next note picks up.

## Key terms recap

Framework: a set of reusable code and conventions you build your application inside of, instead of writing everything from scratch.

Progressive framework: NestJS's own description of itself, meaning it does not force one specific way of doing everything (you can still drop down to raw Express style code if you need to), it just gives strong defaults.

Decorator: a special piece of syntax starting with `@` that attaches metadata or behavior to a class, method, or property. Explained in depth once we hit controllers.

TypeScript: a superset of JavaScript that adds static types, meaning types are checked while you are writing code, not only while the program is running.


---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. How does NestJS compare to bare Express, and what architectural paradigm does it introduce to the Node.js ecosystem?
**Answer:**
Express is an unopinionated, minimalist routing and middleware library for Node.js. While Express gives developers complete freedom, it does not provide an architectural blueprint. In real-world enterprise apps, this often leads to the "spaghetti architecture" problem: inconsistent folder layouts, business logic leaked into route handlers, tightly coupled modules, and lack of dependency inversion.

NestJS sits on top of Express (or Fastify) as an abstraction layer. It brings enterprise-grade structure inspired by Angular and Spring Boot:
1. **Enforced Modularity:** Code is logically grouped into Modules (`@Module()`), Controllers (`@Controller()`), and Providers (`@Injectable()`).
2. **First-Class Dependency Injection (IoC):** Classes do not manually instantiate dependencies with `new`; the framework injects singletons or scoped instances automatically via reflection.
3. **Cross-Cutting Pipeline:** Built-in lifecycle stages (Middleware $\rightarrow$ Guards $\rightarrow$ Interceptors $\rightarrow$ Pipes $\rightarrow$ Controller $\rightarrow$ Interceptors $\rightarrow$ Exception Filters).
4. **Compile-Time Type Safety:** Native TypeScript design guarantees compile-time checks across request bodies, responses, and internal service communication.

#### Q2. Can NestJS use an HTTP engine other than Express? How and why would you switch to Fastify?
**Answer:**
Yes. NestJS uses the **Adapter Pattern** (`HttpAdapterHost`) to decouple its framework internals from the underlying HTTP server. By default, it uses `@nestjs/platform-express`. However, it officially supports `@nestjs/platform-fastify`.

- **Why switch to Fastify?**
  Fastify is engineered for maximum throughput and low overhead, handling roughly 2x to 3x more requests per second than Express under heavy I/O benchmarks due to its internal schema compilation and optimized JSON serialization.
- **How to switch:**
  Install `@nestjs/platform-fastify`, and in `src/main.ts` pass the `FastifyAdapter`:
  ```typescript
  import { NestFactory } from '@nestjs/core';
  import { FastifyAdapter, NestFastifyApplication } from '@nestjs/platform-fastify';
  import { AppModule } from './app.module';

  async function bootstrap() {
    const app = await NestFactory.create<NestFastifyApplication>(
      AppModule,
      new FastifyAdapter()
    );
    await app.listen(3000, '0.0.0.0');
  }
  bootstrap();
  ```
- **Trade-offs:** Some Express-specific middleware (like certain passport strategies or multer configurations) require Fastify equivalents (`@fastify/multipart`, etc.).

#### Q3. What role does `reflect-metadata` play in NestJS?
**Answer:**
JavaScript at runtime has no concept of TypeScript types because types are stripped during compilation (type erasure). NestJS relies on constructor parameter types to resolve dependencies automatically (Dependency Injection).

When `experimentalDecorators` and `emitDecoratorMetadata` are set to `true` in `tsconfig.json`, the TypeScript compiler uses the `reflect-metadata` polyfill to serialize type information into hidden JavaScript metadata keys (like `'design:paramtypes'`). At application boot time (`NestFactory.create`), NestJS inspects this metadata using reflection to discover which service class needs to be instantiated and injected into which controller.

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. What is the fundamental architectural trade-off between an unopinionated micro-framework and an opinionated monolithic framework?
**Answer:**
- **Unopinionated Frameworks (Express, Flask, Sinatra):**
  - *Strengths:* Minimal runtime overhead, fast initial learning curve, total flexibility to choose database libraries, project layout, and abstractions.
  - *Weaknesses:* Architectural consistency is entirely reliant on team discipline. As headcount and features scale, different engineers invent divergent architectural patterns in the same repo, leading to high cognitive load, hard-to-test code, and refactoring bottlenecks.
- **Opinionated Frameworks (NestJS, Spring Boot, Ruby on Rails, Django):**
  - *Strengths:* Standardized design patterns (MVC, DI, Layered Architecture). Any developer joining the team immediately knows where routing, data access, validation, and domain logic live. Built-in abstractions for security, testing, and error handling accelerate long-term velocity.
  - *Weaknesses:* Higher initial learning curve, framework lock-in, and occasional overhead/boilerplate for trivial utility services.

#### Q2. What is the Single Responsibility Principle (SRP) and Separation of Concerns (SoC) in backend services, and what failure modes arise when they are violated?
**Answer:**
- **Separation of Concerns (SoC):** A software architecture principle dictating that a program should be divided into distinct sections, where each section addresses a separate concern (e.g., transport protocol handling, business calculation, database persistence, authorization).
- **Single Responsibility Principle (SRP):** An object or class should have only one reason to change.

**Failure Modes When Violated:**
1. **The "Fat Controller" Antipattern:** When HTTP controllers parse request headers, validate body formats, execute SQL/database queries, and format output directly.
   - *Result:* If the database schema changes, the HTTP controller breaks. If the application is ported to a CLI command, WebSocket event, or gRPC message, none of the business logic can be reused because it is tightly entangled with HTTP `req`/`res` objects.
2. **Untestability:** When networking and business logic are fused together, unit testing requires mocking network sockets, HTTP request objects, and database connections simultaneously, rendering fast, isolated unit tests impossible.

#### Q3. How does compile-time static typing reduce defects and system downtime compared to dynamic duck-typing in backend distributed systems?
**Answer:**
In dynamically typed systems (e.g., raw JavaScript, Python without type annotations), errors such as `TypeError: Cannot read properties of undefined` or passing a string instead of an integer to a financial calculation function can only be discovered at runtime, often when hit by real user traffic.

1. **Catching Boundary Mismatches Early:** Static typing forces the developer to explicitly define contracts (interfaces/types) between system layers. If a Service method changes its return type, the compiler immediately flags every broken caller across the entire codebase during the build step.
2. **Self-Documenting Codebases:** Types act as living, compiler-enforced documentation. Engineers do not have to guess what fields a `Customer` object carries or inspect runtime logs to understand function inputs and outputs.
3. **Refactoring Confidence:** Large-scale renames, structural migrations, and database schema updates can be verified systematically by compiler diagnostics before code is deployed to staging or production environments.
