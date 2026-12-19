Below is **developer-facing documentation** that traces the conditional pipeline end-to-end for the `*gvsIf / *gvsElseIf / *gvsDefault` example, grounded strictly in the interfaces and services you listed.

The intent is **auditability**: a developer should be able to put a breakpoint in any layer and understand *why* a specific branch is mounted, updated, or removed.

---

# GVS Conditional Rendering – Execution & Runtime Resolution Guide

This document explains **how conditional rendering works in GVS**, using
`src/cd-guig/views/gvs-doc-if-else.controller.js` as the reference implementation.

It is divided into two scenarios:

1. **Initial page load** – from `Menu.loadResource()` to first DOM paint
2. **User interaction** – clicking **Prod**, causing conditional re-evaluation

Two Mermaid diagrams are provided to visually anchor the flow.

---

## 1. Initial Page Load – Conditional Resolution Sequence

### High-level goal

Compile the template, group conditional directives, resolve the active branch, and mount only the winning DOM elements.

---

## 1.1 Entry Point: `Menu.loadResource()`

Although not shown in the snippet, the effective execution chain is:

```
Menu.loadResource()
  → controller __init()
  → controller __activate()
  → CdDirectiveBinderService.bindToDom()
  → GvsTemplateEngineService.compile()
```

At this point:

* `ctlGvsDocIfElse.mode === "dev"`
* No DOM has been conditionally mounted yet

---

## 1.2 Template Compilation Phase

### Key services involved

| Responsibility       | Service                                            |
| -------------------- | -------------------------------------------------- |
| Template parsing     | `gvs-template-engine.service.ts`                   |
| Directive discovery  | `gvs-directive-registry.service.ts`                |
| Conditional grouping | `gvs-default-conditional-group-builder.service.ts` |
| Element creation     | `gvs-element-factory.service.ts`                   |
| Trace hooks          | `gvs-trace.service.ts`                             |

---

### Step-by-step breakdown

#### 1. Template parsing

The `__template()` output is walked node-by-node.

Each of the following directives is detected:

```html
<div *gvsIf="mode === 'dev'">...</div>
<div *gvsElseIf="mode === 'prod'">...</div>
<div *gvsDefault>...</div>
```

Each directive instance is registered as a `GvsDirectiveInstance`.

---

#### 2. Conditional participation is attached

Each directive instance is annotated with **conditional participation metadata**:

```ts
interface GvsDirectiveInstance {
  conditional?: GvsConditionalDescriptor;
}
```

⚠️ **Important distinction**

At this stage, this is **participation**, not resolution.

Each element knows:

* which conditional group it belongs to
* which role it plays in the chain

---

## 1.3 Participation → BranchDescriptor Mapping

This is where the **two historical definitions of `GvsConditionalDescriptor` are reconciled**.

### Compile-time view (participation)

Each directive contributes a **branch**:

```ts
GvsConditionalBranchDescriptor {
  kind: IF | ELSE_IF | ELSE
  predicate?: (ctx) => boolean
  elements: GvsElement[]
  index: number
}
```

These branches are collected into a **single group descriptor**:

```ts
GvsConditionalDescriptor {
  id: GvsConditionalGroupId
  branches: readonly GvsConditionalBranchDescriptor[]
  semantics: {
    exclusive: true
    ordered: true
    allowDefault: true
  }
  resolve(ctx): GvsConditionalBranchDescriptor | null
}
```

➡️ **Outcome**:
Three independent directive instances become **one logical conditional unit**.

---

## 1.4 Initial Resolution (`mode === "dev"`)

The group’s `resolve(ctx)` method is invoked:

```ts
resolve(ctx) {
  for (branch of branches) {
    if (branch.kind === ELSE) return branch
    if (branch.predicate?.(ctx)) return branch
  }
  return null
}
```

Evaluation order:

1. `IF (mode === 'dev')` → ✅ **true**
2. ELSE_IF skipped
3. DEFAULT skipped

---

## 1.5 Runtime Mounting

### Runtime entity involved

