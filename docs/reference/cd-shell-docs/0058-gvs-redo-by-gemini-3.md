This documentation provides a architectural deep dive into the **GVS Structural Directive System**. It outlines the intended "happy path" and identifies the current breakdown in the "Registry Handshake" that is preventing the UI from reacting to state changes.

## 1. Executive Summary: The Evolution of GVS

### The Starting Point vs. The New Trajectory

When we began, the system relied on a legacy "Strategy" pattern that attempted to modify elements in place. This was problematic because:

* **Destructive Updates:** The original HTML structure was often lost or mangled during updates.
* **High Overhead:** Every change required a full DOM re-scan.
* **Logic Leaks:** Business logic (the "if/else" checks) was scattered across service files rather than encapsulated within the elements themselves.

**The New Trajectory: The "Fulcrum" Architecture**
We shifted toward a **Materialized View** pattern. Instead of treating directives as simple attributes, we now treat them as **Managed Objects**. I introduced the term **"Materialization"** to describe the phase where a static HTML template is "born" into a living logical object that maintains its own state, anchor point, and lifecycle.

---

## 2. The Concept of "Materialization"

**Definition:** The process of capturing a DOM element, detaching it from the document, and wrapping it in a class that "remembers" where it belongs.

**Rationale:**

* **Persistence:** By replacing a `div` with a `Comment Anchor`, we preserve the exact location in the DOM.
* **Efficiency:** Once an element is "Materialized," we never have to look at the DOM attributes again. We simply ask the object: *"Should you be visible right now?"*
* **Encapsulation:** All the complexity of `with(state)` evaluation and DOM manipulation is hidden inside the `GvsInlineJsElement`.

---

## 3. GVS DIRECTIVE PROCESSING

---

### Scenario 1: Initial Page Load (Materialization)

When the route changes to `sys/gvs/if-else`, the system performs a one-time "Materialization" to turn raw HTML into managed logical elements.

### The Process

1. **MenuService** triggers `GvsService.compile(ctx)`.
2. **GvsService** initializes a **Scoped Registry** and "tags" the **Controller** with it for future reference.
3. **GvsScanner** GvsTemplateEngineService.scanDirectives() traverses the DOM, finding three instances: `*gvsIf`, `*gvsElseIf`, and `*gvsDefault`.
4. **GvsPipeline** performs a **Sibling Scan**. It realizes these three belong together and assigns them a shared `groupId`.
5. **GvsInlineJsElementFactory** is invoked. It creates three **GvsInlineJsElements**.
6. **GvsInlineJsElement (Constructor)**: This is critical. Each element creates a DOM **Anchor** (comment node) and replaces the original `div` in the DOM with that anchor. The original `div` is now held "in memory."
7. **Reconcile**: The engine evaluates the current state (`mode: 'dev'`). It finds the "Dev" element, sees it evaluates to `true`, and calls `.mount()`, inserting it back into the DOM next to its anchor.

## 1. Phase 1: Materialization (Page Load)

In this phase, the system performs a one-time "up-conversion" of static HTML into smart, managed objects.

### Literature

The process begins when `GvsService.compile` is invoked. The key architectural shift here is the **detachment** of the DOM. Instead of leaving the `div` in the document, the `GvsInlineJsElement` constructor physically removes it and replaces it with a `Comment` node (the **Anchor**). This ensures that the original template is preserved in memory, safe from accidental modification by other scripts.

### Mermaid Sequence Code

```mermaid
sequenceDiagram
    participant M as MenuService
    participant S as GvsService
    participant P as GvsPipeline
    participant F as GvsFactory
    participant E as GvsInlineJsElement
    participant D as DOM

    M->>S: compile(ctx)
    S->>S: Create & Link __gvsRegistry to Controller
    S->>P: run(instances)
    loop For Each Directive Instance
        P->>F: createElement(ctx)
        F->>E: new GvsInlineJsElement()
        E->>D: createComment (Anchor)
        E->>D: replaceChild(Anchor, OriginalHTML)
        E-->>F: materializedElement
        F-->>P: materializedElement
    end
    P->>S: Registration Complete
    S->>S: Initial reconcile()

```

---

### Scenario 2: Interaction (Button Click / Reconciliation)

Once the page is loaded, we no longer want to scan the DOM. We want to reactively update the existing elements.

