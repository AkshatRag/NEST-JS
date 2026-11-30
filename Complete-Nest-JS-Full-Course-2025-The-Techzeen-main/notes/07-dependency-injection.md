# 7. Dependency Injection (DI)

## Prerequisites, Required Tools & Libraries

Before Dependency Injection can function, NestJS relies on specific metadata reflection packages and TypeScript compiler settings:

### 1. Required Packages
- **`reflect-metadata`**: Required by TypeScript and NestJS to emit and read design-time type metadata off constructor parameters at runtime.
- **`@nestjs/core` & `@nestjs/common`**: Contain the IoC container engine and the `@Injectable()` decorator.
  ```bash
  npm install @nestjs/core @nestjs/common reflect-metadata
  ```

### 2. TypeScript Compiler Flags (`tsconfig.json`)
Make sure your `tsconfig.json` has the following two flags enabled, otherwise NestJS cannot detect constructor parameter types for automatic injection:
```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

### 3. Nest CLI Generators for Injectable Classes
```bash
# Generate any injectable service:
nest generate service <name>     # shorthand: nest g s <name>

# Generate a custom provider/class:
nest generate class <name>       # shorthand: nest g cl <name>
```

## The problem DI solves, shown without NestJS first

Imagine you did not have any framework at all, and you wrote this by hand:

```ts
class CategoryController {
    private categoryService: CategoryService;
    constructor() {
        this.categoryService = new CategoryService();
    }
}
```

This looks harmless for one class. But now imagine `CategoryService` itself needed a database connection class, which needed a configuration class, which needed to read a file from disk. `CategoryController` would now be responsible for knowing how to construct all of that, just to get a `CategoryService` it can use. Every class in your app would be tangled together, tightly coupled to the exact construction details of every class it depends on. Testing becomes painful too: if you want to test `CategoryController` in isolation, you cannot easily swap in a fake `CategoryService`, because the controller is hardcoded to build a real one itself.

## What Dependency Injection actually is

The slide deck defines it precisely: "It is a mechanism where the framework automatically provides the required dependencies, without creating them manually." In NestJS, you never write `new CategoryService()`. Instead, you declare what you need as a typed constructor parameter, and the framework figures out how to build it and hands it to you:

```ts
constructor(private readonly categoryService: CategoryService){}
```

This is called Inversion of Control (IoC): instead of your class controlling when and how its dependencies are created, control is inverted, the framework creates and owns that responsibility, and your class simply declares what it needs.

## How NestJS actually pulls this off (the mechanism, not just the concept)

This is where `emitDecoratorMetadata` and `experimentalDecorators` from `tsconfig.json` (mentioned in [02-project-setup-and-structure.md](02-project-setup-and-structure.md)) come back into play. When TypeScript compiles a class with decorators and `emitDecoratorMetadata` turned on, it embeds extra metadata about the types of a class's constructor parameters into the compiled output, using a library called `reflect-metadata` (listed as a dependency in `package.json`). At runtime, NestJS reads that metadata off of `CategoryController`'s constructor, sees that the first parameter has type `CategoryService`, and looks that type up in its internal registry of known providers.

That registry is built during the `NestFactory.create(AppModule)` call in `main.ts`. NestJS walks through `AppModule`, and every module it imports, collecting every class listed in every `providers` array. Because `src/category/category.module.ts` declares:

```ts
@Module({
  controllers: [CategoryController],
  providers: [CategoryService]
})
export class CategoryModule {}
```

NestJS now knows: "if anything asks for `CategoryService`, here is how to build one, and here is which module it belongs to." When `CategoryController` is created and NestJS sees it needs a `CategoryService` in its constructor, it either creates a fresh instance (the first time it is needed) or, more commonly, hands back an instance it already created earlier, depending on the provider's "scope" (explained below).

This is exactly why `CategoryService` had to be listed in `category.module.ts`'s `providers` array, and why `CategoryController` had to be listed in that same module's `controllers` array, in the same module. If `CategoryService` were only declared as a provider somewhere else and never exported to where `CategoryController` lives, NestJS would throw an error at startup saying it cannot resolve the dependency, because it has no record of how to build it in that context.

## Provider scope: why the "singleton" behavior matters

By default, every provider in NestJS is a singleton, meaning exactly one instance of that class is created for the entire lifetime of the application, and every class that injects it gets that exact same shared instance. This is why `src/customer/customer.service.ts` can safely keep state directly on the class:

```ts
@Injectable()
export class CustomerService {
    private customers: Customer[] = [];

    getAllCustomers(): Customer[] {
        return this.customers;
    }

