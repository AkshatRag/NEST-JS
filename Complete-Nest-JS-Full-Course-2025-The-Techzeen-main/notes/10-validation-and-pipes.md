# 10. Validation and Pipes

## Prerequisites, Required Tools & Installation Commands

Before implementing validation and pipes, install the necessary libraries and review the CLI generator commands:

### 1. Required Libraries to Install
To use `ValidationPipe` with automatic schema enforcement and validation decorators, install:
```bash
npm install class-validator class-transformer
```
- **`class-validator`**: Provides `@IsString()`, `@IsInt()`, `@IsEmail()`, `@IsBoolean()`, `@Min()`, `@Max()`, etc.
- **`class-transformer`**: Converts plain request JSON objects into class instances so decorators can be evaluated.

Built-in pipes (`ValidationPipe`, `ParseIntPipe`, `ParseBoolPipe`, `ParseUUIDPipe`) and the `PipeTransform` interface are provided by default in:
```bash
npm install @nestjs/common
```

### 2. Nest CLI Generator Command for Custom Pipes
To generate a custom pipe file (like the `UppercasePipe` in this repo):
```bash
nest generate pipe common/pipes/uppercase
# Shorthand:
nest g pi common/pipes/uppercase --no-spec
```

## What a pipe is and where it sits in the request flow

A pipe is a class that runs right before a value reaches the parameter of a route handler (a controller method). A pipe can do one of two things: transform the incoming value into a different shape, or validate the incoming value and throw an error if it does not meet some rule (or both at once). The slide deck's phrasing: "A Pipe runs before the data hits the route handler." Pipes are the mechanism that sits between "raw data just arrived over HTTP" and "clean, trustworthy data that the controller method actually receives as an argument."

## Built in pipes: `ParseIntPipe`

The simplest built in pipe used in this repo is `ParseIntPipe`, seen in `src/exception/exception.controller.ts`:

```ts
@Get('hello/:id')
getHello(@Param('id', ParseIntPipe) id: number){
    return {message: `Your ID Is: ${id}`}
}
```

Recall from [05-controllers.md](05-controllers.md) that everything coming out of a URL is a raw string. `@Param('id', ParseIntPipe)` says "take the raw string value of the `id` route parameter, and run it through `ParseIntPipe` before giving it to me." `ParseIntPipe` converts that string into an actual JavaScript number. If the string cannot be converted into a valid integer (say someone requests `/exception/hello/abc`), `ParseIntPipe` throws a `400 Bad Request` error automatically, before `getHello` even runs. This is strictly better than the manual `Number(id)` conversion you saw in `student.controller.ts`, because `Number("abc")` silently produces `NaN` instead of raising any error, which could let broken data slip further into your application unnoticed.

## Building a custom pipe: the `UppercasePipe` example

NestJS lets you write your own pipes for logic specific to your app. `src/common/pipes/uppercase/uppercase.pipe.ts`:

```ts
import { ArgumentMetadata, Injectable, PipeTransform } from '@nestjs/common';

@Injectable()
export class UppercasePipe implements PipeTransform {
  transform(value: any, metadata: ArgumentMetadata) {
    if(typeof value === 'string')
    {
      return value.toUpperCase();
    }
    return value;
  }
}
```

Breaking this down: `implements PipeTransform` is a TypeScript interface that requires this class to have a `transform` method with a specific signature. This is how NestJS recognizes something as a valid pipe, structurally, rather than through a decorator. `transform(value: any, metadata: ArgumentMetadata)` receives two things: `value`, the actual incoming data for this parameter, and `metadata`, information about what kind of parameter this is (its expected type, whether it came from `@Body`, `@Param`, `@Query`, and so on), which this particular pipe does not need and therefore does not use. The body of the method is simple: if the value is a string, return an uppercased version of it; otherwise, return the value completely unchanged. Whatever `transform` returns becomes the actual value the controller method receives.

This pipe is used in `src/myname/myname.controller.ts`:

```ts
@Post('custom')
transformName(@Body('name', new UppercasePipe()) name: string){
    return {message: `Received name: ${name}`}
}
```

Notice `new UppercasePipe()`, an actual instance, rather than just the class reference the way `ParseIntPipe` was passed above. Both styles are valid in NestJS. Passing the class reference (`ParseIntPipe`) lets NestJS instantiate it for you using dependency injection, which matters more if the pipe itself needs injected dependencies. Passing an already created instance (`new UppercasePipe()`) works fine for a pipe with no dependencies of its own, like this one. If a client sends `{"name": "zara"}` to `POST /myname/custom`, the response will be `{"message": "Received name: ZARA"}`, because the pipe transformed the value before the method body ever ran.

