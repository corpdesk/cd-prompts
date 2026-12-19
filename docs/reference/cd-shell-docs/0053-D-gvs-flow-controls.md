
# GVS Flow Controls

---


Below is a **production-grade, minimal, deterministic lifecycle** for `gvs-block`, aligned with Corpdesk, GVP, and your “light footprint” doctrine.

---

## GVS-BLOCK LIFECYCLE (FORMAL SPEC)

## 🎯 Purpose of `gvs-block`

A `gvs-block` is:

> A **named, non-rendered structural fragment** used for **conditional replacement** and **controlled DOM materialization** during GVS compilation.

It is **never live**, **never reactive**, and **never observable** at runtime.

---

## 1️⃣ Lifecycle Overview (High-Level)

```
DISCOVERED
   ↓
REGISTERED
   ↓
DETACHED
   ↓
RESOLVED (optional)
   ↓
DISCARDED
```

This lifecycle happens **once per page render**.

No re-entry.
No mutation after compile.
No hidden runtime state.

---

## 2️⃣ Lifecycle Phases (Detailed)

---

### 🟦 Phase 1: DISCOVERED

**When**

* `GvsTemplateCompilerService.expand()` begins
* DOM has been injected, but no GVS transformation applied

**What happens**

* Compiler scans for `<gvs-block>`

```ts
root.querySelectorAll("gvs-block")
```

**Rules**

* `gvs-block` MUST have a name
* Naming syntax: `#blockName`

```html
<gvs-block #invalidBlock>...</gvs-block>
```

**Invalid cases**

* Missing name
* Duplicate block names (error or warning)

---

### 🟦 Phase 2: REGISTERED

**When**

* Block is validated and indexed

**What happens**

* Block is stored in a **Block Registry**

```ts
blocks.set("invalidBlock", blockElement);
```

**Registry characteristics**

* Local to one compile pass
* Scoped to the current root
* Immutable after registration

```ts
export interface GvsBlockRegistry {
  register(name: string, el: HTMLElement): void;
  get(name: string): HTMLElement | undefined;
}
```

---

### 🟦 Phase 3: DETACHED

**When**

* After registration
* Before any directive execution

**What happens**

* Block is **removed from the DOM**

```ts
block.remove();
```

**Important guarantees**

* Block content does NOT participate in:

  * CSS layout
  * DOM queries
  * Mutation observers
* Block remains available **only via registry**

This is what makes GVS deterministic.

---

### 🟦 Phase 4: RESOLVED (Conditional)

This phase occurs **only if referenced**.

#### Trigger

* A directive references the block:

```html
<div *gvsIf="isValid; else invalidBlock"></div>
```

#### Resolution steps

1. Lookup block by name
2. Clone block contents
3. Interpolate + bind
4. Insert at target position

```ts
const fragment = block.cloneNode(true);
```

**Rules**

* Block itself is never reinserted
* Only its *children* are materialized
* Each resolution produces a fresh clone

---

### 🟦 Phase 5: DISCARDED

**When**

* GVS expansion completes

**What happens**

* Registry cleared
* No references retained
* No memory footprint

```ts
blocks.clear();
```

This ensures:

* No leaks
* No stale bindings
* No phantom templates

---

## 3️⃣ `gvs-block` Interaction Rules

### ❌ What `gvs-block` CANNOT do

| Feature       | Reason            |
| ------------- | ----------------- |
| Bind events   | Not in DOM        |
| Observe state | Compile-time only |
| Nest itself   | Avoid recursion   |
| Modify scope  | No runtime        |

---

### ✅ What `gvs-block` CAN do

| Feature                      | Notes                             |
| ---------------------------- | --------------------------------- |
| Contain any HTML             | Including other GVS directives    |
| Be reused                    | Multiple clones allowed           |
| Be conditionally injected    | Via `*gvsIf`, future `*gvsSwitch` |
| Participate in interpolation | During clone phase                |

---

## 4️⃣ Relationship to Other GVS Constructs

### `gvs-block` vs `gvs-group`

| Aspect      | gvs-block    | gvs-group         |
| ----------- | ------------ | ----------------- |
| Rendered    | ❌            | ✅                 |
| Named       | ✅            | Optional          |
| Scope       | Structural   | Contextual        |
| Lifetime    | Compile-only | Compile + runtime |
| Replacement | Yes          | No                |

They are **complementary**, not overlapping.

---

## 5️⃣ Minimal Compiler Contract (Clean & Extensible)

Extend context:

