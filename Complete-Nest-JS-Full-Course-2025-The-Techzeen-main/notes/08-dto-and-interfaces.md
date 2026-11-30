# 8. DTOs and Interfaces

## Prerequisites, Required Tools & Installation Commands

Before implementing DTOs with runtime validation, you need to install the validation libraries and use the CLI generator commands:

### 1. Required Libraries
To enable validation decorators (`@IsString()`, `@IsInt()`, etc.) and object transformation:
```bash
npm install class-validator class-transformer
```
- **`class-validator`**: Decorators like `@IsString()`, `@IsInt()`, `@IsNotEmpty()`, `@IsEmail()`.
- **`class-transformer`**: Transforms plain JavaScript request objects into actual typed class instances.

### 2. Nest CLI Generator Commands for DTOs and Interfaces
You can scaffold DTO classes and interfaces directly using the Nest CLI:
```bash
# Generate a DTO class (e.g., CreateCustomerDto):
nest generate class customer/dto/create-customer.dto --no-spec
# Shorthand:
nest g cl customer/dto/create-customer.dto --no-spec

# Generate a TypeScript Interface (e.g., Customer):
nest generate interface customer/interfaces/customer.interface
# Shorthand:
nest g it customer/interfaces/customer.interface
```

This note covers two closely related but distinct TypeScript concepts that this repo uses together: interfaces and DTOs (Data Transfer Objects).

## Interfaces: describing a shape, at compile time only

A TypeScript interface describes what properties an object must have, and their types. It exists purely for the TypeScript compiler, and it disappears entirely once your code is compiled to JavaScript. Look at `src/customer/interfaces/customer.interface.ts`:

```ts
export interface Customer{
    id: number;
    name: string;
    age: number;
}
```

This says "anything typed as `Customer` must have a numeric `id`, a string `name`, and a numeric `age`, nothing more is required or promised by the type itself." It is used in `src/customer/customer.service.ts`:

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

`private customers: Customer[] = [];` tells TypeScript "this array will only ever contain objects shaped like `Customer`." If somewhere else in the code you accidentally tried to push an object missing `age`, TypeScript would refuse to compile. This is exactly what the slide deck means by "type safe code": mistakes about the shape of your data are caught while you are writing the code, not later when a user hits a broken endpoint in production.

Because an interface is compile time only, you cannot use it to check data that is coming from outside your program (like an actual HTTP request body) at runtime, because by the time your code is actually running, the interface no longer exists in any form the running program can inspect. This is precisely the gap DTOs fill.

## DTOs: describing a shape that also exists at runtime

A DTO (Data Transfer Object) is an object whose job is to carry data between layers, most commonly between the client and your backend. In this repo, DTOs are written as classes, not interfaces, and that difference is deliberate and important. Look at `src/customer/dto/create-customer.dto.ts`:

```ts
import { IsInt, IsString } from 'class-validator';

export class CreateCustomerDto {
  @IsString()
  name: string;
  @IsInt()
  age: number;
}
```

Because this is a class, not an interface, it still exists as a real, usable thing when your compiled code actually runs, unlike an interface which vanishes at compile time. That matters because `class-validator`'s decorators (`@IsString()`, `@IsInt()`) need something real to attach validation rules to at runtime. This is the whole reason the slide deck says DTOs help "ensure only required data is passed (security and validation)": because a DTO class survives into the running application, NestJS's `ValidationPipe` can actually inspect an incoming request body against it while the app is live, and reject anything that does not match.

## How the DTO gets used and validated, end to end

In `src/customer/customer.controller.ts`:

```ts
@Post()
addCustomer(@Body() createCustomerDto: CreateCustomerDto) {
    return this.customerService.addCustomer(createCustomerDto);
}
```

And back in `main.ts`:

```ts
app.useGlobalPipes(new ValidationPipe({
  whitelist: true,
  forbidNonWhitelisted: true
}))
```

Here is the full sequence of what happens when a client sends `POST /customer` with a JSON body like `{"name": "Aiman", "age": 22}`:

