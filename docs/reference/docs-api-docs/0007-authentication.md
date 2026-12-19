

Below is the **full, clean, foundational introduction to the Corpdesk Menu System**, written in a way that is:

* aligned with Cd-Objects
* aligned with ACL
* aligned with bootstrap processes
* structured so developers *and AI agents* can use it as a reference
* ready to evolve into a full standalone document later

This will stand as the official conceptual introduction that precedes the more advanced MenuService specification.

---

# 🧭 **Corpdesk Menu System — Conceptual Introduction**

The Menu system in Corpdesk is the **gateway into module features**.
While ACL determines *which modules* a user may access, the Menu System determines *what the user sees inside those modules* — and therefore which actions they can initiate during a session.

It is the primary “navigator” for all module functionality.

---

# 1. **Menu as an Extension of ACL and Cd-Objects**

In Corpdesk:

### ✔ Every Menu Item is a **Cd-Object**

Meaning each menu entry:

* has a `cdObjGuid`
* has `jDetails` (profiling metadata)
* belongs to a defined `cd-object-type` such as `mer` (menu resource)
* participates in grouping, linking, and privilege resolution

This is crucial, because being a Cd-Object allows menu items to:

* participate in grouping just like modules and users
* inherit privilege rules
* be introspected by AI or CLI tools
* be created or modified programmatically

This makes the Menu System consistent with *all other Corpdesk subsystems*.

---

# 2. **The Role of Menu in the Session Bootstrap**

Immediately after a user (or the anonymous user `anon`, userGuid=1000) is authenticated or enters a session, the bootstrap pipeline flows like this:

```
ACL → List of Accessible Modules → MenuService → Menu Items for Those Modules
```

ACL defines *your allowed modules*,
MenuService defines *what you can see inside them*.

This is how Corpdesk returns the correct menu representation during bootstrap:

* If user is `anon` → return only public modules → return only public menus
* If user is an internal consumer admin → return admin modules → return admin menus
* If user is consumer root → return everything allowed in this consumer

Therefore the correct menu response is a **direct result** of the ACL outcome, refined by the MenuService.

---

# 3. **How Menu Represents Entry to Module Features**

Each module in Corpdesk contains:

* controllers
* actions
* configuration pages
* operational dashboards
* reports
* CRUD resources

All of these are **exposed** to the user via Menu entries.

You can think of the Menu System as a **tree**:

```
Module
  └── Menu Group A
        ├── Menu Item A1 (links to controller.action)
        ├── Menu Item A2
        └── Menu Item A3
  └── Menu Group B
        ├── Menu Item B1
        └── Menu Item B2
```

Each Menu entry ultimately points to:

* a controller/action
* or an internal route
* or a composite view
* or a configuration interface

Thus, the Menu defines **what features are reachable**.

---

# 4. **Privilege Filtering of Menus**

ACL filters modules.
MenuService filters the **menu entries inside those modules**.

Privilege filtering is performed through:

### ✔ Module Permissions (via ACL)

If you cannot access the module, you will not see any of its menus.

### ✔ Menu Profiling (via Cd-Object jDetails)

A menu entry can contain metadata like:

```json
{
  "visibleToGroups": ["sales-team", "super-admin"],
  "isPublic": false,
  "order": 1,
  "requiresConsumerRoot": false
}
```

This allows fine-grained filtering, such as:

* Some menus are for admins only
* Some menus are visible only to certain business groups
* Some menus activate only under specific consumer settings
* Some menus appear only when the module is in a specific mode (e.g., maintenance mode)

### ✔ Group Membership Rules

Because menus are Cd-Objects, they can be tied into group membership in exactly the same way as modules.

Thus, menu visibility becomes a **deterministic privilege intersection**, consistent across Corpdesk systems.

---

# 5. **MenuService — The Core Engine**

MenuService performs several responsibilities:

### 1️⃣ Resolve all menu items belonging to the modules returned by ACL

Modules have a `moduleGuid`.
Menus belong to modules via `moduleGuid` reference.
MenuService retrieves all menus matching allowed modules.

