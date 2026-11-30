# 6. Services and Providers

## Prerequisites, Required Tools & Generator Commands

Before creating and using services and providers, ensure the necessary tooling and packages are ready:

### 1. Required Packages
The `@Injectable()` decorator and dependency injection tokens live inside:
```bash
npm install @nestjs/common @nestjs/core reflect-metadata
```

### 2. Nest CLI Service Generation Commands
To generate a service and automatically register it in the module's `providers` array:
```bash
# Generate services used in this project:
nest generate service student
nest generate service product
nest generate service category
nest generate service customer
nest generate service employee
nest generate service database
nest generate service ev

# Shorthand syntax:
nest g s <service-name>

# Generate a service without a unit test file:
nest g s <service-name> --no-spec
```

## What a service is

A service is a plain TypeScript class whose job is to hold logic: fetching data, running calculations, applying rules, talking to a database. The slide deck in `slides/Services in Nest JS.pdf` defines it exactly this way: "a TypeScript class with logic like calculations, data access, etc, used to write business logic in a clean and reusable way."

Crucially, a service does not know it is being used inside a web application. It has no idea what an HTTP request or response is. Look at `src/product/product.service.ts`:

```ts
@Injectable()
export class ProductService {
    private products = [
        { id: 1, name: "Mobile", price: 20000 },
        { id: 2, name: "Tablet", price: 40000 },
        { id: 3, name: "Laptop", price: 80000 },
    ];
    getAllProducts(){
        return this.products;
    }
    getProductById(id: number){
        return this.products.find((product) => product.id === id)
    }
}
```

There is nothing in this file that mentions routes, headers, status codes, or JSON. It is just a class with an array and two plain methods. That is exactly the point. This same class could, in theory, be reused inside a completely different kind of application, a command line tool, a scheduled background job, a GraphQL resolver, without changing a single line, because it has zero dependency on how it gets called.

## The `@Injectable()` decorator

```ts
@Injectable()
export class ProductService { ... }
```

`@Injectable()` marks a class as something NestJS's dependency injection system is allowed to manage. It does two things in practice: it lets this class be injected into other classes (like a controller), and it lets this class itself receive injected dependencies in its own constructor.

Every service in this repo has this decorator: `CategoryService`, `CustomerService`, `EmployeeService`, `StudentService`, `ProductService`, `DatabaseService`, `EvService`. Notice `EmployeeService` is almost empty:

```ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class EmployeeService {}
```

Even with a completely empty body, the decorator is still required if you ever intend to inject this class somewhere. Without `@Injectable()`, NestJS's dependency injection container has no way of knowing this class is meant to participate in the system at all, and trying to inject it elsewhere would fail at startup.

## "Provider" is the bigger category that "service" belongs to

The architecture note ([03-architecture-overview.md](03-architecture-overview.md)) already introduced this distinction, but it is worth repeating precisely, because interviewers and documentation use "provider" constantly. A provider is any class registered in a module's `providers` array that NestJS's dependency injection container knows how to create and hand out. A service is simply a provider whose specific purpose is holding business logic. You could have other kinds of providers too, for example a class purely responsible for talking to an external payment API, or a class that just formats dates, that you might not call a "service" by name but that is architecturally identical, it is registered the same way, injected the same way, and created the same way.

In `src/app.module.ts`:

```ts
providers: [AppService, ProductService, DatabaseService, EvService],
```

All four of these are providers. All four happen to also be services in the conventional naming sense.

## Why keeping logic in services (and out of controllers) actually matters

This is not just a style preference, it produces four concrete benefits, matching the "Why We Use Services" slide:

Testability: because `ProductService` has no dependency on HTTP, you can write a unit test that creates a `ProductService` directly, calls `getProductById(1)`, and checks the result, with zero need to spin up a fake HTTP request. Look at `src/product/product.service.spec.ts` in this repo for exactly this pattern of testing a service in isolation (more in [17-testing-in-nestjs.md](17-testing-in-nestjs.md)).

Reusability: the same service can be called from multiple controllers, or even from another service, without duplicating the logic.