The global `ValidationPipe` intercepts the incoming body before the controller method runs. It looks at the parameter type declared on `addCustomer`, which is `CreateCustomerDto`. It uses `class-transformer` internally to turn the plain incoming JSON object into an actual instance of the `CreateCustomerDto` class. Then it runs `class-validator`'s checks against that instance, based on the decorators you wrote: `@IsString()` on `name` checks that `name` really is a string, `@IsInt()` on `age` checks that `age` really is a whole number. If either check fails, `ValidationPipe` automatically throws a `400 Bad Request` error, and `addCustomer` never even runs. If a client sent `{"name": "Aiman", "age": 22, "isAdmin": true}`, the extra `isAdmin` field would be silently deleted because of `whitelist: true`, or the whole request would be rejected because of `forbidNonWhitelisted: true` (this project uses both settings together, so the outcome here is rejection, since `forbidNonWhitelisted` makes any non-whitelisted property an error rather than something to quietly strip). This connects directly to [10-validation-and-pipes.md](10-validation-and-pipes.md), where `ValidationPipe` itself is explained fully.

Only if validation passes does `addCustomer(createCustomerDto)` run, and by that point, `createCustomerDto` is guaranteed to actually have a string `name` and a numeric `age`, exactly as declared.

## DTO versus Interface, side by side

Both `CreateCustomerDto` and `Customer` describe data shapes, but they serve different moments in the data's life and are written differently on purpose.

`Customer` (the interface) describes the full, final shape of data once it exists inside your system, including fields the system itself generates, like `id`. Notice `Customer` has `id`, but `CreateCustomerDto` does not, because a client creating a new customer should never be the one deciding its `id`, the server generates that (`id: Date.now()` in `CustomerService`). An interface is the right tool here because this shape is only ever used internally, inside TypeScript code, never validated against raw untrusted input.

`CreateCustomerDto` (the DTO, a class) describes exactly what a client is allowed to send in, and nothing more. It needs to be a class, decorated with `class-validator` decorators, precisely because it must survive into the running application to actually validate real incoming data.

A simple rule of thumb for your own future projects: if the data is coming in from outside your app (a request body, query parameters) and needs validation, write a DTO class. If the data only describes the internal shape of something your own code already trusts, a plain interface is enough and is slightly lighter weight since it costs nothing at runtime.

## Interfaces used for responses too

The DTO slide deck also mentions interfaces being used for response objects, not just requests. In this repo, `Customer` plays exactly that dual role: it types the internal storage array (`private customers: Customer[]`) and it types what `getAllCustomers(): Customer[]` and `addCustomer(...): Customer` return. This is a common, sensible pattern: use one interface to represent "the full internal shape of this entity" and reuse it both as your storage type and your return type, while using separate, narrower DTO classes for each kind of incoming request (a `CreateCustomerDto` might look different from an eventual `UpdateCustomerDto`, since an update might allow every field to be optional, similar to how `student.controller.ts` used `Partial<{...}>` for its `PATCH` route, see [05-controllers.md](05-controllers.md)).

## Key terms recap

Interface: a TypeScript-only construct describing an object's shape, checked at compile time, erased at runtime.

DTO (Data Transfer Object): an object, written as a class in NestJS, that defines and (with `class-validator`) enforces the shape of data moving between layers, especially incoming request data.

`class-validator`: the library providing decorators like `@IsString()` and `@IsInt()` used to declare validation rules directly on a DTO's properties.

`class-transformer`: the library NestJS's `ValidationPipe` uses internally to convert a plain incoming object into an actual instance of your DTO class before validating it.


---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. Why must DTOs (Data Transfer Objects) in NestJS be declared as Classes instead of TypeScript Interfaces?
**Answer:**
This is one of the most common NestJS interview questions.
- **Type Erasure:** TypeScript interfaces are a compile-time-only language construct. When TypeScript is compiled to JavaScript (`tsc`), all interfaces, type aliases, and type annotations are completely stripped away from the output files (`type erasure`).
- **Runtime Metaprogramming:** NestJS’s `ValidationPipe` runs at **runtime**, after compilation has already occurred. Because Classes are real JavaScript functions/objects that exist at runtime, `reflect-metadata` can store metadata keys directly on the class prototype.
- **Decorator Evaluation:** Libraries like `class-validator` attach rules via property decorators (`@IsString()`, `@IsEmail()`). These decorators require a real runtime constructor to attach validation metadata. If you used an interface, there would be no runtime object for `ValidationPipe` or `class-validator` to inspect, and all runtime validation would silently fail.