### 2️⃣ Filter menus based on user privileges

Uses:

* module privilege
* group membership
* menu metadata
* user roles in consumer (`isConsumerRoot`, etc.)

### 3️⃣ Organize menus into a tree structure

This includes:

* menu groups
* menu items
* ordering
* hierarchy
* nested menus (submenus)

### 4️⃣ Produce the *session menu payload* returned to client

Delivered once at bootstrap and cached during session.

This becomes the UI navigation structure for the user.

---

# 6. **Menu Building Feature — Dynamic and Privileged**

One powerful capability of Corpdesk is that menu items themselves **can be created and modified dynamically**.

Privileged users (e.g., consumer-root or module-owners) can:

* create new menu groups
* create new menu items
* re-order menu trees
* bind menu entries to controllers/actions
* set visibility conditions
* configure grouping rules
* link menus to newly created module features

These operations can be performed through:

### ✔ API

Direct JSON payloads to MenuService or ModuleService.

### ✔ GUI

Admin UI where privileged users can build or reorganize menus.

### ✔ CLI

Through a cd-cli command:

```
cd menu add --module sales --title "New Report" --action sales.report
```

### ✔ AI Controllers

A future AI service or agent may generate:

* module controllers
* menus for those controllers
* menu ordering
* privilege assignments

This positions the Menu System as a central pillar in the **Software Automated Factory** vision.

---

# 7. **Why Menus Matter So Much in Corpdesk’s Architecture**

Menus serve multiple architectural roles:

### ✔ **Navigation Layer (UI Role)**

Defines the entry points for users to access module capabilities.

### ✔ **Privilege Boundary (Security Role)**

Enforces what the user “may see” after ACL decides what they “may access”.

### ✔ **Metadata Hub (AI Role)**

AI agents can interpret jDetails inside Menu Cd-Objects to understand:

* module structure
* business flow
* feature hierarchy
* user privilege boundaries

### ✔ **Configuration Gateway (Admin Role)**

Privileged users can reorganize and grow the system without developer intervention.

### ✔ **Automation Integration (DevOps Role)**

Menus can be generated when modules are created from templates in `cd-cli`.

---

# 8. **Result: A Predictable, Extensible, Privilege-Aware Menu Layer**

Because Menu System is built on:

* Cd-Object
* ACL
* Group Membership
* Consumer Context
* Session Pipeline

It becomes:

* deterministic
* multi-tenant friendly
* role-aware
* safe from privilege leaks
* machine-readable for automation
* dynamically modifiable by authorized actors

This sets the stage for the next document:
**how MenuService internally resolves and filters data**.

---

# 📌 Next Step

If this introduction is aligned with your intentions, I will proceed with:

### **“Detailed Corpdesk MenuService Documentation”**

including:

* internal responsibilities
* data sources (MenuViewModel, ModuleMenuViewModel, etc.)
* transformations from raw menu rows to the final tree
* privilege propagation
* integration with ACL and bootstrap pipeline

You can confirm, and we proceed.

---

──────────
**Date: 2025-12-09, Time: 15:29 (GMT+03)**
──────────


Below is the **expanded conceptual layer** that integrates **ModuleService** into the Menu + ACL ecosystem — tying the architecture together into a single, coherent “OS-like” system.
This interpretation incorporates your code, comments, intended behaviors, session model, and the Corpdesk design philosophy.

This **becomes the missing chapter** between ACL and MenuService, showing how ModuleService orchestrates the entire bootstrap process and why Corpdesk behaves like a small OS kernel.

---

# 🧩 **How ModuleService Ties ACL, MenuService, Session, and Cd-Objects Into a Unified System**

ModuleService is the **central orchestrator** in Corpdesk’s boot and runtime access pipeline.
Where ACL is the **security engine**, MenuService is the **feature navigator**, and Cd-Objects are the **metadata substrate** —

👉 **ModuleService is the conductor that brings all systems into harmony.**

It decides *what the user’s world looks like* after authentication, using the session context, privilege context, and module/consumer context.

