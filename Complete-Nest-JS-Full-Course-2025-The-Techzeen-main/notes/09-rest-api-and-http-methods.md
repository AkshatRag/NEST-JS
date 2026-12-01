# 9. REST API and HTTP Methods

## Prerequisites, Required Tools & CLI Commands

Before testing and building RESTful APIs with various HTTP verbs, install the following tools and packages:

### 1. Required Packages
All HTTP routing decorators (`@Get`, `@Post`, `@Put`, `@Patch`, `@Delete`, `@Param`, `@Body`, `@Query`, `@HttpCode`) and HTTP exceptions (`NotFoundException`, `BadRequestException`) are provided by:
```bash
npm install @nestjs/common @nestjs/core
```

### 2. Scaffold a Full REST CRUD Resource with Nest CLI
The Nest CLI has a dedicated command to scaffold an entire REST API resource (module, controller, service, entity, DTOs) in one command:
```bash
nest generate resource student
# Shorthand:
nest g res student
```
When prompted:
- What transport layer do you use? **REST API**
- Would you like to generate CRUD entry points? **Yes (Y)**

### 3. API Testing Tools
To test each HTTP method with payloads and parameters:
- **Postman**: For crafting GET, POST, PUT, PATCH, DELETE requests.
- **Thunder Client** (VS Code Extension): In-editor REST client.
- **cURL**: Command-line HTTP tool:
  ```bash
  # GET example
  curl -X GET http://localhost:3000/student

  # POST example with JSON payload
  curl -X POST http://localhost:3000/student -H "Content-Type: application/json" -d "{\"name\":\"Sara\",\"age\":22}"
  ```

## What an API is, in the most basic terms

API stands for Application Programming Interface. It is any defined way for two pieces of software to talk to each other. In a web backend context, the "API" is the set of URLs your server exposes, and the rules for what you can send to them and what you get back. Your frontend (a website or mobile app) is the client, and it talks to your NestJS app over HTTP using that API.

## What makes an API a REST API specifically

REST stands for Representational State Transfer. It is a set of conventions (not a strict protocol like some others) for designing APIs. The core ideas relevant to a beginner are:

Everything is a resource, addressed by a URL. In this repo, `/student`, `/category`, `/customer`, `/product` are all resources.

You use standard HTTP methods to say what you want to do to that resource, rather than inventing your own verbs in the URL. This is the biggest thing that separates a REST API from a poorly designed one. A non-REST style API might have URLs like `/getStudents`, `/createStudent`, `/deleteStudent`. A REST style API instead has one URL per resource, `/student`, and expresses the action through the HTTP method: `GET /student` to read, `POST /student` to create, `DELETE /student/:id` to remove.

Communication is stateless. Each request from the client to the server must carry everything the server needs to understand it; the server does not remember anything about "the client's session" between separate requests purely from the connection itself (any session-like behavior has to be built explicitly, for example with tokens, which is what the `AuthGuard` in [11-guards-and-authorization.md](11-guards-and-authorization.md) is a small taste of).

## The five HTTP methods, and exactly what each one means

The slide deck defines these cleanly, and `src/student/student.controller.ts` gives you a working example of every single one:

`GET`, used to read or fetch data, and it should never change anything on the server. `getAll()` and `getOne()` in `StudentController` are both `GET` routes, and both only read from the `students` array, never modify it.

`POST`, used to create new data. `create()` is a `POST` route; it adds a brand new student to the array.

`PUT`, used to update existing data completely, meaning you are expected to send the entire new representation of the resource, replacing what was there before. Look at `updateStudent` in `src/student/student.service.ts`:

```ts
updateStudent(id: number, data: {name: string; age: number}){
    const index = this.students.findIndex((s) => s.id === id);
    if(index === -1) throw new NotFoundException('Student not found!');
    this.students[index] = { id, ...data};
    return this.students[index];
}
```

Notice `this.students[index] = { id, ...data}` completely replaces the object at that index. If `data` were missing a field, that field would simply not exist in the new object, this is the literal meaning of "update completely."

`PATCH`, used to partially update existing data, meaning you only send the fields you actually want to change. Look at `patchStudent`:

```ts
patchStudent(id: number, data: Partial<{ name: string; age: number}>){
    const student = this.getStudentById(id);
    Object.assign(student, data);
    return student;
}
```

`Object.assign(student, data)` merges `data`'s fields onto the existing `student` object, leaving any field not present in `data` untouched. This is the practical difference between `PUT` and `PATCH`, and it is a very common interview question: `PUT` replaces the whole resource, `PATCH` only changes the parts you send.

`DELETE`, used to remove data. `deleteStudent` finds the index of the matching student and calls `this.students.splice(index, 1)`, removing exactly one element starting at that index.

