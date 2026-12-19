
This is a **very good pause**, and you’re absolutely right to call it *before* creating more classes. What you’re feeling is a classic signal:

> *“We are still on the right conceptual track, but we’ve lost the mental map.”*

Let’s rebuild that map **diagram-first**, not code-first.

I’ll do this in three layers:

1. **Architectural positions (static diagram in words)**
2. **Basic / conceptual sequence diagram** (conditional encountered, inline-JS path)
3. **Detailed sequence diagram** (explicitly placing *every existing class* you listed)

No new classes will be invented here. This is about **placing what already exists**.

---

# 1. Architectural View — Where Each Thing Lives

Think in **four horizontal layers**. This is the key simplification.

```
┌────────────────────────────────────────────┐
│  A. Orchestration / Pipeline               │
└────────────────────────────────────────────┘
┌────────────────────────────────────────────┐
│  B. Directive Semantics (WHAT it means)    │
└────────────────────────────────────────────┘
┌────────────────────────────────────────────┐
│  C. Element Materialization (HOW rendered) │
└────────────────────────────────────────────┘
┌────────────────────────────────────────────┐
│  D. Runtime Resolution (WHEN active)       │
└────────────────────────────────────────────┘
```

Now let’s **anchor every class** you listed into one of these layers.

---

## A. Orchestration / Pipeline (Flow control)

These classes **do not own semantics**. They sequence work.

* `gvs.service.ts`
* `gvs-pipeline.service.ts`
* `gvs-template-compiler.service.ts`
* `gvs-template-engine.service.ts`
* `gvs-template-context.service.ts`
* `gvs-trace.service.ts`

📌 **Responsibility**
“Walk the DOM, invoke directives, coordinate compile & runtime.”

They should never know *what* an `if` means.

---

## B. Directive Semantics (Declarative meaning)

These classes answer: **“What does this directive represent?”**

* `gvs-directive.service.ts`
* `gvs-directive-registry.service.ts`

Concrete directives:

* `gvs-if-directive.service.ts`
* `gvs-else-if-directive.service.ts`
* `gvs-default-directive.service.ts`
* `gvs-switch-directive.service.ts`
* `gvs-case-directive.service.ts`
* `gvs-for-directive.service.ts`
* `gvs-slot-directive.service.ts`
* `gvs-block-directive.service.ts`
* `gvs-fragment-directive.service.ts`
* `gvs-on-directive.service.ts`

📌 **Responsibility**

* Parse attributes
* Emit **compile-time intent**
* Never touch DOM insertion/removal directly

This is where **conditional participation metadata** is born — not resolution.

---

## C. Element Materialization (Strategy-dependent)

These answer: **“How do we turn intent into something runnable?”**

Factories:

* `gvs-element-factory.service.ts`
* `gvs-inline-js-element-factory.service.ts`
* `gvs-template-element-factory.service.ts`
* `gvs-static-element-factory.service.ts`

Concrete elements:

* `gvs-inline-js-element.service.ts`
* `gvs-template-element.service.ts`
* `gvs-static-element.service.ts`

📌 **Responsibility**

* Produce `GvsElement`
* Attach anchor
* Bind lifecycle methods
* Strategy-specific DOM handling

They **do not decide whether an element is active**.

---

## D. Runtime Resolution (Stateful decisions)

These answer: **“Which branch is active *now*?”**

* `gvs-conditional-element.service.ts`
* `gvs-default-conditional-group-builder.service.ts`
* `gvs-default-element-resolver.service.ts`

📌 **Responsibility**

* Group conditionals
* Evaluate predicates
* Mount / unmount elements

This layer is where **conditions become behavior**.

---

# 2. Basic / Conceptual Sequence Diagram

### (*Inline JS, conditional encountered*)

This is the **mental model you should be able to explain on a whiteboard in 60 seconds**.

```
DOM Scan
  |
  v
Pipeline
  |
  v
Directive detected (*gvsIf)
  |
  v
Directive emits "conditional participation"
  |
  v
Element Factory is asked to create element
  |
  v
Inline-JS Element is created (inactive)
  |
  v
Conditional Group Builder groups IF / ELSE / DEFAULT
  |
  v
Runtime starts
  |
  v
Resolver evaluates condition
  |
  v
One branch mounts, others unmount
```

Key idea:

> **Nothing renders immediately just because it was encountered.**

---

# 3. Detailed Sequence Diagram (With Your Actual Classes)

Now the same flow, but **every step tied to a class you already have**.

---

### ① Compilation Phase

```
gvs.service
  |
  v
gvs-pipeline.service
  |
  v
gvs-template-compiler.service
  |
  v
gvs-directive-registry.service
```

Registry finds `gvs-if-directive.service`.

---

### ② Directive Semantics

```
gvs-if-directive.service
  |
  |-- parses expression
  |-- assigns groupId
  |-- role = "if"
  v
gvs-template-context
```

No DOM changes yet.

---

### ③ Element Creation (Inline JS Strategy)

```
gvs-element-factory.service
  |
  v
gvs-inline-js-element-factory.service
  |
  v
gvs-inline-js-element.service
```

Result:

* Element has `anchor`
* Element has `conditional participation`
* Element is **not mounted**

---

### ④ Conditional Group Assembly (Compile-time)

```
gvs-default-conditional-group-builder.service
```

This service:

* Collects IF / ELSE-IF / DEFAULT
* Orders them
* Produces a **conditional group**

No evaluation yet.

---

### ⑤ Runtime Initialization

```
gvs-template-engine.service
  |
  v
gvs-runtime-context
```

Runtime state becomes available.

---

### ⑥ Runtime Resolution (Critical Step)

```
gvs-default-element-resolver.service
  |
  v
gvs-conditional-element.service
```

Resolver:

1. Evaluates IF
2. If false → ELSE-IF
3. If none → DEFAULT

---

### ⑦ DOM Effects

```
gvs-inline-js-element.service
  |
  |-- mount()
  |-- unmount()
```

Only **one branch’s elements are mounted**.

---

# 4. Why It *Feels* Like Too Many Classes (But Isn’t Yet)

Right now, classes feel excessive because:

* The **diagram wasn’t explicit**
* Responsibilities are correct but **not visually grouped**
* Some services are “thin” by design (placeholders for consolidation later)

The architecture is actually **very clean**, but the mental compression hasn’t happened yet.

That compression will happen when:

* `*if / *else-if / *default` collapse into **one conditional directive family**
* Group builder + resolver become a single **ConditionalEngine**
* Inline/template factories unify behind one façade

⚠️ Doing that **now** would be premature. You were right to delay it.

---

# 5. What We Should Do Next (Before Writing More Code)

Before defining *any* new class, we should:

1. **Freeze this diagram** as canonical
2. **Annotate each existing service** with:

   * Layer (A–D)
   * Compile-time or runtime
3. **Refactor only names**, not behavior, if needed

👉 My recommendation for the *next step*:

* Walk through **one full `*gvsIf` lifecycle** using *only interfaces*, no implementations
* Confirm every method belongs in the layer it lives in

If you want, next we can:

* Produce an **ASCII UML-style sequence diagram**
* Or annotate your `tree` output with layer tags
* Or identify **which classes are candidates for future consolidation**

Just tell me where you want to zoom in.

Glad that helped — this is exactly the right moment to “lock the picture in the head” 👍
Below is a **detailed Mermaid sequence diagram** for **processing a conditional directive (`*gvsIf / *gvsElseIf / *gvsDefault`) using `useInlineJs`**.

I’ve kept it **faithful to your current class set**, and I’ve been very deliberate about *who talks to whom* so this doubles as an architectural contract.

You can paste this directly into any Mermaid-compatible viewer.

---

## Detailed Mermaid Sequence Diagram

### *Conditional Directive Processing (Inline JS Strategy)*