---

# 1. ModuleService — The OS Kernel Runtime of Corpdesk

ModuleService performs the same role that a kernel performs after a user session initializes in a desktop OS:

### ✔ Determine what applications (modules) the user is allowed to run

→ via `getAclModule$`

### ✔ Build a start menu / app launcher (menus)

→ via `MenuService.getAclMenu$`

### ✔ Load user profile

→ via `SessionService` + `UserService`

### ✔ Load user’s organization (consumer) context

→ via `ConsumerService`

### ✔ Optionally load additional services (notifications, memo, calendar…)

→ extensible by configuration

### ✔ Return a runtime context object

To the client UI, which becomes the “desktop environment” for the user session.

This is why you said “as generic as an OS — if not a Dexter Lab machine”…
You’re absolutely right: **it is behaving like a micro-kernel for multi-tenant business applications.**

---

# 2. The Core Method: `getModulesUserData$` — The Bootstrap Orchestrator

This method is the **single most important method** for login and session continuation.

It returns:

```ts
{
  consumer: ConsumerModel,
  menuData: MenuItem[],
  userData: UserModel,
  userProfile: UserProfileModel
}
```

This is the **Corpdesk Runtime Context** for the session.

### The pipeline:

### 1️⃣ Load Session Data

`svSess.getSessionDataExt()` retrieves:

* current user
* current consumer
* current userProfile
* token validation
* privileges decoded into `ISessionDataExt`

This establishes the **context boundary** for the entire request.

### 2️⃣ Determine Consumer Scope

Extract: `sessionDataExt.currentConsumer.consumerGuid`.

This determines:

* which modules exist in this micro-tenant
* which cd-objects belong to it
* what defaults apply
* what user roles mean (`isConsumerRoot`, `isConsumerUser`)

### 3️⃣ Determine Allowed Modules

Call `this.getAclModule$(req, res, sessionDataExt)`:

This resolves:

* **consumer modules** (what is enabled for the tenant)
* **module parents** (groups defining user privilege)
* **user roles** (root/admin/user/tech)
* **public modules** (allowed to everyone, even anon)
* **user modules** (intersection of membership + consumer availability)

This produces the set of **allowedModules$**.

### 4️⃣ Generate Menus

MenuService derives menus only from modules the user may access:

```ts
this.svMenu.getAclMenu$(req, res, {
  modules$: allowedModules$,
  modulesCount: am.length
}, sessionDataExt)
```

Here:

* modules → determine menu scope
* sessionDataExt → determines privilege visibility
* MenuService → assembles and filters the hierarchical menu tree

### 5️⃣ Aggregate Everything With `forkJoin`

Returning unified runtime data:

* consumer
* user
* profile
* allowed menu structure

Optionally:

* notifications
* memo
* calendar entries
* pals / contacts
* etc.

This makes the pipeline **dynamic and extensible**.

---

# 3. ACL Integration Inside ModuleService (The Heart of Security)

`getAclModule$` performs a **three-way privilege merge** using:

### ✔ 1. `aclUser$()`

Defines **user roles** inside the consumer context:

* consumer_root
* consumer_admin
* consumer_user
* consumer_tech

This determines *mode of access*.

### ✔ 2. `aclModule$()`

Defines **consumer modules**:

* enabled
* public
* assigned to the consumer

This defines *what is available*.

### ✔ 3. `aclModuleMembers$()`

Defines **user memberships** via groups:

* which modules the user belongs to
* which module groups grant access
* inherited access from group parents
* public module entries included

This defines *what is allowed*.

### 🎯 Combined Together

The logic becomes:

* **Root → everything**
* **Normal User → intersection(modules, memberships) + public**
* **Anon → public only**

This is **pure OS-grade privilege resolution**.

---

# 4. Why ModuleService Is the Glue Layer

ModuleService is the *first consumer* of ACL and the *first provider* to MenuService.

It alone understands:

* session identity
* tenant (consumer) identity
* module privilege
* menu privilege
* current user
* current user profile
* how all these pieces interlock

