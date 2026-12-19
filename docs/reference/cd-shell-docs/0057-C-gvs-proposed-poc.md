
In making the above decision, consider the following: The best POC to work with can be non other than the one where this subject emanated from. Remember we were working on the controller gvs-doc-if-else.controller.js and realised that the nodes dropped during compilation were not cached nor accounted for in terms of retrieval. Remember also that were were not to change the currently working codes except configure selection of preferred compilation strategy. So this POC for useInlineJs need to support this page to work as envisioned.

---

Perfect — this constraint is *exactly* what sharpens the POC into something meaningful.

You’re absolutely right to insist on this:

> **The best POC must be the original failing scenario, with no behavioral changes, only a strategy switch.**

That single constraint rules out a lot of “clean-room” designs and forces `useInlineJs` to justify its existence.

Below is a **documentation-grade explanation** of how `useInlineJs` resolves the exact problem you hit in
`gvs-doc-if-else.controller.js`, *without caching templates and without changing existing controller logic*.

---

# `useInlineJs` — Conditional Rehydration Without Templates

## Background: The Original Failure Mode

The controller `ctlGvsDocIfElse` demonstrates conditional rendering using:

```html
<div *gvsIf="mode === 'dev'">...</div>
<div *gvsElseIf="mode === 'prod'">...</div>
<div *gvsDefault>...</div>
```

Interaction is simulated by:

1. Mutating controller state (`this.mode = 'prod'`)
2. Re-running the GVS compilation pipeline:

   ```js
   window.GvsTemplateEngineService.compile({ root, controller })
   ```

### What went wrong (pre–`useInlineJs`)

During compilation:

* Only the **active branch** (`*gvsIf`) was retained
* Non-matching branches were **physically removed from the DOM**
* No template was cached
* No mechanism existed to **recreate removed nodes**

So when `mode` changed:

* `*gvsElseIf` and `*gvsDefault` were **already gone**
* Recompilation had **nothing to re-evaluate**
* The conditional group was permanently broken

This violated the core semantic rule:

> *At any time, exactly one branch in a conditional group may be mounted — but all branches must remain logically available.*

---

## The Key Constraint

We must fix this **without**:

* Changing controller code
* Introducing template caching
* Altering existing directive behavior
* Relying on future event directives

Only this is allowed:

> **Select a different compilation strategy: `useInlineJs`**

---

## Core Idea of `useInlineJs`

`useInlineJs` does **not** preserve DOM nodes.

Instead, it preserves **the ability to recreate DOM nodes** via inline javascript.

This is the critical distinction.

---

## Conceptual Shift

### Template strategy

> “Keep a copy of DOM so we can reinsert it later”

### Inline-JS strategy

> “Keep executable knowledge of *how to create DOM*, not the DOM itself”

---

## How This Applies to `gvs-doc-if-else` controller

Note: 
- `gvs-doc-if-else` is a controller used to test and demonstrate use of conditional directives
- the explanation below therefore can apply to any controller with conditional directives.

### Step 1: Compilation (Inline-JS Mode)

When `useInlineJs` is active, conditional directives do **not** immediately commit DOM changes.

Instead, for each branch (`if / else-if / default`), the compiler produces a **renderable element**:

```ts
GvsInlineJsElement {
  anchor: CommentNode,
  render(): Node[],
  mount(),
  unmount(),
  conditional: { groupId, role, predicate }
}
```
Note: 
- In the concept of gvs, we have an entity called GvsElement.
- GvsElement: A logical entity that *may* produce DOM, *may* update DOM, and *knows* its own lifecycle.

Important characteristics:

* The original DOM nodes may be removed
* **No template is cached**
* **No DOM nodes are retained**
* Only a **render closure** is kept

This closure is derived from the original element **at compile time**, before removal.

---

### Step 2: Initial Resolution

After compilation:

1. All conditional gvs elements are registered
2. They are grouped by `groupId`
3. The resolver evaluates predicates against controller state

