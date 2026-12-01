# 11. Guards and Authorization

## Prerequisites, Required Tools & Generator Commands

Before implementing authentication and role-based guards, review the required packages and Nest CLI commands:

### 1. Required Packages
All core guard interfaces (`CanActivate`, `ExecutionContext`, `SetMetadata`, `UseGuards`) and `Reflector` are provided by the core packages:
```bash
npm install @nestjs/common @nestjs/core rxjs
```
(RxJS is required because `canActivate()` can return a `boolean`, a `Promise<boolean>`, or an `Observable<boolean>`.)

### 2. Nest CLI Generator Commands for Guards and Custom Decorators
You can generate guard files and custom decorator files with the Nest CLI:
```bash
# Generate AuthGuard:
nest generate guard guards/auth
# Shorthand:
nest g gu guards/auth --no-spec

# Generate RolesGuard:
nest generate guard guards/roles
# Shorthand:
nest g gu guards/roles --no-spec

# Generate Custom Decorator (e.g., @Roles()):
nest generate decorator guards/roles/roles --no-spec
# Shorthand:
nest g d guards/roles/roles --no-spec
```

### 3. API Testing Tools (Sending Custom Headers)
To test guards that inspect headers (like `Authorization` or `x-user-role`):
- **Postman / Thunder Client**: Use the **Headers** tab to add `Authorization: Bearer my-secret-token` or `x-user-role: admin`.
- **cURL**:
  ```bash
  curl -H "Authorization: Bearer my-secret-token" http://localhost:3000/product
  curl -H "x-user-role: admin" http://localhost:3000/user-roles/admin-data
  ```

## What "protecting a route" actually means

The slides frame this well: protecting a route means restricting access to it so only authorized requests get through, for example only logged in users, or only users with a specific role like admin. A guard is the NestJS building block designed specifically for this decision: should this particular request be allowed to continue, or should it be stopped right here?

## The `CanActivate` interface

Every guard is a class decorated with `@Injectable()` that implements the `CanActivate` interface, meaning it must have a method called `canActivate` that returns `true` (let the request through), `false` (block it), or a `Promise`/`Observable` that eventually resolves to `true` or `false` (for when the decision requires asynchronous work, like checking a database or calling an external auth service).

## Example 1: a simple token check with `AuthGuard`

`src/guards/auth/auth.guard.ts`:

```ts
@Injectable()
export class AuthGuard implements CanActivate {
  canActivate(
    context: ExecutionContext,
  ): boolean | Promise<boolean> | Observable<boolean> {
    const request = context.switchToHttp().getRequest();
    const authHeader = request.headers['authorization'];

    return authHeader === 'Bearer my-secret-token';
  }
}
```

`context: ExecutionContext` is an object NestJS gives every guard, representing the current request in a protocol-agnostic way (the same guard system works for HTTP, WebSockets, and microservices, `ExecutionContext` is the abstraction that makes that possible). `context.switchToHttp()` narrows that generic context down specifically to the HTTP case, and `.getRequest()` then gives you the actual underlying request object (the same kind of `request` object Express normally hands you).

`request.headers['authorization']` reads the `Authorization` header the client sent with their request. The guard's entire decision is a single line: `return authHeader === 'Bearer my-secret-token'`. If the client sent exactly the header `Authorization: Bearer my-secret-token`, the guard returns `true` and the request proceeds. Otherwise it returns `false`, and NestJS automatically responds with a `403 Forbidden` error, without the controller method ever running. This is obviously a toy example (a real app would check the token against a database or decode and verify a JWT), but it demonstrates the exact mechanism real authentication guards use.

This guard is applied in `src/product/product.controller.ts`:

```ts
@Get()
@UseGuards(AuthGuard)
getProducts(){
    return this.productService.getAllProducts();
}
```

`@UseGuards(AuthGuard)` attaches the guard to just this one route. Only `GET /product` requires the header; `GET /product/:id` right below it in the same controller has no guard and remains open to anyone.

