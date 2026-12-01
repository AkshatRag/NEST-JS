# 5. Controllers

## Prerequisites, Required Tools & Generator Commands

Before working with controllers and testing routes, set up the following tools and packages:

### 1. Required Packages
All controller decorators (`@Controller`, `@Get`, `@Post`, `@Put`, `@Patch`, `@Delete`, `@Param`, `@Body`, `@Query`, `@UseFilters`, `@UseGuards`) are part of NestJS common:
```bash
npm install @nestjs/common @nestjs/core
```

### 2. Nest CLI Controller Generation Commands
To generate a controller file and automatically register it in the appropriate module:
```bash
# Generate controllers used in this project:
nest generate controller student
nest generate controller product
nest generate controller category
nest generate controller customer
nest generate controller employee

# Shorthand syntax:
nest g co <controller-name>

# To generate a controller without a test file (.spec.ts):
nest g co <controller-name> --no-spec
```

### 3. API Testing Tools
To test your controller endpoints with HTTP verbs (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`):
- **Postman**: Desktop application for executing HTTP requests.
- **Thunder Client**: Lightweight VS Code extension for running API requests directly in the editor.
- **cURL**: Command line HTTP client.

## What a controller's job is, and is not

A controller's only job is to receive an HTTP request and return a response, delegating any real work to a service. It should not contain business logic, calculations, or data storage. If you find yourself writing an `if` statement that checks business rules directly inside a controller method, that logic almost always belongs in a service instead.

## The `@Controller()` decorator

```ts
@Controller('student')
export class StudentController {
```

The string you pass to `@Controller()` is a route prefix. Every method inside this class that has its own HTTP method decorator gets that prefix automatically prepended to its path. So `@Get()` with no argument inside `StudentController` means `GET /student`, and `@Get(':id')` means `GET /student/:id`.

You can also write `@Controller()` with no argument at all, which is exactly what `src/app.controller.ts` does:

```ts
@Controller()
export class AppController {
  constructor(private readonly appService: AppService) {}

  @Get()
  getHello(): string {
    return this.appService.getHello();
  }
}
```

With no prefix, `@Get()` here maps to the literal root path `/`.

## The five HTTP method decorators used in this repo

NestJS gives you one decorator per HTTP verb: `@Get()`, `@Post()`, `@Put()`, `@Patch()`, `@Delete()`. The clearest place to see all five used together is `src/student/student.controller.ts`, which implements a complete CRUD (Create, Read, Update, Delete) API for a list of students:

```ts
@Controller('student')
export class StudentController {
    constructor(private readonly studentService: StudentService){};

    @Get()
    getAll(){
        return this.studentService.getAllStudents();
    }

    @Get(':id')
    getOne(@Param('id') id: string){
        return this.studentService.getStudentById(Number(id))
    }

    @Post()
    create(@Body() body: { name: string; age: number } ){
        return this.studentService.createStudent(body);
    }

    @Put(':id')
    update(@Param('id') id: string, @Body() body: { name: string; age: number} ){
        return this.studentService.updateStudent(Number(id), body);
    }
    @Patch(':id')
    patch(@Param('id') id: string, @Body() body: Partial<{ name: string; age: number}> ){
        return this.studentService.patchStudent(Number(id), body);
    }
    @Delete(':id')
    remove(@Param('id') id:string){
        return this.studentService.deleteStudent(Number(id));
    }

}
```

Go through each route and match it to what it does, and to [09-rest-api-and-http-methods.md](09-rest-api-and-http-methods.md) for what the HTTP verb itself semantically means:

`GET /student` calls `getAll()`, which asks the service for every student.

`GET /student/:id` calls `getOne()`. The `:id` in the decorator is a route parameter placeholder. Whatever the client puts in that position of the URL (for example the `5` in `/student/5`) becomes available through `@Param('id')`.

`POST /student` calls `create()`, reading the new student's data out of the request body with `@Body()`.

`PUT /student/:id` calls `update()`, which is meant to replace the entire student record at that id.

`PATCH /student/:id` calls `patch()`, which is meant to update only some fields, notice the type is `Partial<{ name: string; age: number }>`, meaning every field is optional here, unlike the full `{ name: string; age: number }` type used for `create` and `update`.

`DELETE /student/:id` calls `remove()`, removing that student.

## `@Param()`, decoding route parameters

```ts
@Get(':id')
getOne(@Param('id') id: string){
    return this.studentService.getStudentById(Number(id))
}
```

`:id` inside the route path is a placeholder. `@Param('id')` extracts exactly that named piece from the incoming URL and injects it as the `id` argument of the method. One crucial detail beginners trip over: everything that comes out of a URL is always a string, even if it looks like a number. That is exactly why the code immediately wraps it: `Number(id)`, converting the string `"5"` into the actual number `5` before handing it to the service. You will see in [10-validation-and-pipes.md](10-validation-and-pipes.md) that NestJS also offers a pipe, `ParseIntPipe`, that does this conversion automatically and more safely (it throws a proper error if the value is not actually a valid number, instead of silently producing `NaN`). Compare this manual `Number(id)` approach here to `src/exception/exception.controller.ts`, which uses `ParseIntPipe` instead, to see both styles side by side.

You can also grab all route parameters at once with `@Param()` with no argument, which gives you an object containing every named parameter, but this repo always uses the named form, `@Param('id')`, which is the more explicit and readable style.

## `@Body()`, reading the request payload

```ts
@Post()
create(@Body() body: { name: string; age: number } ){
    return this.studentService.createStudent(body);
}
```

`@Body()` extracts the parsed JSON body of the incoming request. When a client sends a `POST` request with a JSON payload like `{"name": "Zara", "age": 21}`, `@Body()` hands you that entire object. Here the type annotation is written inline (`{ name: string; age: number }`), which works but is considered messy style once a shape gets reused. `src/customer/customer.controller.ts` shows the cleaner alternative, using a dedicated DTO class instead of an inline type:

```ts
@Post()
addCustomer(@Body() createCustomerDto: CreateCustomerDto) {
    return this.customerService.addCustomer(createCustomerDto);
}
```

DTOs are their own topic, fully explained in [08-dto-and-interfaces.md](08-dto-and-interfaces.md), because they do more than just describe a shape, they also enable automatic validation.

You can also pass a specific key to `@Body()`, like `@Body('name')`, to extract just one field instead of the whole object. That exact pattern is used in `src/myname/myname.controller.ts`:

```ts
@Post('custom')
transformName(@Body('name', new UppercasePipe()) name: string){
    return {message: `Received name: ${name}`}
}
```

Here `@Body('name', new UppercasePipe())` pulls out just the `name` field from the request body, and immediately runs it through a custom pipe before it ever reaches the method body. Pipes are covered in [10-validation-and-pipes.md](10-validation-and-pipes.md).

## Controllers that inject a service versus controllers that do not

Compare `src/employee/employee.controller.ts`:

```ts
@Controller('employee')
export class EmployeeController {
    @Get()
        getEmployee(){
            return 'Employee data fetched successfully!!';
        }
}
```

to `src/category/category.controller.ts`:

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

`EmployeeController` never injects `EmployeeService` and just returns a hardcoded string directly. This works, and NestJS does not require a controller to use a service, but it defeats the entire purpose of the architecture described in [03-architecture-overview.md](03-architecture-overview.md). `CategoryController` shows the pattern you should actually follow: the controller stays "thin" and delegates the real answer to `categoryService.getCategories()`. As you build your own features, always aim for the `CategoryController` shape, not the `EmployeeController` shape, even for something this simple, because it is the shape that scales.

## Applying guards, filters, and pipes at the controller level

You will meet these decorators properly in their own notes, but it is worth noticing here that they can be stacked directly above `@Controller()` or above an individual method. For example, `src/exception/exception.controller.ts`:

```ts
@Controller('exception')
@UseFilters(HttpExceptionFilter)
export class ExceptionController {
    @Get('hello/:id')
    getHello(@Param('id', ParseIntPipe) id: number){
        return {message: `Your ID Is: ${id}`}
    }
}
```

`@UseFilters(HttpExceptionFilter)` above the whole class means every route inside this controller uses that custom error handler. `ParseIntPipe`, passed as a second argument straight into `@Param('id', ParseIntPipe)`, is applied to just that one parameter of just that one method. This shows the general pattern in NestJS: almost every cross cutting feature (guards, pipes, filters, interceptors) can be applied at three different scopes, globally (in `main.ts`), at the controller level (above the class), or at the method/parameter level (right where it is used), and you choose the narrowest scope that fits what you actually need.

## Key terms recap

Route: a combination of an HTTP method and a URL path that maps to one controller method.

Route parameter: a named placeholder in a path (like `:id`) whose value comes from the actual URL the client requested.

`@Param()`: decorator that extracts route parameters.

`@Body()`: decorator that extracts the parsed request body.

CRUD: Create, Read, Update, Delete, the four basic operations most APIs need to support for any resource.


---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. What is the fundamental difference between the standard (recommended) approach and the library-specific (`@Res()`) approach in NestJS controllers?
**Answer:**
- **Standard Approach (Recommended):**
  The controller method returns a plain JavaScript value, object, array, or Promise/Observable (`return this.service.findAll()`).
  - *Benefits:* NestJS automatically serializes the returned value into JSON, sets appropriate Content-Type and Content-Length headers, assigns status code `200` (or `201` for `@Post`), and passes the output through NestJS interceptors. The method is completely decoupled from the underlying HTTP platform (Express vs Fastify) and can be easily unit-tested by calling the method and asserting on the returned value.
- **Library-Specific Approach (`@Res()` or `@Response()`):**
  You inject the raw platform response object: `@Get() findAll(@Res() res: Response)`.
  - *Consequences:* You take manual ownership of the response stream (`res.status(200).send(...)`).
  - *Downsides:* NestJS interceptors that transform response bodies are bypassed, compatibility with Fastify is broken, and unit testing requires mocking the entire Express response object (including `.status()`, `.json()`, `.send()`).
  - *Passthrough Mode:* If you only need to set a custom cookie or header without taking full manual control, pass the passthrough flag: `@Res({ passthrough: true }) res: Response`.

#### Q2. Explain the difference between `@Param()`, `@Query()`, and `@Body()`, and how NestJS extracts them.
**Answer:**
- **`@Param('id')`:** Extracts values from the URL path placeholders (e.g., in `@Get('users/:id')`, requesting `/users/42` extracts `"42"`). Always extracted as a string unless parsed via a Pipe (like `ParseIntPipe`).
- **`@Query('filter')`:** Extracts values from the URL query string after the `?` character (e.g., requesting `/users?role=admin&limit=10` with `@Query('role')` extracts `"admin"`). Used for sorting, filtering, and pagination.
- **`@Body('email')`:** Extracts parsed payload data from the HTTP request body (e.g., parsed from JSON or URL-encoded form data). Available only on methods that accept request payloads (typically `POST`, `PUT`, `PATCH`).

#### Q3. How do you override default HTTP status codes and attach custom response headers declaratively in NestJS controllers?
**Answer:**
NestJS provides declarative method-level decorators:
```typescript
import { Controller, Post, HttpCode, HttpStatus, Header } from '@nestjs/common';

@Controller('orders')
export class OrderController {
  @Post()
  @HttpCode(HttpStatus.ACCEPTED) // Sets HTTP 202 Accepted instead of default 201 Created
  @Header('Cache-Control', 'none')
  @Header('X-Custom-Header', 'OrderProcessing')
  createOrder() {
    return { status: 'queued' };
  }
}
```
Using declarative decorators keeps the handler clean, avoids leaking `res` object references, and preserves portability across HTTP engines.

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. How does an HTTP server parse a raw TCP network byte stream into paths, headers, query parameters, and body payloads?
**Answer:**
At the OS level, network cards receive Ethernet frames and assemble TCP packets. The operating system kernel exposes a streaming TCP socket to the web server:
1. **Request Line:** The server reads characters until the first CRLF (`\r\n`). It parses three space-delimited tokens: `METHOD` (e.g., `GET`), `REQUEST_TARGET` (e.g., `/products?sort=asc`), and `HTTP_VERSION` (e.g., `HTTP/1.1`).
2. **Path vs Query Parsing:** The `REQUEST_TARGET` string is split on the first `?`. The left side is the resource route (`/products`), and the right side is parsed into key-value query parameters (`sort=asc`).
3. **Headers Parsing:** The server reads subsequent lines until it encounters an empty line (two consecutive CRLFs: `\r\n\r\n`). Each line is split on the first `:` into key-value pairs (e.g., `Host: api.example.com`, `Content-Type: application/json`).
4. **Body Parsing:** If a `Content-Length` header is present, the server knows how many subsequent bytes to read from the socket. If `Transfer-Encoding: chunked` is present, it reads chunks until a terminating zero-length chunk. If `Content-Type` is `application/json`, the raw string of bytes is passed through a JSON parser (`JSON.parse`) to produce in-memory objects.

#### Q2. When should an API designer use Path Parameters vs Query Parameters vs Request Bodies?
**Answer:**
- **Path Parameters (`/accounts/:accountId/transactions/:id`):**
  - *Semantic Meaning:* Identifies a specific, unique resource or hierarchical identity in the resource tree.
  - *Rule:* If removing the parameter changes the *identity* of what resource you are pointing to, it belongs in the path.
- **Query Parameters (`/transactions?from=2026-01-01&status=pending&page=2`):**
  - *Semantic Meaning:* Modifies how the collection is retrieved, filtered, sorted, paginated, or projected.
  - *Rule:* The core resource remains the same (`/transactions`), but query params alter the view, presentation, or subset returned.
- **Request Body (JSON payload in `POST`/`PUT`/`PATCH`):**
  - *Semantic Meaning:* Complex, high-volume, or sensitive state data being submitted to create or update resources.
  - *Rule:* Data that exceeds URL length limitations (URLs are typically capped around 2048 characters by proxies/browsers) or contains sensitive data that should not appear in browser history, proxy access logs, or server URL metrics.

#### Q3. What is the difference between Blocking I/O and Non-Blocking Event-Driven I/O in backend servers?
**Answer:**
- **Blocking I/O (Traditional Multi-Threaded Model, e.g., Apache with PHP or old Java Servlets):**
  - Each incoming HTTP connection is allocated a dedicated OS thread.
  - When the thread queries a database or reads a file from disk, the thread is blocked (put to sleep by the OS scheduler) waiting for the I/O bytes to return.
  - *Limitation:* 10,000 concurrent requests require 10,000 OS threads. Each thread consumes 1MB-2MB of stack memory, leading to gigabytes of RAM overhead and severe CPU thrashing due to OS context switching (The C10K problem).
- **Non-Blocking Event-Driven I/O (Node.js / epoll / kqueue):**
  - A single main thread runs an event loop.
  - When a database query or network read is initiated, the kernel registers the socket file descriptor with OS polling mechanisms (Linux `epoll`, macOS `kqueue`) and the event loop immediately continues processing other incoming HTTP requests.
  - When the database response arrives, the OS notifies the event loop, which places the callback/Promise on the event queue to execute.
  - *Result:* Millions of concurrent open connections can be maintained with minimal memory overhead, provided CPU-bound computations do not block the event loop.