    addCustomer(createCustomerDto: CreateCustomerDto): Customer {
        const newCustomer: Customer = {
            id: Date.now(),
            ...createCustomerDto,
        };
        this.customers.push(newCustomer);
        return newCustomer;
    }
}
```

`this.customers` starts as an empty array. Every request to `POST /customer` pushes a new entry onto it. This only works correctly because it is the same `CustomerService` instance handling every request; if NestJS created a brand new `CustomerService` for every single incoming request, `this.customers` would reset to empty every time and nothing would ever be remembered between requests. This in-memory array is standing in for a real database in this teaching project (see [16-mongodb-and-nosql-intro.md](16-mongodb-and-nosql-intro.md) for what a real persistence layer would look like instead), but understanding that it survives across requests because of singleton scope is an important detail to internalize now, since it will matter the moment you add a real database.

## Constructor injection, one more time, with a slightly more complex example

`src/guards/roles/roles.guard.ts` shows a provider injecting another provider that comes from NestJS core itself, not from your own code:

```ts
@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector){}
  ...
}
```

`Reflector` is a utility class NestJS itself provides globally, so you can inject it into your own classes exactly the same way you inject your own services, using the same constructor injection syntax. There is nothing special about `Reflector` from a syntax point of view, it is injected exactly like `CategoryService` was. This is a nice proof that dependency injection in NestJS is one single, consistent mechanism, whether the thing being injected is something you wrote or something the framework itself ships.

Similarly `src/ev/ev.service.ts` injects `ConfigService`, another framework provided class, from the `@nestjs/config` package:

```ts
@Injectable()
export class EvService {
    constructor(private configureService: ConfigService){}

