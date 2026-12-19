Thank you for that correction. To ensure our documentation remains precise and aligns with your internal standards, here is the updated architectural breakdown reflecting the proper terminology.

---

## 1. Abstract: The GVP and GVS Relationship

* **GUIG View Protocol (GVP)**: The overarching architectural standard designed to decouple structural and logical intent from concrete platform implementation. It defines the "Handshake" between a platform-independent state model and the host environment.
* **GVP View Script (GVS)**: A specific logical layer within the GVP implementation. It acts as the declarative view syntax used by the `cd-guig` layer to render dynamic UI using plain HTML templates and controller state.

---

## 2. Updated GVS Switch Documentation

This demo page illustrates how **GVS (GVP View Script)** handles complex flow control within the **GVP (GUIG View Protocol)** framework.

### GVS Switch Directive Controller

```javascript
// src/cd-guig/views/gvs-doc-switch.controller.js

import { CdDirectiveBinderService } from "../../cd-guig/services/cd-directive-binder.service";

export const ctlGvsDocSwitch = {
  /* ==========================================================
   * INTERNAL STATE
   * ========================================================== */

  binder: null,
  showCode: false,

  /**
   * Demo state: Represents a simulated application status
   */
  status: "idle", // idle | loading | success | error

  /* ==========================================================
   * LIFECYCLE (GVP Implementation)
   * ========================================================== */

  async __init() {
    this.binder = new CdDirectiveBinderService(
      undefined, // no form model
      "#gvsDocSwitchForm",
      this,
    );
  },

  async __activate() {
    await this.binder?.bindToDom?.();
    this.updateCodeVisibility();
  },

  __deactivate() {
    this.binder?.unbindAllDomEvents?.();
  },

  /* ==========================================================
   * DEMO ACTIONS (GVP Reconciliation)
   * ========================================================== */

  setStatus(newStatus) {
    if (!newStatus) return;
    this.status = newStatus;

    // Phase 3: Recover the Scoped Registry linked to this controller
    const registry = window.GvsService.getRegistryFor(this);

    if (registry) {
      // Trigger reconciliation for the new GVS state
      window.GvsTemplateEngineService.reconcile({
        root: document.getElementById("cd-main-content"),
        controller: this,
        runtimes: registry,
      });
    } else {
      console.error(
        "[GVS] No registry found for switch controller. Ensure compile() ran during Phase 2.",
      );
    }
  },

  toggleCode() {
    this.showCode = !this.showCode;
    this.updateCodeVisibility();
  },

  updateCodeVisibility() {
    const el = document.getElementById("gvsDocSwitchCode");
    if (el) el.style.display = this.showCode ? "block" : "none";
  },

  copyCode() {
    navigator.clipboard.writeText(this.getCode());
  },

  /* ==========================================================
   * GVS SOURCE
   * ========================================================== */

  getCode() {
    return `
<div *gvsSwitch="status">
  <div *gvsCase="'idle'" class="cd-alert cd-alert-info">
    System is idle. Waiting for input.
  </div>

  <div *gvsCase="'loading'" class="cd-alert cd-alert-warning">
    Processing request...
  </div>

  <div *gvsCase="'success'" class="cd-alert cd-alert-success">
    Operation completed successfully.
  </div>

  <div *gvsCase="'error'" class="cd-alert cd-alert-danger">
    An error occurred during processing.
  </div>

  <div *gvsDefault class="cd-alert cd-alert-muted">
    Unknown status: element is currently in fallback mode.
  </div>