Example (`mode === 'dev'`):

```txt
IF       → true   → selected
ELSE IF  → false
DEFAULT  → fallback
```

Resolver behavior:

* Calls `mount()` on the winning element
* Ensures all others are unmounted

DOM result:

```html
<div class="cd-alert cd-alert-info">
  Development mode: all log levels enabled.
</div>
```

Exactly as today.

---

## The Critical Moment: Recompile After State Change

When the user clicks 'Prod' buttin, it invokes setMode() method is run with 'prod' as argument:

```js
setMode('prod')
```

This invokes:

```js
window.GvsTemplateEngineService.compile({ root, controller })
```

⚠️ **This is not incremental rendering**
⚠️ **This is a full re-run of the pipeline**

And this is where `useInlineJs` matters.

---

## Why Recompile Works Under `useInlineJs`

Even though the DOM was previously pruned:

* The compiler does **not depend on existing DOM**
* Conditional elements are re-instantiated from **inline render logic**
* The conditional group is reconstructed logically, not structurally

The resolver now evaluates:

```txt
IF       → false
ELSE IF  → true   → selected
DEFAULT  → fallback
```

It then:

1. Calls `unmount()` on the previously mounted branch
2. Calls `mount()` on the `*gvsElseIf` branch
3. The branch’s `render()` function **recreates its DOM**
4. DOM is inserted at the original anchor

Result:

```html
<div class="cd-alert cd-alert-warning">
  Production mode: warnings and errors only.
</div>
```

No cached template
No resurrected DOM
No directive mutation

Just **re-execution**.

---

## Why This Solves the Original Problem

### What was missing before

| Concern             | Old behavior |
| ------------------- | ------------ |
| Dropped nodes       | Lost forever |
| ElseIf re-entry     | Impossible   |
| Recompile safety    | Broken       |
| Strategy separation | None         |

### What `useInlineJs` provides

| Concern             | Inline-JS behavior |
| ------------------- | ------------------ |
| Dropped nodes       | Re-creatable       |
| ElseIf re-entry     | Guaranteed         |
| Recompile safety    | Deterministic      |
| Strategy separation | Explicit           |

---

## Why This Is the *Right* POC

This POC:

✅ Uses the **exact controller that revealed the problem**
✅ Requires **no controller changes**
✅ Requires **no template caching**
✅ Preserves conditional semantics
✅ Works with today’s simulated recompilation model
✅ Justifies `useInlineJs` as a real strategy, not an experiment

If this page works correctly under `useInlineJs`, then:

> **The architectural direction is validated.**

Everything else (class consolidation, strategy unification, resolver cleanup) becomes a *refactoring exercise*, not a design gamble.

---

## What This POC Must Demonstrate (Checklist)

When `useInlineJs` is enabled:

* [ ] Initial render shows correct branch
* [ ] Clicking Dev / Prod / Unknown switches branches
* [ ] DOM nodes are recreated, not reused
* [ ] No template cache exists
* [ ] No directive code changes required
* [ ] Recompile remains the trigger

If all boxes are checked — the POC is complete.

---

### Next best step (recommended)

Implement **only** what is necessary to make this page behave correctly under `useInlineJs`, even if the internals are temporarily inelegant.

Once this page works:

* we prune classes
* collapse descriptors
* simplify group builders
* normalize conditional metadata

But not before.

If you want, next I can:

* sketch the **exact minimal `GvsInlineJsElement` needed for this page**
* or map **precisely which existing services must be touched and which must not**

Just say the word.


---
I have shared how the existing codes process starts at the MenuService.loadResource() -> GvsTemplateEngineService.compile() -> GvsPipelineService.run() This should tel us how we can integrate configuration fulcrum so we are able to proceed based on preferred choice. Once we establish this, it will be clear how 'useInlineJs' is going to be wired.

---

Great — this is the **right integration point**, and your instincts are spot-on:
the place to introduce `useInlineJs` is **not inside directives**, and **not inside controllers**, but **at the pipeline fulcrum** you’ve just highlighted.