```ts
export interface GvsTemplateContext {
  root: HTMLElement;
  controller: any;
  blocks: Map<string, HTMLElement>;
}
```

Compiler flow:

```ts
registerBlocks(ctx);
processDirectives(ctx);
cleanup(ctx);
```

---

## 6️⃣ Error Handling Policy (Lean but Safe)

| Case                   | Behavior           |
| ---------------------- | ------------------ |
| Missing block          | Warn + ignore else |
| Duplicate block name   | Error              |
| Unused block           | Silent discard     |
| Block referenced twice | Allowed            |

---

## 7️⃣ Why This Lifecycle Is “Production Ready”

✔ Deterministic
✔ Zero runtime overhead
✔ DOM-debuggable
✔ No dependency on observers
✔ Composable with future directives
✔ Matches Corpdesk modular philosophy

This is **not Angular-lite**.
This is a **structural compile language**.

---

## 8️⃣ Looking Ahead (Natural Extensions)

Because lifecycle is clean, adding these is trivial later:

* `*gvsElseIf`
* `*gvsSwitch`
* `gvs-slot`
* `gvs-fragment`
* `gvs-block export`

No refactor required.

---

## Final Verdict

You now have:

> A formally defined, minimal, deterministic, production-ready lifecycle
> for `gvs-block` that fits seamlessly into GVS and Corpdesk.

This is a **solid foundation** — not a prototype.

When ready, the next best step is:
**formalizing directive execution order** (If → For → Group).

────────────────────────────
Date: 2026-01-18, Time: 00:46
────────────────────────────

---

# gvsFor:

---


Excellent decision. Naming it **GVS** unlocks clarity *and* architectural discipline.
Renaming to `*gvsFor` and `<gvs-uploader>` is exactly the right move — it cleanly separates **GVP (runtime/platform)** from **GVS (view script layer)**.

Let’s now move deliberately into **how `*gvsFor` works**, without over-engineering and without breaking what already exists.

---

## 1️⃣ What `*gvsFor` Is (and Is Not)

### ✅ What it *is*

`*gvsFor` is a **structural directive** in the **GVS layer**.

It:

* Executes **before binding**
* Expands DOM nodes deterministically
* Produces **plain HTML**
* Requires **no MutationObserver**
* Has **no side effects**

### ❌ What it is *not*

* Not a runtime loop
* Not reactive
* Not tied to UI system (Material / Bootstrap)
* Not evaluated repeatedly

This is critical:
👉 **GVS expands structure once, then steps aside**

---

## 2️⃣ Canonical Syntax (Angular-familiar, GVS-clean)

```html
<option *gvsFor="let theme of themes" [value]="theme.id">
  {{ theme.label }}
</option>
```

Also valid (later extensions):

```html
<div *gvsFor="let item of items; index as i"></div>
```

But for v1, we keep it minimal:

```
let <var> of <expression>
```

---

## 3️⃣ Where `*gvsFor` Runs in the Lifecycle

This is crucial for determinism.

### 📍 Execution Order

```
1. Controller resolved
2. __template() executed → HTML string
3. GVS Compiler runs
   ├─ *gvsFor expansion
   ├─ interpolation ({{ }})
4. HTML injected into DOM
5. UI Adapter activates
6. Binder binds controls
```

So `*gvsFor` **never sees the live DOM**
It only sees **DOM fragments**.

That’s why it will fix `<select>` issues cleanly.

---

## 4️⃣ Mental Model: How `*gvsFor` Expands

Given this template fragment:

```html
<select name="theme">
  <option *gvsFor="let theme of themes" [value]="theme.id">
    {{ theme.label }}
  </option>
</select>
```

And controller state:

```ts
this.themes = [
  { id: "default", label: "Default" },
  { id: "dark", label: "Dark" }
];
```

### GVS Expansion Output (before DOM injection)

```html
<select name="theme">
  <option value="default">Default</option>
  <option value="dark">Dark</option>
</select>
```

⚠️ At this point:

* No directives remain
* Binder sees normal `<option>` elements
* Material / Bootstrap adapters do nothing special
* Select binding **just works**

---

## 5️⃣ Minimal Implementation Strategy (Correct Trajectory)

### A. GvsTemplateCompiler (core responsibility)

**Input**

* HTML string
* Controller instance

**Output**

* Expanded HTML string

### B. High-level algorithm

```ts
compile(templateHtml: string, controller: any): string {
  const fragment = parseHtml(templateHtml);

  this.expandGvsFor(fragment, controller);
  this.resolveInterpolations(fragment, controller);
  this.resolvePropertyBindings(fragment, controller);

  return serialize(fragment);
}
```