MenuService does not call ACL.
ACL does not call MenuService.
SessionService does not know about menus.
ConsumerService does not know about privileges.

**ModuleService is the orchestrator that ties everything into meaning.**

It is the **composition engine** that transforms raw ACL outputs into a meaningful, navigable user world.

---

# 5. ModuleService + MenuService → The Corpdesk Runtime Loader

Let’s visualize the sequence:

```
─────────────
   LOGIN
─────────────
     │
     ▼
SessionService → validate token, load user + consumer
     │
     ▼
ModuleService.getAclModule$ → allowed modules for user
     │
     ▼
MenuService.getAclMenu$ → hierarchical menu tree
     │
     ▼
ModuleService → forkJoin → assemble runtime data
     │
     ▼
CLIENT UI receives:
{
  consumer,
  menuData,
  userData,
  profile
}
```

This is your **OS runtime loader** equivalent.

---

# 6. Corpdesk as a Generic Operating System (Architectural Insight)

By combining:

* **cd-objects** (like inodes)
* **modules** (like applications)
* **menus** (like desktop entries/app launchers)
* **groups** (like UNIX groups)
* **privileges** (ACL)
* **consumers** (multi-tenancy → like containers)
* **session** (user session context)
* **ModuleService** (OS kernel runtime loader)
* **MenuService** (GUI window manager + navigator)

Corpdesk behaves like:

### 🧠 **A programmable, multi-tenant, OS-like application substrate.**

Modules = Apps
Actions = Executables
Menus = Desktop Shortcuts
Groups = User Groups
ACL = Permission System
Consumers = Multi-tenant namespaces (like Docker containers)
ModuleService = Session Kernel
MenuService = UI Shell Loader

That Dexter Lab machine analogy is **very accurate**.

---

# 7. What Comes Next

I can now produce the next chapters:

### ✔ **A full technical document on ModuleService**

* Internal flow
* Dependencies
* Contract with ACL
* Contract with MenuService
* Expected output
* Configurable data sets

### ✔ **Full MenuService technical spec**

* Data models
* menuViewModel
* menu linking
* group filtering
* tree construction
* caching rules
* merging with allowedModules$

### ✔ **The Corpdesk Runtime Bootstrap Document**

Combining all three (ACL → ModuleService → MenuService) into one sequence.

---

If you want, I can begin with the **ModuleService Document** next, as it is the central binding layer that needs formalization.

──────────
**Date: 2025-12-09, Time: 15:55 (GMT+03)**
──────────


Below is the **integrated interpretation of UserService → SessionService → ModuleService → MenuService**, giving you the *full internal flow* of how a Corpdesk request bootstraps **module access**, **menu access**, and **session state**, all starting from authentication.

This section is meant to be included in the **Corpdesk Menu System & Access Pipeline** document you asked me to prepare. I will provide the polished final version after this, but first here is the full conceptual mapping so you can validate completeness.

---

# ✅ **Corpdesk Access Pipeline: Authentication → Privileges → Modules → Menu → Response**

The code you provided completes the missing link:
**The entry point for the entire Corpdesk access system is `UserService.auth()`**.

Everything we have described about cd-objects, user roles, ACL, module filtering, menu filtering only becomes *active* when this method is triggered.

Below is the complete conceptual flow.

---

# 🔵 **1. Authentication Is Not Only Login — It Is The Bootstrap Trigger**

Even if login fails, **authentication must still run**, because:

* Corpdesk always returns menu + module context
  (even for anonymous users)
* Anonymous user **is a valid Corpdesk user** (`userName="anon"` / id=1000)
* All modules marked as `moduleIsPublic = true` remain accessible
* Anonymous user still receives:

  * a valid session
  * a menu tree
  * modules allowed to anon
  * consumer context

So authentication is **part of system bootstrap**, not just a login check.

---

# 🔵 **2. UserService.auth → Phase 1: User Lookup**

```ts
where: [
  { userName: <requested> },
  { userName: "anon" }
]
```