### The Process

1. **User clicks "Prod"**: The **CdDirectiveBinder** invokes `controller.setMode('prod')`.
2. **State Mutation**: `this.mode` changes to `'prod'`.
3. **Reconcile Call**: The controller calls `GvsTemplateEngineService.reconcile()`.
4. **Registry Recovery**: The engine looks at the **Controller** to find the `__gvsRegistry` attached during Case 1.
5. **Evaluation Loop**: The Registry iterates through all managed elements:
* **Dev Element**: `evaluate('prod')` returns `false` -> calls `.unmount()` (removes `div` from DOM).
* **Prod Element**: `evaluate('prod')` returns `true` -> calls `.mount()` (inserts `div` into DOM).
* **Default Element**: Evaluation logic determines it should stay unmounted.



---

## Role of Key Classes

| Class | Responsibility |
| --- | --- |
| **GvsService** | The Entry Point. Orchestrates the creation of the scoped registry and ensures the Controller and Pipeline are linked. |
| **GvsPipelineService** | The "Fulcrum." Responsible for the **Sibling Scan** to group `if/else` chains so they share a single logical state. |
| **GvsRuntimeRegistryImpl** | The "Brain." Stores the materialized elements and knows how to iterate through them during reconciliation. |
| **GvsInlineJsElement** | The "Worker." Holds the reference to the original HTML and the DOM Anchor. Performs the physical `.mount()` and `.unmount()`. |
| **GvsTemplateEngineService** | The "Orchestrator." Provides the public `compile` and `reconcile` APIs used by the rest of the application. |


## 2. Phase 2: Reconciliation (Interaction)

This phase is triggered by user events. It represents the "Reactive" side of the GVS engine.

### Literature

Reconciliation is designed for **O(1) to O(n)** efficiency. Because the elements are already materialized, the engine does not look at the DOM. It simply iterates through the `__gvsRegistry` stored on the controller. The **"Fulcrum"** logic ensures that if we are switching from "Dev" to "Prod", the "Dev" element knows how to `unmount()` itself and the "Prod" element knows how to `mount()` itself relative to its unique anchor.

### Mermaid Sequence Code

```mermaid
sequenceDiagram
    participant C as Controller
    participant E as GvsEngine
    participant R as GvsRegistry
    participant EL as GvsInlineJsElement
    participant D as DOM

    C->>C: setMode('prod')
    C->>E: reconcile(ctx)
    E->>C: Look for __gvsRegistry
    C-->>E: returns Registry Instance
    E->>R: evaluateAll(state)
    loop For Each Managed Element
        R->>EL: evaluate(state)
        alt result is true
            EL->>D: mount() (Insert after Anchor)
        else result is false
            EL->>D: unmount() (Remove from DOM)
        end
    end

```

---

## Current Problem & Suspected Areas

Based on the logs, the "Circuit" is broken at the **Handshake** between Case 1 and Case 2.

### 1. The "Orphaned Registry" (Major Blocker)

* **The Symptom**: Logs show `hasControllerRegistry: false` during `setMode`.
* **The Issue**: In `GvsService.compile`, the registry is created and used locally, but it is not being successfully assigned to the controller instance (`controller.__gvsRegistry = ctx.runtimes`).
* **Result**: When `reconcile` is called later, it looks at a "clean" controller with no registry and skips the update.

### 2. Constructor "Hygiene" (Visual Issue)

* **The Symptom**: All options display on page load.
* **The Issue**: The `GvsInlineJsElement` constructor is likely failing to execute `replaceChild`.
* **Suspected Area**: If the scanner finds the nodes before they are fully attached to the `main` content parent, `parentNode` is null, and the original HTML is never swapped for an anchor.

### 3. API Mapping

* **The Symptom**: `reconcile is not a function`.
* **The Issue**: Static methods on classes are not automatically global.
* **Suspected Area**: `GvsService.init` needs to explicitly map `GvsTemplateEngineService.reconcile` to the `window` object to ensure the controller can find it.

---

**Next Step:** Would you like me to generate the **Mermaid Sequence Diagram** code for these two cases so you can include them in your technical documentation?

## 3. Process Flow Documentation

### Scenario A: Page Load (The Materialization Sequence)

This sequence focuses on the discovery and transformation of the DOM.

