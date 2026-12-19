This document outlines the transition from static script-based logic to a purely **OOP Runtime Architecture**.

Instead of generating a `<script>` tag, the `GvsTemplateEngineService` orchestrates a "Materialization" process. When it encounters structural directives like `*gvsIf` or `*gvsElseIf`, it replaces the physical DOM nodes with **GvsElement** objects that encapsulate the logic, the "Inline-JS" strategy, and the original template content.

---

# 🧠 GVS OOP Architecture: Inline-JS Materialization

## 1. Core Logic: The "Anchor & Factory" Pattern

Since we are not using `<template>` tags or `<script>` tags, the compiler must:

1. **Identify** the directive (e.g., `*gvsIf="mode === 'dev'"`).
2. **Extract** the element from the DOM.
3. **Insert** an invisible "Anchor" (Comment or empty Text node).
4. **Wrap** the element in an **InlineJsElement** object that holds the logic in a closure.

### 🧩 Structural Strategy: Inline-JS

In your configuration, `inline-js` is priority 1 for `conditional` kinds. This means instead of a global registry, each directive instance creates its own **isolated executable context**.

---

## 2. Sequence Diagram: Conditional Materialization

This diagram shows how `MenuService.loadResource()` triggers the compilation that results in OOP "Materialized Elements" instead of raw HTML.

```mermaid
sequenceDiagram
    autonumber
    participant Menu as MenuService
    participant Engine as GvsTemplateEngineService
    participant Pipeline as GvsPipelineService
    participant Registry as GvsDirectiveRegistryService
    participant IfDir as GvsIfDirective (Implementation)
    participant Factory as GvsElementFactory
    participant InlineEl as GvsInlineJsElement (OOP Instance)

    Note over Menu, InlineEl: 1. Triggered by MenuService.loadResource()
    Menu->>Engine: compile({ root, controller })
    
    Engine->>Pipeline: run(ctx)
    
    Note over Pipeline: Stage: STRUCTURE
    Pipeline->>Registry: getDefsByStage(STRUCTURE)
    Registry-->>Pipeline: [gvsIf, gvsElseIf, gvsDefault]

    loop For each Node matching selector [*gvsIf]
        Pipeline->>IfDir: compile(ctx, node)
        IfDir->>IfDir: Extract expression: "mode === 'dev'"
        
        Note over IfDir: Strategy: inline-js (from IGvsShellConfig)
        
        IfDir->>Factory: create({ strategy: 'inline-js', node, expression })
        Factory->>InlineEl: new InlineJsElement(node, expression)
        InlineEl-->>Factory: materializedElement
        
        Note right of InlineEl: node is removed from DOM<br/>and stored in InlineEl instance.
        
        Factory-->>IfDir: materializedElement
        IfDir->>IfDir: Register in ConditionalGroup
    end

    Note over Pipeline, InlineEl: 2. Evaluation Phase (DOM Quiescence)
    Pipeline->>InlineEl: mount() / unmount() based on expression
    InlineEl->>InlineEl: eval("mode === 'dev'")
    alt Expression is True
        InlineEl->>Menu: appendChild(originalNode) to root
    else Expression is False
        InlineEl->>Menu: removeChild(originalNode)
    end

```

---

## 3. Data Structure & Model Definition

To achieve this without `<script>` tags, we define a "Materialized Element" that lives in the `runtimes` property of your `GvsTemplateContext`.

### A. The Materialized Element (`models/gvs.model.ts`)

```ts
export interface IGvsMaterializedElement {
  readonly anchor: Node;      // The physical marker in the DOM
  readonly content: HTMLElement; // The original "compiled" HTML element
  readonly expression: string;   // The logic: "mode === 'dev'"
  
  mount(): void;              // Logic to inject content into DOM
  unmount(): void;            // Logic to remove content from DOM
  evaluate(scope: any): boolean; // The actual logic runner
}

```

### B. The Inline-JS Implementation (`services/gvs-inline-js-element.service.ts`)

This class replaces the `<script>` logic from the previous example.