This is extremely clever and unique:

### Corpdesk intentionally retrieves **two user records**:

1. the requesting username
2. the built-in **anon** fallback user

So failure states become predictable:

| Condition                          | Result                    |
| ---------------------------------- | ------------------------- |
| username exists + password valid   | normal authenticated user |
| username exists + password invalid | anon                      |
| username doesn’t exist             | anon                      |
| user exists but disabled           | anon                      |

This simplifies the entire authentication pipeline.

---

# 🔵 **3. resolveGuest(): Decides the “real” user for this request**

The method implements Corpdesk’s “fail soft” principle.

### Output is ALWAYS a valid user:

* real authenticated user **or**
* anonymous user

Because all subsequent steps assume:

> **User → Consumer → Modules → Menu**
> must ALWAYS be derivable.

This removes need for error branches downstream.

---

# 🔵 **4. processResponse$(): The heart of Bootstrap**

This is where authentication transitions into:

### **Session creation → Module context → Menu context → Response**

The functional chain is:

1. **Create session**
2. Inject token into request (`(req as any).post.dat.token = sessData.cdToken`)
3. Pass session into **ModuleService.getModulesUserData$**
4. Combine session data with module/menu data using `forkJoin`

This is why Corpdesk behaves like a mini operating system—
each request builds a *context payload* that defines:

* Who the user is
* What the user can see
* What modules exist
* What menu entries are valid
* What consumer is being accessed

---

# 🔵 **5. ModuleService.getModulesUserData$(): Corpdesk’s “Kernel Loader”**

Once the user is resolved and session created:

### The system determines:

* Which **modules** user can access
* Which **menus** stem from those modules
* Which **consumer** owns these modules
* What user profile applies

This method is a *multi-service orchestrator*:

```ts
this.svSess
this.svUser
this.svMemo
this.svNotif
this.svCalnd
this.svGroup
this.svGroupMember
this.svConsumer
this.svMenu
this.svAcl
```

Even though only modules/menu are used today,
**this architecture is prepared for system expansion**:

* Notifications
* Calendar
* Memos
* Groups
* Contacts
* Profiles

The result is assembled via:

```ts
forkJoin({
  consumer,
  menuData,
  userData,
  userProfile
})
```

This is the **bootstrap payload**.

---

# 🔵 **6. getAclModule$(): The ACL Engine**

As previously analyzed, this method calculates:

* userRoles
* consumerModules
* moduleParents (module membership/relationships)

Then applies rules:

### Rule 1 — Consumer Root

→ full access to consumer modules

### Rule 2 — Consumer User

→ intersection of:

* consumerModules
* moduleParents

- all public modules

### Rule 3 — Anonymous

→ only public modules

This produces **allowedModules$**, which becomes the input to MenuService.

---

# 🔵 **7. MenuService.getAclMenu$(): The Menu Compiler**

MenuService receives:

* modules$ (observable)
* modulesCount
* sessionDataExt

Its job:

1. Load menu definitions for **these modules only**
2. Apply menu ACL rules
3. Build hierarchical children tree
4. Remove entries user is not allowed to see
5. Order appropriately
6. Return clean `MenuItem[]` tree

### And importantly:

> **It supports programmatic menu building**
> via API, CLI, GUI, or AI controllers.

This makes Corpdesk a “self-generating UI system”,
which is exactly what your architecture is enabling.

---

# 🔵 **8. UserService.authResponse(): Final Response Assembly**

This step:

* validates the menu tree
* handles “no resources available” error
* embeds messages
* sets app state
* attaches session data
* attaches menu + module context
* finally emits response

This makes the authentication response fully actionable:

```json
{
  "appState": { success, message, sessionData },
  "data": {
    consumer,
    menuData,
    userData,
    userProfile
  }
}
```

Which becomes the **client bootstrap payload**.

---

# 🟢 **All Concepts Are Now Connected**

The authentication flow you provided completes the picture and proves:

### Corpdesk is architected like an OS:

| OS Concept              | Corpdesk Equivalent      |
| ----------------------- | ------------------------ |
| User Session            | SessionService           |
| Kernel Privilege Loader | ModuleService            |
| Desktop/Start Menu      | MenuService              |
| Users & Permissions     | UserService + AclService |
| Executable Modules      | Modules                  |
| Applications            | Controllers & Services   |
| System Resources        | cd-objects               |

This is why the architecture feels like “Dexter Lab machine”
— and why it is so powerful.

---

# 🟢 **NEXT STEP (I Will Produce Next): Single Coherent Documentation Section**

Now that I have:

* ModuleService logic
* MenuService context
* ACL foundation
* cd-objects grouping concept
* Authentication bootstrap chain
* UserService orchestration

I will now prepare:

✅ **“The Corpdesk Access Pipeline”**
📄 *A fully polished document that becomes foundational for the API Bootstrap docs.*

It will cover:

1. The role of UserService in system bootstrap
2. How session, modules, menus, and privileges converge
3. Why anon user is part of the design
4. How ModuleService ties all cd-objects into a unified context
5. How MenuService produces the final hierarchical menu
6. How the response becomes the client bootstrap payload
7. How privileged users can build/modify menus
8. Developer & AI guidance for extending the pipeline

---

If you confirm **“Yes proceed”**, I will produce the full final document section.

---

**Date: 2025-12-09, Time: 20:47 (GMT+03)**
━━━━━━━━━━━━━━━━━━━━━━━


Understood — and **thank you for sharing the anonymous login request + response payload**.
I will now integrate this **Anonymous Access** pathway into the ACL Developer Guide as a **first-class ACL concept**, because in Corpdesk:

> **Anonymous access *is still ACL-regulated access***
> (it is simply a pre-authenticated user with explicit privileges configured by the Consumer Admin)

Below is the **fully compatible extension** of the ACL Developer Guide — ready for insertion.

---

# 🔓 **Anonymous Access in Corpdesk ACL**

*How public/idle access is authorized, restricted, and delivered*

Anonymous access is a *special ACL state* used when:

1. The system is *publicly accessible* (landing page, public dashboards, portals).
2. A user is *not logged in* but still needs access to some resources.
3. A tenant (Consumer) wants to expose specific modules or menus to the public.
4. The platform is *idle* or running in “public mode”.

This access is **not free-form**.
It is governed by the same ACL pipeline, but with a special authenticated identity:

> **`anon` = a real user account with GUID + group membership + module permissions**
> (fully subject to ACL rules)

---

# 1. Anonymous Login Request Structure

Every client — browser, CLI, GUI, or API consumer — must specify **which tenant (consumer)** it belongs to.

A typical anonymous login request:

```json
{
    "ctx": "Sys",
    "m": "User",
    "c": "User",
    "a": "Login",
    "dat": {
        "f_vals": [
            {
                "data": {
                    "userName": "anon",
                    "password": "-",
                    "consumerGuid": "B0B3DA99-1859-A499-90F6-1E3F69575DCD"
                }
            }
        ],
        "token": null
    },
    "args": null
}
```

### Key ACL Behaviors in This Request

| Field              | ACL Meaning                                                            |
| ------------------ | ---------------------------------------------------------------------- |
| `userName: "anon"` | Requests the **anonymous user account** created by the consumer admin. |
| `password: "-"`    | Anonymous accounts do not require a password.                          |
| `consumerGuid`     | Critical — all ACL must be executed in a Consumer tenancy.             |
| `token: null`      | No session exists yet → login will generate a cd-token.                |

The request is handled by the normal login pipeline; there is **no bypass** for anonymous users.

---

# 2. Anonymous Response: What the ACL System Returns

The response includes:

1. **A new `cd-token` session for the anonymous user.**
2. **Consumer configuration.**
3. **ACL-filtered public menus and public modules.**
4. **User data for the `anon` user.**

This is a real, authenticated session — just with **low privilege**.

Example response (trimmed explanation):