## Mapping HTTP methods to their decorators and their meaning together

| HTTP verb | Decorator | Meaning | Example route in this repo |
|---|---|---|---|
| GET | `@Get()` | Read data, no side effects | `GET /student`, `GET /student/:id` |
| POST | `@Post()` | Create a new resource | `POST /student`, `POST /customer` |
| PUT | `@Put()` | Replace a resource entirely | `PUT /student/:id` |
| PATCH | `@Patch()` | Partially update a resource | `PATCH /student/:id` |
| DELETE | `@Delete()` | Remove a resource | `DELETE /student/:id` |

(A small note on formatting here: this table uses a Markdown table, which renders as neat rows and columns rather than a plain hyphenated bullet list, purely for readability.)

## Why organizing an app around REST actually helps you

The slide deck's "Importance of REST API" points come alive once you look at `StudentController` as a whole. Every route follows the exact same shape: extract the id and/or body, hand it straight to the matching service method, return the result. Because every route follows this same shape, once you understand one route in this controller, you understand all six of them instantly. Any other developer opening this file for the first time can predict what `PATCH /student/5` does without reading a single line of the service, just from knowing REST conventions. That predictability is the real value: it turns "understanding this specific API" into "already knowing REST, so I already mostly understand this API."

## HTTP status codes, briefly

Although this repo's controllers mostly just `return` plain values and let NestJS pick a sensible default status code (`200 OK` for a normal successful response, `201 Created` by default for a successful `POST`), the server also needs a way to signal that something went wrong. `src/student/student.service.ts` uses NestJS's built in `NotFoundException`:

```ts
getStudentById(id: number){
    const student = this.students.find((s) => s.id === id);
    if(!student) throw new NotFoundException('Student not Found!');
    return student;
}
```

Throwing `NotFoundException` automatically produces an HTTP response with status code `404`, meaning "the resource you asked for does not exist," along with the message you passed in. This connects directly to [13-exception-filters.md](13-exception-filters.md), where you will see how a custom filter can reshape exactly what this error response looks like.

## Key terms recap

API: a defined way for two programs to communicate.

REST: an architectural style for APIs built around resources (URLs) and standard HTTP methods.

Stateless: each request is handled independently, with no memory of previous requests baked into the protocol itself.

Idempotent (a term you will encounter once you read more about REST): an operation that produces the same end result no matter how many times you repeat it. `PUT` and `DELETE` are meant to be idempotent (replacing a resource with the same data twice, or deleting an already-deleted resource, should not cause additional side effects), while `POST` is typically not (calling it twice usually creates two separate resources).


---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. How does NestJS handle asynchronous return values (Promises and RxJS Observables) from controller route handlers?
**Answer:**
NestJS has native, first-class support for both JavaScript `Promise` and RxJS `Observable`:
- **Promises (`async / await`):**
  If a controller method returns a Promise (`async findAll() { return await this.service.findAll(); }`), NestJS pauses the response pipeline, awaits the resolution of the Promise, and automatically writes the resolved value as JSON to the HTTP response stream. If the Promise rejects, the unhandled rejection is routed immediately to the active Exception Filter layer.
- **RxJS Observables:**
  If a method returns an RxJS `Observable`, NestJS automatically subscribes to the stream under the hood. It collects the emitted value(s) and, upon stream completion, serializes the last emitted value to the response. If the Observable emits an error, it is passed to the Exception Filters.
This means developers never need to write manual `.then()`, `.catch()`, or `.subscribe()` logic inside controller methods.

#### Q2. Name the primary built-in HTTP Exceptions in `@nestjs/common` and their associated HTTP status codes.
**Answer:**
All NestJS HTTP exceptions inherit from the base `HttpException` class:
- `BadRequestException` $\rightarrow$ `400 Bad Request` (Validation or malformed payload)
- `UnauthorizedException` $\rightarrow$ `401 Unauthorized` (Missing or invalid auth token)
- `ForbiddenException` $\rightarrow$ `403 Forbidden` (Authenticated, but insufficient permissions/roles)
- `NotFoundException` $\rightarrow$ `404 Not Found` (Resource does not exist)
- `MethodNotAllowedException` $\rightarrow$ `405 Method Not Allowed`
- `ConflictException` $\rightarrow$ `409 Conflict` (Duplicate unique key, e.g., email already registered)
- `GoneException` $\rightarrow$ `410 Gone` (Resource permanently deleted)
- `UnprocessableEntityException` $\rightarrow$ `422 Unprocessable Entity` (Syntactically correct, but semantic validation failed)
- `InternalServerErrorException` $\rightarrow$ `500 Internal Server Error` (Unexpected runtime crash)
- `BadGatewayException` $\rightarrow$ `502 Bad Gateway` (Upstream service failure)
- `ServiceUnavailableException` $\rightarrow$ `503 Service Unavailable` (Server under maintenance/overload)