```ts
export class GvsInlineJsElement implements IGvsMaterializedElement {
  constructor(
    public readonly content: HTMLElement,
    public readonly expression: string,
    public readonly anchor: Node = document.createComment('gvs-anchor')
  ) {
    // 1. Replace the element in the DOM with the anchor immediately
    if (content.parentNode) {
      content.parentNode.replaceChild(this.anchor, content);
    }
  }

  evaluate(controller: any): boolean {
    // Pure OOP implementation of the logic
    try {
      const fn = new Function('ctx', `with(ctx) { return ${this.expression} }`);
      return !!fn(controller);
    } catch (e) {
      console.error("[GVS] Evaluation error", e);
      return false;
    }
  }

  mount() {
    this.anchor.parentNode?.insertBefore(this.content, this.anchor.nextSibling);
  }

  unmount() {
    this.content.remove();
  }
}

```

---

## 4. Why this works for "Wide Case Scenarios"

By using a `GvsConditionalGroup` (another OOP Class), we handle the `If -> ElseIf -> Default` chain:

1. **Grouping:** The `GvsPipelineService` identifies that 3 siblings belong to the same logical group.
2. **Chain Resolution:** It asks the Group: "Which of your branches is true?"
3. **Mutual Exclusion:** The Group calls `.evaluate()` on the `GvsIf` branch. If true, it calls `.mount()` on that element and `.unmount()` on all others.

## 5. Next Step for Implementation

To make this work in your system, we need to finalize the `GvsPipelineService.run()` method to handle the **Strategy Resolver**. This resolver will check your `IGvsShellConfig` (e.g., finding that `inline-js` is the preferred strategy for `conditional` kinds) and return the correct factory.

**Would you like me to sketch the `GvsPipelineService` implementation that uses the `IGvsShellConfig` to choose between strategies?**

---

That is an excellent approach. Adhering to a **"Document-Sync-Implement"** cycle is the best way to maintain architectural integrity, especially when building a "Fulcrum" service that manages strategy switching at runtime. It treats the documentation as a living specification rather than a static artifact.

### Does the document need updating now?

Yes, based on our shift toward a **Registry-Driven Reconciliation** model (the "Inline-JS" path), there are two specific areas in the sequence diagram that should be refined before we write more code:

1. **The Registry Handshake:** The current diagram shows the `Pipeline` talking directly to the `InlineEl`. In the real implementation, the `Pipeline` should hand the `MaterializedElement` to a `RuntimeRegistry`. It is the **Registry** that later coordinates with the **Controller** to decide when to "reconcile."
2. **The "Fulcrum" Decision Point:** We should explicitly model the `SysCacheService` lookup in the diagram to show exactly where the `OperationScope` check happens. This ensures we don't "drift" into hardcoding strategies later.

---

### Proposed Updated Sequence Diagram (Refining the Fulcrum)

This update reflects the "Reconcile vs. Compile" split we just sketched in the code.

```mermaid
sequenceDiagram
    autonumber
    participant Menu as MenuService
    participant Engine as GvsTemplateEngineService
    participant Pipeline as GvsPipelineService
    participant Cache as SysCacheService
    participant Factory as GvsElementFactory
    participant Registry as GvsRuntimeRegistry
    participant InlineEl as GvsInlineJsElement

    Note over Menu, Registry: Phase 1: Strategic Compilation
    Menu->>Engine: compile({ root, controller })
    Engine->>Pipeline: run(directive, ctx)

    Pipeline->>Cache: getGvsConfig()
    Cache-->>Pipeline: IGvsShellConfig (inline-js priority)
    
    Note over Pipeline: Fulcrum Logic: Strategy = RECONCILE (inline-js)

    Pipeline->>Factory: create(directive, ctx)
    Factory-->>Pipeline: materializedElement (InlineEl)

    Pipeline->>Registry: register(materializedElement)
    
    Note over Menu, Registry: Phase 2: Runtime Reconciliation
    Note right of Registry: Triggered by state change or DOM stable
    Registry->>InlineEl: evaluate(controller)
    InlineEl-->>Registry: true/false
    
    alt is True
        Registry->>InlineEl: mount()
    else is False
        Registry->>InlineEl: unmount()
    end

```

### Why this update is necessary:

* **Separation of Concerns:** It clarifies that the `Pipeline`'s job ends at **Registration**. It doesn't decide if the element is visible *right now*; it only decides *how* the element should behave for the rest of its lifecycle.
* **Fulcrum Visibility:** It highlights the `SysCacheService` as the source of truth for the strategy, matching your requirement that the system remains configuration-driven.
* **OOP Correctness:** It shows the `GvsInlineJsElement` being "born" (instantiated) during the pipeline run, which matches our implementation plan.

