# 16. MongoDB and NoSQL Introduction

## Prerequisites, Required Tools & Installation Commands

When you are ready to connect a real MongoDB database to a NestJS application, here are the required packages, database installation options, and GUI management tools:

### 1. Required Packages to Install
To connect NestJS with MongoDB using the official Mongoose integration:
```bash
# Install NestJS Mongoose wrapper and the Mongoose ODM
npm install @nestjs/mongoose mongoose

# Install TypeScript type definitions (optional for dev)
npm install -D @types/mongoose
```

### 2. MongoDB Database Server Setup Options
You need a running MongoDB database instance. You can choose one of three options:
- **Option A: Cloud (MongoDB Atlas - Recommended & Free)**:
  Create a free cloud M0 cluster at [mongodb.com/atlas](https://www.mongodb.com/atlas) and get a connection URI (e.g. `mongodb+srv://<user>:<password>@cluster.mongodb.net/mycourse`).
- **Option B: Local Docker Container**:
  ```bash
  docker run -d --name mongodb -p 27017:27017 -v mongo_data:/data/db mongo:latest
  ```
- **Option C: Local MongoDB Community Server**:
  Download and install from [mongodb.com/try/download/community](https://www.mongodb.com/try/download/community).

### 3. Recommended Tools for Database Inspection
- **MongoDB Compass**: Official visual GUI tool to inspect collections, documents, indexes, and run queries.
- **`mongosh` (MongoDB Shell)**: Command-line interface for MongoDB operations.

## An important honesty note before anything else

Every other note in this folder ties a concept directly to real, working code inside `src`. This one is different: as of this snapshot of the repo, there is no actual MongoDB or Mongoose code anywhere in `src`. The `slides/MongoDB Introduction.pdf` deck covers the concept, and this project already stores everything (students, customers, products, categories) in plain in-memory arrays sitting directly inside services, for example `private students = [...]` in `src/student/student.service.ts`, or the connection status simulated with a boolean flag in `src/database/database.service.ts` (see [14-lifecycle-events.md](14-lifecycle-events.md)). This note explains the concept from the slides honestly, and then explains exactly what would need to be added to this project to make it real, without pretending code exists that does not. If a later version of this course repo adds real MongoDB integration, this is the note to come back and update with the real file paths.

## What "NoSQL" means

Most people's first exposure to databases is a relational (SQL) database, like MySQL or PostgreSQL, where data lives in rigid tables with predefined columns, and relationships between tables are explicit. NoSQL, from the slide deck, means "Not Only SQL." It refers to a whole family of databases that do not require that rigid table structure. Instead, NoSQL databases commonly store data in flexible formats, frequently JSON-like documents, and they do not require you to define every field up front with a fixed schema before you can store data.

## What MongoDB specifically is

MongoDB is the most widely used NoSQL database, and it is document based rather than table based. Instead of rows in a table, MongoDB stores JSON-like objects called documents, grouped into collections (the rough MongoDB equivalent of a table). A single "customer" document in MongoDB might look almost identical to the plain object this project already builds by hand in `CustomerService`:

```json
{
  "_id": "651f2b9e...",
  "name": "Bilal",
  "age": 30
}
```

Compare that to the interface already defined in this repo, `src/customer/interfaces/customer.interface.ts`:

```ts
export interface Customer{
    id: number;
    name: string;
    age: number;
}
```

The shape is almost the same conceptually, MongoDB's `_id` plays the same role this project's manually generated `id: Date.now()` plays in `CustomerService.addCustomer`, a unique identifier for each record. The core difference is that MongoDB is a real, persistent database. Right now, if you restart this app's server process, every customer ever added through `POST /customer` disappears instantly, because `private customers: Customer[] = []` is just a JavaScript array living in memory, and memory is wiped clean every time the process restarts. A real MongoDB collection would keep that same data safely on disk, across restarts, deployments, and even across multiple copies of your app running at once.

## Why MongoDB pairs especially well with NestJS

The slide deck's "Benefits with NestJS" points are genuinely accurate reasons this pairing is common in the Node.js ecosystem specifically:

MongoDB documents are already JSON-like, and JavaScript/TypeScript objects are also JSON-like, so there is very little translation needed between "the shape of my data in the database" and "the shape of my data in my code," unlike a SQL database where you often need a heavier mapping layer.

There is an official, well maintained integration package, `@nestjs/mongoose`, that wraps the popular `mongoose` library (a MongoDB tool for Node.js) in NestJS's module and dependency injection conventions, so connecting to MongoDB slots into the exact same `imports: [...]` pattern you already learned in [04-modules.md](04-modules.md) for `ConfigModule`.

MongoDB's schema can be changed without formal database migrations (the multi-step process SQL databases typically require to safely change a table's structure), which makes it faster to iterate on while a project's data model is still evolving, which is exactly the situation you are in as a learner building small features quickly.

## What it would actually take to add real MongoDB support to this project (illustrative only, not present in this repo)

This is a sketch of the shape the code would take, based on standard `@nestjs/mongoose` conventions, so you know what to look for or attempt yourself as a next step. None of the following file paths currently exist in this repo.

You would install `@nestjs/mongoose` and `mongoose`, then import `MongooseModule.forRoot(process.env.DATABASE_URL)` into `AppModule`, following the exact same `imports: [...]` pattern already used for `ConfigModule.forRoot({ isGlobal: true })`. This is precisely why `src/ev/ev.service.ts` already reads a `DATABASE_URL` environment variable through `ConfigService`, that value is meant to be a MongoDB connection string, ready for exactly this next step (see [15-environment-variables-and-config.md](15-environment-variables-and-config.md)).

Inside a feature module, like `CustomerModule`, you would define a schema class (using `@Schema()` and `@Prop()` decorators from `@nestjs/mongoose`) describing the shape of a document, register it with `MongooseModule.forFeature([...])` in that module's `imports`, and then inject a `Model<Customer>` into `CustomerService`'s constructor, the exact same constructor injection pattern from [07-dependency-injection.md](07-dependency-injection.md), just injecting a database model instead of a hand-written service.

`CustomerService`'s methods would then call real, asynchronous Mongoose model methods, `this.customerModel.find()` instead of `return this.customers`, and `this.customerModel.create(createCustomerDto)` instead of manually pushing onto an in-memory array, meaning those methods would need to become `async` and their return types would become `Promise<Customer[]>` and `Promise<Customer>`.

The DTO (`CreateCustomerDto`) and its `class-validator` decorators would not need to change at all, since validating incoming data (covered in [08-dto-and-interfaces.md](08-dto-and-interfaces.md) and [10-validation-and-pipes.md](10-validation-and-pipes.md)) is a concern completely separate from how that validated data eventually gets stored.

## Key terms recap

NoSQL: a category of databases that do not require the rigid tables and fixed schemas of traditional SQL databases.

Document: MongoDB's basic unit of storage, a JSON-like object.

Collection: MongoDB's rough equivalent of a table, a named group of documents.

Mongoose: the most common Node.js library for working with MongoDB, providing schemas and models on top of the raw database driver.

`@nestjs/mongoose`: the official NestJS package that wraps Mongoose in NestJS's module and dependency injection system.


---

## Interview Questions & Answers

### Section 1: NestJS-Specific Interview Questions

#### Q1. How does `@nestjs/mongoose` integrate MongoDB into the NestJS module and dependency injection architecture?
**Answer:**
NestJS wraps the Mongoose ODM into its standard module pattern using two steps:
1. **Root Connection (`MongooseModule.forRoot`):**
   In `AppModule`, you establish the global database connection pool:
   ```typescript
   MongooseModule.forRootAsync({
     imports: [ConfigModule],
     useFactory: async (config: ConfigService) => ({
       uri: config.get<string>('DATABASE_URL'),
     }),
     inject: [ConfigService],
   })
   ```
2. **Feature Registration (`MongooseModule.forFeature`):**
   In each domain module (e.g., `CustomerModule`), you register specific schemas:
   ```typescript
   @Module({
     imports: [
       MongooseModule.forFeature([{ name: Customer.name, schema: CustomerSchema }]),
     ],
     providers: [CustomerService],
     controllers: [CustomerController],
   })
   export class CustomerModule {}
   ```
This modular design ensures that each feature module only loads and has access to the database collections it explicitly declares in its `imports`.

#### Q2. How do `@Schema()` and `@Prop()` decorators define MongoDB schemas in NestJS, and how does TypeScript typing connect with Mongoose?
**Answer:**
NestJS uses TypeScript classes decorated with `@Schema()` to generate Mongoose schemas:
```typescript
import { Prop, Schema, SchemaFactory } from '@nestjs/mongoose';
import { HydratedDocument } from 'mongoose';

export type CustomerDocument = HydratedDocument<Customer>;

@Schema({ timestamps: true }) // Automatically adds createdAt and updatedAt
export class Customer {
  @Prop({ required: true, trim: true })
  name: string;

  @Prop({ required: true, min: 0 })
  age: number;

  @Prop({ unique: true, sparse: true })
  email?: string;
}

export const CustomerSchema = SchemaFactory.createForClass(Customer);
```
- `@Schema()` marks the class as a MongoDB document definition.
- `@Prop()` defines field properties, indexes, uniqueness, and validations in Mongoose.
- `SchemaFactory.createForClass(Customer)` builds the true underlying Mongoose `Schema` object at runtime using reflection metadata.

#### Q3. How do you inject a Mongoose Model into a NestJS Service using `@InjectModel()`?
**Answer:**
Because Mongoose models are dynamic objects created by Mongoose at runtime, NestJS uses the `@InjectModel()` decorator to resolve the model injection token:
```typescript
import { Injectable, NotFoundException } from '@nestjs/common';
import { InjectModel } from '@nestjs/mongoose';
import { Model } from 'mongoose';
import { Customer, CustomerDocument } from './schemas/customer.schema';
import { CreateCustomerDto } from './dto/create-customer.dto';

@Injectable()
export class CustomerService {
  constructor(
    @InjectModel(Customer.name)
    private readonly customerModel: Model<CustomerDocument>,
  ) {}

  async create(createCustomerDto: CreateCustomerDto): Promise<Customer> {
    const createdCustomer = new this.customerModel(createCustomerDto);
    return await createdCustomer.save();
  }

  async findAll(): Promise<Customer[]> {
    return await this.customerModel.find().exec();
  }

  async findById(id: string): Promise<Customer> {
    const customer = await this.customerModel.findById(id).exec();
    if (!customer) throw new NotFoundException(`Customer #${id} not found`);
    return customer;
  }
}
```
Always call `.exec()` on Mongoose queries (`.find().exec()`) because Mongoose queries return thenables, not true standard JavaScript Promises. Calling `.exec()` returns a real Promise with a complete stack trace if an error occurs.

---

### Section 2: First-Principles Backend Engineering Questions (Language-Agnostic)

#### Q1. What is the fundamental architectural trade-off between Relational (SQL) and Document (NoSQL) databases?
**Answer:**
- **Relational Databases (PostgreSQL, MySQL):**
  - **Data Model:** Normalized tables with rigid columns and foreign-key constraints.
  - **Strengths:** Strong consistency (ACID), transactional integrity, powerful relational `JOIN` queries across multiple tables, zero data duplication (normalization).
  - **Weaknesses:** Rigid schema migrations; horizontal scaling (sharding across multiple master nodes) is complex and expensive.
  - **Ideal For:** Financial ledgers, e-commerce transactions, enterprise ERP systems, and complex relational graphs where data integrity is paramount.
- **Document Databases (MongoDB, Couchbase, DynamoDB):**
  - **Data Model:** Self-contained, hierarchical JSON-like documents (BSON).
  - **Strengths:** Schema flexibility (dynamic properties per document), native hierarchical modeling (nesting items inside orders), natural horizontal scaling (auto-sharding).
  - **Weaknesses:** Lacks strict relational constraints; multi-document transactions carry performance overhead; denormalization causes data duplication.
  - **Ideal For:** Content management, user profiles, real-time analytics, product catalogs with varying attributes, and high-velocity event ingestion.

#### Q2. Explain the CAP Theorem and compare ACID vs BASE consistency models from first principles.
**Answer:**
- **The CAP Theorem:** In any distributed data store, across network partitions (P), a system can guarantee at most **two** of the following three:
  1. **Consistency (C):** Every read receives the most recent write or an error.
  2. **Availability (A):** Every non-failing node returns a non-error response, without guaranteeing it is the most recent write.
  3. **Partition Tolerance (P):** The system continues to operate despite arbitrary message loss or network partition between nodes.
  *Since network partitions are an inevitable physical reality in distributed networks, systems must choose between **CP** (Consistency over Availability) and **AP** (Availability over Consistency).*

- **ACID (Traditional SQL - CP focus):**
  - **Atomicity:** All operations in a transaction succeed, or all roll back (all-or-nothing).
  - **Consistency:** Database transitions only from one valid state to another valid state adhering to all constraints.
  - **Isolation:** Concurrent transactions execute without interfering with one another.
  - **Durability:** Once committed, data is permanently written to non-volatile disk/WAL.
- **BASE (NoSQL - AP focus):**
  - **Basically Available:** System guarantees availability (reads and writes succeed even during partitions).
  - **Soft state:** State may change over time without immediate user interaction due to background replication.
  - **Eventual consistency:** Given enough time without new updates, all replicas converge to the exact same value.

#### Q3. What is the First-Principles Trade-off: Embedding vs Referencing (Denormalization vs Normalization) in Document Databases?
**Answer:**
When modeling a relationship (e.g., An `Order` has multiple `LineItems`):
- **Embedding (Denormalization - "Data that is read together should be stored together"):**
  Store line items directly inside an array in the `order` document:
  ```json
  { "orderId": 101, "items": [{ "sku": "A", "qty": 2, "price": 50 }] }
  ```
  - *Pros:* Atomic single-disk read/write. Zero expensive lookups or joins. Maximum read throughput.
  - *Cons:* If `items` grow indefinitely (unbounded array), the document can exceed MongoDB's 16MB document limit. Updating product details requires updating thousands of duplicated embedded order documents.
- **Referencing (Normalization):**
  Store line items in a separate `order_items` collection and store only IDs in the `order` document:
  - *Pros:* Small, fixed-size documents. Updates to products happen in one canonical document.
  - *Cons:* Requires multi-query lookups (`$lookup` / joins) or multiple round-trips over the network to reconstruct the full order, increasing read latency.
- **Rule of Thumb:**
  - One-to-Few (e.g., a customer with 3 delivery addresses) $\rightarrow$ **Embed**.
  - One-to-Many or Many-to-Many (e.g., a blog post with 50,000 comments, or books and authors) $\rightarrow$ **Reference**.