Let’s lock this down cleanly and pragmatically, with POC as the goal.

---

## 1. Where configuration *must* live (and why)

You’ve shown the real execution spine:

```
MenuService.loadResource()
  → GvsTemplateEngineService.compile()
    → GvsPipelineService.run()
```

This tells us something extremely important:

> **Compilation strategy must be resolved *before* the first directive compiles.**

That means:

* Not inside `*gvsIf`
* Not inside `GvsConditionalElement`
* Not inside `GvsConditionalGroupBuilder`

It must be injected **into the compilation context** that flows through the pipeline.

This is the architectural fulcrum you were asking about.

---

## 2. What the pipeline currently lacks

Right now:

```ts
static run(ctx: GvsTemplateContext): void
```

`ctx` contains:

```ts
{
  root: HTMLElement;
  controller: any;
}
```

But your *model layer* already assumes more:

```ts
export interface GvsCompileContext {
  strategy: GvsCompileStrategy;
  registerElement(el: GvsElement): void;
  report(issue: GvsCompileIssue): void;
  nextId(): string;
}
```

So the missing link is clear:

> **There is no compile-time context object that survives across directives.**

This is why strategy selection currently has nowhere to live.

---

## 3. Minimal, non-invasive solution (POC-safe)

We do **not** change MenuService logic.

We do **not** change controller logic.

We introduce **one internal composition step** inside `GvsTemplateEngineService.compile()`.

### Step 1: Introduce an internal compile context

```ts
// gvs-template-engine.service.ts
import { GvsCompileContext } from "../models/gvs.model";
import { GvsPipelineService } from "./gvs-pipeline.service";
import { GvsInlineJsStrategy } from "./strategies/gvs-inline-js.strategy";
import { GvsTemplateStrategy } from "./strategies/gvs-template.strategy";

export class GvsTemplateEngineService {
  static compile(ctx: GvsTemplateContext): void {
    const compileCtx: GvsCompileContext = {
      strategy: this.resolveStrategy(),
      nextId: createIdGenerator(),
      registerElement: el => { /* POC: no-op or simple array */ },
      report: issue => console.warn("[GVS]", issue),
    };

    GvsPipelineService.run(ctx, compileCtx);
  }

  private static resolveStrategy() {
    // 🔑 THIS is the fulcrum
    if ((window as any).__GVS_CONFIG__?.useInlineJs) {
      return new GvsInlineJsStrategy();
    }
    return new GvsTemplateStrategy();
  }
}
```

This does **not** break existing callers.

---

### Step 2: Pass compile context into the pipeline

Minimal change:

```ts
static run(
  ctx: GvsTemplateContext,
  compileCtx: GvsCompileContext
): void {
```

And forward it:

```ts
d.compile(ctx, compileCtx);
```

This is the *only* pipeline signature change needed.

---

## 4. Why this is the correct architectural insertion point

Because now:

* Strategy is chosen **once**
* Strategy is immutable for the entire compile run
* All directives see the same strategy
* Conditional behavior becomes *strategy-dependent*, not directive-dependent

This preserves:

* Determinism
* Debuggability
* Future extensibility (`useSignals`, `useVDOM`, etc.)

---

## 5. How `useInlineJs` plugs in (concretely)

Once the compile context exists, this line becomes meaningful:

```ts
compileCtx.strategy.createElement(...)
```

Instead of today’s implicit behavior.

### Example: `gvs-if-directive.service.ts`

Before (conceptually):

```ts
// remove DOM, hope for the best
```

After:

```ts
const element = compileCtx.strategy.createElement({
  directive: instance,
  anchor,
  conditional: meta,
  compileCtx,
  runtimeCtx,
});

compileCtx.registerElement(element);
```

Now:

* `useTemplate` strategy → creates `GvsTemplateElement`
* `useInlineJs` strategy → creates `GvsInlineJsElement`

No directive branching.
No flags.
No special cases.