Separation of concerns: routing concerns (what URL, what HTTP verb, how to read parameters) live in one place, and business concerns (what the data actually is and how it should be processed) live in another. When a bug shows up, you immediately know which file to look in based on what kind of bug it is.

Scalability of the codebase: as an app grows, controllers stay small and predictable (every method is roughly three lines: extract input, call service, return output), while all the complexity accumulates in a well organized layer of services that can each be reasoned about independently.

## Injecting a service into a controller, the constructor pattern

Every properly built controller in this repo follows this exact shape, seen here in `src/category/category.controller.ts`:

```ts
@Controller('category')
export class CategoryController {
    constructor(private readonly categoryService: CategoryService){}

    @Get()
    getAllCategories(){
        return this.categoryService.getCategories();
    }
}
```

`constructor(private readonly categoryService: CategoryService)` is doing two things simultaneously, which is a TypeScript shorthand worth understanding fully rather than memorizing. Normally in TypeScript you would write a class property and a constructor separately:

```ts
export class CategoryController {
    private readonly categoryService: CategoryService;
    constructor(categoryService: CategoryService) {
        this.categoryService = categoryService;
    }
}
```

Writing `private readonly categoryService: CategoryService` directly inside the constructor's parameter list is shorthand that does exactly the same thing: it declares the property and assigns it from the constructor argument automatically, in one line. `private` means this property can only be accessed from inside this class. `readonly` means once it is set in the constructor, it can never be reassigned. This pattern is called constructor injection, and it is how virtually all dependency injection happens in NestJS. It is the entire subject of the next note.

## Key terms recap

Service: a class holding business logic, unaware of HTTP.

Provider: the general term for any class NestJS's dependency injection container can create and supply, of which a service is one kind.

`@Injectable()`: the decorator that opts a class into the dependency injection system.

Constructor injection: declaring a dependency as a typed constructor parameter so NestJS supplies an instance of it automatically.


---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. What are Custom Providers in NestJS, and when would you use `useValue`, `useClass`, `useFactory`, and `useExisting`?
**Answer:**
By default, writing `providers: [ProductService]` is shorthand for:
```typescript
{
  provide: ProductService,
  useClass: ProductService,
}
```
NestJS allows custom provider declarations for advanced architectures:
1. **`useValue`:** Injects a constant value, configuration object, or third-party mock library directly:
   ```typescript
   { provide: 'API_CONFIG', useValue: { timeout: 5000, retries: 3 } }
   ```
2. **`useClass`:** Allows dynamically swapping an implementation depending on the environment:
   ```typescript
   {
     provide: EmailService,
     useClass: process.env.NODE_ENV === 'production' ? SendGridEmailService : MockEmailService,
   }
   ```
3. **`useFactory`:** Creates a provider dynamically by invoking a factory function, with support for injecting other dependencies:
   ```typescript
   {
     provide: 'DATABASE_CONNECTION',
     useFactory: async (config: ConfigService) => {
       const client = new DatabaseClient(config.get('DB_URL'));
       await client.connect();
       return client;
     },
     inject: [ConfigService],
   }
   ```
4. **`useExisting`:** Aliases an existing provider under a different token:
   ```typescript
   { provide: 'ILogger', useExisting: WinstonLoggerService }
   ```

#### Q2. What catastrophic problems happen if you instantiate a service with `const s = new ProductService()` inside a controller?
**Answer:**
1. **Bypassing the IoC Container:** When you call `new`, you are manually creating an instance outside of NestJS's lifecycle management. NestJS cannot inject any sub-dependencies that `ProductService` requires in its constructor (like database repositories or config services), leading to `undefined` runtime errors.
2. **Loss of Singleton Caching:** Instead of sharing one managed singleton instance, every request or controller invocation allocates a new service in memory, increasing garbage collection churn and memory consumption.
3. **Testing Nightmare:** You cannot mock or replace the service during unit tests because the controller is tightly hardcoded to instantiate that concrete implementation.
4. **Lifecycle Hooks Broken:** Any lifecycle methods on the service (`onModuleInit`, `onApplicationShutdown`) will never be called because the IoC container does not know this instance exists.