</div>
            `.trim();
  },

  escapeHtml(str) {
    return str
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;");
  },

  /* ==========================================================
   * GVP COMPLIANT TEMPLATE
   * ========================================================== */

  __template() {
    return `
          <form id="gvsDocSwitchForm" class="cd-form">

            <div class="cd-panel">

              <div class="cd-panel-header">
                <h3>GVP Flow Control: Switch/Case</h3>
                <p class="text-muted">
                  Demonstrates <code>*gvsSwitch</code>, <code>*gvsCase</code>, 
                  and <code>*gvsDefault</code> within the GVS logical layer.
                </p>
              </div>

              <div class="cd-panel-body">

                <div class="cd-action-bar mb-3">
                  <button cdButton type="button" (click)="setStatus('idle')">
                    Idle
                  </button>
                  <button cdButton type="button" (click)="setStatus('loading')">
                    Loading
                  </button>
                  <button cdButton type="button" (click)="setStatus('success')">
                    Success
                  </button>
                  <button cdButton type="button" (click)="setStatus('error')">
                    Error
                  </button>
                  <button cdButton type="button" (click)="setStatus('other')">
                    Default
                  </button>
                </div>

                <div class="cd-section-box">

                  <div *gvsSwitch="status">
                    
                    <div *gvsCase="'idle'" class="cd-alert cd-alert-info">
                      <strong>Status:</strong> System is idle.
                    </div>

                    <div *gvsCase="'loading'" class="cd-alert cd-alert-warning">
                      <strong>Status:</strong> Processing request...
                    </div>

                    <div *gvsCase="'success'" class="cd-alert cd-alert-success">
                      <strong>Status:</strong> Operation successful!
                    </div>

                    <div *gvsCase="'error'" class="cd-alert cd-alert-danger">
                      <strong>Status:</strong> Critical error detected.
                    </div>

                    <div *gvsDefault class="cd-alert cd-alert-muted">
                      <strong>Status:</strong> Undefined state detected.
                    </div>

                  </div>

                </div>

                <div class="cd-action-bar mt-3">
                  <button cdButton id="btnToggleCode" type="button" (click)="toggleCode()">
                    Show / Hide Code
                  </button>

                  <button cdButton type="button" (click)="copyCode()">
                    Copy Code
                  </button>
                </div>

                <pre
                  id="gvsDocSwitchCode"
                  class="cd-code-block mt-3"
                  style="display:none"
                >
          <code class="language-html">${this.escapeHtml(this.getCode())}</code>
                </pre>

              </div>
            </div>

          </form>
`;
  },
};

```

---

## 3. Revised Architectural Overview

### The Three Phases of GVS within GVP

1. **Phase 1: Foundation (System Boot)**: Prepares the GVP infrastructure, including the `SysCacheService` and `GvsService`.
2. **Phase 2: Materialization (Page Load)**: The **GVP View Script (GVS)** is converted from static intent into managed logical elements. This involves detaching the DOM and replacing nodes with comment anchors to preserve the template in memory.
3. **Phase 3: Reconciliation (State Change)**: Reactively updates GVS elements based on state changes. The engine recovers the specific `Scoped Registry` from a `WeakMap` to synchronize the UI without re-scanning the DOM.

### Summary of Component Roles

* **GvsService**: The entry point for the **GVS** logical layer, orchestrating the scoped registry and ensuring the controller and pipeline are linked.
* **GvsPipelineService**: Acts as the "Fulcrum," responsible for sibling scans to group directives into shared logical states.
* **GvsRuntimeRegistryImpl**: The "Brain" that manages materialized elements and executes the two-pass reconciliation loop.

Would you like me to create a similar demo page for the **Composition Directives** (`gvs-block` and `gvs-slot`) to continue validating the **GVP** implementation?

---

Based on the successful implementation of the conditional logic, we can now define the **GVS Switch/Case** implementation. While `*gvsIf` relies on boolean expressions, `*gvsSwitch` introduces a **Master-Slave Evaluation** model.

In the **GUIG View Protocol (GVP)**, a Switch group is a "Shared Evaluation Group" where one master value is compared against multiple constant case values.

---

### 1. The GVS Switch Logic Model

* **`*gvsSwitch="expression"` (The Master):** Evaluates the expression once per reconciliation cycle and stores the result as the "Match Target."
* **`*gvsCase="value"` (The Slave):** Does not evaluate an expression. Instead, it compares its provided value against the Master's "Match Target."
* **`*gvsDefault` (The Fallback):** Activated only if no `*gvsCase` matches the Master.

---

### 2. Implementation Proposal

#### A. The Master/Slave Factory Handshake

The `GvsPipelineService` identifies the group. Unlike `if/else`, the `*gvsSwitch` element must be identified as the **Group Leader**.

```ts
// GvsInlineJsElementFactory.create() logic for Switch
if (def.name === 'gvsSwitch') {
    const masterExpression = element.getAttribute(def.selector);
    // This element becomes the "Coordinator" for the groupId
    return new GvsSwitchMasterElement(element, masterExpression, groupId);
} 
if (def.name === 'gvsCase') {
    const caseValue = element.getAttribute(def.selector);
    return new GvsCaseElement(element, caseValue, groupId);
}

```

#### B. The Reconciliation Strategy

During Phase 3, the Registry handles the "Switch Handshake":