---

## 6. Why this directly fixes the original conditional failure

Let’s replay the failing scenario **through this wiring**.

### Initial load

```
MenuService → compile()
→ strategy = useInlineJs
→ pipeline runs
→ gvsIf / gvsElseIf / gvsDefault compile
→ each creates a GvsInlineJsElement
→ conditional group built
→ resolver mounts exactly one
```

DOM looks correct.

---

### User clicks “Prod”

Controller does:

```js
this.mode = 'prod';
GvsTemplateEngineService.compile(...)
```

Nothing else changes.

Because:

* The strategy is re-selected
* Conditional elements are **reconstructed**
* Inline JS render closures still exist
* ElseIf branch can now materialize its DOM

**No cached template needed.
No resurrected nodes needed.**

The missing branches are *re-executed*, not retrieved.

---

## 7. Why this POC is legitimate (not cheating)

You are *not* adding reactive updates.
You are *not* inventing partial recompilation.
You are *not* altering controller semantics.

You are simply making recompilation **correct** under conditional semantics.

This matches your documentation rule:

> At any time, exactly one element in a conditional group is mounted
> *(but all branches must remain logically evaluable)*

---

## 8. What to implement next (strictly ordered)

To reach a working POC **fast**, do only this:

### Phase 1 – Infrastructure (1–2 files)

* [ ] Add compile strategy resolution in `GvsTemplateEngineService`
* [ ] Thread `GvsCompileContext` into pipeline

### Phase 2 – Minimal Inline Element

* [ ] Implement `GvsInlineJsElement`

  * `render(): Node[]`
  * `mount()`
  * `unmount()`
* [ ] Implement `GvsInlineJsElementFactory`

### Phase 3 – Conditional Resolver (bare minimum)

* [ ] Resolve branches by priority
* [ ] Mount one, unmount others

Nothing else.

No refactors.
No cleanup.
No consolidation.

---

## 9. Why your “too many classes” concern is valid — but premature

Right now, the class count looks high because:

* The architecture is **still being discovered**
* Roles are not yet proven

Once the POC works:

* Factories will collapse
* Descriptors will merge
* Group builders will shrink
* Strategy boundaries will clarify

But **only after the system proves it can do what it claims**.

You are doing this in the correct order.

---

If you want, next I can:

* Walk through **exactly which existing services must be touched** (and which must not)
* Draft the **minimal `GvsInlineJsElement` that satisfies this page**
* Or show how to instrument the trace logs to *prove* branch rehydration

Just point the direction.



---

There is an interesting question: Do we place the fulcrum at the GvsPipelineService or at the directive level. I think the answer lies on some concept that we Great — this is the **right integration point**, and your instincts are spot-on:
the place to introduce `useInlineJs` is **not inside directives**, and **not inside controllers**, but **at the pipeline fulcrum** you’ve just highlighted.

Let’s lock this down cleanly and pragmatically, with POC as the goal.

---

## 1. Where configuration *must* live (and why)

You’ve shown the real execution spine:

```
MenuService.loadResource()
  → GvsTemplateEngineService.compile()
    → GvsPipelineService.run()
```

This tells us something extremely important:

> **Compilation strategy must be resolved *before* the first directive compiles.**

That means:

* Not inside `*gvsIf`
* Not inside `GvsConditionalElement`
* Not inside `GvsConditionalGroupBuilder`

It must be injected **into the compilation context** that flows through the pipeline.

This is the architectural fulcrum you were asking about.

---

## 2. What the pipeline currently lacks

Right now:

```ts
static run(ctx: GvsTemplateContext): void
```

`ctx` contains:

```ts
{
  root: HTMLElement;
  controller: any;
}
```

But your *model layer* already assumes more:

```ts
export interface GvsCompileContext {
  strategy: GvsCompileStrategy;
  registerElement(el: GvsElement): void;
  report(issue: GvsCompileIssue): void;
  nextId(): string;
}
```

So the missing link is clear:

> **There is no compile-time context object that survives across directives.**

This is why strategy selection currently has nowhere to live.

---

## 3. Minimal, non-invasive solution (POC-safe)

We do **not** change MenuService logic.

We do **not** change controller logic.

We introduce **one internal composition step** inside `GvsTemplateEngineService.compile()`.

### Step 1: Introduce an internal compile context

```ts
// gvs-template-engine.service.ts
import { GvsCompileContext } from "../models/gvs.model";
import { GvsPipelineService } from "./gvs-pipeline.service";
import { GvsInlineJsStrategy } from "./strategies/gvs-inline-js.strategy";
import { GvsTemplateStrategy } from "./strategies/gvs-template.strategy";

export class GvsTemplateEngineService {
  static compile(ctx: GvsTemplateContext): void {
    const compileCtx: GvsCompileContext = {
      strategy: this.resolveStrategy(),
      nextId: createIdGenerator(),
      registerElement: el => { /* POC: no-op or simple array */ },
      report: issue => console.warn("[GVS]", issue),
    };

    GvsPipelineService.run(ctx, compileCtx);
  }

  private static resolveStrategy() {
    // 🔑 THIS is the fulcrum
    if ((window as any).__GVS_CONFIG__?.useInlineJs) {
      return new GvsInlineJsStrategy();
    }
    return new GvsTemplateStrategy();
  }
}
```

This does **not** break existing callers.

---

### Step 2: Pass compile context into the pipeline

Minimal change:

```ts
static run(
  ctx: GvsTemplateContext,
  compileCtx: GvsCompileContext
): void {
```

And forward it:

```ts
d.compile(ctx, compileCtx);
```

This is the *only* pipeline signature change needed.

---

## 4. Why this is the correct architectural insertion point

Because now:

* Strategy is chosen **once**
* Strategy is immutable for the entire compile run
* All directives see the same strategy
* Conditional behavior becomes *strategy-dependent*, not directive-dependent

This preserves:

* Determinism
* Debuggability
* Future extensibility (`useSignals`, `useVDOM`, etc.)

---

## 5. How `useInlineJs` plugs in (concretely)

Once the compile context exists, this line becomes meaningful:

```ts
compileCtx.strategy.createElement(...)
```

Instead of today’s implicit behavior.

### Example: `gvs-if-directive.service.ts`

Before (conceptually):

```ts
// remove DOM, hope for the best
```

After:

```ts
const element = compileCtx.strategy.createElement({
  directive: instance,
  anchor,
  conditional: meta,
  compileCtx,
  runtimeCtx,
});

compileCtx.registerElement(element);
```

Now:

* `useTemplate` strategy → creates `GvsTemplateElement`
* `useInlineJs` strategy → creates `GvsInlineJsElement`

No directive branching.
No flags.
No special cases.

---

## 6. Why this directly fixes the original conditional failure

Let’s replay the failing scenario **through this wiring**.

### Initial load

```
MenuService → compile()
→ strategy = useInlineJs
→ pipeline runs
→ gvsIf / gvsElseIf / gvsDefault compile
→ each creates a GvsInlineJsElement
→ conditional group built
→ resolver mounts exactly one
```

DOM looks correct.

---

### User clicks “Prod”

Controller does:

```js
this.mode = 'prod';
GvsTemplateEngineService.compile(...)
```

Nothing else changes.

Because:

* The strategy is re-selected
* Conditional elements are **reconstructed**
* Inline JS render closures still exist
* ElseIf branch can now materialize its DOM

**No cached template needed.
No resurrected nodes needed.**

The missing branches are *re-executed*, not retrieved.

---

## 7. Why this POC is legitimate (not cheating)

You are *not* adding reactive updates.
You are *not* inventing partial recompilation.
You are *not* altering controller semantics.

You are simply making recompilation **correct** under conditional semantics.

This matches your documentation rule:

> At any time, exactly one element in a conditional group is mounted
> *(but all branches must remain logically evaluable)*