## Example 2: role based access with `RolesGuard`, a custom decorator, and `Reflector`

This is a more advanced and more realistic pattern: instead of hardcoding "only admins can access this route" logic separately into every route that needs it, you build one reusable guard plus a small custom decorator that lets you declare which roles are allowed, right on each route.

First, the enum of possible roles, `src/guards/roles/roles.enums.ts`:

```ts
export enum Role {
    User = 'user',
    Admin = 'admin'
}
```

An `enum` (short for enumeration) is a TypeScript feature for defining a fixed set of named constant values. Using `Role.Admin` everywhere instead of the raw string `'admin'` prevents typos (misspelling `'admni'` would be caught by TypeScript, misspelling a raw string would not be).

Next, the custom decorator, `src/guards/roles/roles.decorator.ts`:

```ts
import { SetMetadata } from "@nestjs/common";

export const ROLES_KEY = 'roles';

export const Roles = (...roles: string[]) => SetMetadata(ROLES_KEY, roles);
```

This is your first look at building your own decorator, and it is simpler than it looks. `SetMetadata(key, value)` is a NestJS helper function that attaches a small piece of arbitrary metadata to whatever it is used on (a class or a method). `Roles` is defined as a function that takes any number of role strings (`...roles: string[]` is JavaScript's "rest parameter" syntax, collecting every argument into an array) and immediately calls `SetMetadata('roles', roles)`. Calling `Roles('admin')` therefore produces a decorator that, when placed above a route, tags that route with the metadata `{ roles: ['admin'] }`. `ROLES_KEY` is just the string `'roles'` pulled out into a shared constant, so both the decorator and the guard that reads it later refer to the exact same key and can never accidentally drift apart from a typo.

Now, the guard that reads that metadata back out, `src/guards/roles/roles.guard.ts`:

```ts
@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector){}
  canActivate(
    context: ExecutionContext,
  ): boolean | Promise<boolean> | Observable<boolean> {
    const requiredRoles = this.reflector.getAllAndOverride<Role[]>(
      ROLES_KEY, [
        context.getHandler(),
        context.getClass(),
      ]
    );
    if(!requiredRoles) return true;
    const request = context.switchToHttp().getRequest<{ headers: Record<string, string>}>();
    const userRole = request.headers['x-user-role'] as Role;
    return requiredRoles.includes(userRole);
  }
}
```

`Reflector` (injected through the constructor, exactly the way any other provider would be, see [07-dependency-injection.md](07-dependency-injection.md)) is the tool that reads metadata that was attached with `SetMetadata`. `this.reflector.getAllAndOverride<Role[]>(ROLES_KEY, [context.getHandler(), context.getClass()])` looks for metadata stored under the key `'roles'`, checking first the specific route handler method (`context.getHandler()`) and falling back to the whole controller class (`context.getClass()`) if the method itself has none. This lets you put `@Roles(...)` either on one specific route, or on an entire controller to cover every route inside it.

`if(!requiredRoles) return true;` is an important detail: if a route has no `@Roles(...)` decorator at all, `requiredRoles` will be `undefined`, and the guard lets the request through unconditionally. This means `RolesGuard` only restricts routes that were explicitly marked, it does nothing on its own to a route with no `@Roles` decorator attached to it.

If there are required roles, the guard reads a custom header, `x-user-role`, off the request, and checks whether that role is included in the list of roles allowed for this route. This is, again, a simplified stand-in for how a real app would determine the current user's role (typically decoded from an authentication token rather than trusted directly from a raw header a client could set to anything), but the authorization logic pattern itself (declare allowed roles on a route, check the current user's role against them in a guard) is exactly how production role based access control works.

Finally, seeing it all wired together in `src/user-roles/user-roles.controller.ts`:

```ts
@Controller('user-roles')
export class UserRolesController {
    @Get('admin-data')
    @UseGuards(RolesGuard)
    @Roles(Role.Admin)
    getAdminData(){
        return { message: 'Only admin can access'}
    }
    @Get('user-data')
    getUserData(){
        return { message: 'Anyone can access'}
    }
}
```