#### Q3. How does NestJS decide the default HTTP status code for route handlers, and how can it be overridden?
**Answer:**
- **Default Convention:**
  - All `@Get()`, `@Put()`, `@Patch()`, and `@Delete()` handlers default to HTTP `200 OK`.
  - All `@Post()` handlers default to HTTP `201 Created`.
- **Overriding:**
  Use the `@HttpCode()` decorator at the method level:
  ```typescript
  @Delete(':id')
  @HttpCode(HttpStatus.NO_CONTENT) // 204 No Content
  remove(@Param('id') id: string) {
    return this.service.delete(id);
  }
  ```

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. What is the fundamental difference between a true RESTful API and an RPC (Remote Procedure Call) API disguised as HTTP?
**Answer:**
- **REST (Resource-Oriented):**
  - **Noun-Based URIs:** Endpoints represent resources (e.g., `/orders`, `/orders/123/items`).
  - **Uniform Interface:** Standard HTTP verbs dictate the operation on the resource:
    - `GET /orders/123` $\rightarrow$ Fetch order
    - `POST /orders` $\rightarrow$ Create order
    - `PUT /orders/123` $\rightarrow$ Replace order
    - `DELETE /orders/123` $\rightarrow$ Cancel/delete order
  - **Stateless & Hypermedia-Aware:** Relies on HTTP headers, content negotiation (`Accept`), and status codes.
- **RPC over HTTP (Action-Oriented, e.g., JSON-RPC, gRPC over HTTP/2, or bad REST):**
  - **Verb-Based URIs:** Endpoints represent method names:
    - `POST /getOrderDetails`
    - `POST /createOrder`
    - `POST /deleteOrder`
  - All calls frequently use `POST` with HTTP `200 OK` regardless of whether the operation was a read, write, or failure (with errors returned inside the JSON payload: `{"error": "not_found"}`).
- **Why REST Wins for Public Web APIs:** REST leverages HTTP intermediaries (caching proxies, CDNs, API gateways) which understand standard HTTP verbs and status codes for automatic caching and retries.

#### Q2. Explain "Safety" and "Idempotence" in HTTP methods from first principles. Why is this critical for distributed networks?
**Answer:**
- **Safe Methods (`GET`, `HEAD`, `OPTIONS`):**
  - An HTTP method is safe if calling it does not alter the state of the server (read-only).
  - *Distributed Benefit:* Safe requests can be cached aggressively by browsers, CDNs, and proxy servers without danger of corrupting backend data.
- **Idempotent Methods (`GET`, `HEAD`, `PUT`, `DELETE`):**
  - An HTTP method is idempotent if executing it $N$ times consecutively produces the exact same server state as executing it 1 time:
    $$f(f(x)) = f(x)$$
  - `PUT /users/42` with body `{"age": 30}` sets the age to 30. Sending it once or sending it 100 times leaves the age at 30.
  - `DELETE /users/42` deletes user 42. Sending it once deletes the user. Sending it again still leaves user 42 deleted (even if status changes from `200` to `404`, the *server state* is identical).
- **Non-Idempotent Methods (`POST`):**
  - Calling `POST /payments` creates a charge. Calling it 5 times creates 5 separate charges.
- **Why It Matters for Network Retries:**
  In distributed networks, connections drop before an acknowledgment arrives. If a network timeout occurs on an **idempotent** request (`PUT`, `DELETE`), the client or gateway can safely retry automatically without risk. If it retries a **non-idempotent** request (`POST`), it risks duplicating credit card charges unless protected by an Idempotency-Key.

#### Q3. What is the semantic and architectural difference between HTTP `PUT` and HTTP `PATCH`?
**Answer:**
- **`PUT` (Full Replacement):**
  - The client transmits the **complete** new representation of the resource.
  - If a resource has `{ "name": "Alice", "age": 25, "role": "admin" }` and the client sends `PUT /users/1` with `{ "age": 26 }`, any omitted properties (`name`, `role`) are replaced with null or default values.
  - `PUT` is strictly idempotent.
- **`PATCH` (Partial Modification):**
  - The client transmits **only the delta** (the specific fields that should be changed), leaving all omitted fields untouched.
  - Sending `PATCH /users/1` with `{ "age": 26 }` updates only `age`, preserving `name` and `role`.
- **Race Conditions in Partial Updates:**
  If two clients simultaneously read an entity, modify different fields, and `PUT` the entire object back, Client B will overwrite and erase Client A's updates (The Lost Update Problem). Handling partial updates via `PATCH` with optimistic locking (`ETag` and `If-Match` headers) prevents concurrent state collisions.
