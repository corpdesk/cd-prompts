Perfect, George. I’m fully aligned with the goal:

# 🎯 **Objective: Document the Generic Bootstrap Sequence in Corpdesk API**

This upcoming document will explain—**step-by-step, generically and framework-independently**—how Corpdesk API boots, authenticates, establishes a session, and then processes all subsequent module/controller actions using the same token.

The document will cover:

---

# 📘 **Scope for the “Corpdesk API Generic Bootstrap” Document**

### **1. API Application Boot Sequence**

We will trace the runtime from:

* `index.ts`
* `main.ts`
* Initialization of:

  * environment loading
  * config
  * routing maps
  * contexts (sys/app)
  * core services (BaseService, SessionService, AclService, ModuleService, etc.)

---

### **2. BaseService Generic Processing Pipeline**

This is the heart of Corpdesk automation.

We will document how:

* Every request enters through `BaseService`
* It extracts:

  * ctx (Sys/App)
  * module
  * controller
  * action
  * dat
  * token
  * clientId

And how **BaseService** generically:

1. Builds an internal “service input” object
2. Validates token if provided
3. Loads ACL data
4. Identifies the correct module (local or cloned Git module)
5. Instantiates the appropriate controller dynamically
6. Invokes the requested action (public method)
7. Collects:

   * app_state
   * session
   * data.response

---

### **3. Authentication Bootstrap (Critical Part)**

We will describe the full bootstrap flow:

```
UserService.auth()
 → SessionService.create()
 → ModuleService.getModulesUserData$
 → ACL Intersection
 → menuData assembly
 → cd_token generation
 → app_state.success = true
 → response to client
```

We will also highlight the important rule:

> **After successful auth, all subsequent requests must include the same cd_token until expiry.**

---

### **4. Post-Authentication Request Flow**

We will document what happens next:

* User opens a module (e.g., HR → Employees)
* Frontend sends:

```
token: cd_token
m: "Employees"
c: "Employees"
a: "list"
```

And the server pipeline is:

```
main.ts → router → BaseService
  → token verification
  → load ACL
  → controller action execution
  → structured response (app_state + data)
```

---

### **5. Token Expiry Handling**

We will document:

* TTL behavior
* How BaseService detects expired token
* How `sess.jToken` or future JWT will integrate

---



---

## **Date: 2025-12-09, Time: 15:11 EAT**