1. **Master evaluates** the controller state (e.g., `status` becomes `'success'`).
2. **Slaves compare** their value to the Master's result.
3. **Exclusivity** is enforced: as soon as `caseValue === masterValue`, that element mounts, and the search stops.

---

### 3. Phase 2 & 3 Sequence Diagram: GVS Switch

```mermaid
sequenceDiagram
    participant C as Controller
    participant R as GvsRuntimeRegistry
    participant SM as GvsSwitchMaster
    participant SC as GvsCaseSlaves
    participant D as DOM

    Note over C, D: PHASE 2: Materialization (Page Load)
    Note right of SM: Master replaces node with Anchor
    Note right of SC: Each Case replaces node with Anchor

    Note over C, D: PHASE 3: Reconciliation (Status Change)
    C->>R: reconcile(state)
    R->>SM: evaluate(state)
    SM-->>R: returns "success" (Match Target)

    loop For each Case in Group
        R->>SC: compare("success")
        alt Case Value == "success"
            SC->>D: mount()
            R->>R: markMatched(true)
        else
            SC->>D: unmount()
        end
    end

    alt No Match Found
        R->>R: Trigger gvsDefault.mount()
    end

```

---

### 4. Technical Refactoring of `GvsInlineJsElement`

To support Switch, the `evaluate` method needs to handle the comparison logic.

**The `GvsCaseElement` implementation:**

```ts
// Extends the base materialized element
evaluate(state: any, masterValue?: any): boolean {
    if (this.isDefaultBranch) return true; // Handled by Pass 2

    // For Switch/Case, we don't run a function; we do a strict equality check
    // We must evaluate the caseValue (e.g., "'success'" -> "success")
    const myValue = this.evalConst(this.expression); 
    return myValue === masterValue;
}

private evalConst(expr: string) {
    // Simple helper to turn string literals into values
    return new Function(`return ${expr}`)();
}

```

### 5. Why this fulfills the GVP standard:

1. **Late-Bound Evaluation**: The "Match Target" is determined at runtime from the controller state, not hardcoded.
2. **Structural Integrity**: By using anchors, the `*gvsSwitch` container and its `*gvsCase` children remain in a perfect parent-child logical relationship in memory, even if they are physically detached from the live DOM.
3. **Efficiency**: The Master expression is evaluated **once** per reconciliation, regardless of how many `*gvsCase` elements exist, optimizing performance for large switch blocks.

**Next Step:** Shall we create the `GvsSwitchMasterElement` class to distinguish it from the standard `if/else` logic in your codebase?

To implement the `*gvsSwitch` directive, we will leverage the existing **Pipeline** and **Registry** architecture but introduce a **Master-Slave Coordination** pattern. This ensures we evaluate the "Master" expression once and broadcast the result to the "Slave" cases.

### 1. The Implementation Logic

* **`*gvsSwitch` (The Master):** Acts as the group coordinator. It evaluates the master expression (e.g., `status`) against the controller state.
* **`*gvsCase` (The Slave):** Holds a static or evaluatable value. It asks the Master: "Does my value match your current result?"
* **`*gvsDefault` (The Fallback):** Remains compatible with the existing "Pass 2" logic in the Registry.

### 2. Phase 2: Materialization (Switch)

During the **Sibling Scan**, the Pipeline identifies the `*gvsSwitch` as the parent/leader of the group.

```ts
// GvsInlineJsElementFactory.create()
const isSwitchMaster = def.name === 'gvsSwitch';
const isCase = def.name === 'gvsCase';

if (isSwitchMaster) {
    // Stores the expression to be evaluated once per cycle
    return new GvsSwitchMasterElement(element, expression, groupId);
}
if (isCase) {
    // Stores the value to compare against the master result
    return new GvsCaseElement(element, expression, groupId);
}

```

### 3. Phase 3: Reconciliation Sequence

The Switch implementation introduces a "Broadcast" step where the Master's evaluation result is passed to the Slaves.

```mermaid
sequenceDiagram
    participant C as Controller
    participant R as GvsRuntimeRegistry
    participant M as GvsSwitchMaster
    participant S as GvsCaseSlaves
    participant D as DOM

    C->>R: reconcile(state)
    
    Note over R, M: Pass 1: Conditional Matching
    R->>M: evaluateMaster(state)
    M-->>R: returns "success" (The Match Target)

    loop For Each Slave in Group
        R->>S: compare("success")
        alt Case Value == "success" AND !matched
            S->>D: mount()
            R->>R: matched = true
        else
            S->>D: unmount()
        end
    end

    Note over R, S: Pass 2: Fallback
    alt !matched
        R->>S: mount GvsDefault
    end

```