---

**Next Step:**
I recommend we lock this diagram in as our "Target State." Once you're happy with this flow, would you like me to start on the **`GvsRuntimeRegistry`** implementation? That is the piece that will actually hold these materialized elements and trigger the `.mount()`/`.unmount()` calls when your controller state changes.

---

This updated sequence diagram reflects the "Strategic Fulcrum" approach. It explicitly shows how the **Pipeline** identifies a group of sibling directives, assigns them a shared identity, and then hands them over to the **Registry** for OOP-based reconciliation.

```mermaid
sequenceDiagram
    autonumber
    participant Menu as MenuService
    participant Engine as GvsTemplateEngineService
    participant Pipeline as GvsPipelineService
    participant Cache as SysCacheService
    participant Factory as GvsInlineJsElementFactory
    participant Registry as GvsRuntimeRegistryImpl

    Note over Menu, Engine: 1. Template Compilation Phase
    Menu->>Engine: compile({ root, controller })
    Engine->>Pipeline: run(instances, ctx)

    Note over Pipeline: GVP Fulcrum: Identify Strategy
    Pipeline->>Cache: getGvsConfig()
    Cache-->>Pipeline: IGvsShellConfig (inline-js priority)

    loop For each Conditional Group (if/elseif/else)
        Pipeline->>Pipeline: Generate unique groupId
        
        loop For each Directive in Group
            Pipeline->>Factory: create(instance, groupId)
            create participant InlineEl as GvsInlineJsElement
            Factory->>InlineEl: new(node, expression, groupId)
            Note right of InlineEl: Node replaced by Comment Anchor
            Factory-->>Pipeline: materializedElement
            
            Pipeline->>Registry: register(groupId, materializedElement)
        end
    end

    Note over Registry, InlineEl: 2. Runtime Reconciliation Phase
    Note right of Menu: Triggered by setMode() or onDomStable
    Menu->>Registry: reconcileAll(runtimeCtx)

    loop For each GroupId in Map
        Registry->>Registry: Find first branch where evaluate() is true
        Registry->>InlineEl: evaluate(ctx.state)
        
        alt is Match (First True)
            Registry->>InlineEl: mount()
        else is Not Match
            Registry->>InlineEl: unmount()
        end
    end

```

### Key Architectural Updates in this Diagram:

1. **Group Identification (Step 7):** The Pipeline now performs a logical grouping. This is crucial for the **"Fulcrum"** because it ensures that `*gvsIf` and `*gvsElseIf` are treated as a single logical unit with one shared `groupId`.
2. **The Anchor Swap (Step 11):** It visually clarifies that the `InlineJsElement` constructor handles the "DOM extraction"—removing the real element and leaving a comment anchor behind.
3. **The Registry "First-True" Logic (Step 17):** It explicitly shows the mutual exclusivity logic. The Registry iterates through branches until it finds a match, then ensures all others are unmounted.
4. **State Mapping (Step 18):** It confirms that `evaluate()` uses `ctx.state` (the controller we mapped earlier) to run the logic.

---

### Ready to implement the Pipeline logic?

The next logical step is to refine the **`GvsPipelineService.run()`** and its grouping logic to support this flow. This will involve the "Sibling Scan" to ensure directives like `*gvsElseIf` find their parent `*gvsIf`.

Would you like me to provide the **`GvsPipelineService`** implementation for this grouping and registration logic?

---

This is a strategic decision. To prepare the system for future AI integration and automation, the "source of truth" must reside in the interaction between the **Logical Element (OOP Object)** and the **Runtime Registry**.

The diagram below represents the complete "Fulcrum" architecture, incorporating the **Scoped Registry** for isolation, the **Grouping Logic** for mutual exclusivity, and the **Unified Context** for data flow.

### GVS Strategic Architecture: From Compilation to Reconciliation