```mermaid
sequenceDiagram
    autonumber

    %% ─────────────────────────────────────────────
    %% ORCHESTRATION / PIPELINE
    %% ─────────────────────────────────────────────
    participant GVS as gvs.service
    participant Pipeline as gvs-pipeline.service
    participant Compiler as gvs-template-compiler.service
    participant Registry as gvs-directive-registry.service
    participant Trace as gvs-trace.service

    %% ─────────────────────────────────────────────
    %% DIRECTIVE SEMANTICS
    %% ─────────────────────────────────────────────
    participant IfDir as gvs-if-directive.service
    participant ElseIfDir as gvs-else-if-directive.service
    participant DefaultDir as gvs-default-directive.service

    %% ─────────────────────────────────────────────
    %% ELEMENT MATERIALIZATION
    %% ─────────────────────────────────────────────
    participant Factory as gvs-element-factory.service
    participant InlineFactory as gvs-inline-js-element-factory.service
    participant StaticFactory as gvs-static-element-factory.service
    participant InlineEl as gvs-inline-js-element.service
    participant StaticEl as gvs-static-element.service

    %% ─────────────────────────────────────────────
    %% CONDITIONAL GROUPING & RESOLUTION
    %% ─────────────────────────────────────────────
    participant GroupBuilder as gvs-default-conditional-group-builder.service
    participant Resolver as gvs-default-element-resolver.service
    participant CondEl as gvs-conditional-element.service

    %% ─────────────────────────────────────────────
    %% RUNTIME
    %% ─────────────────────────────────────────────
    participant Runtime as gvs-runtime-context
    participant Engine as gvs-template-engine.service


    %% =================================================
    %% COMPILATION PHASE
    %% =================================================
    GVS ->> Pipeline: processTemplate(root)
    Pipeline ->> Compiler: compile(root)
    Compiler ->> Trace: stage(STRUCTURE)

    Compiler ->> Registry: findDirectives(node)
    Registry -->> Compiler: [gvsIf, gvsElseIf, gvsDefault]

    %% =================================================
    %% DIRECTIVE SEMANTICS (IF)
    %% =================================================
    Compiler ->> IfDir: compile()
    IfDir ->> IfDir: parse condition expression
    IfDir ->> Compiler: emit ConditionalCompileMeta<br/>(groupId, role=if, expression)

    %% =================================================
    %% DIRECTIVE SEMANTICS (ELSE-IF)
    %% =================================================
    Compiler ->> ElseIfDir: compile()
    ElseIfDir ->> ElseIfDir: parse condition expression
    ElseIfDir ->> Compiler: emit ConditionalCompileMeta<br/>(groupId, role=else-if, expression)

    %% =================================================
    %% DIRECTIVE SEMANTICS (DEFAULT)
    %% =================================================
    Compiler ->> DefaultDir: compile()
    DefaultDir ->> Compiler: emit ConditionalCompileMeta<br/>(groupId, role=default)

    %% =================================================
    %% ELEMENT CREATION (INLINE JS STRATEGY)
    %% =================================================
    Compiler ->> Factory: createElement(ctx)
    Factory ->> InlineFactory: supports(ctx)?
    InlineFactory -->> Factory: true

    Factory ->> InlineFactory: create(ctx)
    InlineFactory ->> InlineEl: new InlineJsElement(anchor, conditional)
    InlineEl -->> Factory: GvsElement

    %% Static content fallback
    Factory ->> StaticFactory: supports(ctx)?
    StaticFactory -->> Factory: true
    StaticFactory ->> StaticEl: new StaticElement(anchor, conditional)

    %% =================================================
    %% CONDITIONAL GROUP BUILDING (COMPILE-TIME)
    %% =================================================
    Compiler ->> GroupBuilder: register(element, conditionalMeta)
    GroupBuilder ->> GroupBuilder: group by groupId
    GroupBuilder ->> GroupBuilder: order branches (if → else-if → default)

    %% =================================================
    %% RUNTIME INITIALIZATION
    %% =================================================
    GVS ->> Engine: start()
    Engine ->> Runtime: createRuntimeContext()

    %% =================================================
    %% CONDITIONAL RESOLUTION (RUNTIME)
    %% =================================================
    Engine ->> Resolver: resolve(groupId, runtime)

    Resolver ->> CondEl: test(ctx) [IF]
    CondEl -->> Resolver: false

    Resolver ->> CondEl: test(ctx) [ELSE-IF]
    CondEl -->> Resolver: true

    %% =================================================
    %% DOM EFFECTS
    %% =================================================
    Resolver ->> InlineEl: mount(ctx)
    Resolver ->> InlineEl: unmount() [inactive branches]

    Note over Resolver,InlineEl: Exactly one branch is mounted.<br/>All others are unmounted.

```

---

## How to Read This Diagram (Important)

### Vertical slices = architectural layers

* **Top** → orchestration
* **Middle** → directive semantics
* **Lower-middle** → element creation
* **Bottom** → runtime behavior

No arrows violate layer boundaries — this is a *very* good sign.