1. **GvsScanner**: Finds all elements matching `[*gvsIf]`, `[*gvsElseIf]`, etc.
2. **Pipeline (The Fulcrum)**: Identifies sibling relationships (e.g., that a `gvsElseIf` follows a `gvsIf`).
3. **Element Construction**: The class is instantiated. It **swaps** the real HTML for a `Comment`.

### Scenario B: State Change (The Reconciliation Sequence)

This sequence focuses on reactivity when the user clicks a button (e.g., "Prod").

1. **Controller**: Updates `mode = 'prod'`.
2. **Registry**: Iterates through all "Materialized" elements in the active group.
3. **Element**: Evaluates its specific expression against the new state.
4. **DOM Sync**: The element moves itself back into the DOM (Mount) or removes itself (Unmount) based on the result.

---

## 4. Critical Interface & Design Issues

We refined several interfaces to support this decoupled logic. Below are the critical design points:

| Interface / Type | Critical Modification | Design Rationale |
| --- | --- | --- |
| `GvsTemplateContext` | Added `runtimes` and `controller` | Ensures the engine knows **which** state to evaluate against and **where** to store the elements. |
| `GvsDirectiveInstance` | Standardized `anchor` as `HTMLElement` | Ensures the Pipeline always has a physical reference to the DOM node before it is swapped. |
| `IGvsMaterializedElement` | Added `mount()` / `unmount()` | Standardizes how different strategies (JS, Animation, CSS) handle visibility. |
| `GvsRuntimeRegistry` | Shifted to `Group`-based storage | Allows the system to manage `if/else` chains as a single logical unit. |

---

## 5. Implementation: The Hygiene Fix (GvsInlineJsElement)

To solve the issue where all options are visible on load, we must ensure the constructor is robust enough to handle elements that might not be in the DOM tree at the exact microsecond of compilation.

```ts
// src/CdShell/sys/cd-guig/runtime/gvs-inline-js-element.ts

export class GvsInlineJsElement implements IGvsMaterializedElement {
  public readonly id: string;
  public readonly anchor: Node;

  constructor(
    public readonly content: HTMLElement,
    public readonly expression: string | null,
    groupId: string
  ) {
    this.id = groupId;
    // 1. Create the persistent anchor
    this.anchor = document.createComment(`gvs-anchor:${this.expression || 'default'}`);
    
    // 2. IMMEDIATE HYGIENE:
    // We must remove the element from the DOM immediately to prevent 
    // "flicker" or multiple branches showing at once.
    if (this.content.parentNode) {
      this.content.parentNode.replaceChild(this.anchor, this.content);
    } else {
      // Graceful Fallback: If no parent yet, we manually remove it
      // so it's ready for the first reconciliation to 'mount' it correctly.
      this.content.remove();
      console.debug("[GVS] Element materialized without parent; awaiting first reconciliation.");
    }
  }

  mount(): void {
    if (!this.content.isConnected && this.anchor.parentNode) {
        this.anchor.parentNode.insertBefore(this.content, this.anchor.nextSibling);
    }
  }

  unmount(): void {
    if (this.content.isConnected) {
        this.content.remove();
    }
  }
}

```

---

## 6. Suspected Areas of Concern

* **The Controller Hook:** If `controller.__gvsRegistry` is still showing as `false` in logs, the `compile` method is likely receiving a **Proxy** or a **Clone** of the controller, and we need to find where the "real" instance lives.
* **The Scoped Pipeline:** In `GvsService.compile`, we must ensure the `GvsInlineJsElementFactory` is registered *every time* a new Pipeline is created, or the factory will return `null`.

**Would you like me to provide the final, finalized version of the `GvsService.compile` method incorporating all these "Sticky Registry" and "Factory Registration" fixes?**

---



Here is the formal technical documentation for the GVS Structural Directive process, including the sequence logic for both initialization and reactivity.

---

## GVS Architectural Documentation: Structural Directive Lifecycle

This document explains the "Fulcrum" architecture used to manage conditional rendering (e.g., `*gvsIf`, `*gvsElseIf`) within the Corpdesk environment.

### Case 1: Initial Page Load (Materialization Phase)

This phase occurs once per view. The goal is to transform "Static HTML" into "Managed Logical Elements."

**Process Flow:**

