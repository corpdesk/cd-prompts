You’re absolutely right on all three points 👍 — and your instinct to **centralize GVS lifecycle in `GvsService`** is the correct Corpdesk move. Let me respond point-by-point, then give you **refined Mermaid diagrams** that reflect this corrected architecture.

---

## 1️⃣ Runtime registry wiring — refined decision (✅ agreed)

> *If registering all, it is better at shell bootstrap… Menu is selective and would repeat work.*

✅ **100% correct**

### Final position

* **`GvsRuntimeRegistryImpl` must be created once per shell lifecycle**
* It must **NOT** be recreated per menu navigation
* Therefore:

  * ❌ not MenuService
  * ❌ not TemplateEngine
  * ✅ **Shell bootstrap via `GvsService.init()`**

This aligns with Corpdesk’s pattern:

* `SysCacheService` → global-ish
* `GvsService` → shell-scoped orchestration
* `MenuService` → navigation only

---

### What `GvsService` owns (clean separation)

`GvsService` becomes the **GVS Composition Root**:

* runtime registry
* runtime context
* pipeline
* factory registration
* helper accessors

Think of it as:

> “GVS exists before the first menu click.”

---

### Suggested shape of `GvsService`

```ts
export class GvsService {
  private static runtimeRegistry: GvsRuntimeRegistryImpl;
  private static runtimeCtx: GvsRuntimeContext;
  private static pipeline: GvsPipelineService;

  static init(shellState: Record<string, unknown>) {
    // 1️⃣ Runtime registry (ONCE)
    this.runtimeRegistry = new GvsRuntimeRegistryImpl();

    // 2️⃣ Runtime context (shell-scoped)
    this.runtimeCtx = {
      blocks: new Map(),
      switches: new WeakMap(),
      config: {
        useInlineJs: true, // later from SysCache
      },
      state: shellState,
      runtimes: this.runtimeRegistry,
    };

    // 3️⃣ Pipeline
    this.pipeline = new GvsPipelineService(
      console,
      this.runtimeCtx
    );

    // 4️⃣ Register factories (ONCE)
    this.registerFactories();
  }

  private static registerFactories() {
    this.pipeline.registerFactory(
      new GvsInlineJsElementFactory()
    );

    // future:
    // this.pipeline.registerFactory(new GvsIfElementFactory());
  }

  /* -------------------------------------------- */
  /* Accessors used by MenuService / Engine        */
  /* -------------------------------------------- */

  static getPipeline(): GvsPipelineService {
    return this.pipeline;
  }

  static getRuntimeContext(): GvsRuntimeContext {
    return this.runtimeCtx;
  }

  static resetRuntimes() {
    this.runtimeRegistry.disposeAll();
  }
}
```

This answers **both registry + factory wiring** cleanly.

---

## 2️⃣ Factory registration — confirmation & exact location

> *Instead of GvsBootstrapService, we can still make use of GvsService…*

✅ Yes — **GvsService is the right abstraction**

### Where is `GvsPipelineService` initiated?

📍 **Answer:** It must be initiated **inside `GvsService.init()`**

Not in:

* MenuService
* TemplateEngine
* Controller

Because:

* Pipeline depends on runtime context
* Runtime context depends on shell state
* Shell state exists before navigation

So the order is:

```
Shell bootstrap
 → GvsService.init()
   → create runtime registry
   → create runtime ctx
   → create pipeline
   → register factories
```

After that:

* MenuService **only consumes** pipeline
* Never constructs it
* Never registers factories

---

### How MenuService should now look (conceptually)

```ts
const pipeline = GvsService.getPipeline();
const runtimeCtx = GvsService.getRuntimeContext();

for (const directive of directives) {
  pipeline.run({
    directive,
    compileCtx,
    runtimeCtx,
    anchor: directive.anchor,
  });
}
```

MenuService becomes **thin and correct** again.

---

## 3️⃣ Refined Mermaid sequence diagrams (corrected)

Below are **updated diagrams** reflecting this improved architecture.

---

## 🧭 Diagram 1 — Shell launch (GVS initialization)

```mermaid
sequenceDiagram
  participant Browser
  participant Shell
  participant GvsService
  participant RuntimeRegistry
  participant GvsPipeline

  Browser->>Shell: app bootstrap
  Shell->>GvsService: init(shellState)

  GvsService->>RuntimeRegistry: new GvsRuntimeRegistryImpl
  GvsService->>GvsService: create runtimeCtx
  GvsService->>GvsPipeline: new GvsPipeline(runtimeCtx)

  GvsService->>GvsPipeline: registerFactory(InlineJsFactory)

  Note right of GvsService: GVS ready before navigation
```

---

## ▶️ Diagram 2 — Menu click (“Prod”)

```mermaid
sequenceDiagram
  participant User
  participant MenuService
  participant ControllerCache
  participant Controller
  participant GvsTemplateEngine
  participant GvsPipeline
  participant RuntimeRegistry

  User->>MenuService: click "Prod"

  MenuService->>ControllerCache: resolve controller
  ControllerCache-->>MenuService: controller

  MenuService->>Controller: __activate()

  MenuService->>GvsTemplateEngine: compile(root)
  GvsTemplateEngine-->>MenuService: directive instances

  loop each directive
    MenuService->>GvsPipeline: run(factoryCtx)
    GvsPipeline->>GvsPipeline: resolveStrategy
    GvsPipeline->>GvsPipeline: createElement
    GvsPipeline->>GvsElement: mount(runtimeCtx)
  end

  GvsPipeline->>RuntimeRegistry: reconcileAll(runtimeCtx)
```

---

## 🧠 Final architectural truth (this locks it in)

* **`GvsService`**

  * owns lifecycle
  * owns registry
  * owns pipeline
  * owns factories

* **`MenuService`**

  * navigation only
  * never instantiates GVS infrastructure

* **`Pipeline`**

  * strategy + factory resolution
  * no ownership

* **`RuntimeRegistry`**

  * persistent
  * reconciliation only

This is now **clean, non-redundant, deterministic, and Corpdesk-native**.

If you want, next we can:

* formalize `GvsCompileContextImpl` as a GVS-class (your original instinct)
* or design `GvsIfElement` + `GvsConditionalRuntime` properly
* or wire `SysCache → runtimeCtx.config` cleanly

---

## Date: 2026-01-31, Time: 00:55