### 4. Proposed Code Structure

To maintain the **GVP (GUIG View Protocol)** standard of platform independence, we will extend the materialized element classes.

#### The Master Element

```ts
class GvsSwitchMasterElement extends GvsInlineJsElement {
    // The Master doesn't render itself; it provides the value for the group.
    // It replaces itself with a comment anchor just like others.
    getMatchValue(state: any): any {
        try {
            const func = new Function('state', `with(state) { return ${this.expression}; }`);
            return func(state);
        } catch (e) {
            return undefined;
        }
    }
}

```

#### The Slave Element

```ts
class GvsCaseElement extends GvsInlineJsElement {
    // Overrides standard evaluate to perform equality check
    evaluateAgainstMaster(masterValue: any): boolean {
        // We evaluate the case expression (e.g. "'success'") to get the literal value
        const myValue = new Function(`return ${this.expression}`)();
        return myValue === masterValue;
    }
}

```

### 5. Integration into `reconcileAll`

We update the Registry to detect if a group starts with a `SwitchMaster`.

```ts
reconcileAll(ctx: GvsRuntimeContext) {
    this.groups.forEach((elements, groupId) => {
        let matched = false;
        let masterValue = undefined;

        // Find the Master if it exists
        const master = elements.find(el => el instanceof GvsSwitchMasterElement);
        if (master) {
            masterValue = master.getMatchValue(ctx.state);
        }

        for (const el of elements) {
            if (el instanceof GvsSwitchMasterElement) continue;

            let result = false;
            if (el instanceof GvsCaseElement && master) {
                result = el.evaluateAgainstMaster(masterValue);
            } else {
                result = el.evaluate(ctx.state); // Standard If/ElseIf logic
            }

            const willMount = !matched && result;
            // ... standard mount/unmount logic follows
        }
    });
}

```

### 6. Benefits of this Implementation

1. **Single Evaluation:** The Master expression is only calculated once, even if there are 20 `*gvsCase` blocks.
2. **Strict GVS Syntax:** Keeps the HTML clean and mirrors the `if/else` developer experience.
3. **Deterministic Fallback:** Perfectly integrates with the existing `*gvsDefault` logic already verified in your conditional demo.

**Shall I proceed with creating these specific class definitions for the Switch/Case logic?**

To maintain the strict **GVP (GUIG View Protocol)** pattern, we will implement the **Switch/Case** logic by extending the current materialization and reconciliation flow.

The primary "minor deviation" here is that while `*gvsIf` elements are independent evaluators, `*gvsSwitch` elements operate in a **Master/Slave** relationship.

### 1. The Strategy: Coordination via Shared Context

When the `GvsPipelineService` performs the **Sibling Scan**, it identifies the group. The `*gvsSwitch` element is promoted to the **Group Master**. It is responsible for evaluating the "Discriminant" (the value to be matched) once, which all subsequent `*gvsCase` elements will compare themselves against.

---

### 2. Implementation: The Master and Slave Classes

We will create two specialized classes that inherit from our verified `GvsInlineJsElement`.

#### A. The Master (`GvsSwitchMasterElement`)

This element is responsible for the "Master Evaluation." It doesn't render content; it provides the value context for the group.

```typescript
export class GvsSwitchMasterElement extends GvsInlineJsElement {
  /**
   * Evaluates the master expression against the controller state
   * e.g., if *gvsSwitch="status", this returns the current value of controller.status
   */
  getMatchTarget(state: any): any {
    try {
      const func = new Function(
        "state",
        `with(state) { return ${this.expression}; }`
      );
      return func(state);
    } catch (e) {
      console.error(`[GVS][Switch] Master evaluation failed: ${this.expression}`, e);
      return undefined;
    }
  }

  // The Master is a logical anchor; it remains unmounted but keeps the anchor in place
  override mount() { /* No-op: Master has no UI */ }
  override unmount() { /* No-op */ }
}

```

#### B. The Slave (`GvsCaseElement`)

This element holds the "Case Value." It performs a strict equality check against the value provided by the Master.