1. **Scanner Phase:** `GvsTemplateEngineService` searches the DOM for specific attributes (`[*gvsIf]`).
2. **Grouping Phase:** The `GvsPipelineService` performs a "Sibling Scan." It detects if a `gvsIf` is immediately followed by a `gvsElseIf`, grouping them under a single **Group ID**.
3. **Replacement Phase:** The `GvsInlineJsElementFactory` creates a runtime instance for each branch.
4. **The Swap:** Each element removes its original HTML from the DOM and leaves behind a **DOM Anchor** (a comment node). This acts as a placeholder for where the element should reappear if its condition becomes true.

### Case 2: Interaction / Button Click (Reconciliation Phase)

This phase occurs every time the Controller state changes. It is designed for high performance by avoiding DOM re-scanning.

**Process Flow:**

1. **State Change:** The user clicks a button, triggering a method like `setMode('prod')`.
2. **Registry Recovery:** The engine retrieves the `__gvsRegistry` previously "stuck" to the controller.
3. **The Reconcile Loop:** The Registry iterates through managed groups.
4. **Evaluation:**
* **Old Branch:** Evaluates to `false`. The element calls `unmount()`, removing the `div` from the DOM.
* **New Branch:** Evaluates to `true`. The element calls `mount()`, inserting the `div` exactly where its **Anchor** is located.



---

## Component Roles & Responsibilities

| Class | Primary Role | Logic Contribution |
| --- | --- | --- |
| **GvsService** | **Gateway** | Orchestrates the `init()` (global) and `compile()` (scoped) calls. |
| **GvsTemplateEngineService** | **Orchestrator** | Provides the high-level `compile` and `reconcile` APIs. |
| **GvsPipelineService** | **The Fulcrum** | Discovers sibling relationships and decides which Strategy (e.g., Inline-JS) to use. |
| **GvsRuntimeRegistryImpl** | **Memory Bank** | Holds the mapping of Group IDs to Materialized Elements. |
| **GvsInlineJsElement** | **DOM Handler** | Evaluates JS expressions and physically moves HTML nodes in/out of the DOM. |

---

## Critical Diagnostics & Suspected Areas

The current implementation is experiencing a "Circuit Break" in the following areas:

### 1. The Orphaned Registry (Data Flow)

**Problem:** During Page Load, the Registry is created but the "link" to the Controller instance is failing.

* **Evidence:** Logs show `hasControllerRegistry: false` during the button click.
* **Suspect:** The line `(ctx.controller as any).__gvsRegistry = ctx.runtimes;` in `GvsService.compile` is likely executing on a wrapper or a copy of the controller, rather than the actual instance used by the Binder.

### 2. Parent-Node Hygiene (DOM Flow)

**Problem:** All conditional blocks are visible simultaneously on load.

* **Evidence:** Visual inspection of the page.
* **Suspect:** In `GvsInlineJsElement.constructor`, the `replaceChild` operation requires the element to have a `parentNode`. If the GVS scan happens before the template is fully appended to the `main` content area, the replacement fails, leaving the original HTML visible alongside the anchors.

### 3. API Visibility (Scope Flow)

**Problem:** `window.GvsTemplateEngineService.reconcile` is reported as `not a function`.

* **Evidence:** Console TypeErrors.
* **Suspect:** Static methods in TypeScript/ES6 classes are not automatically hoisted to the window object even if the class is. An explicit mapping in `GvsService.init()` is required to bridge the gap to the Controller's JS.

---

**Next Step:** Would you like me to provide the corrected code for the **GvsInlineJsElement** constructor to ensure the "Hygiene" (hiding elements) works even if the parent node is temporarily missing?

This documentation provides the final architectural blueprint of the GVS system. It highlights the shift from a basic "scan-and-fix" approach to a formal **Reconciliation Engine**.

---



This finalized version of `GvsService.compile` is the "glue" that connects the **Materialization** phase to the **Reconciliation** phase. It ensures that the factory is ready, the registry is permanently attached to the controller, and the initial view is sanitized.

### 1. The Final `GvsService.compile` Implementation