    getDbUrl(){
        return this.configureService.get<string>('DATABASE_URL')
    }
}
```

More on this exact example in [15-environment-variables-and-config.md](15-environment-variables-and-config.md).

## Why this matters for testing

Because a class only ever declares what it needs (a type), rather than how to build it, you can substitute a fake version of that dependency during testing without changing the class under test at all. Look at how `src/product/product.controller.spec.ts` sets things up (explained fully in [17-testing-in-nestjs.md](17-testing-in-nestjs.md)): NestJS's testing utilities let you build a small, isolated version of the dependency injection container just for the test, and swap in mock providers wherever you want, which would be far harder if `ProductController` manually constructed its own `ProductService` internally.

## Key terms recap

Dependency Injection (DI): a class declares what it needs, and an external system supplies it, instead of the class constructing its own dependencies.

Inversion of Control (IoC): the general principle behind DI, control over object creation is inverted away from the object that uses the dependency.

IoC container: the internal registry NestJS builds during startup that knows how to create every provider and controller in your app.

Singleton scope: the default behavior where one shared instance of a provider is reused everywhere it is injected, for the whole life of the application.

`reflect-metadata`: the library that allows TypeScript's decorator metadata (like constructor parameter types) to be read at runtime, which is what makes automatic dependency injection technically possible.


---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. Explain the three Injection Scopes in NestJS (`Scope.DEFAULT`, `Scope.REQUEST`, `Scope.TRANSIENT`) and the severe performance danger of `Scope.REQUEST`.
**Answer:**
NestJS supports three injection scopes for providers:
1. **`Scope.DEFAULT` (Singleton - Default & Strongly Recommended):**
   - Exactly **one** instance of the provider is instantiated during application bootstrap and cached across the entire lifetime of the process.
   - Reused across every incoming request.
   - Extremely memory-efficient and fast (zero garbage collection overhead per request).
2. **`Scope.REQUEST`:**
   - A **new instance** of the provider is created exclusively for every incoming HTTP request and garbage-collected when the request finishes.
   - *Use Case:* When a service must hold request-specific metadata (e.g., current tenant ID in multi-tenant SaaS, authenticated user headers).
3. **`Scope.TRANSIENT`:**
   - A **new dedicated instance** is created each time the provider is injected into a consumer class. Two controllers injecting the same transient provider get two separate instances.

**The Performance Danger of `Scope.REQUEST` (Scope Bubbling):**
Injection scopes **bubble up** the dependency hierarchy. If `DatabaseService` is marked `Scope.REQUEST`, then any `Service` that injects `DatabaseService` automatically becomes request-scoped. Any `Controller` that injects that service also becomes request-scoped.
- *Result:* Instead of running with pre-warmed singletons, NestJS must dynamically re-instantiate dozens of classes, wire dependency trees, and allocate memory on **every single incoming HTTP request**.
- *Benchmark Impact:* Under high concurrency (e.g., 5,000+ RPS), this causes massive CPU spikes and severe memory churn due to constant V8 garbage collection cycles.

#### Q2. TypeScript interfaces disappear at runtime due to type erasure. How do you inject an Interface in NestJS?
**Answer:**
Because TypeScript interfaces are erased during JavaScript compilation, they cannot be used as runtime injection tokens. Writing:
```typescript
constructor(private repo: IUserRepository) {} // FAILS AT RUNTIME: IUserRepository is undefined
```
fails because NestJS has no runtime object to look up in the IoC map.

**The Solution: String or Symbol Injection Tokens with `@Inject()`:**
1. Define a string or symbol token for the interface:
   ```typescript
   export const USER_REPOSITORY_TOKEN = 'USER_REPOSITORY_TOKEN';
   ```
2. Bind the concrete implementation to that token in the module:
   ```typescript
   {
     provide: USER_REPOSITORY_TOKEN,
     useClass: PostgresUserRepository,
   }
   ```
3. Inject using the `@Inject()` decorator:
   ```typescript
   constructor(
     @Inject(USER_REPOSITORY_TOKEN)
     private readonly userRepo: IUserRepository,
   ) {}
   ```
This achieves 100% decoupling: the controller only knows the `IUserRepository` contract, and the implementation can be swapped at will.

#### Q3. How does the NestJS IoC container compile its dependency graph and guarantee topological resolution order?
**Answer:**
1. **Graph Construction:** When `NestFactory.create` runs, it scans all modules and creates a Directed Dependency Graph where vertices are providers/controllers and edges represent injection dependencies.
2. **Cycle Detection:** It performs depth-first traversal to ensure the graph is a Directed Acyclic Graph (DAG). If cycles exist without `forwardRef()`, it throws an exception.
3. **Topological Sort:** It orders provider instantiations so that root dependencies with no dependencies of their own (e.g., configuration, connection pools) are instantiated first. Their instances are cached in the IoC container map (`Map<Token, Instance>`).
4. **Dependency Resolution:** Nest moves up the tree, resolving and passing cached instances into the constructors of dependent classes until controllers at the leaves of the tree are instantiated.

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. Explain Inversion of Control (IoC) and the "Hollywood Principle" from first principles.
**Answer:**
- **Traditional Control Flow:**
  Your custom application code is in the driver's seat. When your code needs a database connection or an HTTP client, it calls standard libraries directly (`new Database()`) and controls the flow of execution from start to finish.
- **Inversion of Control (The Hollywood Principle: "Don't call us, we'll call you"):**
  A framework container takes the driver's seat. The framework owns the main loop, life-cycle, and object instantiation. Your application code registers components (controllers, handlers, providers) with the container.
- **Why Invert Control?**
  By relinquishing control over *when* and *how* classes are instantiated, you decouple architectural policies from low-level implementation mechanics. You can change when an object is created, how long it lives (lifecycle scopes), and how it is monitored or intercepted without altering a single line of your domain code.

#### Q2. Why is Dependency Injection vastly superior to the classic "Singleton Design Pattern" and Global Variables?
**Answer:**
The classic Singleton pattern (`MyService.getInstance()`) or global variable exports (`export const db = new Database()`) introduce fatal architectural flaws:
1. **Hidden Dependencies:** Looking at a class constructor that takes zero arguments tells you nothing about what that class relies on. Hidden deep inside its methods are direct calls to `GlobalDB.query()` or `AuthService.getInstance()`. With DI, all dependencies are declared publicly and explicitly in the constructor.
2. **Impossible Test Isolation:** Singletons persist across test runs. A unit test that modifies state in `AuthService.getInstance()` leaks that state into the next test, causing mysterious, flaky test failures. With DI, each test creates a fresh, isolated mock instance.
3. **Tight Concurrency & Lifetime Coupling:** A class hardcoded to `getInstance()` cannot easily be upgraded to support multi-tenancy, per-tenant database routing, or connection pools without rewriting every single consumer.

#### Q3. Why is Constructor Injection universally favored over Property (Field) Injection and the Service Locator pattern?
**Answer:**
- **Property (Field) Injection (`@Inject() private repo: Repo;` without constructor):**
  - Leaves the class in an incomplete, uninitialized state if instantiated outside the framework.
  - If you try to write a pure unit test with `const s = new MyService()`, `this.repo` is `undefined`, forcing you to rely on reflection or framework test harnesses just to inject a mock.
- **Service Locator Pattern (`locator.get('Repo')` inside methods):**
  - Violates the API contract transparency. The class claims it needs no dependencies, but hides a runtime call to a service locator map. If a key is missing from the locator, runtime crashes happen inside methods instead of being caught at instantiation time.
- **Constructor Injection:**
  - **Guarantees Complete State:** A class cannot be instantiated without supplying all its required dependencies.
  - **Immutability:** Dependencies can be marked `readonly`, ensuring they are never accidentally reassigned or mutated after construction.
  - **Zero Framework Dependency in Tests:** You can test the class in plain TypeScript/JavaScript using `new MyService(mockRepo)` without booting any IoC container.