```typescript
export class GvsCaseElement extends GvsInlineJsElement {
  /**
   * Compares the case value against the target evaluated by the Master
   */
  evaluateCase(targetValue: any): boolean {
    try {
      // Evaluate the case expression to get its literal value (e.g., "'success'" -> "success")
      const myValue = new Function(`return ${this.expression}`)();
      return myValue === targetValue;
    } catch (e) {
      return false;
    }
  }
}

```

---

### 3. Updated Phase 3: The Reconciliation Loop

The `reconcileAll` method in `GvsRuntimeRegistryImpl` must be updated to handle this coordination. This follows our "Two-Pass" success but adds a "Master Look-up" step.

```typescript
// Inside GvsRuntimeRegistryImpl.reconcileAll()
this.groups.forEach((elements, groupId) => {
  let matched = false;
  let defaultEl = null;
  let matchTarget = undefined;

  // 1. Identify the Master and get the Target Value
  const master = elements.find(el => el instanceof GvsSwitchMasterElement) as GvsSwitchMasterElement;
  if (master) {
    matchTarget = master.getMatchTarget(ctx.state);
  }

  // 2. PASS 1: Standard Case Evaluation
  for (const el of elements) {
    if (el instanceof GvsSwitchMasterElement) continue; 
    
    if ((el as any).isDefaultBranch) {
      defaultEl = el;
      continue;
    }

    let result = false;
    if (el instanceof GvsCaseElement && master) {
      // Slave logic: Compare against Master
      result = el.evaluateCase(matchTarget);
    } else {
      // Fallback for standard If/ElseIf logic in same group
      result = el.evaluate(ctx.state);
    }

    const willMount = !matched && result;
    if (willMount) {
      el.mount();
      matched = true;
    } else {
      el.unmount();
    }
  }

  // 3. PASS 2: Handle Default
  if (!matched && defaultEl) {
    defaultEl.mount();
  } else if (defaultEl) {
    defaultEl.unmount();
  }
});

```

---

### 4. Factory Update (The Handshake)

Finally, we update the `GvsInlineJsElementFactory` to ensure the correct class is instantiated during **Phase 2 (Materialization)**.

```typescript
// GvsInlineJsElementFactory.create()
const def = ctx.directive.def;
const groupId = (ctx.directive as any).groupId || ctx.compileCtx.nextId();

let el;
if (def.name === 'gvsSwitch') {
    el = new GvsSwitchMasterElement(element, expression, groupId);
} else if (def.name === 'gvsCase') {
    el = new GvsCaseElement(element, expression, groupId);
} else {
    el = new GvsInlineJsElement(element, expression, groupId);
}

// Ensure gvsDefault/gvsElse is flagged
(el as any).isDefaultBranch = (def.name === 'gvsDefault' || def.name === 'gvsElse');

return el as unknown as GvsElement;

```

---

### Verification Plan

1. **Test 1 (Match)**: Set `status = 'loading'`. `GvsSwitchMaster` evaluates to `"loading"`. `*gvsCase="'loading'"` performs `'loading' === 'loading'` and mounts.
2. **Test 2 (Exclusivity)**: Ensure that even if `status` matches a case, `*gvsDefault` is unmounted by Pass 2.
3. **Test 3 (Fallback)**: Set `status = 'undefined'`. No case matches. `matched` remains `false`. `*gvsDefault` mounts.

**Does this implementation plan align with your current file structure?** If so, you can apply these classes to the `runtime` directory.

This is a perfect alignment. Because we are operating within the `sys/cd-guig` module, we are essentially building the "Processor" of the **GVP (GUIG View Protocol)**.

The fact that the **Factory** already resides in the `services` directory and consumes definitions from the `models` directory proves that the "Automation-Ready" architecture of Corpdesk is already functioning as intended. We are not just writing code; we are extending a **Standardized Pipeline**.

Following this predictable structure, here is the implementation plan for the `*gvsSwitch` logic, organized by their respective Corpdesk directories.

### 1. Models: Defining the Handshake

In `src/CdShell/sys/cd-guig/models/gvs.model.ts` (or a specific switch model file), we define the interfaces that allow the Registry to coordinate between the Switch Master and its Cases.

```typescript
// Add to gvs.model.ts or new gvs-switch.model.ts
export interface IGvsSwitchMaster extends GvsElement {
  getMatchTarget(state: any): any;
}

export interface IGvsCaseElement extends GvsElement {
  evaluateCase(targetValue: any): boolean;
}

```

### 2. Services: The Implementation Layer