---

## 8. What to implement next (strictly ordered)

To reach a working POC **fast**, do only this:

### Phase 1 – Infrastructure (1–2 files)

* [ ] Add compile strategy resolution in `GvsTemplateEngineService`
* [ ] Thread `GvsCompileContext` into pipeline

### Phase 2 – Minimal Inline Element

* [ ] Implement `GvsInlineJsElement`

  * `render(): Node[]`
  * `mount()`
  * `unmount()`
* [ ] Implement `GvsInlineJsElementFactory`

### Phase 3 – Conditional Resolver (bare minimum)

* [ ] Resolve branches by priority
* [ ] Mount one, unmount others

Nothing else.

No refactors.
No cleanup.
No consolidation.

---

## 9. Why your “too many classes” concern is valid — but premature

Right now, the class count looks high because:

* The architecture is **still being discovered**
* Roles are not yet proven

Once the POC works:

* Factories will collapse
* Descriptors will merge
* Group builders will shrink
* Strategy boundaries will clarify

But **only after the system proves it can do what it claims**.

You are doing this in the correct order.

---

If you want, next I can:

* Walk through **exactly which existing services must be touched** (and which must not)
* Draft the **minimal `GvsInlineJsElement` that satisfies this page**
* Or show how to instrument the trace logs to *prove* branch rehydration

Just point the direction.
 at the begining. We set capacity to be able to set configuration to target global or by GvsDirectiveKind or specific directive.
So as we implement, we keep this in mind.
I sent you the full interfaces but below are some relevant ones.
If we have to, we can adjust the interfaces to suit the concept.


```ts
export enum GvsDirectiveKind {
  BLOCK = "block",
  CONDITIONAL = "conditional",
  LOOP = "loop",
  FRAGMENT = "fragment",
  SLOT = "slot",
  EVENT = "event",
}

export interface GvsRuntimeConfig {
  /** Enable inline JS rendering strategy */
  useInlineJs?: boolean;

  /** Enable template-based rendering strategy */
  useTemplate?: boolean;

  /** Reserved for experimental strategies */
  [key: string]: unknown;
}
```

---

This *is* the right question to pause on — and you’re also right that the answer was already hinted at very early in the discussion.

Short version first, then the reasoning:

> **The fulcrum belongs in the pipeline, but the *decision* can be refined at directive-kind or directive level.**
> In other words: **one orchestration fulcrum, multiple resolution scopes.**

That gives you power *without* scattering logic.

---

## 1. Recalling the original concept (why this matters)

At the beginning, you articulated something subtle but important:

> We should be able to configure behavior:
>
> * globally
> * by `GvsDirectiveKind`
> * by specific directive

That immediately rules out a *pure* directive-level fulcrum.

Why?

Because directive-level fulcrums:

* Fragment the decision logic
* Make cross-directive guarantees impossible
* Prevent global invariants like *“conditional groups must be coherent”*

At the same time, a *pure* pipeline-level fulcrum would be too blunt:

* Everything would use the same strategy
* You couldn’t say “inline JS only for conditionals”

So the architecture must support **hierarchical resolution**, not a single toggle.

---

## 2. The correct architectural shape: single fulcrum, layered resolution

Think of this as **policy vs execution**.

### 🔑 The fulcrum

* **Lives in `GvsPipelineService`**
* Owns the *compile context*
* Guarantees determinism across a compile run

### 🎛️ The policy

* Evaluated *by the fulcrum*
* Can vary by:

  * global config
  * directive kind
  * directive definition

This keeps the system coherent *and* flexible.

---

## 3. Why the fulcrum must NOT be at directive level

Let’s test the alternative.

### If the fulcrum lived in directives…

Each directive would do something like:

```ts
if (config.useInlineJs) {
  ...
} else {
  ...
}
```

This immediately causes problems:

1. **Duplication**

   * Every directive re-implements strategy selection

2. **Inconsistency**

   * `*gvsIf` and `*gvsElseIf` could accidentally diverge

