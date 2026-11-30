# 4. Modules

## Prerequisites, Required Tools & Generator Commands

Before working with modules, make sure you have the CLI and libraries set up.

### 1. Required Libraries
The `@Module()` decorator, `NestModule` interface, and `MiddlewareConsumer` are all provided by:
```bash
npm install @nestjs/common @nestjs/core
```
For external modules like `ConfigModule` seen in `AppModule`:
```bash
npm install @nestjs/config
```

### 2. Nest CLI Module Generation Commands
You can generate feature modules instantly with the Nest CLI, which automatically creates the folder, creates `<name>.module.ts`, and registers the new module inside `app.module.ts`:
```bash
# Generate specific feature modules used in this repo:
nest generate module category
nest generate module customer
nest generate module employee
nest generate module student

# Shorthand syntax:
nest g mo <module-name>

# Generate module without creating a test spec file:
nest g mo <module-name> --no-spec
```

## What a module actually is, at the code level

A module is a plain TypeScript class with an empty body, decorated with `@Module()`. All of the real information lives inside the object you pass to that decorator. Here is the simplest possible example from this repo, `src/employee/employee.module.ts`:

```ts
import { Module } from '@nestjs/common';
import { EmployeeService } from './employee.service';
import { EmployeeController } from './employee.controller';

@Module({
  providers: [EmployeeService],
  controllers: [EmployeeController]
})
export class EmployeeModule {
    
}
```

Notice the class body is empty. `EmployeeModule` does not have any methods or properties of its own (except in cases where a module implements lifecycle hooks, or the `NestModule` interface for middleware configuration, which you will see below). The class exists purely so NestJS has something to attach the `@Module()` metadata to, and so other modules have something to `import`.

## The four properties you can put inside `@Module()`

`controllers`: an array of controller classes that belong to this module. NestJS will instantiate these and start listening for the routes they declare.

`providers`: an array of classes (usually services) that belong to this module and should be available for dependency injection inside it.

`imports`: an array of other modules whose exported providers you want to use inside this module. This is how modules connect to each other.

`exports`: an array of providers from this module's own `providers` list that you want to make available to any other module that imports this one. If you do not export something, it stays private to this module even if another module imports it.

This repo's modules mostly only use `controllers` and `providers`, because most of the feature modules here are self-contained and do not need to share services with each other. `AppModule`, however, uses `imports` heavily, which is the more interesting case.

## The root module: `AppModule`

Every NestJS app needs exactly one entry point module, conventionally called `AppModule`, and it is the one you pass into `NestFactory.create()` in `main.ts`. Look at `src/app.module.ts`:

```ts
@Module({
  imports: [EmployeeModule, CategoryModule, StudentModule, CustomerModule, ConfigModule.forRoot({
    isGlobal: true,
  })],
  controllers: [AppController, UserController, ProductController, MynameController, UserRolesController, ExceptionController, DatabaseController, EvController],
  providers: [AppService, ProductService, DatabaseService, EvService],
})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer.apply(LoggerMiddleware).forRoutes('*');
  }
}
```

This single class ties the whole application together. Let's take it apart piece by piece.

`imports: [EmployeeModule, CategoryModule, StudentModule, CustomerModule, ConfigModule.forRoot({ isGlobal: true })]` pulls in four feature modules that this project built as fully independent modules, plus a special module (`ConfigModule`) from a third party package. `ConfigModule.forRoot({...})` is a common pattern you will see with real NestJS packages: instead of just writing `ConfigModule`, you call a static method (`forRoot`) that lets you pass configuration options while importing it. `isGlobal: true` here means "once this is imported into the root module, make its exported provider (`ConfigService`) available everywhere in the app without needing to import `ConfigModule` again in every other module." This is expanded on in [15-environment-variables-and-config.md](15-environment-variables-and-config.md).

`controllers: [AppController, UserController, ProductController, ...]` registers a bunch of controllers directly on the root module instead of giving each of them their own dedicated module. This is a shortcut that is fine for a small learning project, but in a real production app, every feature would typically get its own module (like `CategoryModule` does), even if that module only contains one controller and one service. Doing so keeps the root module small and keeps each feature's code physically grouped together, which matters a lot once a codebase grows to dozens of features.