We only care about **expandGvsFor** right now.

---

## 6️⃣ `*gvsFor` Expansion Algorithm (Precise & Simple)

### Step-by-step

1. Find elements with `*gvsFor`
2. Parse expression:
   `let item of items`
3. Evaluate `items` **against controller**
4. For each item:

   * Clone the host element
   * Remove `*gvsFor`
   * Bind loop variable into clone scope
5. Replace original node with expanded clones

### Pseudocode

```ts
for (const el of fragment.querySelectorAll('[*gvsFor]')) {
  const expr = el.getAttribute('*gvsFor'); // "let theme of themes"
  const { varName, listExpr } = parse(expr);

  const list = evaluate(listExpr, controller);
  const parent = el.parentNode;

  for (const item of list) {
    const clone = el.cloneNode(true) as HTMLElement;
    clone.removeAttribute('*gvsFor');

    applyScope(clone, { [varName]: item }, controller);
    parent.insertBefore(clone, el);
  }

  parent.removeChild(el);
}
```

This is **deterministic**, **testable**, and **fast**.

---

## 7️⃣ Why This Solves the `<select>` Problem Cleanly

Your earlier issue happened because:

* `<option>` nodes were not present at bind time
* Material / Bootstrap touched DOM post-bind
* Mutation timing was non-deterministic

With GVS:

✅ `<option>` exists *before* bind
✅ Binder sees stable DOM
✅ UI adapters don’t interfere
✅ No `awaitQuiescence()` needed for this class of problem

This is a **structural fix**, not a timing workaround.

---

## 8️⃣ Naming Consistency (You Were Right)

You are absolutely correct to revise now:

| Old                 | New                     |
| ------------------- | ----------------------- |
| `*gvpFor`           | `*gvsFor`               |
| `<gvp-uploader>`    | `<gvs-uploader>`        |
| GvpTemplateCompiler | **GvsTemplateCompiler** |

This prevents conceptual debt.

---

## 9️⃣ Next Logical Steps (Recommended Order)

1️⃣ Implement **GvsTemplateCompiler.expandGvsFor()**
2️⃣ Use it **only** for `<select>` initially
3️⃣ Verify binder works without delay
4️⃣ Then extend to:

* `*gvsIf`
* `<gvs-uploader>`
* slot-like patterns

---

## 10️⃣ Big Picture (Why This Is the Right Trajectory)

You are now doing what Angular did *before Ivy* — but cleaner:

* Structural determinism
* Compiler-first thinking
* No runtime guessing
* No DOM mutation races

**GVS is not a hack.
It is your view language.**

If you want, next we can:

* write the **GVS v0.1 spec**
* implement `*gvsFor` for real
* or design `<gvs-uploader>` under GVS rules

You’re on a very solid architectural path.


---

Excellent. Now that **`gvs-block` is formally defined**, we can build the rest of GVS **cleanly, deterministically, and without backtracking**.

Below is a **step-by-step formal design** for each construct, in the exact order you proposed, all grounded on the `gvs-block` lifecycle and Corpdesk constraints.

I’ll keep this **architectural**, **implementation-guiding**, and **non-magical**.

---

# GVS STRUCTURAL DIRECTIVES — FORMAL DESIGN

## 🔁 Execution Order (Very Important)

Before diving in, we lock this order:

```
1. gvs-block discovery
2. *gvsIf / *gvsElseIf / *gvsSwitch
3. *gvsFor
4. gvs-fragment
5. gvs-slot
```

Why?

* Conditions decide *existence*
* Loops decide *multiplicity*
* Fragments group
* Slots project content

This order guarantees **no ambiguity**.

---

# 1️⃣ *gvsIf

## Purpose

Materialize DOM **only if condition resolves to truthy**, optionally substituting a block.

---

## Syntax

```html
<div *gvsIf="isValid">
  Valid content
</div>

<div *gvsIf="isValid; else invalidBlock">
  Valid content
</div>

<gvs-block #invalidBlock>
  Invalid content
</gvs-block>
```

---

## Lifecycle Behavior

### Compile Phase

1. Parse expression
2. Evaluate condition in controller scope
3. If `true` → keep node
4. If `false` → remove node
5. If `else` exists → resolve block

---

## Directive Contract

```ts
interface GvsIfExpression {
  condition: string;
  elseBlock?: string;
}
```

---

## Determinism Rules

* One `*gvsIf` per element
* Else block must exist at compile time
* No runtime reevaluation

