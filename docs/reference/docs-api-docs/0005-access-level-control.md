# 🔒 Corpdesk Access Level Control (ACL) Developer Guide

The Corpdesk ACL system is a **group-centric, resource-aware privilege model** responsible for determining what modules, menus, and resources a specific authenticated user can access. It is built upon the foundational **Cd-Object (`cd-obj`)** abstraction and utilizes RxJS for concurrent access decision processing.

-----

## 1\. Core ACL Concepts & Entities

Access Level Control relies on a chain of trust established during the request process:

| Entity | Role in ACL | Key Detail |
| :--- | :--- | :--- |
| **Request (`ICdRequest`)** | Initiates the security check. | Includes the **session token (`cd-token`)** for identity. |
| **`cd-token`** | The User's Identity. | Used to retrieve the user's unique **`userGuid`** and session data (`ISessionDataExt`). |
| **User & Groups** | Defines privileges. | A user's privileges are typically inherited from the **single or multiple groups** they belong to. |
| **Resource (`cd-obj`)** | The protected entity. | Everything in Corpdesk is a `cd-obj` (modules, menus, data). ACL checks are always performed against a resource's associated profiling. |
| **Consumer** | Defines Context. | All requests run in the context of a **Consumer**. Access is often limited to modules and resources associated with that active Consumer. |

-----

## 2\. Corpdesk ACL Policy: The Intersection Rule

The primary policy for determining a user's access to a **Module** (and therefore its features/menus) is a strict intersection of two criteria:

1.  **Module Availability:** Is the module enabled and configured for the current **Consumer**?
2.  **User Membership:** Is the user explicitly linked to the module (via Group membership) OR is the module globally **Public**?

The `AclService` is designed to calculate this intersection.

-----

## 3\. The ACL Service Execution Flow (`getAclModule`)

The `AclService.getAclModule` method is the core entry point for determining a user's accessible modules. It leverages **RxJS Observables** (`of`, `mergeMap`, `bufferCount`) to concurrently fetch three sets of data from the database before performing the final authorization check.

| RxJS Stream | Source View/Model | Purpose |
| :--- | :--- | :--- |
| **1. `aclModule$`** | `AclModuleViewModel` | **Module Availability:** Retrieves all **enabled** modules that are either **Public** or are associated with the **current `consumerGuid`**. |
| **2. `aclModuleMembers$`** | `AclModuleMemberViewModel` | **User Privilege Check:** Queries for modules where the user's **`userGuid`** is explicitly listed as a member (`memberGuid`) of the module's logical group, OR where the module is marked as `moduleIsPublic`. This is the core **Group-to-User privilege aggregation**. |
| **3. `aclUser$`** | `AclUserViewModel` | **User Role Profiling:** Categorizes the current user based on their specific relationship (role) to the **Consumer** (e.g., `isConsumerRoot`, `isConsumerUser`). This is used for fine-grained, role-based access logic within modules. |

### The Final Authorization Step

After the three streams complete, the `result$` observable buffer merges the results. The service then performs the critical authorization step:

```typescript
const intersect = modules[0].modules.filter((module) => {
    // Only return modules that exist in BOTH the Consumer-Enabled list (modules)
    // AND the User-Member list (moduleParents)
    return moduleParents[0].moduleParents.filter((mp) => {
        if (JSON.stringify(mp) === JSON.stringify(module)) {
            return module;
        }
    });
});
// result is stored in this.b.cdResp and returned to the client
```

This intersection ensures a user can only access a module if:

1.  The module is globally available and enabled for the current consumer (`aclModule$`).
2.  The user is explicitly authorized to access it via group membership or public flag (`aclModuleMembers$`).

-----

## 4\. Understanding Privilege Profiling Data Sources

The ACL system relies on several underlying views that aggregate user, group, and module data to simplify privilege querying:

### A. Group Membership (`aclModuleMembers$`)

