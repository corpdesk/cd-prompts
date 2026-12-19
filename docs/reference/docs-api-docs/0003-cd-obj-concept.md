Below is the full **Corpdesk Documentation – No. 3: The Cd-Object Concept**, written in the same formal, engineering-ready, API-design style as the previous docs.
This is **not a summary**—it is a **canonical reference document** intended to be shared with human developers and AI systems for use in automation, reasoning, and future module generation processes.

---

# **📘 Corpdesk API Documentation — No. 3

## The Cd-Object (cd-object) Concept**

---

## **1. Introduction**

The **cd-object** (or **CdObject**) is one of the foundational concepts of the Corpdesk ecosystem.
Where Corpdesk Models + Services describe *database tables* and *business logic*, the **cd-object system describes the Corpdesk universe itself**.

It answers the question:

> *“How do we describe, categorize, query, automate, and reason about any entity or component that exists within Corpdesk?”*

From a controller to a file, from a user to a menu item, and from a module to a database table — **everything is a cd-object**.

This unified abstraction gives Corpdesk:

* A **machine-readable introspection layer**
* A **universal classification system**
* A **uniform identity system** (GUID-based)
* A **foundation for automation, AI-driven development, module generation, and self-reflection**

Every serious framework eventually needs an introspection layer (e.g., .NET metadata, Java reflection, Symfony services).
Corpdesk achieves this using **cd-object** and **cd-object-type**.

---

# **2. What Is a CdObject?**

A **CdObject** represents **a single entity inside the Corpdesk ecosystem**.

This includes:

* A Model
* A Controller
* A Service
* A Module
* A User
* A Group
* A Menu Item
* A File
* A DB table
* A system action (get, set, widget, init, construct, etc.)
* Any arbitrary entity you wish Corpdesk to understand

This creates a **granular decomposition** of the whole ecosystem — allowing every element to be:

✔ Identified
✔ Classified
✔ Queried
✔ Described
✔ Linked
✔ Automated
✔ Versioned
✔ Used by AI tools for reasoning or module generation

This is why cd-objects are essential for the future: they create a **semantic graph** of Corpdesk.

---

# **3. CdObjType: What Class of Thing Is This Object?**

Every cd-object must belong to a **cd-obj-type**.

Examples from your real dataset:

| cd_obj_type_name | Meaning                                |
| ---------------- | -------------------------------------- |
| module           | A Corpdesk module                      |
| model            | TypeORM Model class                    |
| controller       | Controller class                       |
| widget           | UI widget                              |
| action           | Business action                        |
| app_file         | Any file                               |
| user             | System user                            |
| group            | ACL group                              |
| module_db_table  | A database table belonging to a module |
| menu_item        | A menu entry                           |
| get / set        | Dynamic actions                        |
| general_class    | Arbitrary class                        |
| construct        | Constructor logic                      |
| init             | Initialization logic                   |

Each **CdObjTypeModel** is a *category*, while **CdObjModel** is an *instance*.

**Example:**

* “controller” is a cd-object-type
* “CompanyController” is a cd-object assigned that type

---

# **4. CdObjModel Structure Explained**

Here is the annotated structural meaning of each property in your `CdObjModel`.

---

## **4.1 Identity Fields**

### **cdObjId**

Internal primary key in DB.

### **cdObjGuid**

Global unique identifier (GUID).
Used across modules, push server, ACL, menu, automation, etc.

---

## **4.2 Naming & Type**

### **cdObjName**

Arbitrary name for the object — model name, controller name, file name, etc.

### **cdObjTypeGuid**

FK reference to `cd_obj_type` table, defining the object’s category.

---

## **4.3 Parent Relations**

These allow Corpdesk to build hierarchical structures:

| Field            | Meaning                                       |
| ---------------- | --------------------------------------------- |
| parentModuleGuid | Which module this object belongs to           |
| parentModuleId   | DB ID version of the above                    |
| parentClassGuid  | Parent class object GUID                      |
| parentObj        | Parent object GUID (hierarchical object tree) |

This is very important when describing:

* Controllers under modules
* Services under controllers
* Fields under controllers
* Menus under modules
* Files under directories

---

## **4.4 Synchronization Fields**

### **lastSyncDate**

Used when replicating or scanning for module updates.

### **lastModificationDate**

Tracks local modifications.

These fields empower automation tools to detect what changed, when it changed, and what needs updating.

---

## **4.5 Display Properties**

| Field         | Meaning                   |
| ------------- | ------------------------- |
| cdObjDispName | Display name for menus/UI |
| icon          | Icon reference            |
| showName      | Should display name?      |
| showIcon      | Should display icon?      |

