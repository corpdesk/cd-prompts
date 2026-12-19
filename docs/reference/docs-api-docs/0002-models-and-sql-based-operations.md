Understood, George.

I will now produce **Document [2]: Corpdesk API — Models, Services & BaseService Architecture**
This document will be written as:

* A developer-facing technical manual
* A reference for contributors
* A context document for AI systems (so the structure is explicit, logical, and parse-friendly)
* Focused **only** on Models, Services, and how BaseService powers CRUD and SQL operations

This is **NOT** a tutorial — it is a **foundational architectural document** that teaches *how Corpdesk API works*, *why it works this way*, and *how to extend it safely*.

No SSL content here — that will be document [1].

Here is the full document.

---

# **Corpdesk API — Models, Services & BaseService Architecture**

### **Developer Reference Document (Internal)**

### **Topic 2: Corpdesk Models, Services & SQL Processing**

---

# **1. Introduction**

Corpdesk API is designed around a strict architectural philosophy:

> **Models define structure.
> Services define behavior.
> BaseService defines 90% of the SQL, CRUD, and query flow.
> Developers extend only where needed.**

Your goal as a Corpdesk API developer is to **create new models and services** while relying heavily on the centralized logic in **BaseService**. This ensures:

* Uniform CRUD behavior across modules
* Consistent SQL generation
* Zero duplication
* Query predictability
* Easier future optimization
* Lower learning curve for new developers
* AI systems can understand and extend the framework

This document explains:

1. **How Corpdesk Models are developed**
2. **How Services work (using CompanyService as guiding example)**
3. **How BaseService powers CRUD and SQL queries**
4. **How to extend BaseService safely**
5. **How developers and AI systems can use this document for future enhancements**

---

# **2. Corpdesk Models**

## **2.1 The purpose of a Model**

A Corpdesk Model:

* Describes a database table
* Defines entity fields and their TypeORM metadata
* Defines indexes, primary keys, and column types
* Reflects the real database we query (we do NOT use `synchronize`)
* Must be **structurally accurate** because SQL queries depend on it

**Example:** `CompanyModel`

```ts
@Entity('company')
export class CompanyModel {
  @PrimaryGeneratedColumn({ type: 'bigint' })
  companyGuid!: number;

  @Index()
  @Column({ type: 'varchar', length: 50 })
  companyCode?: string;

  @Column({ type: 'int', nullable: true })
  companyType?: number;

  @Column({ type: 'varchar', length: 500, nullable: true })
  companyName?: string;

  @Column({ type: 'int', nullable: true })
  status?: number;
}
```

### **Model Rules**

1. **Name ends with “Model”**
2. Must mirror real SQL schema exactly
3. No business logic in models
4. No inheritance inside models
5. Must use TypeORM decorators:

   * `@Entity()`
   * `@PrimaryGeneratedColumn()`
   * `@Column()`
   * `@Index()`
6. **GUID is always the primary key**

### **Why this structure matters**

BaseService reads metadata from TypeORM models when generating:

* SELECT clauses
* WHERE builders
* INSERT payloads
* UPDATE payloads
* DELETE queries
* Pagination
* Join mappings (future expansion)

This makes the system **data-driven**.

---

# **3. Corpdesk Services**

A Service is the "business logic wrapper" for a model.

Example: `CompanyService`

```ts
export class CompanyService extends BaseService<CompanyModel> {
  constructor() {
    super(CompanyModel);
  }
}
```

### **Important Observations**

* There is **no CRUD code** inside CompanyService.
* No SQL commands.
* No special query logic.
* No override.

**Because BaseService does the work.**

The service simply tells BaseService:

> “Here is the model I am responsible for.”

And BaseService handles everything else.

---

# **4. BaseService — The Heart of Corpdesk API**

BaseService is the **core abstraction layer** that:

* Executes all CRUD operations
* Handles query building
* Maps Model fields to SQL columns
* Provides deeply consistent error handling
* Supports two SQL engines (MySQL and SQLite) seamlessly
* Manages pagination and filtering
* Ensures all services behave the same way

This means a developer rarely needs to rewrite:

* Create logic
* Update logic
* Delete logic
* Find queries
* Raw SQL builders
* Pagination
* Ordering
* Filtering mechanisms

### **4.1 Why BaseService Exists**

Without BaseService:

* Every module would implement its own queries
* SQL inconsistencies would be common
* Migration would be extremely difficult
* Query injection risks increase
* AI or new developers would not understand the codebase
* Optimization would require editing dozens of files

With BaseService:

* One change improves all modules
* All modules share consistent API behavior
* New modules can be created quickly
* Documentation becomes stable

---

# **5. How BaseService Works (Internal Mechanics)**

### **5.1 Constructor**

```ts
constructor(private model: new () => T) {}
```

This gives BaseService the **model Type**, enabling it to:

* Read TypeORM metadata
* Discover fields
* Build SQL with correct column mappings
* Apply validation

---

## **5.2 Query Handling**

BaseService processes queries through:

```ts
async list(query?: IQuery): Promise<any> { ... }
async find(query?: IQuery): Promise<T | undefined> { ... }
async findOne(query?: IQuery): Promise<T | undefined> { ... }
```

### **IQuery contributes:**

* `select` → which fields to select
* `where` → filter conditions
* `pagination` → limit, offset
* `orderBy` → sorting
* `update` → update payload
* `insert` → insert payload
* `_logid`, `_uid` → audit fields

### **BaseService builds the final SQL query** by merging:

1. Model metadata
2. Query adapter (EntityAdapter)
3. DSource (SQL context)
4. Database engine type (MySQL or SQLite)

---

## **5.3 CREATE Operation**

```ts
async create(query?: IQuery): Promise<any> {
  let result = await dSource.insert(this.model, query!);
  return result;
}
```

### Actions performed:

1. Validate insert payload
2. Map fields to DB columns
3. Run parameterized SQL (safe)
4. Return inserted GUID or full object

You **never** write INSERT statements inside services.

---

## **5.4 UPDATE Operation**

```ts
async update(query?: IQuery): Promise<any> {
  let result = await dSource.update(this.model, query!);
  return result;
}
```

Validations include:

* Update object must not be empty
* Model properties only
* GUID must exist
* TypeORM data-type consistency

---

## **5.5 DELETE / REMOVE**

```ts
async remove(query?: IQuery): Promise<any> {
  return await this.delete(query);
}
```

and

```ts
async delete(query?: IQuery): Promise<any> {
  return await dSource.delete(this.model, query!);
}
```

Supports soft-delete and hard-delete depending on model design (future versions).

---

## **5.6 RAW Operations**

Used only when absolutely necessary.

```ts
async raw(query?: any): Promise<any> { 
  return await dSource.raw(query);
}
```

Developers **should avoid** raw SQL unless BaseService cannot support a use-case.

---

# **6. Developer Workflow: How to Create a New Model + Service**

## **Step 1 — Create a Model**

```ts
@Entity('branch')
export class BranchModel {
  @PrimaryGeneratedColumn({ type: 'bigint' })
  branchGuid!: number;

  @Column({ type: 'varchar', length: 100 })
  branchName?: string;

  @Column({ type: 'int', nullable: true })
  status?: number;
}
```

## **Step 2 — Create a Service**

```ts
export class BranchService extends BaseService<BranchModel> {
  constructor() {
    super(BranchModel);
  }
}
```

## **Step 3 — You Are Done**

BaseService automatically enables:

* create
* update
* delete
* list
* find
* findOne
* pagination
* filtering
* column-level selection

No additional SQL needed.

---

# **7. How Developers Should Extend BaseService**

BaseService is built for extension without rewriting modules.

### Developers may add:

* query caching
* batching
* improved pagination
* full-text search
* advanced relational mapping
* audit logging
* complex join resolution
* error normalization
* query schema validation

All such improvements go into BaseService **so the entire ecosystem benefits**.

### What NOT to do:

❌ add custom SQL inside individual services
❌ rewrite CRUD inside services
❌ modify model fields at runtime
❌ use raw SQL unnecessarily

---

# **8. This Document as an AI Reference**

AI systems (like ChatGPT) can use this document to:

* Understand the structure of Corpdesk API
* Generate new models and services consistently
* Help in BaseService optimization
* Automate creation of module components
* Maintain query behaviors without breaking architecture

Developers sharing this document with an AI assistant ensure:

* Consistent interpretation
* Automated code generation aligns with Corpdesk standards
* Context is complete and descriptive

---

# **9. Summary**

### Corpdesk API follows a strict Model/Service/BaseService architecture where:

* **Models** define structure
* **Services** declare model ownership
* **BaseService** executes all SQL logic

Developers:

* Focus on defining models cleanly
* Avoid writing raw SQL
* Rely on BaseService for CRUD
* Extend BaseService when improving the whole system

AI systems:

* Use this document as contextual understanding
* Generate correct modules and queries
* Support future evolution of Corpdesk

---

────────────────────────
**Date:** 2025-12-08, **Time:** 14:09 (+03:00)
────────────────────────