```ts
export interface GvsConditionalRuntime {
  reconcile(ctx: GvsRuntimeContext): void;
  dispose(): void;
}
```

**What happens:**

* Winning branch elements are mounted via `element.mount(ctx)`
* All other branch elements remain unmounted
* Anchors are preserved for future reconciliation

---

### 📊 Mermaid Diagram — Initial Load

```mermaid
sequenceDiagram
  participant Menu
  participant Controller
  participant TemplateEngine
  participant ConditionalBuilder
  participant ConditionalRuntime
  participant DOM

  Menu->>Controller: __init()
  Menu->>Controller: __activate()
  Controller->>TemplateEngine: compile(root, controller)

  TemplateEngine->>ConditionalBuilder: build conditional groups
  ConditionalBuilder->>TemplateEngine: GvsConditionalDescriptor

  TemplateEngine->>ConditionalRuntime: reconcile(ctx)
  ConditionalRuntime->>ConditionalRuntime: resolve(ctx)

  ConditionalRuntime->>DOM: mount IF branch (dev)
```

---

## 2. User Clicks **Prod** – Conditional Reconciliation

### Trigger

```js
<button (click)="setMode('prod')">
```

Since event directives are not live yet, this method **manually re-runs compilation**.

---

## 2.1 Controller Mutation

```ts
setMode(mode) {
  this.mode = mode; // "prod"
  GvsTemplateEngineService.compile(...)
}
```

Two critical effects:

1. Runtime context changes (`ctx.controller.mode`)
2. Compilation pipeline is re-entered

---

## 2.2 Conditional Re-evaluation

During recompilation:

* Existing `GvsConditionalRuntime` instances are reused or recreated
* `reconcile(ctx)` is invoked again

### New resolution path

Evaluation order:

1. `IF (mode === 'dev')` → ❌ false
2. `ELSE_IF (mode === 'prod')` → ✅ true
3. DEFAULT skipped

---

## 2.3 DOM Reconciliation Semantics

Inside `reconcile(ctx)`:

* Previously mounted **dev branch** is unmounted
* **prod branch** elements are mounted
* DOM anchors remain stable
* No orphan nodes remain

This matches the **exclusive + ordered** semantics declared in the descriptor.

---

### 📊 Mermaid Diagram — Clicking “Prod”

```mermaid
sequenceDiagram
  participant User
  participant Controller
  participant TemplateEngine
  participant ConditionalRuntime
  participant DOM

  User->>Controller: click "Prod"
  Controller->>Controller: mode = "prod"

  Controller->>TemplateEngine: compile()
  TemplateEngine->>ConditionalRuntime: reconcile(ctx)

  ConditionalRuntime->>ConditionalRuntime: resolve(ctx)
  ConditionalRuntime->>DOM: unmount IF (dev)
  ConditionalRuntime->>DOM: mount ELSE_IF (prod)
```

---

## 3. Key Invariants for Developers

### 3.1 What never changes

* Conditional **group identity**
* Branch ordering
* Anchor nodes

### 3.2 What always changes

* Active branch index
* Mounted DOM elements

### 3.3 Where to debug

| Goal               | Breakpoint                                         |
| ------------------ | -------------------------------------------------- |
| Why branch chosen  | `GvsConditionalDescriptor.resolve()`               |
| Why DOM changed    | `GvsConditionalRuntime.reconcile()`                |
| Why element exists | `GvsElementFactory.create()`                       |
| Why branch grouped | `gvs-default-conditional-group-builder.service.ts` |
| Full trace         | `gvs-trace.service.ts`                             |

---

## 4. Mental Model Summary

> **Conditionals are not directives at runtime — they are state machines.**

* Directives contribute **branches**
* Branches form **groups**
* Groups own **resolution**
* Runtime owns **DOM reconciliation**

Once this clicks, the entire system becomes predictable and auditable.

---

If you want next:

* a **trace log walkthrough** (`gvs-trace.service.ts`)
* or a **stack-level breakpoint map**
* or a **runtime data structure snapshot**

say the word.