```mermaid
sequenceDiagram
    autonumber
    participant Menu as MenuService
    participant Engine as GvsTemplateEngineService
    participant Pipeline as GvsPipelineService
    participant Cache as SysCacheService
    participant Factory as GvsInlineJsElementFactory
    participant Registry as GvsRuntimeRegistryImpl (Scoped)
    participant InlineEl as GvsInlineJsElement (Materialized)

    Note over Menu, Engine: PHASE 1: Scoped Compilation & Materialization
    Menu->>Engine: compile(ctx)
    Note right of Engine: ctx.runtimes = new Registry()
    
    Engine->>Pipeline: run(instances, ctx)
    Pipeline->>Cache: resolveStrategy(CONDITIONAL)
    Cache-->>Pipeline: inline-js (Priority 1)

    loop For each Conditional Cluster (Sibling Scan)
        Pipeline->>Pipeline: Generate unique groupId
        
        loop For each Branch (*gvsIf, *gvsElseIf, *gvsDefault)
            Pipeline->>Factory: create(instance, groupId)
            Factory->>InlineEl: new(node, expression, groupId)
            Note right of InlineEl: Swap Node for Comment Anchor
            Factory-->>Pipeline: materializedElement (OOP)
            
            Pipeline->>Registry: register(groupId, materializedElement)
        end
    end

    Note over Menu, Registry: PHASE 2: Triggered Runtime Reconciliation
    Note right of Menu: e.g., setMode('prod') called on controller
    
    Menu->>Engine: reconcile(ctx)
    Engine->>Pipeline: createRuntimeContext(ctx, strategy)
    Pipeline-->>Engine: runtimeCtx (state = controller)
    
    Engine->>Registry: reconcileAll(runtimeCtx)

    loop For each GroupId in Map
        Registry->>Registry: Identify first branch where evaluate(state) == true
        
        Registry->>InlineEl: evaluate(runtimeCtx.state)
        
        alt is Target Branch
            Registry->>InlineEl: mount(runtimeCtx)
        else is Inactive Branch
            Registry->>InlineEl: unmount()
        end
    end

```

### Current Architectural Status & AI-Readiness

1. **Contextual Isolation (Step 2):** By using a Scoped Registry rather than a singleton, the system can handle multiple independent modules on one page. An AI agent scanning this would see distinct "Logical Scopes," making automated testing and state-prediction much easier.
2. **The Sibling Scan (Step 6):** The Pipeline now treats `*gvsIf` clusters as a single transaction. This prevents "Logical Drift" where an `else` branch might render alongside an `if` branch.
3. **The State-to-Context Bridge (Step 15):** We have cleanly mapped the **Controller** to the **Runtime State**. This is the key for automation; to simulate the UI, an automation script only needs to mutate the `state` object and trigger `reconcileAll()`.
4. **OOP Materialization (Step 10):** We have moved from manipulating raw HTML strings to managing a collection of `IGvsMaterializedElement` objects. This allows us to add metadata to these objects (like AI-friendly tags or tracking IDs) without polluting the actual DOM.

### Document Review: Verification of "Where we are"

* **Resolved:** Property errors on `mount()` are fixed by the `createRuntimeContext` bridge.
* **Resolved:** The `conditionals` Set vs. Group Map mismatch is handled by the dynamic getter in the Registry.
* **Resolved:** Multiple independent sets are supported via the Scoped Registry in `GvsTemplateContext`.

**Is this diagram finalized to your satisfaction as our current "Source of Truth"?** If so, we are ready to proceed with the implementation of the **`GvsTemplateEngineService.reconcile()`** method and the final wiring to the **`MenuService`**.

---

This test page is the perfect "living laboratory" for the architecture we've built. It highlights a critical bridge: the transition from **re-compiling** to **reconciling**.

As per your note that the developer should not be aware of GVS mechanics, the developer simply manipulates `this.mode` and expects the UI to follow. In your current `setMode` implementation, you are manually calling `compile()`. Our goal is to ensure that once the system is fully tied up, `compile()` happens once, and `reconcile()` handles the state changes.

### 1. Analysis of the Test Page vs. Our Architecture

The `ctlGvsDocIfElse` controller currently performs what we call a "Hard Reset" in `setMode`. Because we have now implemented **Materialized Elements** and a **Scoped Registry**, we can shift this demo toward the final intended pattern.

| Current Demo Action (`setMode`) | Proposed GVS Pattern | Benefit |
| --- | --- | --- |
| `this.mode = mode` | `this.mode = mode` | Same developer experience. |
| Calls `compile()` (re-scans DOM) | Calls `reconcile()` (loops registry) | No DOM scanning; much lighter. |
| Re-extracts HTML from template | Uses cached `InlineJsElements` | Preserves state of other elements. |

---

### 2. Implementation: GvsTemplateEngineService.reconcile()