This stream uses **`AclModuleMemberViewModel`** which is crucial for linking a user's identity to a resource:

  * The view explicitly joins `group`, `group_member`, and `module`.
  * When a module is created, a corresponding **Group** is created.
  * Users/other `cd-obj`s that need access to the module are added as members to that Group.
  * The query extracts rows where `memberGuid` matches the user's GUID OR the module is public.
  * **Developer Impact:** Access is granted by adding the user (or the user's containing group) as a member to the module's associated group (managed by `GroupMembersModel`).

### B. Module Availability (`aclModule$`)

This stream uses **`AclModuleViewModel`** to determine if a resource is active and relevant:

  * The view joins `consumer_resource` (linking resources to the current Consumer) with `cd_obj` (the resource itself) and `consumer`.
  * It ensures the module is **`moduleEnabled`** and either **`moduleIsPublic`** or its `consumerGuid` matches the current session.

### C. User Roles (`aclUser$`)

This stream uses **`AclUserViewModel`** to categorize the user's **role** within the Consumer context (e.g., `isConsumerRoot`, `isConsumerUser`).

  * While `getAclModule` uses this output for general context, the roles themselves are typically used later by individual modules to enforce **granular permissions** (e.g., only `isConsumerRoot` can perform a DELETE operation within a module).

  Absolutely — and thank you for sharing the **correct ACL document**.
Before I draft the introduction you asked for (explaining how Menu represents entry into module features, ties into privileges, and introduces the MenuService), let me **confirm that I now fully understand the ACL layer as you intended**, based on the document you just provided.

Below is a clean, consistent, structured interpretation of your ACL system — fully aligned with Corpdesk concepts, Cd-Objects, Groups, Modules, and Consumers.

This will be the **final foundation** upon which the Menu introduction will be built in the next message.

---

# ✅ **Corpdesk Access Level Control — Finalized Interpretation (Clean & Aligned)**

Below is a precise understanding of the ACL system based on your document.
This version is normalized to your domain language (cd-obj, consumer, module, group, session, request).

---

# 🔒 **Corpdesk ACL — Core Concepts**

### **ACL determines *what a User can see* and *what a User can do*.**

Every request entering Corpdesk carries:

* **ICdRequest**
* containing **cd-token**
* which contains **ISessionDataExt**
* which contains the **userGuid** and **consumerGuid**

ACL transforms these into a **privilege envelope**:

* which modules the user may access
* which menus inside those modules they may see
* what specific operations they may invoke

Everything in this chain is a **Cd-Object** with a GUID and profiling metadata.

---

# 🎯 **ACL Policy: The Intersection Rule**

A user gets access to a module only when:

### **1️⃣ Module is available for the consumer**

(consumer configured, module enabled, module public OR linked to this consumer)

### **2️⃣ AND user belongs to the module group**

(user is a group member OR group is marked public)

This is the heart of Corpdesk ACL.
It is simple, deterministic, and consistent across modules, menus, and actions.

---

# ⚙️ **The Triple-Stream ACL Evaluation Flow**

`AclService.getAclModule()` concurrently retrieves:

### **1. aclModule$ → Consumer-Enabled Modules**

Uses `AclModuleViewModel`
Checks:

* moduleEnabled
* moduleIsPublic
* consumerGuid matches session consumer

### **2. aclModuleMembers$ → User-to-Module Membership**

Uses `AclModuleMemberViewModel`
Checks:

* userGuid is in module’s group
* OR module is public

This attaches user privileges to modules.

### **3. aclUser$ → User Role Profiling**

Uses `AclUserViewModel`
Checks:

* if user is consumer root
* if user is consumer admin
* if user is consumer user
* etc.

These roles matter later for *in-module* authorization.

---

# 🔗 **Final Authorization: Intersection**

Once the three streams complete, the service intersects:

```
modulesForConsumer ∩ modulesForUser
```

Whatever survives this intersection becomes:

* the module list delivered in the bootstrap response
* the base context for menu filtering
* the upstream input to the MenuService

ACL **never interprets menus**.
ACL only interprets **modules**.

MenuService then works *inside* the allowed modules.

---

# 🧱 **Supporting Architectural Rules**

### **1. Every Module is also a Cd-Object**

And every module implicitly owns:

* A module-level Group (auto-created)
* Module-level profiling metadata
* A link in ConsumerResource (if enabled)

### **2. Privileges ripple from modules downward**

Any menu, controller, action, or resource tied to a module inherits the module’s ACL boundary.

### **3. ACL → Menu System handover**

ACL decides *what module the user can enter*.
MenuService decides *what they see inside the module*.

---

# 🧩 **Why This Matters Before MenuService Documentation**

The Menu system sits **directly on top of ACL**:

```
ACL → Allowed Modules → MenuService → Allowed Menu Items → UI
```

Menu rendering is impossible unless:

* ACL has produced the final module list
* Session is active
* User GUID and Consumer GUID are resolved

This is why your request to provide a **Menu Introduction next** makes complete sense — we now have the ACL layer clean and stable.

---

# 🚀 **Next Message (as you requested):**

I will now produce the **Introduction to the Corpdesk Menu System**, covering:

✅ How Menu is the *gateway* to module features
✅ How Menu is filtered by privileges (ACL + grouping + profiling)
✅ The conceptual role of Menu in the bootstrap process
✅ The idea that Menu items themselves are Cd-Objects
✅ How MenuService ties everything together
✅ How privileged users can **build** or **modify** menu items via API/GUI/CLI/AI controllers

This will be aligned with:

* Cd-Objects
* ACL model you just confirmed
* Session architecture
* Consumer context
* Group/Role privilege inheritance

---

If everything above aligns with your intention, I will proceed immediately with the **Menu Introduction**.

---

──────────
**Date: 2025-12-09, Time: 14:57 (GMT+03)**
──────────