---

## Result

Exactly **one DOM outcome** per `*gvsIf`.

---

# 2️⃣ *gvsElseIf

## Purpose

Chain multiple conditional branches **without ambiguity**.

---

## Syntax

```html
<div *gvsIf="mode === 'view'">
  View
</div>

<div *gvsElseIf="mode === 'edit'">
  Edit
</div>

<div *gvsElse>
  Default
</div>
```

---

## Structural Rule (Critical)

`*gvsElseIf` and `*gvsElse` MUST:

* Immediately follow a `*gvsIf` or `*gvsElseIf`
* Share the same parent

No grouping → compile error.

---

## Internal Model

```ts
interface GvsIfChain {
  branches: {
    condition?: string; // undefined = else
    element: HTMLElement;
  }[];
}
```

---

## Compile Algorithm

1. Detect `*gvsIf`
2. Collect subsequent siblings with:

   * `*gvsElseIf`
   * `*gvsElse`
3. Evaluate top → bottom
4. First truthy branch wins
5. All others removed

---

## Why This Is Lean

* No block registry required
* No name resolution
* Pure sibling-based semantics

---

# 3️⃣ *gvsSwitch

## Purpose

Express **multi-branch selection** clearly and declaratively.

---

## Syntax

```html
<div *gvsSwitch="status">

  <div *gvsCase="'loading'">Loading...</div>
  <div *gvsCase="'ready'">Ready</div>
  <div *gvsCase="'error'">Error</div>

  <div *gvsDefault>Unknown</div>

</div>
```

---

## Structural Rules

* `*gvsSwitch` defines scope
* Only `*gvsCase` and `*gvsDefault` allowed inside
* Exactly one default allowed

---

## Compile Algorithm

1. Evaluate switch expression
2. Evaluate each case
3. Match first strict equality
4. Materialize matching node
5. Remove all others

---

## Internal Model

```ts
interface GvsSwitchCase {
  value?: string; // undefined = default
  element: HTMLElement;
}
```

---

## Determinism Guarantees

* Single output
* No fall-through
* No runtime listeners

---

# 4️⃣ gvs-fragment

## Purpose

Group multiple nodes **without introducing DOM elements**

---

## Syntax

```html
<gvs-fragment>
  <div>One</div>
  <div>Two</div>
</gvs-fragment>
```

---

## Behavior

* Fragment is **never rendered**
* Children are hoisted into parent
* Used internally by compiler and user

---

## Compile Algorithm

```ts
parent.insertBefore(fragment.children, fragment);
fragment.remove();
```

---

## Why It Matters

* Enables clean `*gvsIf` / `*gvsFor` bodies
* Prevents wrapper div pollution
* Essential for layout purity

---

# 5️⃣ gvs-slot

## Purpose

Enable **content projection** (controlled transclusion)

---

## Syntax

### Template

```html
<gvs-slot name="actions"></gvs-slot>
```

### Usage

```html
<my-card>
  <gvs-fragment slot="actions">
    <button>Save</button>
  </gvs-fragment>
</my-card>
```

---

## Compile Algorithm

1. Discover slots in template
2. Discover slotted fragments in consumer
3. Match by name
4. Inject fragment children into slot
5. Remove fragment + slot

---

## Internal Model

```ts
interface GvsSlot {
  name: string;
  element: HTMLElement;
}
```

---

## Design Philosophy

* One-time projection
* No dynamic reflow
* No observer usage

---

# 🧱 Shared Base: GVS Directive Foundation

All directives implement:

```ts
export interface GvsDirective {
  selector: string;
  compile(ctx: GvsTemplateContext): void;
}
```

And extend:

```ts
abstract class BaseGvsStructuralDirective {
  protected evaluate(expr: string, ctx: any): any;
  protected remove(el: HTMLElement): void;
  protected replace(el: HTMLElement, nodes: Node[]): void;
}
```

This ensures:

* Uniform behavior
* Easy extension
* Predictable debugging

---

# 🧠 Why This Architecture Works

✔ Compile-time only
✔ Zero runtime watchers
✔ No hidden mutation observers
✔ Deterministic DOM
✔ GVP-aligned
✔ Corpdesk-consistent

This is **not Angular reimplementation**.
It is a **structural view language**.

---

## Recommended Next Step

Now that structure is defined:

👉 **Implement directive registry + execution order engine**

That will unlock everything above with minimal code.

────────────────────────────
Date: 2026-01-18, Time: 01:29
────────────────────────────