This method is the "Logic Heartbeat" that the `setMode` action should eventually call. It doesn't look for new `*gvs` attributes; it simply asks the registry to look at the current state of the controller.

```ts
// src/CdShell/sys/cd-guig/services/gvs-template-engine.service.ts

export class GvsTemplateEngineService {
  /**
   * RECONCILE: The optimized path for state changes.
   * Developer Code -> State Change -> Reconcile -> UI Update.
   */
  static reconcile(ctx: GvsTemplateContext): void {
    const registry = ctx.runtimes;

    if (!registry) {
      console.warn("[GVS][Engine] Reconcile skipped: No registry found. Did you call compile() first?");
      return;
    }

    // 1. Prepare the Runtime Context (The data bundle for the logic)
    const runtimeCtx: GvsRuntimeContext = {
      state: ctx.controller as Record<string, unknown>,
      runtimes: registry,
      config: { useInlineJs: true }, // Determined during compile stage
      blocks: new Map(),
      switches: new WeakMap()
    };

    console.debug("[GVS][Engine] Triggering reconciliation for state:", runtimeCtx.state);

    // 2. Delegate to the Scoped Registry
    // This will iterate through our InlineJsElements and toggle mount/unmount
    registry.reconcileAll(runtimeCtx);
  }
}

```

---

### 3. The "Developer Experience" (No Mechanics Awareness)

To honor your requirement that the developer code should not be aware of GVS mechanics, the interaction in the controller should eventually look like this:

```js
setMode(mode) {
    this.mode = mode; // 1. Mutate state
    
    // 2. Mechanics are hidden. The developer just calls 'reconcile' 
    // or eventually, a Proxy/Binder will do it automatically.
    const root = document.getElementById("cd-main-content");
    window.GvsTemplateEngineService.reconcile({
        root,
        controller: this,
        runtimes: this.__gvsRegistry // Managed by the system
    });
}

```

### 4. Why this works for Illustration 1

When `setMode('prod')` is called:

1. The `GvsRuntimeRegistry` iterates through the group we created in the `Pipeline`.
2. The **First Element** (`*gvsIf="mode === 'dev'"`) runs its `evaluate(state)`. It returns `false`. It calls `unmount()`.
3. The **Second Element** (`*gvsElseIf="mode === 'prod'"`) runs its `evaluate(state)`. It returns `true`.
4. The Registry calls `mount()` on the second element and **stops looking** for further matches in that group (handling the `ElseIf/Default` logic).

---

### 5. Final Full Sequence Diagram (The Integrated Test State)

This diagram shows how the `MenuService` and the `Controller` (Test Page) interact with the GVS services we've built.

```mermaid
sequenceDiagram
    autonumber
    participant Menu as MenuService
    participant Ctl as GvsDocIfElse.Controller
    participant Engine as GvsTemplateEngineService
    participant Registry as GvsRuntimeRegistry (Scoped)
    participant InlineEl as GvsInlineJsElement

    Note over Menu, Engine: 1. INITIAL LOAD (MenuService)
    Menu->>Engine: compile(ctx)
    Engine->>Registry: register(InlineJsElements)
    Engine->>Engine: reconcile(ctx)
    Registry->>InlineEl: mount() [Initial State: dev]

    Note over Ctl, Registry: 2. INTERACTION (setMode('prod'))
    Ctl->>Ctl: this.mode = 'prod'
    Ctl->>Engine: reconcile(ctx)
    Engine->>Registry: reconcileAll(runtimeCtx)
    
    Note over Registry, InlineEl: Mutual Exclusivity Check
    Registry->>InlineEl (If): evaluate() -> false
    InlineEl (If)->>InlineEl (If): unmount()
    
    Registry->>InlineEl (ElseIf): evaluate() -> true
    InlineEl (ElseIf)->>InlineEl (ElseIf): mount()

```

### 📋 Status Check for "Critique" Readiness

We have now:

1. Implemented the **Structural Directive Logic** (If/ElseIf/Default).
2. Ensured **Isolation** via Scoped Registries.
3. Mapped **Controller State** to Runtime Context.
4. Implemented the **Reconciliation Heartbeat**.

**Are you ready to perform the "Critique" of this OOP implementation against the intended Illustration 1 behavior?** Or should we verify the `GvsPipelineService` strategy resolution (the JSON config part) one last time?