---

## Key Architectural Truths This Diagram Locks In

### 1. Directives never mount DOM

They **only describe intent**.

### 2. Factories never evaluate conditions

They **only materialize elements**.

### 3. Resolver is the only place where:

* Conditions are evaluated
* DOM visibility changes

### 4. Inline vs Template is isolated

Only the **factory + element pair** changes.

---

## Why This Diagram Will Save You Later

When you later say:

> “We have too many classes”

You’ll be able to:

* Merge **GroupBuilder + Resolver** safely
* Collapse `if / else-if / default` directives
* Replace Inline + Template factories with a single polymorphic one

…without breaking the mental model, because **the arrows stay the same**.

---

If you want next, I can:

* Produce a **class-to-layer table** (one-liner per class)
* Show a **collapsed future diagram** (post-consolidation)
* Or do the same diagram for `*gvsFor` to compare patterns

Just point 👇

---

27th Jan 2026: Update of 'useInlineJs' conceptual design (Ref: 0057-D-gvs-proposed-poc-2.md):

---

### ❌ What `useInlineJs` is NOT

* It is **not** “recompile but safer”
* It is **not** “recreate DOM from logic on every state change”
* It is **not** incremental compilation either

### ✅ What `useInlineJs` IS

* A **single compilation**
* That **emits runtime JS**
* Which **owns the conditional group forever**
* And **reacts to state changes without pipeline involvement**

Once compiled:

* the pipeline is done
* the DOM is no longer the source of truth
* the *generated JS is*

This matches *exactly* what you described in your prompt.

---

## 2️⃣ Reconciling this with the existing fulcrum (no changes needed)

Good news:
**nothing we decided about the fulcrum needs to change.**

Why?

Because the fulcrum was never about *when* compilation happens.
It was about **who decides the strategy**.

The fulcrum still does this:

```text
Pipeline
 └── StrategyResolver
      ├── Global config
      ├── DirectiveKind (CONDITIONAL)
      └── Directive override
```

What changes is **what the selected strategy does**.

So:

* `useTemplate` strategy → DOM-based, may need recompilation
* `useInlineJs` strategy → *codegen*, one-time compile

Same fulcrum.
Different execution semantics.

That’s clean.

---

## 3️⃣ Mapping your prompt + Gemini response into Corpdesk/GVS terms

Gemini’s response is close, but we need to **translate it into GVS language** and align it with Corpdesk services/models.

Let’s do that explicitly.

---

### 3.1 Conceptual alignment table

| Gemini Term       | Corpdesk / GVS Equivalent        |
| ----------------- | -------------------------------- |
| Compiler Service  | `GvsPipelineService` + strategy  |
| Conditional Group | `GvsConditionalGroupDescriptor`  |
| Branch Meta       | `GvsConditionalBranchDescriptor` |
| Inline Script     | `InlineJsStrategy` output        |
| Context (`ctx`)   | `GvsRuntimeContext.controller`   |
| Anchor div        | `GvsAnchorNode` / comment marker |

So we are **not replacing** the pipeline —
we are **changing the product of one strategy**.

---

## 4️⃣ How `useInlineJs` integrates into the existing pipeline

Let’s walk the real flow, using *your actual services*.

### Step 1: MenuService remains unchanged ✅

This line still runs **once**:

```ts
window.GvsTemplateEngineService.compile({
  root: contentEl,
  controller,
});
```

That is **correct and necessary**.

The key change is:

> under `useInlineJs`, this call happens **only on initial render**, not on state change.

Your current demo calls it again — that’s fine *for now* — but becomes unnecessary once events exist.

---

### Step 2: Pipeline resolves strategy (unchanged)

In `GvsPipelineService.run()`:

* directives are discovered
* directive kind is `CONDITIONAL`
* runtime config says `useInlineJs: true`
* resolver returns:

```ts
InlineJsConditionalStrategy
```

Nothing else changes.

---

### Step 3: Conditional directives do NOT prune DOM destructively

This is important.

Under `useInlineJs`:

* we **do not drop siblings and forget them**
* we **do not depend on future DOM scans**

Instead, during compilation:

1. The conditional group is **identified**
2. The group is **captured as a semantic object**
3. The original DOM nodes are **replaced with a stable anchor**
4. A `<script>` block is **emitted once**

This is the crucial shift.