## `ValidationPipe`: the pipe that actually enforces your DTOs

This is the most important pipe in the whole project, and it is registered globally in `main.ts`:

```ts
app.useGlobalPipes(new ValidationPipe({
  whitelist: true,
  forbidNonWhitelisted: true
}))
```

`ValidationPipe` is a pipe built into `@nestjs/common` specifically to work together with `class-validator` decorators on your DTOs (fully explained in [08-dto-and-interfaces.md](08-dto-and-interfaces.md)). Because it is registered with `useGlobalPipes`, it automatically applies to every single route in the entire application, on every parameter that has a DTO class as its type, without you needing to attach anything manually per route.

`whitelist: true` means: for any property present on the incoming object that is not declared with a decorator in the target DTO class, strip it out silently before validation even happens.

`forbidNonWhitelisted: true` changes what happens to those same stray, undeclared properties: instead of quietly removing them, it makes their mere presence an error, and the whole request gets rejected with a `400 Bad Request`. Using both options together (as this project does) means: any field you did not explicitly declare on your DTO is treated as a mistake by the client, not silently tolerated.

Walking through `CreateCustomerDto` (`src/customer/dto/create-customer.dto.ts`) one more time with this lens:

```ts
export class CreateCustomerDto {
  @IsString()
  name: string;
  @IsInt()
  age: number;
}
```

If a `POST /customer` request body is `{"name": "Bilal", "age": 30}`, it passes cleanly. If it is `{"name": "Bilal", "age": "thirty"}`, `@IsInt()` fails because `"thirty"` is a string, not an integer, and `ValidationPipe` rejects the request. If it is `{"name": "Bilal", "age": 30, "extra": "hack"}`, `forbidNonWhitelisted` rejects the request because of the undeclared `extra` field.

## Where you can apply a pipe: three levels of scope

This mirrors the same "three levels" pattern you already saw with filters and guards in [05-controllers.md](05-controllers.md).

Global scope: `app.useGlobalPipes(...)` in `main.ts`, applies to every route in the whole app. This project's `ValidationPipe` is set up this way.

Parameter scope: passed directly as a second argument to a decorator like `@Param('id', ParseIntPipe)` or `@Body('name', new UppercasePipe())`, applies to just that one argument of just that one method. Both examples used in this repo are set up this way.

There is also a method level and controller level scope, using the `@UsePipes(...)` decorator above a method or class, which this repo does not happen to use, but which works the same way `@UseFilters(...)` and `@UseGuards(...)` do (see [11-guards-and-authorization.md](11-guards-and-authorization.md)).

## Key terms recap

Pipe: a class that transforms and/or validates a value before it reaches a route handler's parameter.

`PipeTransform`: the interface a custom pipe must implement, requiring a `transform(value, metadata)` method.

`ValidationPipe`: NestJS's built in pipe that validates an incoming object against a DTO class's `class-validator` decorators.

`whitelist` / `forbidNonWhitelisted`: `ValidationPipe` options controlling what happens to properties on the incoming data that were not declared on the DTO.

`ParseIntPipe`: a built in pipe that converts a string (commonly from a route parameter) into a number, throwing an error if the conversion is not possible.


---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. What are the two primary responsibilities of a NestJS Pipe?
**Answer:**
A pipe operates on the arguments passed into a route handler before the handler method executes. It performs two distinct roles:
1. **Transformation:**
   Converts input data from one format or type into another (e.g., converting a raw string `"123"` into an integer `123`, applying uppercase formatting, or converting a string representation of a date into a JavaScript `Date` object).
2. **Validation:**
   Evaluates the input data against defined rules (e.g., checking if an email is formatted properly, or ensuring a numeric ID is greater than zero). If valid, the data passes through untouched; if invalid, the pipe throws an exception (typically `BadRequestException`), halting the request before domain code runs.

#### Q2. Explain the signature of `PipeTransform.transform(value: any, metadata: ArgumentMetadata)`. What does `ArgumentMetadata` contain?
**Answer:**
Any custom pipe implements `PipeTransform`:
```typescript
export interface PipeTransform<T = any, R = any> {
  transform(value: T, metadata: ArgumentMetadata): R;
}
```
- **`value`:** The currently processed parameter value (e.g., the extracted `@Param()`, `@Body()`, or `@Query()`).
- **`metadata: ArgumentMetadata`:** Contains reflective metadata about the argument being transformed:
  ```typescript
  export interface ArgumentMetadata {
    type: 'body' | 'query' | 'param' | 'custom';
    metatype?: Type<any> | Function; // The TypeScript type declared in the controller (e.g., CreateCustomerDto or Number)
    data?: string;                   // The string key passed to the decorator (e.g., 'id' in @Param('id'))
  }
  ```
  This metadata allows generic pipes to inspect what type is expected (`metadata.metatype`) and dynamically adapt validation behavior.

