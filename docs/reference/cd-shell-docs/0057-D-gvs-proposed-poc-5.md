Perfect pause point 👍 — this is exactly where harmonization either *locks in* or quietly drifts.

Below is a **design-accurate reconciliation** between:

* **Where we are**
* **Where we’re heading**
* **What the documentation already claims**
* **How the three concrete classes fit into the sequence diagrams**

I’ll be explicit, name mismatches clearly, and end with **corrected Mermaid diagrams** that now *explicitly place*:

* `GvsRuntimeRegistryImpl`
* `GvsConditionalRuntimeImpl`
* `GvsConditionalInlineJsRuntime`

---

## 1. First: Clarify the Roles (No Ambiguity)

Let’s anchor each class to a **single responsibility**.

### 1.1 `GvsRuntimeRegistryImpl`

**What it is**

* A **runtime-phase orchestrator**
* Owns *collections* of runtimes
* Knows **when** reconciliation happens, not **how**

**Implements**

```ts
GvsRuntimeRegistry
```

**Responsibilities**

* Store `Set<GvsConditionalRuntime>`
* Call `reconcile(ctx)` on each runtime
* Dispose them when needed

**Critically**

> ❌ It does **not** compile
> ❌ It does **not** inspect DOM
> ❌ It does **not** evaluate expressions

---

### 1.2 `GvsConditionalRuntimeImpl`

**What it is**

* A **strategy-agnostic conditional runtime**
* Bridges *descriptor → elements → DOM*

**Implements**

```ts
GvsConditionalRuntime
```

**Responsibilities**

* Ask its `GvsConditionalDescriptor` which branch is active
* Mount / unmount branch elements
* Track the currently active branch

**Critically**

> ❌ It does **not** know *how* predicates were compiled
> ❌ It does **not** care about inline-js vs template

---

### 1.3 `GvsConditionalInlineJsRuntime`

**What it is**

* A **compile-time helper / builder**
* Strategy-specific
* Exists to *produce* a runtime, not to *be* one

This is the most important clarification.

> ⚠️ **`GvsConditionalInlineJsRuntime` is NOT a runtime in the architectural sense**

Despite the name, its correct role is:

* Compile inline-JS expressions
* Produce predicates
* Assemble a `GvsConditionalDescriptor`
* Instantiate `GvsConditionalRuntimeImpl`
* Register it into `GvsRuntimeRegistryImpl`

Think of it as:

> **Inline-JS Conditional Runtime *Builder***

(You may later want to rename it, but that’s optional.)

---

## 2. Mapping This Back to the Documentation Claim

Your quoted documentation says:

> *“Reconciliation is runtime-driven, not pipeline-driven”*

This remains **100% correct** *after* the clarification above.

### Key insight

* **Pipeline phase**

  * Uses *strategy helpers* (like `GvsConditionalInlineJsRuntime`)
  * Produces **real runtimes**
* **Runtime phase**

  * Only `GvsRuntimeRegistryImpl` + `GvsConditionalRuntimeImpl` exist

So the doc is right — the *name* was misleading, not the concept.

---

## 3. Corrected & Fully Harmonized Diagrams

Below are the **final, harmonized diagrams**, now explicitly showing where each class fits.

---

## Diagram 1 — Application Launch (Compile Phase, Precise)

> Shows *exactly* where runtime objects are constructed — and where they stop.

```mermaid
sequenceDiagram
  participant Menu
  participant Controller
  participant TemplateEngine
  participant Pipeline
  participant IfDirective
  participant InlineJsConditionalBuilder as GvsConditionalInlineJsRuntime
  participant RuntimeRegistry as GvsRuntimeRegistryImpl

  Menu->>Controller: __init()
  Menu->>Controller: __activate()

  Controller->>TemplateEngine: compile(templateCtx)
  TemplateEngine->>Pipeline: run(templateCtx)

  loop Compile stages
    Pipeline->>IfDirective: compile(templateCtx)
    IfDirective->>InlineJsConditionalBuilder: build descriptor + predicates
    InlineJsConditionalBuilder->>RuntimeRegistry: register(new GvsConditionalRuntimeImpl)
  end

  Note right of RuntimeRegistry: Runtimes are constructed\nNo reconciliation yet
```

### Why this is now correct

* ✅ TemplateEngine only delegates
* ✅ Pipeline only runs compile stages
* ✅ Inline-JS logic happens **during compile**
* ✅ Registry is populated, not executed
* ❌ No DOM switching yet

---

## Diagram 2 — User Clicks “Prod” (Runtime Reconciliation Phase)

> This is the **pure runtime world** — no pipeline, no directives.

```mermaid
sequenceDiagram
  participant User
  participant Controller
  participant RuntimeRegistry as GvsRuntimeRegistryImpl
  participant ConditionalRuntime as GvsConditionalRuntimeImpl
  participant DOM

  User->>Controller: click "Prod"
  Controller->>Controller: state.mode = "prod"

  Controller->>RuntimeRegistry: reconcileAll(runtimeCtx)

  loop each conditional runtime
    RuntimeRegistry->>ConditionalRuntime: reconcile(ctx)
    ConditionalRuntime->>DOM: unmount previous branch
    ConditionalRuntime->>DOM: mount active branch
  end
```

### Why this matches your interfaces *exactly*

* ✅ Uses `GvsRuntimeContext.state`
* ✅ Uses `GvsRuntimeRegistry.reconcileAll`
* ✅ Uses `GvsConditionalRuntime.reconcile`
* ❌ No compile
* ❌ No strategy switching
* ❌ No pipeline

---

## 4. Where This Leaves the Current Code (Honest Status)

### Aligned

* Interfaces ✅
* Runtime model ✅
* Documentation intent ✅
* Conditional runtime design ✅

### Still transitional (known + acceptable)

* Demo controller still calls `compile()` on click
* Pipeline not yet creating `GvsRuntimeContext`
* Registry not yet persisted across recompiles

But importantly:

> **Nothing we formalized contradicts the current code — it only removes ambiguity.**

---

## 5. Mental Model to Keep Everyone Sane

If a developer remembers only one rule, it should be this:

> **Pipeline builds runtimes.
> Runtime registry executes them.
> Nothing else crosses that line.**

With this, your design, diagrams, interfaces, and upcoming refactors are now in **full harmony**.

If you want, the *next safe step* is:

* formalizing `GvsRuntimeRegistryImpl`
* or renaming / re-scoping `GvsConditionalInlineJsRuntime` for clarity

Just say the word.