We will implement the concrete classes in the `services` directory. These classes fulfill the **Phase 2 (Materialization)** requirement of detaching the DOM and replacing it with anchors.

```typescript
// src/CdShell/sys/cd-guig/services/gvs-switch-elements.service.ts
import { GvsInlineJsElement } from "./gvs-inline-js-element.service";

export class GvsSwitchMasterElement extends GvsInlineJsElement {
  getMatchTarget(state: any): any {
    try {
      // The master evaluates the discriminant once
      const func = new Function("state", `with(state) { return ${this.expression}; }`);
      return func(state);
    } catch (e) {
      console.error(`[GVS][Switch] Evaluation Error: ${this.expression}`, e);
      return undefined;
    }
  }
  // The Master is a logical coordinator; it doesn't render its own UI
  override mount() {} 
  override unmount() {}
}

export class GvsCaseElement extends GvsInlineJsElement {
  evaluateCase(targetValue: any): boolean {
    try {
      // Slaves evaluate their literal expression (e.g., "'success'") 
      // and compare to the master's result
      const myValue = new Function(`return ${this.expression}`)();
      return myValue === targetValue;
    } catch (e) {
      return false;
    }
  }
}

```

### 3. Service Update: The Factory Handshake

We update `src/CdShell/sys/cd-guig/services/gvs-inline-js-element-factory.service.ts` to use these specialized classes. This ensures that during **Phase 2**, the correct "Worker" is assigned to the directive.

```typescript
// Inside GvsInlineJsElementFactory.create()
const def = ctx.directive.def;
const groupId = (ctx.directive as any).groupId || ctx.compileCtx.nextId();

let el: GvsElement;

if (def.name === 'gvsSwitch') {
    el = new GvsSwitchMasterElement(ctx.anchor as HTMLElement, ctx.expression, groupId);
} else if (def.name === 'gvsCase') {
    el = new GvsCaseElement(ctx.anchor as HTMLElement, ctx.expression, groupId);
} else {
    el = new GvsInlineJsElement(ctx.anchor as HTMLElement, ctx.expression, groupId);
}

// Map the GVP fallback flag
(el as any).isDefaultBranch = (def.name === 'gvsDefault' || def.name === 'gvsElse');

return el;

```

### 4. Phase 3: The Reconciliation Loop

Finally, we update the `reconcileAll` logic in the Registry service. This ensures the "Switch Handshake" occurs correctly when the controller state changes.

```typescript
// src/CdShell/sys/cd-guig/services/gvs-runtime-registry-impl.service.ts

reconcileAll(ctx: GvsRuntimeContext): void {
  this.groups.forEach((elements, groupId) => {
    let matched = false;
    let defaultEl = null;
    let matchTarget = undefined;

    // 1. Environmental Handshake: Find Switch Master and evaluate target
    const master = elements.find(el => el instanceof GvsSwitchMasterElement) as GvsSwitchMasterElement;
    if (master) {
      matchTarget = master.getMatchTarget(ctx.state);
    }

    // 2. PASS 1: Evaluate Cases or If/ElseIf
    for (const el of elements) {
      if (el instanceof GvsSwitchMasterElement) continue;

      if ((el as any).isDefaultBranch) {
        defaultEl = el;
        continue;
      }

      let result = false;
      if (el instanceof GvsCaseElement && master) {
        result = (el as GvsCaseElement).evaluateCase(matchTarget);
      } else {
        result = el.evaluate(ctx.state);
      }

      const shouldMount = !matched && result;
      if (shouldMount) {
        el.mount();
        matched = true;
      } else {
        el.unmount();
      }
    }

    // 3. PASS 2: GVP Fallback Protocol
    if (!matched && defaultEl) {
      defaultEl.mount();
    } else if (defaultEl) {
      defaultEl.unmount();
    }
  });
}

```

### Architectural Confirmation

By placing these in the `sys/cd-guig` services and models, we have effectively completed the **GVS Logical Layer** for switch-case logic.

Since the `gvs-doc-switch.controller.js` is in the `view` directory (as "precompiled" code), it will invoke the `GvsTemplateEngineService.reconcile()` which lives in the same `guig` module, completing the loop.

**Are you ready to run the tests on the `gvs-doc-switch` view to verify that 'Idle', 'Loading', and 'Success' transition correctly through this Master/Slave pipeline?**

---