#### Q3. What built-in pipes does NestJS provide out of the box, and what happens when they fail?
**Answer:**
NestJS includes nine built-in pipes in `@nestjs/common`:
- `ValidationPipe`: Validates incoming objects using `class-validator` rules on DTO classes.
- `ParseIntPipe`: Converts strings to integers. Throws `BadRequestException` if string contains non-digits (e.g., `/users/abc`).
- `ParseFloatPipe`: Converts strings to floating-point numbers.
- `ParseBoolPipe`: Converts string `"true"` or `"false"` (or boolean values) to a JavaScript boolean.
- `ParseArrayPipe`: Parses comma-separated strings or arrays into typed arrays with custom item validation.
- `ParseUUIDPipe`: Validates that a route param is a valid UUID (versions 3, 4, or 5). Prevents invalid database key lookups.
- `ParseEnumPipe`: Validates that an input value matches an approved TypeScript `enum`.
- `DefaultValuePipe`: Injects a default fallback value if an incoming query parameter or body field is omitted or `undefined`.
- `ParseFilePipe`: Validates uploaded files (size, MIME type) in multipart form requests.

When any of these parsing pipes encounter invalid input, they throw an immediate `400 Bad Request` with an explanatory message, preventing unparsed data from reaching the controller.

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. Why is trusting raw client input the root cause of the OWASP Top 10 vulnerabilities (SQL Injection, XSS, Remote Code Execution)?
**Answer:**
In computing, data and code often share the same transport channels (Von Neumann architecture). When an application receives an untrusted byte stream and concatenates it directly into downstream interpreters (a SQL engine, a shell command line, an HTML renderer, or an LDAP directory), the boundary between "passive data" and "executable instructions" is breached:
- In SQL Injection, an unvalidated string `' OR '1'='1` alters the boolean logic of the database query.
- In Cross-Site Scripting (XSS), unvalidated HTML/JS strings are rendered into other users' browsers.
- In Remote Code Execution (RCE), malformed inputs alter deserialization or shell arguments.

**First-Principles Defense:**
1. **Strict Input Typing & Whitelisting:** Validate at the network boundary that input conforms to an exact syntax (regex, type, length). Reject everything else.
2. **Parameterized / Prepared Statements:** Never concatenate strings into queries. Keep data isolated in bound parameters so database engines treat input strictly as passive literals.

#### Q2. Why should "Parsing" (Data Normalization) strictly precede "Validation" in an execution pipeline?
**Answer:**
- **Parsing / Deserialization:** Converts raw external data formats (JSON strings, query string arrays, header strings) into canonical in-memory data structures with proper primitive types (Strings, Integers, Booleans, Enums, Dates).
- **Validation:** Asserts that the canonical in-memory data structures adhere to business rules and safety invariants.

**Why Order Matters:**
If you attempt to validate an unparsed string `"true"` against a boolean rule, or string `"100"` against an integer boundary rule, validation code becomes polluted with defensive string-parsing checks (`typeof val === 'string' && !isNaN(parseInt(val))`). By normalizing raw inputs into strongly typed canonical representations first, validation rules become simple, expressive, and impossible to bypass through encoding or formatting tricks.

#### Q3. What is the Fail-Fast Principle in software engineering, and how does perimeter validation prevent resource waste?
**Answer:**
- **The Fail-Fast Principle:** A system should halt operation and surface an error as immediately and visibly as possible when a fault or invalid state is detected, rather than continuing execution in an ambiguous state.
- **Resource Protection at the Perimeter:**
  Handling an HTTP request consumes expensive resources: connection pool slots, database CPU, disk I/O, and cache memory.
  If a client sends an invalid request body:
  - *Bad Architecture (Deep Failure):* The request passes through routing, controller, service layer, opens a database transaction, and fails only when the database returns a constraint error 200ms later.
  - *Good Architecture (Perimeter Validation):* A pipe/validator rejects the request at the network boundary in 1 millisecond. Zero database queries are issued, zero transaction locks are acquired, and server resources remain available for valid user traffic.