#### Q2. Explain the cooperative roles of `class-transformer` and `class-validator` when a request hits a NestJS endpoint.
**Answer:**
1. **Raw JSON Ingestion:** When a client sends an HTTP `POST` with JSON (`{"name": "Sara", "age": "25"}`), Express/Fastify parses the byte stream into a plain, un-prototyped JavaScript object (`Object.prototype`).
2. **Transformation (`class-transformer`):** NestJS's `ValidationPipe` uses `plainToInstance(CreateUserDto, rawObject)`. This instantiates a true instance of the `CreateUserDto` class and maps the incoming plain values onto it, performing type conversions (e.g., converting string `"25"` to numeric `25` if `@Type(() => Number)` is used).
3. **Validation (`class-validator`):** `validate(dtoInstance)` is invoked. It reads the metadata attached to the class properties (`@IsString()`, `@Min(18)`). If any property fails a rule, it aggregates an array of detailed `ValidationError` objects, halts the controller execution, and automatically generates an HTTP `400 Bad Request` response.

#### Q3. What is `@nestjs/mapped-types` (or `@nestjs/swagger`), and how do `PartialType`, `PickType`, and `OmitType` prevent DTO duplication?
**Answer:**
In CRUD applications, an update DTO often has the exact same fields as a creation DTO, except all fields are optional (for `PATCH` operations).
- **Without Mapped Types:** Developers copy-paste `CreateUserDto` into `UpdateUserDto` and manually add `@IsOptional()` to every single property, violating DRY (Don't Repeat Yourself).
- **With Mapped Types (`PartialType`):**
  ```typescript
  import { PartialType } from '@nestjs/mapped-types';
  import { CreateUserDto } from './create-user.dto';

  export class UpdateUserDto extends PartialType(CreateUserDto) {}
  ```
  `PartialType` automatically creates a new class where every property from `CreateUserDto` is inherited, marked with `@IsOptional()`, and preserves all original `class-validator` rules without duplicating code.

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. What is the Data Transfer Object (DTO) pattern, and why is exposing database entities directly over public APIs a severe architectural risk?
**Answer:**
A DTO is a simple object meant solely to carry data between processes or layers without holding business logic.

**Catastrophic Risks of Exposing Database Entities Directly:**
1. **Information Leakage (Security):** Database entities frequently contain sensitive columns (e.g., `password_hash`, `two_factor_secret`, `internal_risk_score`). Returning raw entities can accidentally serialize private data to public clients.
2. **Tight API-to-Database Coupling:** If your database column is named `tbl_usr_fname`, your public JSON contract would force clients to consume `{"tbl_usr_fname": "John"}`. If you later normalize the database or rename columns, you break every mobile app and third-party consumer in production. DTOs insulate your public contract from database refactoring.
3. **Over-Serialization & Circular References:** Relational entities often have circular relations (`User` has many `Orders`; `Order` belongs to `User`). Serializing raw entities directly into JSON can trigger infinite recursion and crash the server with stack overflow errors.

#### Q2. What is the Mass Assignment (Over-Posting) vulnerability, and how does strict input filtering eliminate it?
**Answer:**
- **The Attack Vector:**
  Suppose a registration form asks for `username` and `password`. The backend blindly takes the incoming JSON payload and saves it to the database:
  ```javascript
  db.users.create(req.body); // VULNERABLE!
  ```
  An attacker inspects network traffic, crafts a malicious payload with extra attributes:
  ```json
  {
    "username": "attacker",
    "password": "password123",
    "role": "superadmin",
    "isVerified": true,
    "accountBalance": 1000000
  }
  ```
  Because the backend did not whitelist input, the attacker grants themselves admin rights and injects money.
- **The First-Principles Fix (Whitelisting):**
  Never trust input. A DTO defines a strict contract specifying *only* what fields the client is permitted to submit. Any field not in the whitelist is stripped or rejected at the network perimeter before domain code is reached.

#### Q3. What is the difference between Boundary Validation and Domain Invariant Validation?
**Answer:**
- **Boundary Validation (Syntactic Validation, e.g., via DTOs/JSON Schema):**
  - Runs at the API entry point (network boundary).
  - Checks data syntax, types, and formats: "Is `email` a valid email string?", "Is `age` an integer greater than 0?", "Is `password` between 8 and 64 characters?".
  - Fast, stateless, and requires no database queries.
- **Domain Invariant Validation (Semantic / Business Validation):**
  - Runs inside the core domain/service layer.
  - Checks stateful business invariants: "Does this email already exist in our database?", "Does the user have sufficient account balance to complete this transfer?", "Can an order be cancelled after it has already shipped?".
  - Requires database access and domain context.
- **Key Insight:** Boundary validation shields the system from malformed junk; domain validation guarantees business integrity. Both are necessary.