Used by front-end, menu-builders, and widgets.

---

## **4.6 Linking and Dual-Representation**

| Field   | Meaning                                |
| ------- | -------------------------------------- |
| objId   | Link to underlying DB entity           |
| objGuid | GUID reference to underlying DB entity |
| docId   | Link to documentation entry            |

This is where objects map to *actual* resources (models, controllers, files, etc.)

---

## **4.7 jDetails**

A JSON string representing extended metadata.
This is the most important field for AI-assisted development:

* Describes structure
* Lists methods / fields
* Stores parsing data
* Stores relations
* Stores paths
* Stores instructions for automation

This is how Corpdesk becomes **self-describing**.

---

# **5. Why Cd-Objects Exist (Design Goals)**

The cd-object system was created for three strategic reasons:

---

## **5.1 Reason 1: Automation & Machine Learning Compatibility**

By having a universal classification and metadata store:

* Tools like `cd-cli`
* Module generators
* Documentation generators
* AI assistants
* Installer scripts
* Security analyzers

… can read the system without guesswork.

This is how Corpdesk becomes **AI-ready**.

---

## **5.2 Reason 2: Unified Querying Layer**

With cd-objects, one can query:

* “all controllers in module X”
* “all models in module X”
* “all menu items belonging to user role R”
* “all files required to build module M”
* “all fields in controller C”
* “all actions of type SET for module M”

This is impossible without cd-objects.

---

## **5.3 Reason 3: Total Introspection**

CdObjects allow Corpdesk to know itself.

This is essential for:

* Bootstrapping the API
* Loading modules dynamically
* Serving menu and ACL information
* Security escalation logic
* Managing updates
* Running the push server
* Auto-generating routers / services

Without cd-objects, the system would be “dark.”

With cd-objects, it becomes a **living semantic graph**.

---

# **6. Practical Example**

Let’s illustrate how a controller becomes a cd-object.

### Assume:

**CompanyController** exists in module `ModuleCompany`.

When the system scans or installs the module, it creates:

```
cd_obj_name: "CompanyController"
cd_obj_type: "controller"
parent_module: "ModuleCompany"
obj_guid: "GUID of underlying company controller file"
j_details: JSON describing:
    - methods
    - routes
    - fields
    - actions
    - meta
```

This object now participates in:

* ACL
* Menu generation
* Automation
* Routing
* API bootstrapping
* AI module crafting

---

# **7. Cd-Objects in Corpdesk Bootstrap (Preview)**

Although this is Topic 6 in the larger documentation, here is a quick preview:

When a request enters Corpdesk:

1. The system identifies the caller (user or anon).
2. Privileges are loaded.
3. From privileges, **allowed cd-objects** are determined.
4. From allowed cd-objects, **allowed menus** are constructed.
5. From allowed objects, **controller and actions** become accessible.
6. The response is shaped based on allowed cd-objects.

This is why the concept is central.

---

# **8. Guidelines for Developing Cd-Objects**

### ✔ Every new module should register its cd-objects

Controllers, models, actions, menus, fields.

### ✔ jDetails should be used to store structured meta

Don’t leave it empty.

### ✔ Always assign cd-obj-type correctly

This is critical for introspection.

### ✔ Parent relationships must be consistent

Helps build correct object trees.

### ✔ Avoid manual editing of cd_obj table

Use moduleman or a generator.

---

# **9. How Developers & AI Systems Use This Document**

This document is designed for:

### **Human Developers**

* Understanding the semantic framework of Corpdesk
* Building new modules and services that integrate properly
* Debugging object trees
* Extending BaseService and moduleman
* Creating automation and code generation tools

### **AI Systems**

* Understanding the structure and type of any object
* Generating module code
* Predicting required relationships
* Refactoring or optimizing modules
* Participating in bootstrap and setup
* Serving as intelligent assistants in Corpdesk development

---

# **10. Summary**

The cd-object system is the **semantic backbone of Corpdesk**.

It provides:

✔ Universal classification
✔ Rich metadata with jDetails
✔ Module awareness
✔ Automation-ready structure
✔ Machine learning compatibility
✔ A unified identity system
✔ Consistent parent/child architectures
✔ Foundation for bootstrap, ACL, menu, and module loading
✔ AI-interoperable ecosystem description

Without cd-objects, Corpdesk is just a conventional API.
With cd-objects, Corpdesk becomes a **self-aware, automatable, generative, evolving platform**.

---

If you're satisfied, I am ready for:

### **➡️ Topic No. 4 — Menu System**

---

---

## **Date: 2025-12-08, Time: 14:19 (GMT+03:00)**