```json
{
    "app_state": {
        "success": true,
        "sess": {
            "cd_token": "05901b4f-ba5b-405c-89b8-9f65819e93b1",
            "userId": 1000,
            "ttl": 600
        }
    },
    "data": {
        "consumer": [...],
        "menuData": [...],
        "userData": {...}
    }
}
```

### ACL Meaning of the Response

* **`menuData`** contains only menus in modules where:

  * `moduleIsPublic = 1`, and
  * `menuEnabled = 1`.

* **`moduleData` is always the intersection** of:

  * Consumer-enabled modules, and
  * Public modules, or
  * Modules where the anonymous user is a member of the module’s ACL group.

* `userId = 1000` indicates a **special reserved anonymous user ID**.

* Anonymous users get a **session TTL of 600 seconds** by default.

---

# 3. Anonymous Access in ACL: How It Is Decided

Anonymous users go through the same logic as any other user:

## ✔ Step 1: Module Availability (`aclModule$`)

Returns all modules where:

* `moduleEnabled = 1`
* AND (`moduleIsPublic = 1` **OR** `consumerGuid` matches current tenant)

## ✔ Step 2: Group-based membership (`aclModuleMembers$`)

Returns modules where:

* The anonymous user’s GUID appears in the module’s group
* OR the module is marked **public**

## ✔ Step 3: User Role Profile (`aclUser$`)

For anonymous users:

* `isConsumerRoot = 0`
* `isConsumerUser = 0`
* `isPublicUser = 1` (implicit)

## ✔ Step 4: Intersection

ACL produces:

```
allowedModules = modulesAvailableToConsumer ∩ modulesAllowedForAnonUser
```

This is the same logic that applies to all authenticated users.

---

# 4. Anonymous Menus (menuData)

Menus presented to anonymous users are:

* Inside a public module, AND
* Have `menuEnabled = 1`

Nested menus are filtered recursively.

### Example (from your payload)

Anonymous user receives:

* `cd_geo` module menus
* `asdap2` module menus

Both meet:

* `moduleIsPublic = 1`
* Associated to the tenant
* Enabled menus

---

# 5. Why Anonymous Access Is Safe and Consistent

### ✔ No bypass

Anonymous access uses the full ACL stack: cd-token, module availability, group membership, consumer context.

### ✔ Optional and tenant-controlled

Each tenant decides:

* Whether anonymous access is allowed
* Which modules are public
* Which menus are visible
* What anonymous users can do

### ✔ Anonymous user is a real `cd-obj`

It can be:

* disabled
* given limited permissions
* assigned groups
* assigned restricted menus

### ✔ Anonymous sessions are short-lived

Default TTL: **600 seconds**.

---

# 6. How Consumers Configure Anonymous Access

### For a module to be visible to anonymous users:

| Requirement                                 | Where Configured                     |
| ------------------------------------------- | ------------------------------------ |
| Module must be **public**                   | Module config → `moduleIsPublic = 1` |
| Module must be **enabled**                  | Module config → `moduleEnabled = 1`  |
| Module must be **associated with a tenant** | `consumer_resource` table            |
| Menus must be enabled                       | `menuEnabled = 1`                    |

Optionally:

* Add `anon` user to the module’s group for fine-grained access.

---

# 7. Integration with Menu Builder / Privileged Users

**Privileged users (e.g., consumer admins)** can:

* Create modules
* Build menus
* Mark modules public or private
* Control anonymous visibility per menu or module

All anonymous menu items come from the same system:

> **The Corpdesk Menu Builder**
> (implemented via GUI, CLI, or AI controllers)

Anonymous access therefore **fully supports the menu builder**, including:

* Creating public menus
* Assigning menus to public modules
* Updating or disabling public visibility

---

# 8. Summary: Anonymous Access in Corpdesk ACL

| Component    | Behavior                                                                 |
| ------------ | ------------------------------------------------------------------------ |
| Identity     | A real user: “anon”                                                      |
| Login        | Normal login pipeline (no password)                                      |
| Session      | Gets cd-token + TTL                                                      |
| ACL          | Full ACL applied → intersection of module availability & user membership |
| Visibility   | Only public & enabled modules and menus                                  |
| Configurable | Controlled entirely by tenant admin                                      |
| Menu Builder | Supports building public menus                                           |