`GET /user-roles/admin-data` has both `@UseGuards(RolesGuard)` (activate the guard on this route) and `@Roles(Role.Admin)` (tell the guard the required role is `'admin'`). Sending this request with header `x-user-role: admin` succeeds; sending it with `x-user-role: user`, or no such header at all, gets rejected with `403 Forbidden`. `GET /user-roles/user-data` has neither decorator, so it is open to anyone.

## Guards versus middleware, briefly

The slide deck draws this distinction directly, and it will make more sense once you read [12-middleware.md](12-middleware.md), but it is worth previewing here: middleware runs earlier and more generically (logging, decoding a token into a usable form), while guards run specifically to make an allow-or-deny decision immediately before a particular route handler executes, and guards have access to rich, route-specific information (via `ExecutionContext`, and metadata via `Reflector`) that plain middleware does not.

## Key terms recap

Guard: a class implementing `CanActivate`, deciding whether a request may proceed to its route handler.

`ExecutionContext`: the object a guard (and other request-scoped mechanisms) receives, giving protocol-agnostic access to the current request.

`@UseGuards()`: the decorator that attaches one or more guards to a route or an entire controller.

`SetMetadata`: a NestJS helper for attaching custom metadata to a class or method, the foundation for building custom decorators like `@Roles()`.

`Reflector`: a NestJS provider used to read metadata (attached via `SetMetadata`) back out at runtime, most commonly inside a guard.


---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. What is the fundamental architectural difference between NestJS Middleware and NestJS Guards? Why are Guards better for authorization?
**Answer:**
- **Middleware:**
  - Inherited directly from Express. Runs early in the lifecycle before route resolution is complete.
  - Middleware is dumb about the destination handler: it does **not** know which controller class or method will execute. It does not have access to route-level reflection metadata (like `@Roles('admin')`).
  - Ideal for transport-level tasks: logging, CORS headers, gzip compression, request ID tagging.
- **Guards:**
  - Implements `CanActivate`. Executes **after** all middleware, but **before** interceptors, pipes, or route handlers run.
  - Has access to the full `ExecutionContext`, meaning it knows the exact controller class (`context.getClass()`) and method (`context.getHandler()`) about to be invoked.
  - Can read custom metadata attached via decorators using `Reflector`.
  - Can return a boolean, `Promise<boolean>`, or `Observable<boolean>`, allowing clean async authentication without manually calling `next()`.
  - Automatically throws `403 Forbidden` when returning `false`.

#### Q2. What is `ExecutionContext` in NestJS, and how does it make guards protocol-agnostic?
**Answer:**
NestJS is designed to run not only HTTP servers (Express/Fastify), but also WebSockets (Socket.io), RPC microservices (gRPC, Kafka, RabbitMQ, NATS), and GraphQL servers.
- `ArgumentsHost` provides an abstraction over raw arguments passed to a handler.
- `ExecutionContext` extends `ArgumentsHost` and adds reflective capabilities:
  - `context.getType()` returns `'http'`, `'ws'`, `'rpc'`, or `'graphql'`.
  - `context.switchToHttp().getRequest()` extracts the HTTP request.
  - `context.switchToWs().getClient()` extracts the WebSocket socket client.
  - `context.switchToRpc().getData()` extracts the microservice message packet.
  - `context.getClass()` / `context.getHandler()` returns the class and method references.
This abstraction allows you to write a single authentication or rate-limiting guard that works identically whether a client connects via HTTP REST, GraphQL, or a WebSocket connection.

#### Q3. How do `SetMetadata` and the `Reflector` service implement Role-Based Access Control (RBAC) in NestJS?
**Answer:**
The RBAC pattern in NestJS uses three cooperating elements:
1. **Custom Decorator (`@Roles(...)`):**
   Uses `SetMetadata('roles', roles)` to attach an array of allowed roles directly to a route handler or controller class at compile time:
   ```typescript
   export const Roles = (...roles: string[]) => SetMetadata('roles', roles);
   ```