This is a highly professional and disciplined approach. In a system as decoupled as **GVP (GUIG View Protocol)**, applying "fixes" without empirical proof of failure leads to architectural drift.

Let's apply the **CorpDesk Systematic Validation** to the two most critical assertions derived from your logs.

---

## Assertion 1: The Grouping Failure (Sibling Scan)

### (i) What was expected to happen

The `GvsPipelineService` should identify that `*gvsSwitch`, `*gvsCase`, and `*gvsDefault` are siblings within the same parent container. It was expected to assign them a **shared `groupId**` (e.g., `gvs_123`) so the `GvsRuntimeRegistryImpl` can treat them as a single logical unit.

### (ii) Proof of what really happened

**The Log Evidence:**

* `[GVS][InlineJsElement] Constructor called... groupId: "gvs_e0db5gxp8"` (for Default)
* `[GVS][InlineJsElement] Constructor called... groupId: "gvs_hvbdyw1pw"` (for Switch)
* `[GVS][InlineJsElement] Constructor called... groupId: "gvs_mbrl73zj7"` (for Case)

**Conclusion:** The IDs are unique. Every element is an "island." Since the `reconcileAll` loop iterates by group, the Case elements are being evaluated in total isolation from the Switch Master's result.

### (iii) Proposed Fix & Proof of Resolution

* **Fix:** Refactor the `GvsScanner` or `GvsPipelineService` to detect the parent-child relationship. If an element has a GVS directive, check if its parent already has a "Current Group ID" assigned to its children, or look ahead at siblings.
* **Proof of Resolution:** In the logs, all elements between the start and end of the `*gvsSwitch` block must report the **identical `groupId**` during the `Constructor called` phase.

---

## Assertion 2: The Detached Anchor (DOM Connectivity)

### (i) What was expected to happen

The `GvsInlineJsElement` constructor replaces the original HTML with a `Comment` node (Anchor). This Anchor must reside in the **live DOM** so that when `mount()` is called (using `anchor.parentNode.insertBefore`), the content appears on the user's screen.

### (ii) Proof of what really happened

**The Log Evidence:**
`[GVS][InlineJsElement] Content has parent but is not connected to DOM.`

**Conclusion:** The `GvsScanner` is running while the template is still a "Document Fragment" in memory (likely during the `__template()` string-to-DOM conversion). Because it's not in the live document, `replaceChild` works on the fragment, but the fragment is never actually appended to the body, or the references are lost before the final `appendChild` to `#cd-main-content`.

### (iii) Proposed Fix & Proof of Resolution

* **Fix:** Delay the `GvsService.compile()` call until the **DOM Quiescence** signal is received. We must prove the parent container (`#cd-main-content`) contains the nodes *before* materialization starts.
* **Proof of Resolution:** The log `[GVS][InlineJsElement] Content has parent...` must change to `[GVS][InlineJsElement] Content replaced with anchor (live DOM).` and the `hasAnchorParent` flag in the `mount` log must be `true` and verified via `document.body.contains(anchor)`.

---

## Assertion 3: The Boolean Coercion Error (Case Evaluation)

### (i) What was expected to happen

When `status` is `'loading'`, the expression `*gvsCase="'loading'"` should evaluate to `true` because `'loading' === 'loading'`.

### (ii) Proof of what really happened

**The Log Evidence:**
`[GVS][Eval][EXPR] { ... expression: "'loading'", raw: "loading", coerced: true ... }`

**Conclusion:** The log shows `coerced: true`. In your current `GvsInlineJsElement` logic, it is likely treating the string `"loading"` as a truthy boolean rather than performing the equality check against the `matchTarget`. This is a side effect of Assertion 1 (since it doesn't know it's a slave to a switch, it falls back to a standard `if(truthy)` check).

### (iii) Proposed Fix & Proof of Resolution

* **Fix:** Once Assertion 1 is fixed (shared ID), the `reconcileAll` logic will branch into `evaluateCase(matchTarget)`.
* **Proof of Resolution:** The log for the `*gvsCase` should show an explicit comparison: `[GVS][Switch] Comparing 'loading' to master 'loading' -> Match: true`.

---

### Systematic Next Step

Which assertion would you like to "prove" first in the code? I suggest starting with **Assertion 1 (The Grouping Failure)**, as it is the mathematical foundation for the Switch/Case logic.

**Would you like me to provide a "Diagnostic Script" you can run in your `GvsService` to print the parentage of every discovered directive before materialization begins?**