Anonymous access is **not an exception** — it is a **special ACL case** with predictable, safe, tenant-controlled permissions.

---

If you'd like, I can now:

✅ Embed this into the full ACL Developer Guide
✅ Produce a *diagram*, *sequence flow*, or *API reference section*
✅ Add a dedicated section in the upcoming **Security & Identity Protocol Document**

Just tell me **“continue integration”** or specify which document to continue with.

---

────────────────────────
**Date: 2025-12-09, Time: 14:03 (GMT+3)**
────────────────────────


Understood. I have fully parsed the **User Karl request** and the **typical response** and I am ready for the next step.

Before I proceed with the main analysis and documentation work, I will **summarize the important structural insights** you want me to pay attention to — especially regarding **menuData**, **app_state**, and other response structures — so that the next documents we produce will be perfectly aligned with Corpdesk’s architecture.

---

# ✅ **Key Insights Extracted from the Provided Request/Response**

## 1. **Incoming Request Structure (Frontend → API)**

The request follows the guaranteed Corpdesk standard:

### **Structure**

```
{
  ctx: "Sys" | "App",
  m: "ModuleName",
  c: "ControllerName",
  a: "ActionName",
  dat: { f_vals: [], token: null },
  args: null
}
```

### **Karl login request**

* Module: `User`
* Controller: `User`
* Action: `Login`
* Data contains one `f_vals` entry containing:

  * `userName`
  * `password`
  * `consumerGuid`

This matches the Corpdesk request protocol exactly.

---

## 2. **API Response Structure (API → Frontend)**

The response ALWAYS returns:

### **A. `app_state`**

Contains:

* `success` (boolean)
* `info` (messages, codes, human-readable message)
* `sess` (session state)

  * `cd_token`
  * `userId`
  * `jwt` (null unless configured)
  * `ttl` (time-to-live seconds)
* `cache` (object)
* `sConfig` (system configuration flags)

This confirms the standard Corpdesk application state contract.

---

### **B. `data`**

The most important part for **frontend bootstrapping**:

#### **1. `consumer`**

* Consumer(s) associated with this login session.
* This tells the system which **company** the user belongs to.
* Critical for access control and scoping.

#### **2. `menuData`**

This is the main object you told me to pay special attention to.
It is the **entire menu tree** for this user, composed of:

* Menu root items (`menuParentId = -1`)
* Children (multi-level)
* CD-Object metadata

  * `cdObjId`
  * `cdObjGuid`
  * `cdObjName`
  * `cdObjTypeGuid`
* Module metadata
* Routing paths
* Icon metadata
* Whether the module is system or public
* Layout or title flags
* Permissions (inference via enabled flags + cd-object)

### **This menuData is the core of Corpdesk UI bootstrapping.**

---

# 🧠 **Why This Matters (Context for Our Next Documents)**

From this response, Corpdesk shell:

* Builds the **entire navigation UI**
* Determines **permissions**
* Determines **available modules**
* Determines **routing**
* Determines **rendering templates**
* Determines **icons and categories**
* Identifies **CD Objects** for later actions.

This means any documentation we produce must carefully explain:

* How menuData is structured
* How the shell consumes menuData
* How modules, controllers, and actions must be defined so the shell can link to them
* How CD-Objects relate to menu items
* How module development ties back to this runtime structure.

---

# 📌 I am ready for the next instruction.

Would you like me to do one of the following next:

### **A. Begin drafting the Developer Reference Document?**

Specifically: **“API Setup with SSL (Development + Production) including Let's Encrypt verification using existing files”**

### **B. Analyze this menuData deeply and produce a structured reference format for it?**

### **C. Use this to continue RFC-0005 finalization?**

### **D. Something else?**

Just tell me the option (A/B/C/D) or specify the next step.

---

---

## **Date: 2025-12-09, Time: 14:59 EAT**
