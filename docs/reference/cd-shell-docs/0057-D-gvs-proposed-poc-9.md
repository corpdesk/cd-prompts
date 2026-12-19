You’re right to call this out — thank you for the detailed re-orientation and for pasting the real bootstrap + menu flow. The earlier “Diagram 2 — Menu click (‘Prod’)” *collapsed multiple lifecycles into one*, which is misleading now that **GvsService.init() is a first-class, critical phase**.

Let’s reset cleanly and lock this in.

---

# Correct Mental Model (Authoritative)

There are **three distinct GVS-relevant lifecycles**, not two:

1. **System bootstrap**
   → GVS infrastructure is initialized **once**
2. **Page navigation (if-else page load)**
   → GVS compiles the template for the controller
3. **In-page interaction (Prod click)**
   → Demo-only recompile (today), future runtime reconciliation (tomorrow)

Each has a *different trigger*, *different ownership*, and *different expectations*.

---

# Diagram 1 — System bootstrap (NEW, foundational)

> **Trigger:** App launch
> **Owner:** `Main.run()`
> **Purpose:** Create *persistent GVS infrastructure*

This is where your new wiring **correctly lives**.

```mermaid
sequenceDiagram
  participant Browser
  participant Main
  participant SysCache
  participant GvsService
  participant RuntimeRegistry
  participant GvsPipeline

  Browser->>Main: run()

  Main->>SysCache: load static + resolved config
  SysCache-->>Main: shellConfig ready

  Note over Main: STEP 2.5 (NEW, CORE)

  Main->>GvsService: init()

  GvsService->>RuntimeRegistry: new GvsRuntimeRegistryImpl
  GvsService->>GvsService: create GvsRuntimeContext
  GvsService->>GvsPipeline: new GvsPipelineService(runtimeCtx)

  GvsService->>GvsPipeline: registerFactory(InlineJsElementFactory)
  Note right of GvsService: Factories registered ONCE

  Main-->>Browser: default page auto-loaded
```

### 🔒 Invariants established here

* `GvsRuntimeRegistryImpl` exists **once**
* `GvsPipelineService` exists **once**
* Element factories are registered **once**
* No menu, no controller, no DOM required yet

This is **exactly** the right place — your instinct was spot on.

---

# Diagram 2 — Page navigation: `gvs-doc-if-else` loaded

> **Trigger:** User selects *if-else* menu item
> **Owner:** `MenuService.loadResource()`
> **Purpose:** Compile the page’s template against its controller

This is what was *previously mislabeled* as Diagram 1/2.

```mermaid
sequenceDiagram
  participant User
  participant MenuService
  participant ControllerCache
  participant Controller
  participant DOM
  participant GvsTemplateEngine
  participant GvsPipeline

  User->>MenuService: select "gvs-doc / if-else"

  MenuService->>ControllerCache: getOrInitializeController
  ControllerCache-->>MenuService: ctlGvsDocIfElse

  MenuService->>DOM: contentEl.innerHTML = controller.__template()

  MenuService->>Controller: __activate()
  Note right of Controller: binder.bindToDom()

  Note over MenuService: STEP 6 (NEW, DETERMINISTIC)

  MenuService->>GvsTemplateEngine: compile({ root, controller })

  GvsTemplateEngine->>GvsPipeline: run() for each directive
  GvsPipeline->>GvsPipeline: resolveStrategy
  GvsPipeline->>GvsElementFactory: create element
  GvsPipeline->>GvsElement: mount(runtimeCtx)

  Note right of GvsPipeline: Inline JS path mounts elements

  MenuService->>DOM: await quiescence
  MenuService->>Controller: binder.onDomStable()

  MenuService->>MenuService: activeController = controller
```

### 🔑 Key clarifications

* **No runtime registry creation here**
* **No factory registration here**
* GVS is *consumed*, not *constructed*
* This is a **compile pass**, not reconciliation

---

# Diagram 3 — In-page interaction: user clicks “Prod”

> **Trigger:** Button click inside `if-else` page
> **Owner:** Controller (`ctlGvsDocIfElse.setMode`)
> **Purpose:** Demo-only structural refresh

This was previously mislabeled as “menu click”.

```mermaid
sequenceDiagram
  participant User
  participant Controller
  participant DOM
  participant GvsTemplateEngine
  participant GvsPipeline
  participant RuntimeRegistry

  User->>Controller: click "Prod"

  Controller->>Controller: mode = "prod"

  Note right of Controller: Demo-only behavior

  Controller->>GvsTemplateEngine: compile({ root, controller })

  GvsTemplateEngine->>GvsPipeline: run() for each directive

  GvsPipeline->>GvsElement: mount / update
  Note right of GvsPipeline: Inline JS re-evaluates expressions

  opt future (NOT YET)
    GvsPipeline->>RuntimeRegistry: reconcileAll()
  end
```

### ⚠️ Important (and you already know this)

* This **recompile is temporary**
* Exists only because:

  * event directives are not wired yet
  * reconciliation runtimes are not fully active
* Long-term:

  * `setMode()` mutates state
  * runtime registry reconciles
  * **no recompile**

You’ve explicitly documented this in the controller — which is good engineering hygiene.

---

# Final Alignment Checklist (sanity check)

| Concern                                  | Correct Answer      |
| ---------------------------------------- | ------------------- |
| Where is `GvsRuntimeRegistryImpl` wired? | `GvsService.init()` |
| How many times is it created?            | Once per app        |
| Where are factories registered?          | `GvsService.init()` |
| Does MenuService create pipelines?       | ❌ No                |
| Does MenuService invoke compile?         | ✅ Yes               |
| Is “Prod click” a menu action?           | ❌ No                |
| Is recompile on click permanent?         | ❌ Demo-only         |

Everything now lines up **cleanly and deterministically** with your real system.

---

If you want, next we can:

* redraw this as a **single consolidated lifecycle diagram**
* mark **temporary vs permanent** paths explicitly
* or evolve Diagram 3 into the *future* reconciliation-based flow (no recompile)

---

## Date: 2026-01-31, Time: 01:48