`providers: [AppService, ProductService, DatabaseService, EvService]` registers the corresponding services for those directly attached controllers.

`implements NestModule` plus the `configure(consumer: MiddlewareConsumer)` method is a completely different mechanism from `controllers`/`providers`/`imports`. This is how you attach middleware to routes, and it is covered fully in [12-middleware.md](12-middleware.md). The short version: `consumer.apply(LoggerMiddleware).forRoutes('*')` says "run `LoggerMiddleware` before every single route in this application" (`'*'` means "all routes").

## Why bother with feature modules at all

Look at the difference between how `category` and `product` are set up. `category` has its own `category.module.ts` and is imported into `AppModule`. `product` has no module file at all; its controller and service are just listed directly inside `AppModule`'s `controllers` and `providers` arrays.

Both approaches work and NestJS does not force you to give every feature a module. But feature modules exist for a real reason: as an app grows to have authentication, orders, payments, users, products, and a dozen other features, if everything lived in one giant `AppModule`, that file would become an unreadable list of fifty controllers and fifty providers. By giving each feature its own module, you get physical, enforced separation: everything related to "customer" lives inside the `customer` folder and is summarized by one small `CustomerModule` file, and `AppModule` only needs to say `imports: [CustomerModule]` instead of listing every single class that customer feature needs.

This also sets up scoping. By default, providers declared in one module are private to that module unless explicitly exported. This means two different features can each have their own internal helper class with the same name, and they will never collide, because each module only sees its own providers unless something is deliberately exported and imported.

## A full trace: how `CustomerModule` gets used

`src/customer/customer.module.ts`:

```ts
@Module({
  providers: [CustomerService],
  controllers: [CustomerController]
})
export class CustomerModule {}
```

`src/app.module.ts` imports it:

```ts
imports: [EmployeeModule, CategoryModule, StudentModule, CustomerModule, ...]
```

Because `CustomerModule` is imported into `AppModule`, and `AppModule` is the module passed to `NestFactory.create(AppModule)` in `main.ts`, NestJS will discover `CustomerModule` during startup, see that it declares `CustomerController`, register the routes on that controller (everything under `/customer`, since `@Controller('customer')` is declared on that class), and make `CustomerService` available for injection into `CustomerController`'s constructor. If `CustomerModule` were never imported anywhere, none of its routes would exist, even though the files would still be sitting there on disk.

## Key terms recap

Module: a class decorated with `@Module()` that groups controllers and providers as one unit and can import other modules.

Root module (`AppModule`): the one module every NestJS app must have, passed into `NestFactory.create()`.

Feature module: a module dedicated to one feature/domain of the app, like `CategoryModule` or `CustomerModule`.

`imports`: brings in another module's exported functionality.

`exports`: makes a provider from this module available to modules that import it.

`forRoot()`: a common convention for a static method on a module class that lets you pass configuration while importing it (used by `ConfigModule.forRoot({...})`).


---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. Explain the four metadata properties accepted by the `@Module()` decorator and their exact responsibilities.
**Answer:**
1. **`controllers`:** An array of controllers declared in this module that should be instantiated and have their routes mounted by the HTTP router.
2. **`providers`:** An array of services, repositories, factories, or helpers instantiated by the Nest injector and available for injection within this module's scope.
3. **`imports`:** An array of other modules whose **exported** providers are needed by the controllers and providers in this module.
4. **`exports`:** A subset of the `providers` declared in this module that should be made available to other modules that import this module. If a provider is listed in `providers` but omitted from `exports`, it remains private to this module.

#### Q2. What happens if Module A imports Module B, but Module B forgot to put `ServiceB` in its `exports` array?
**Answer:**
NestJS will throw a runtime dependency resolution error during application bootstrap:
```text
Nest can't resolve dependencies of the ServiceA (?). Please make sure that the argument ServiceB at index [0] is available in the ModuleA context.
Potential solutions:
- If ServiceB is a provider, is it part of the current ModuleA?
- If ServiceB is exported from a separate @Module, is that module imported within ModuleA?
```
Even though `ModuleA` explicitly imported `ModuleB`, NestJS enforces strict encapsulation. A module’s providers are completely private by default unless explicitly listed in `exports`.