2. **Controller Declaration:**
   Annotates routes with the decorator:
   ```typescript
   @Post('create')
   @Roles('admin', 'manager')
   createProduct() { ... }
   ```
3. **Guard Evaluation (`RolesGuard` with `Reflector`):**
   The guard injects the `Reflector` provider. Inside `canActivate(context)`, `reflector.getAllAndOverride<string[]>('roles', [context.getHandler(), context.getClass()])` extracts the required roles for the current route. It then inspects the user's role on the request object (attached previously during authentication) and verifies if `requiredRoles.includes(user.role)`. If matched, returns `true`; otherwise returns `false` (`403 Forbidden`).

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. What is the precise distinction between Authentication (AuthN) and Authorization (AuthZ) in computer security?
**Answer:**
- **Authentication (AuthN) — "Who are you?":**
  - The process of verifying an entity's identity.
  - Evaluates credentials: username/password, cryptographic signatures, multi-factor tokens (TOTP), biometrics, or API keys.
  - *Outcome:* Establishes a verified Principal (e.g., "The client making this request is User ID 481, email `alice@company.com`").
  - *Failure Code:* HTTP `401 Unauthorized` (which semantically means "Unauthenticated").
- **Authorization (AuthZ) — "What are you permitted to do?":**
  - The process of verifying whether an authenticated identity has permission to perform a specific action on a specific resource.
  - Evaluates access control policies: permissions, roles, access control lists (ACL), or tenancy boundaries.
  - *Outcome:* Decides whether User ID 481 is permitted to execute `DELETE /customers/99`.
  - *Failure Code:* HTTP `403 Forbidden` (The server understands who you are, but refuses access).

#### Q2. Compare Role-Based Access Control (RBAC) with Attribute-Based Access Control (ABAC). When does RBAC break down?
**Answer:**
- **Role-Based Access Control (RBAC):**
  - Permissions are grouped into roles (e.g., `Admin`, `Editor`, `Viewer`). Users are assigned roles.
  - Rules are coarse-grained: `if (user.role === 'Admin') allow()`.
  - *When RBAC Breaks Down (Role Explosion):*
    RBAC cannot handle contextual or relational rules. Suppose a requirement states: "A user can edit an invoice *only if* they are the creator of the invoice, the invoice is still in 'Draft' status, and today is within the current billing cycle."
    Attempting to model this with RBAC leads to thousands of artificial roles (`DraftInvoiceOwnerInBillingCycleRole`), which is completely unmaintainable.
- **Attribute-Based Access Control (ABAC):**
  - Evaluates policies based on four sets of attributes:
    1. **Subject attributes:** User role, department, clearance level.
    2. **Resource attributes:** Resource owner ID, document status, classification.
    3. **Action attributes:** Read, Write, Delete, Approve.
    4. **Environment attributes:** Current timestamp, client IP subnet, time of day.
  - Expressed as dynamic boolean logic:
    $$\text{Allow if: } \text{subject.id} == \text{resource.ownerId} \text{ AND } \text{resource.status} == 'DRAFT'$$
  - Provides infinite granular flexibility without role explosion.

#### Q3. What is the Principle of Least Privilege, and why must security policies be Deny-by-Default?
**Answer:**
- **Principle of Least Privilege (PoLP):** Every module, user, and service in an architecture must possess only the bare minimum set of permissions necessary to execute its specific duty, and not an ounce more.
- **Allow-by-Default (Insecure Anti-Pattern):** Routes or endpoints are open to everyone unless an engineer remembers to manually decorate or protect them. When a developer creates a new endpoint (`/admin/delete-database`) and forgets to add `@UseGuards()`, the endpoint is catastrophically exposed to the public internet.
- **Deny-by-Default (First-Principles Standard):**
  The system assumes all routes and resources are strictly inaccessible unless an explicit, positive grant of permission is attached. If a guard fails to parse, if metadata is missing, or if an unexpected error occurs during authorization check, execution must immediately default to closed (`Fail-Closed` semantics).