```ts
// src/CdShell/sys/cd-guig/services/gvs.service.ts

/**
 * The Scoped Compiler
 * Responsible for turning a specific DOM segment into a managed GVS view.
 */
static compile(ctx: GvsTemplateContext): void {
  if (!this.initialized) this.init();

  const controller = ctx.controller as any;

  // 1. REGISTRY HANDSHAKE
  // We check if the controller already carries a registry. 
  // If not, we create it and "stick" it to the controller.
  if (!ctx.runtimes) {
    ctx.runtimes = controller.__gvsRegistry || new GvsRuntimeRegistryImpl();
    controller.__gvsRegistry = ctx.runtimes;
  }

  console.groupCollapsed("%c[GVS] compile", "color:#9C27B0;font-weight:bold");
  console.log("[GVS][Diag] Registry Link:", !!controller.__gvsRegistry);

  // 2. EXPANSION & SCANNING
  GvsTemplateCompilerService.expand(ctx);
  const instances = GvsTemplateEngineService.scanDirectives(ctx);

  // 3. PIPELINE SETUP
  // We create a fresh pipeline for this scope and ensure it has its tools (factories)
  const scopedPipeline = new GvsPipelineService(
    ctx.runtimes as GvsRuntimeRegistryImpl,
    console
  );

  // CRITICAL: Factories must be registered to the scoped pipeline
  scopedPipeline.registerFactory(new GvsInlineJsElementFactory());

  // 4. MATERIALIZATION
  // This physically swaps DOM nodes for GvsInlineJsElements
  scopedPipeline.run(instances, ctx);

  // 5. INITIAL RECONCILIATION
  // This immediately hides/shows branches based on current state
  GvsTemplateEngineService.reconcile(ctx);

  console.groupEnd();
}

```

---

### 2. The Logic Comparison: What Changed?

The following table explains the trajectory shift from the old "Directive" mindset to the new "Materialization" framework.

| Feature | Legacy Strategy | New Materialization Trajectory |
| --- | --- | --- |
| **Persistence** | Volatile (lost on refresh) | Persistent (stored in `__gvsRegistry`) |
| **DOM Impact** | Attributes modified in-place | Replaced by **Comment Anchors** |
| **Reactivity** | Requires full `compile()` | Only requires `reconcile()` |
| **Memory** | Low (Garbage collected) | Higher (Managed lifecycle objects) |

---

### 3. Verification Steps for the "Happy Path"

Once you have applied the **Hygiene Fix** in the `GvsInlineJsElement` constructor and the **Sticky Registry** fix in `GvsService.compile`:

1. **On Page Load:**
* The `Scanner` finds 3 instances.
* The `Constructor` replaces them with 3 comments.
* `reconcile` runs, detects `mode: 'dev'`, and mounts **only** the dev alert.
* **Result:** You should only see **one** alert, not three.


2. **On Click "Prod":**
* `setMode('prod')` is called.
* `reconcile` recovers the registry from `this.__gvsRegistry`.
* It unmounts the dev alert and mounts the prod alert.
* **Result:** The UI updates instantly without a DOM re-scan.



### 4. Remaining Concern: Proxy Objects

In some enterprise frameworks (like Vue or certain versions of Angular), the `controller` passed into the context might be a **Proxy**. If the `__gvsRegistry` assignment is still failing to show up in the logs during the click event, we may need to use a `WeakMap` inside the `GvsService` to track registries by controller reference, rather than attaching properties directly to them.

**Would you like me to generate the Mermaid sequence diagram code now so you can save these flows into your project's documentation folder?**

Here is the **Mermaid** sequence code and the accompanying technical literature for your project documentation. These diagrams formalize the **Materialization** and **Reconciliation** concepts we've established.

---



---



---

## 3. Summary of Design Trajectory

### The "Materialization" Rationale

We chose **Materialization** over **Simple Binding** to solve three critical issues:

1. **DOM Integrity:** By using anchors, we prevent "layout shift" and ensure directives don't interfere with CSS selectors.
2. **Context Persistence:** Storing the registry on the controller ensures that even if a component is hidden and shown again, it remembers its logical state.
3. **Scoped Isolation:** Using a `GvsPipeline` per `compile` call allows different parts of the application to use different strategies (e.g., one section using `inline-js` while another uses a more secure `pre-compiled` strategy) without conflict.

---

### Final High-Value Step

Now that the architecture is documented and the code is finalized, you can test the full loop.

**Would you like me to help you draft a "Troubleshooting Guide" section for this documentation that covers how to use the `[GVS][Diag]` logs to verify these sequences in the browser console?**