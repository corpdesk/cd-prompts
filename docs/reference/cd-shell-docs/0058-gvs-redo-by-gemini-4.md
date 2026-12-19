Based on the provided architectural documents and the successful implementation of the **Gemini Visual System (GVS)**, here is the conclusive documentation. This version integrates the **Generic View Protocol (GVP)** foundations with the high-level **GVS** logic developed through the three process phases.

---

# GVS — Guig View Syntax

**Developer Guide (v1.0 – Conclusive Framework Specification)**

## 1. Abstract: The GVS/GVP Relationship

**GVS** is the concrete implementation of the **Generic View Protocol (GVP)**. While GVP defines the abstract intent and the "Handshake" between state and environment, GVS provides the runtime engine that parses, materializes, and reconciles these views without a framework toolchain.

---

## 2. Process Phases

The GVS lifecycle is divided into three distinct operational phases that transition a view from static script to a live, reactive interface.

### PHASE 1: System Boot (Foundation)

Before page interaction, the system establishes the infrastructure required for the "Handshake".

1. **Main.run()**: Initial system entry.
2. **SysCacheService**: Loads environmental metadata (tenant policies, active UI system ID).
3. **GvsService & Directive Registry**: Registers known directives (e.g., `*gvsIf`, `*gvsFor`).
4. **MenuService**: Prepares resource loading for the default landing page.

### PHASE 2: Materialization (Page Load)

When a user navigates via the menu, GVS performs a one-time "up-conversion" of raw HTML into managed logical elements.

1. **Compilation Trigger**: `MenuService.loadResource()` invokes `GvsService.compile(ctx)`.
2. **Scoped Registry Initialization**: GVS creates a registry and "tags" the Controller using a `WeakMap` to avoid memory leaks while maintaining a direct link for future reconciliation.
3. **DOM Scanning**: `GvsScanner` traverses the DOM to find directive instances.
4. **Sibling Pipeline**: `GvsPipeline` groups related directives (e.g., an `if/else` chain) and assigns a shared `groupId`.
5. **Factory Context Handshake**: The `GvsInlineJsElementFactory` receives a `GvsElementFactoryContext` containing the directive metadata and anchor.
6. **The Detachment (Anchor Replacement)**: The `GvsInlineJsElement` constructor creates a **DOM Anchor** (comment node) and replaces the original HTML. The original template is now held "in-memory," safe from external DOM interference.
7. **Initial Reconcile**: The engine evaluates the starting state (e.g., `mode: 'dev'`) and inserts the matching element back into the DOM via `.mount()`.

#### Sequence: Materialization (Phase 2)

```mermaid
sequenceDiagram
    participant M as MenuService
    participant S as GvsService
    participant P as GvsPipeline
    participant F as GvsFactory
    participant E as GvsInlineJsElement
    participant D as DOM

    M->>S: compile(ctx)
    S->>S: Create & Link Scoped Registry to Controller
    S->>P: run(instances)
    loop For Each Directive Instance
        P->>F: createElement(factoryCtx)
        F->>E: new GvsInlineJsElement()
        E->>D: createComment (Anchor)
        E->>D: replaceChild(Anchor, OriginalHTML)
        E-->>F: materializedElement
        F-->>P: materializedElement
    end
    P->>S: Registration Complete
    S->>S: Initial reconcile()

```

### PHASE 3: Reconciliation (Switch Condition)

Once materialized, GVS reacts to state changes without re-scanning the DOM, fulfilling the **Dynamic Mutation Protocol**.

1. **State Mutation**: An event (e.g., button click) invokes a controller method that changes state (e.g., `this.mode = 'prod'`).
2. **Reconcile Call**: The controller triggers `GvsTemplateEngineService.reconcile()`.
3. **Registry Recovery**: The engine identifies the `WeakMap` registry linked to the specific controller instance.
4. **Two-Pass Evaluation Loop**:
* **Pass 1**: Evaluates standard conditional branches (`*gvsIf`, `*gvsElseIf`).
* **Pass 2**: If no match is found in Pass 1, the `*gvsDefault` (fallback) element is selected.


5. **DOM Sync**:
* **Old Branch**: Calls `.unmount()` to remove its div from the DOM.
* **New Branch**: Calls `.mount()` to insert its div relative to the Anchor.



#### Sequence: Reconciliation (Phase 3)

```mermaid
sequenceDiagram
    participant C as Controller
    participant E as GvsEngine
    participant R as GvsRegistry
    participant EL as GvsInlineJsElement
    participant D as DOM

    C->>C: setMode('prod')
    C->>E: reconcile(ctx)
    E->>R: evaluateAll(state)
    loop For Each Managed Element Group
        R->>EL: evaluate(state)
        alt result is true AND matchedBefore is false
            EL->>D: mount() (Insert after Anchor)
        else
            EL->>D: unmount() (Remove from DOM)
        end
    end

```

---

## 3. Role of Key Infrastructure Classes

| Class | Responsibility |
| --- | --- |
| **GvsService** | Entry point and orchestrator. Manages the lifecycle and links the Scoped Registry to the Controller. |
| **GvsPipelineService** | The **"Fulcrum."** Performs the sibling scan to group `if/else` chains into a single logical state. |
| **GvsRuntimeRegistryImpl** | The **"Brain."** Uses a Two-Pass loop to manage element exclusivity during reconciliation. |
| **GvsInlineJsElement** | The **"Worker."** Holds the "In-Memory" fragment and DOM Anchor. Executes physical `.mount()` and `.unmount()`. |
| **GvsElementFactoryContext** | The **"Handshake Descriptor."** Provides factories with the context (directive, anchor, compile settings) needed to create elements. |

---

## 4. Architectural Safeguards

* **Logic Isolation**: Controllers interact only with `this.form.value` or state variables; they remain agnostic of whether they are rendered in Bootstrap or a future system.
* **Late-Bound Security**: During reconciliation, the engine can intercept the `mount()` process to enforce tenant-level "Read-Only" policies derived from `SysCacheService`.
* **Memory Hygiene**: The use of `WeakMap` for registries ensures that when a controller is garbage collected, all associated GVS managed elements are automatically purged from memory.

**This framework is now conclusive for GVS implementation.** Would you like me to generate a checklist for verifying new directives against this Three-Phase lifecycle?