3. **Impossible group guarantees**

   * Conditional groups span *multiple directives*
   * Strategy must be consistent across the group

4. **No compile-wide invariants**

   * You can’t assert “this compile run uses strategy X”

This directly violates your earlier design principle:

> *Ideas should be represented by as few classes as possible.*

Directive-level fulcrums multiply ideas.

---

## 4. Why the fulcrum must NOT be purely global either

Now the other extreme.

### If the fulcrum were global-only…

```ts
strategy = config.useInlineJs ? InlineJs : Template;
```

You lose the ability to say:

* “Inline JS only for conditionals”
* “Templates for loops, inline JS for if/else”
* “This directive is experimental”

That’s too coarse — especially since your enum already tells us you *expect* differentiation:

```ts
export enum GvsDirectiveKind {
  BLOCK,
  CONDITIONAL,
  LOOP,
  ...
}
```

Enums like this are *policy hooks*, not decoration.

---

## 5. The correct resolution model (this is the key idea)

### Strategy resolution happens **once**, but via a resolver

Conceptually:

```
Pipeline
  └── StrategyResolver
        ├── Global config
        ├── DirectiveKind overrides
        └── Directive-specific overrides
```

So the fulcrum is *singular*, but its decision logic is layered.

---

## 6. Minimal interface adjustment to support this cleanly

You already have almost everything you need.

### Extend `GvsCompileStrategy` slightly

```ts
export interface GvsCompileStrategy {
  readonly name: string;

  supportsDirective(
    def: GvsDirectiveDef,
    kind: GvsDirectiveKind
  ): boolean;

  createElement(ctx: GvsElementFactoryContext): GvsElement;
}
```

Now strategies can say:

* “I support conditionals but not loops”
* “I am only valid for EVENT directives”

No branching elsewhere.

---

### Introduce a resolver (not a second fulcrum)

```ts
export interface GvsStrategyResolver {
  resolve(
    def: GvsDirectiveDef,
    runtime: GvsRuntimeConfig
  ): GvsCompileStrategy;
}
```

This resolver lives **inside the pipeline**, not inside directives.

---

## 7. How this plays out in practice (POC-friendly)

For your current goal (`useInlineJs` for conditionals):

```ts
resolve(def, config) {
  if (
    def.kind === GvsDirectiveKind.CONDITIONAL &&
    config.useInlineJs
  ) {
    return InlineJsStrategy;
  }

  return TemplateStrategy;
}
```

That’s it.

No directive knows *why* it got a strategy.
It just receives one.

---

## 8. Why this aligns perfectly with the original conditional problem

Recall the original failure:

> *Nodes dropped during compilation were not cached nor retrievable.*

This happened because:

* The pipeline made destructive decisions
* Without preserving a semantic representation

By placing the fulcrum at the pipeline:

* Conditional semantics are preserved
* Strategy determines *how* branches materialize
* Inline JS can regenerate DOM without caching templates

And crucially:

> **All branches in a conditional group are governed by the same strategy resolution.**

That’s impossible to guarantee at directive level.

---

## 9. Mental model (diagram in words)

Think of it like this:

```
Pipeline = Constitution
StrategyResolver = Judiciary
Directive = Citizen
```

* The constitution decides *how decisions are made*
* The judiciary interprets policy per case
* Citizens don’t decide how laws work

That’s the architectural cleanliness you’re aiming for.

---

## 10. Final position (crisp)

* ✅ **Fulcrum** → `GvsPipelineService`
* ✅ **Strategy resolution** → layered (global → kind → directive)
* ❌ **Directive-level fulcrum** → rejected
* ❌ **Pure global toggle** → insufficient

This gives you:

* A clean POC path
* A refactor-friendly future
* A diagrammable architecture
* And a system that explains *itself*

If you want, next we can:

* Formalize `GvsStrategyResolver`
* Wire it into your existing pipeline code
* Or sketch the exact conditional POC flow using this model

Just say the word.