#### Q3. What is a Dynamic Module in NestJS, and what is the convention behind `forRoot()` vs `forFeature()`?
**Answer:**
- **Static Module:** A module whose configuration is fixed at compile time (like `EmployeeModule`).
- **Dynamic Module:** A module configured programmatically at runtime with dynamic parameters (e.g., passing database connection strings or secret keys).
- **Conventions:**
  - **`forRoot()` / `forRootAsync()`:** Typically called once in the root `AppModule` to configure global infrastructure (e.g., `ConfigModule.forRoot()`, `TypeOrmModule.forRoot()`, `MongooseModule.forRoot()`).
  - **`forFeature()`:** Called inside individual domain feature modules to register specific sub-resources (e.g., `TypeOrmModule.forFeature([UserEntity])` or `MongooseModule.forFeature([{ name: 'Customer', schema: CustomerSchema }])`).
  - **`register()` / `registerAsync()`:** Typically used for utility modules configured with specific options per feature (e.g., `JwtModule.register({ secret: '...' })`).

#### Q4. What is the `@Global()` decorator in NestJS, and what are the architectural trade-offs of using it?
**Answer:**
- **What it does:** Marking a module with `@Global()` makes all of its exported providers globally available throughout the entire application without requiring other modules to import it. (e.g., `ConfigModule` with `isGlobal: true` or a global database/logging module).
- **Trade-offs:** Overusing `@Global()` turns your application into a tangled global namespace. It obscures dependencies between modules, violates clear modular boundaries, makes unit testing harder (because mock dependencies must be resolved globally), and creates tight coupling. Global modules should be reserved strictly for core infrastructure utilities (config, caching, logging).

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. How does the concept of "Bounded Context" in Domain-Driven Design (DDD) translate into backend modularity?
**Answer:**
In large systems, domain terms have different meanings in different contexts:
- In the **Ordering Module**, a `Product` represents an SKU, price, and inventory count.
- In the **Shipping Module**, that same `Product` represents package dimensions, weight, and hazardous material flags.
- In the **Customer Support Module**, that same `Product` represents warranty terms and return policies.

A Bounded Context establishes explicit boundaries within which a domain model applies:
- Each module encapsulates its own database tables, services, and DTOs.
- Cross-module communication happens through well-defined public interfaces (APIs, public service contracts, or asynchronous domain events), preventing the creation of a fragile, single 100-column database table that tries to serve every department in an enterprise.

#### Q2. Why is Encapsulation and Information Hiding fundamental to long-term software maintainability?
**Answer:**
- **Information Hiding:** The design principle that modules should conceal their internal implementation details behind stable, minimal public interfaces.
- **Why it matters:**
  If Module A knows the internal SQL queries or private helper methods of Module B, any change to Module B's internal data structures instantly breaks Module A.
  By exposing only public methods (contracts) and keeping internal state private:
  1. The author of Module B can refactor, optimize algorithms, or change internal storage completely without breaking any external consumers.
  2. The cognitive load on engineers consuming Module B is minimized; they only need to understand the public contract, not hundreds of internal helper lines.

#### Q3. What is a Circular Dependency between software modules, why is it dangerous, and how is it resolved from first principles?
**Answer:**
- **Definition:** Module A depends on Module B, and Module B directly or indirectly depends on Module A ($A \rightarrow B \rightarrow A$).
- **Dangers:**
  1. **Compilation & Bootstrapping Deadlocks:** The runtime cannot determine which module to instantiate first.
  2. **Memory Leaks & Infinite Loops:** Recursive method calls between mutually dependent services.
  3. **Tight Architectural Coupling:** The two modules cannot be tested, deployed, or reasoned about independently. They are effectively one giant tangled module split arbitrarily across two files.
- **First-Principles Resolutions:**
  1. **Extract a Third Module (Dependency Inversion):** If Module A and Module B both need a shared entity or calculation, extract that shared logic into a neutral Module C ($A \rightarrow C$ and $B \rightarrow C$).
  2. **Event-Driven Decoupling:** Instead of Service A calling Service B directly, Service A emits an asynchronous domain event (`OrderCreatedEvent`), and Service B listens and reacts without Service A knowing Service B even exists.