#### Q3. What is a Circular Dependency between two services in NestJS, and how do you resolve it using `forwardRef()`?
**Answer:**
- **Problem:** Service A injects Service B, and Service B injects Service A in their constructors. When NestJS tries to instantiate Service A, it needs Service B; but instantiating Service B requires Service A. Bootstrapping hangs or crashes with an `undefined` dependency error.
- **Solution (`forwardRef`):**
  Use the `forwardRef()` utility on both sides of the relationship to defer type resolution until both classes are loaded into memory:
  ```typescript
  // In Service A:
  @Injectable()
  export class ServiceA {
    constructor(
      @Inject(forwardRef(() => ServiceB))
      private readonly serviceB: ServiceB,
    ) {}
  }

  // In Service B:
  @Injectable()
  export class ServiceB {
    constructor(
      @Inject(forwardRef(() => ServiceA))
      private readonly serviceA: ServiceA,
    ) {}
  }
  ```
  *Note:* While `forwardRef()` fixes the runtime crash, circular dependencies are usually an architectural smell indicating that a shared responsibility should be refactored into a third service.

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. Why is Statelessness in backend service instances a strict requirement for Horizontal Autoscaling?
**Answer:**
- **Stateful Service:** A service that stores client session data, shopping cart items, or ongoing user calculations directly in class properties or in-memory arrays (e.g., `this.customers.push(...)`).
- **Stateless Service:** A service that treats every method call as completely independent. Any state needed across requests is fetched from an external shared persistence layer (PostgreSQL, Redis, DynamoDB).

**Why Statelessness Enables Scalability:**
1. **Load Balancer Uniformity:** A load balancer (like AWS ALB or NGINX) distributing traffic across 20 backend container instances can route Request 1 to Pod A and Request 2 to Pod B without caring where the user landed previously.
2. **Zero-Downtime Rolling Deployments & Autoscaling:** If traffic spikes, an autoscaler (Kubernetes HPA) can launch 50 new pods instantly. If traffic subsides, it can terminate pods without worrying about lost in-memory user sessions. If state was trapped in memory on Pod A, killing Pod A destroys user data.

#### Q2. Where should Database Transactions (ACID) be orchestrated in a Layered Architecture: the Controller, the Service, or the Repository?
**Answer:**
Database transactions must be orchestrated in the **Service Layer**.
- **Why not the Controller?**
  Controllers understand HTTP, not transactional business invariants. If a transaction lived in a controller, that multi-step business process could not be invoked from background workers or message queues.
- **Why not the Repository?**
  A repository typically manages single-table queries (e.g., `userRepository.save()` or `accountRepository.deduct()`). A business transaction spans **multiple** repositories (e.g., deduct money from Account A $\rightarrow$ credit money to Account B $\rightarrow$ insert Audit Log record). No single repository has the domain knowledge to coordinate all three.
- **The Service Layer Role:**
  The Service Layer owns the business use case. It opens the database transaction unit of work, executes operations across multiple repositories, and commits if all operations succeed, or rolls back if any operation fails.

#### Q3. What is the difference between an Anemic Domain Model and a Rich Domain Model in enterprise backends?
**Answer:**
- **Anemic Domain Model (Common in simple CRUD apps):**
  - Entities/Models are dumb data bags containing only getters, setters, and properties without any logic.
  - All validation, calculations, and state transition rules live inside Service classes.
  - *Risk:* Over time, services become thousands of lines long with duplicate `if-else` business rules scattered across different services.
- **Rich Domain Model (Domain-Driven Design):**
  - Entities contain both state and behavior (e.g., `order.cancel()`, `bankAccount.withdraw(amount)`).
  - The entity itself enforces its own invariants (e.g., an account cannot withdraw below its overdraft limit; the entity throws an exception directly).
  - *Benefit:* The business rules are encapsulated right next to the data they govern, making logic impossible to bypass and easy to unit test without mocking database connections.
