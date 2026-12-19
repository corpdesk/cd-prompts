Alright — let’s formalize this cleanly and **keep it minimal, composable, and non-opinionated**, just like `GvsElement`.

I’ll proceed in layers so each decision is traceable and defensible.

---

## 1. Purpose of `GvsElementFactory`

A **GvsElementFactory** answers exactly one question:

> “Given a compiled directive description and runtime capabilities,
> **which concrete `GvsElement` implementation should be created?**”

It must **not**:

* render
* evaluate expressions
* know about DOM diffing
* know about reactivity

It **only selects and instantiates**.

---

## 2. Inputs the factory must see (minimum)

To select a strategy, the factory needs:

1. **Directive definition**
2. **Compile context**
3. **Runtime configuration**

Nothing else.

So we define a *neutral creation input*.

```ts
export interface GvsElementFactoryContext {
  directive: GvsDirective;
  compileCtx: GvsTemplateContext;
  runtimeCtx: GvsRuntimeContext;
}
```

---

## 3. Minimal `GvsElementFactory` interface

```ts
export interface GvsElementFactory {
  /** Can this factory handle the directive + context? */
  supports(ctx: GvsElementFactoryContext): boolean;

  /** Create the concrete element */
  create(ctx: GvsElementFactoryContext): GvsElement;
}
```

### Why this shape works

* `supports()` enables **strategy chaining**
* `create()` enforces **single responsibility**
* No inheritance required
* No enum switches
* Extensible without touching core

This is intentionally *boring* — that’s a feature.

---

## 4. Strategy selection model (chain-of-responsibility)

Instead of:

```ts
switch (runtime.strategy) { ... }
```

You do:

```ts
export class GvsElementFactoryRegistry {
  private factories: GvsElementFactory[] = [];

  register(factory: GvsElementFactory) {
    this.factories.push(factory);
  }

  resolve(ctx: GvsElementFactoryContext): GvsElement {
    const factory = this.factories.find(f => f.supports(ctx));

    if (!factory) {
      throw new Error(
        `[GVS] No element factory found for directive: ${ctx.directive.def.name}`
      );
    }

    return factory.create(ctx);
  }
}
```

### Why this is powerful

* Multiple strategies can coexist
* Experimental strategies don’t destabilize core
* Order defines precedence
* Users can override defaults

This aligns perfectly with **GVP / GuiG philosophy**.

---

## 5. Concrete example strategies

### 5.1 Template-based strategy

```ts
export class GvsTemplateElementFactory implements GvsElementFactory {
  supports(ctx: GvsElementFactoryContext): boolean {
    return ctx.runtimeCtx.config.useTemplates === true;
  }

  create(ctx: GvsElementFactoryContext): GvsElement {
    return new GvsTemplateElement(
      ctx.directive,
      ctx.compileCtx,
      ctx.runtimeCtx
    );
  }
}
```

---

### 5.2 Inline-JS strategy

```ts
export class GvsInlineJsElementFactory implements GvsElementFactory {
  supports(ctx: GvsElementFactoryContext): boolean {
    return ctx.runtimeCtx.config.useInlineJs === true;
  }

  create(ctx: GvsElementFactoryContext): GvsElement {
    return new GvsInlineJsElement(
      ctx.directive,
      ctx.compileCtx,
      ctx.runtimeCtx
    );
  }
}
```

---

### 5.3 Fallback / static strategy (always last)

```ts
export class GvsStaticElementFactory implements GvsElementFactory {
  supports(): boolean {
    return true; // last-resort fallback
  }

  create(ctx: GvsElementFactoryContext): GvsElement {
    return new GvsStaticElement(
      ctx.directive,
      ctx.compileCtx
    );
  }
}
```

This ensures **the system never fails silently**.

---

## 6. How directives now compile (important shift)

Instead of:

> “Directive compiles DOM”

You now have:

```ts
compile(ctx: GvsTemplateContext, runtime: GvsRuntimeContext) {
  const element = runtime.elementFactory.resolve({
    directive: this,
    compileCtx: ctx,
    runtimeCtx: runtime,
  });

  runtime.elements.push(element);
}
```

Directives become **element producers**, not renderers.

This is the architectural pivot you were circling around earlier.

---

## 7. How this solves earlier concerns (explicitly)

### ✔ Multiple `if`s → one template

Handled by:

* shared `groupKey`
* factory creates multiple elements pointing to same source

### ✔ Fragment vs template confusion

Factory abstracts *how content is materialized*.

The user only thinks in **GvsElements**, not DOM mechanics.

### ✔ Future render targets (SSR, worker, canvas)

New factory → same interface → no refactor

---

## 8. What we deliberately did NOT include

❌ Priority logic
❌ Conditional resolution
❌ Element grouping
❌ Runtime scheduling

Those belong to **runtime orchestration**, not selection.

---

## 9. Next logical steps (choose one)

1. Define `GvsConditionalElementResolver`
2. Define `GvsElementLifecycleManager`
3. Refactor `GvsBlockDirectiveService` to produce elements
4. Define `GvsTemplateElement` concrete class
5. Formalize `groupKey` semantics for if/else/default

Tell me which one you want next — we’re building this the *right* way.

Alright — let’s formalize this cleanly and **keep it minimal, composable, and non-opinionated**, just like `GvsElement`.

I’ll proceed in layers so each decision is traceable and defensible.

---

## 1. Purpose of `GvsElementFactory`

A **GvsElementFactory** answers exactly one question:

> “Given a compiled directive description and runtime capabilities,
> **which concrete `GvsElement` implementation should be created?**”

It must **not**:

* render
* evaluate expressions
* know about DOM diffing
* know about reactivity

It **only selects and instantiates**.

---

## 2. Inputs the factory must see (minimum)

To select a strategy, the factory needs:

1. **Directive definition**
2. **Compile context**
3. **Runtime configuration**

Nothing else.

So we define a *neutral creation input*.

```ts
export interface GvsElementFactoryContext {
  directive: GvsDirective;
  compileCtx: GvsTemplateContext;
  runtimeCtx: GvsRuntimeContext;
}
```

---

## 3. Minimal `GvsElementFactory` interface

```ts
export interface GvsElementFactory {
  /** Can this factory handle the directive + context? */
  supports(ctx: GvsElementFactoryContext): boolean;

  /** Create the concrete element */
  create(ctx: GvsElementFactoryContext): GvsElement;
}
```

### Why this shape works

* `supports()` enables **strategy chaining**
* `create()` enforces **single responsibility**
* No inheritance required
* No enum switches
* Extensible without touching core

This is intentionally *boring* — that’s a feature.

---

## 4. Strategy selection model (chain-of-responsibility)

Instead of:

```ts
switch (runtime.strategy) { ... }
```

You do:

```ts
export class GvsElementFactoryRegistry {
  private factories: GvsElementFactory[] = [];

  register(factory: GvsElementFactory) {
    this.factories.push(factory);
  }

  resolve(ctx: GvsElementFactoryContext): GvsElement {
    const factory = this.factories.find(f => f.supports(ctx));

    if (!factory) {
      throw new Error(
        `[GVS] No element factory found for directive: ${ctx.directive.def.name}`
      );
    }

    return factory.create(ctx);
  }
}
```

### Why this is powerful

* Multiple strategies can coexist
* Experimental strategies don’t destabilize core
* Order defines precedence
* Users can override defaults

This aligns perfectly with **GVP / GuiG philosophy**.

---

## 5. Concrete example strategies

### 5.1 Template-based strategy

```ts
export class GvsTemplateElementFactory implements GvsElementFactory {
  supports(ctx: GvsElementFactoryContext): boolean {
    return ctx.runtimeCtx.config.useTemplates === true;
  }

  create(ctx: GvsElementFactoryContext): GvsElement {
    return new GvsTemplateElement(
      ctx.directive,
      ctx.compileCtx,
      ctx.runtimeCtx
    );
  }
}
```

---

### 5.2 Inline-JS strategy

```ts
export class GvsInlineJsElementFactory implements GvsElementFactory {
  supports(ctx: GvsElementFactoryContext): boolean {
    return ctx.runtimeCtx.config.useInlineJs === true;
  }

  create(ctx: GvsElementFactoryContext): GvsElement {
    return new GvsInlineJsElement(
      ctx.directive,
      ctx.compileCtx,
      ctx.runtimeCtx
    );
  }
}
```

---

### 5.3 Fallback / static strategy (always last)

```ts
export class GvsStaticElementFactory implements GvsElementFactory {
  supports(): boolean {
    return true; // last-resort fallback
  }

  create(ctx: GvsElementFactoryContext): GvsElement {
    return new GvsStaticElement(
      ctx.directive,
      ctx.compileCtx
    );
  }
}
```

This ensures **the system never fails silently**.

---

## 6. How directives now compile (important shift)

Instead of:

> “Directive compiles DOM”

You now have:

```ts
compile(ctx: GvsTemplateContext, runtime: GvsRuntimeContext) {
  const element = runtime.elementFactory.resolve({
    directive: this,
    compileCtx: ctx,
    runtimeCtx: runtime,
  });

  runtime.elements.push(element);
}
```

Directives become **element producers**, not renderers.

This is the architectural pivot you were circling around earlier.

---

## 7. How this solves earlier concerns (explicitly)

### ✔ Multiple `if`s → one template

Handled by:

* shared `groupKey`
* factory creates multiple elements pointing to same source

### ✔ Fragment vs template confusion

Factory abstracts *how content is materialized*.

The user only thinks in **GvsElements**, not DOM mechanics.

### ✔ Future render targets (SSR, worker, canvas)

New factory → same interface → no refactor

---

## 8. What we deliberately did NOT include

❌ Priority logic
❌ Conditional resolution
❌ Element grouping
❌ Runtime scheduling

Those belong to **runtime orchestration**, not selection.

---

## 9. Next logical steps (choose one)

1. Define `GvsConditionalElementResolver`
2. Define `GvsElementLifecycleManager`
3. Refactor `GvsBlockDirectiveService` to produce elements
4. Define `GvsTemplateElement` concrete class
5. Formalize `groupKey` semantics for if/else/default

Tell me which one you want next — we’re building this the *right* way.

Perfect timing — this is the missing **keystone** between *structural directives* and *elements*.
I’ll define this **formally, minimally, and defensibly**, and I’ll explicitly show how it fixes the `*gvsIf / *gvsDefault` ambiguity you identified earlier.

---

# 1. What is `GvsConditionalElementResolver`?

A **GvsConditionalElementResolver** is responsible for:

> Determining **which one element in a conditional group is active**
> and ensuring all others are detached.

It does **not**:

* create elements
* evaluate expressions directly
* mutate compile-time DOM
* know about directives

It operates purely on **runtime elements**.

---

# 2. Core idea: Conditional Groups

Your earlier concern was absolutely valid:

```html
<div *gvsIf="isReady1">Ready</div>
<div *gvsDefault>Loading1</div>

<div *gvsIf="isReady2">Ready</div>
<div *gvsDefault>Loading2</div>
```

The solution is **explicit grouping**, not proximity inference.

Each conditional element belongs to a **group**.

---

# 3. Minimal conditional metadata

We add this to `GvsElement` (conceptually):

```ts
export interface GvsConditionalMeta {
  groupId: string;
  order: number;        // evaluation order
  predicate?: () => boolean;
  isDefault?: boolean;
}
```

* `groupId` isolates conditions
* `order` ensures deterministic resolution
* `predicate` is optional (default has none)
* `isDefault` is explicit

---

# 4. `GvsConditionalElementResolver` interface (minimal)

```ts
export interface GvsConditionalElementResolver {
  resolve(elements: GvsElement[], runtime: GvsRuntimeContext): void;
}
```

That’s it.

No callbacks.
No return value.
Resolution causes **side effects** (attach/detach).

---

# 5. Canonical implementation

```ts
export class DefaultGvsConditionalElementResolver
  implements GvsConditionalElementResolver
{
  resolve(elements: GvsElement[]): void {
    const groups = this.groupBy(elements);

    groups.forEach(group => this.resolveGroup(group));
  }

  private groupBy(elements: GvsElement[]): Map<string, GvsElement[]> {
    const map = new Map<string, GvsElement[]>();

    for (const el of elements) {
      const meta = el.conditional;
      if (!meta) continue;

      if (!map.has(meta.groupId)) {
        map.set(meta.groupId, []);
      }
      map.get(meta.groupId)!.push(el);
    }

    return map;
  }

  private resolveGroup(group: GvsElement[]): void {
    const sorted = [...group].sort(
      (a, b) => a.conditional!.order - b.conditional!.order
    );

    let activated: GvsElement | null = null;

    for (const el of sorted) {
      const { predicate, isDefault } = el.conditional!;

      if (predicate && predicate()) {
        activated = el;
        break;
      }

      if (!predicate && isDefault && !activated) {
        activated = el;
      }
    }

    for (const el of sorted) {
      if (el === activated) {
        el.attach();
      } else {
        el.detach();
      }
    }
  }
}
```

---

# 6. How directives participate (important)

Directives **do not resolve conditions**.

They only annotate elements.

Example: `*gvsIf`

```ts
element.conditional = {
  groupId,
  order: 0,
  predicate: () => runtime.eval(expr),
};
```

`*gvsElse`

```ts
element.conditional = {
  groupId,
  order: 1,
  predicate: () => true,
};
```

`*gvsDefault`

```ts
element.conditional = {
  groupId,
  order: 99,
  isDefault: true,
};
```

---

# 7. How this fixes the flaw you spotted

Your concern:

> “*gvsDefault will not know which *gvsIf it belongs to”

Correct — and it **shouldn’t**.

Instead:

* `groupId` is computed **once** during compilation
* Usually via a shared anchor or generated UID
* Never inferred at runtime

Result:

* Each section resolves independently
* No accidental cross-activation
* Unlimited nesting supported

---

# 8. Why this design scales

✔ Nested conditionals
✔ Multiple defaults (last wins deterministically)
✔ Async predicates (future)
✔ Server-side resolution
✔ Debuggable resolution logs

No DOM heuristics.
No selector magic.
No Angular-style hidden coupling.

---

# 9. Relationship to earlier concepts

| Concept                         | Role                    |
| ------------------------------- | ----------------------- |
| `GvsDirective`                  | Declares intent         |
| `GvsElementFactory`             | Creates runtime element |
| `GvsElement`                    | Renderable unit         |
| `GvsConditionalElementResolver` | Activates exactly one   |
| `GvsRuntimeContext`             | Orchestrates            |

This is now a **clean pipeline**.

---

# 10. Next natural step (recommended)

You are now ready to define one of:

1. **`GvsConditionalGroupBuilder`** (compile-time grouping)
2. **`GvsElementLifecycle`** (`attach`, `detach`, `dispose`)
3. **`GvsIfDirectiveService` rewritten using elements**
4. **Debug tooling for conditional resolution**
5. **Formal spec for `groupId` derivation**

If you want, I’ll take whichever one you think is the riskiest — that’s usually the right next move.

---

────────────────────────────
Date: 2026-01-24, Time: 13:56
────────────────────────────


Excellent — this is the **right layer** to formalize next.
I’ll keep this **compile-time**, **minimal**, and **mechanically precise**, and I’ll explicitly show how it avoids the ambiguity you flagged earlier.

---

# GvsConditionalGroupBuilder

*(compile-time conditional grouping)*

## 1. Responsibility (strict)

`GvsConditionalGroupBuilder` is responsible for **discovering, grouping, and labeling conditional directives** during compilation.

It **does**:

* create **stable `groupId`s**
* assign **evaluation order**
* validate conditional structure
* annotate nodes / elements with conditional metadata

It **does NOT**:

* evaluate conditions
* touch runtime DOM
* attach / detach nodes
* decide which branch wins

That is **resolver-only** territory.

---

## 2. Why this builder is mandatory

Your earlier example:

```html
<div *gvsIf="isReady1">Ready</div>
<div *gvsDefault>Loading1</div>

<div *gvsIf="isReady2">Ready</div>
<div *gvsDefault>Loading2</div>
```

Fails **unless** grouping is **explicitly assigned at compile-time**.

Runtime inference is:

* ambiguous
* non-deterministic
* impossible to scale

So:
👉 **Every conditional directive must belong to exactly one group before runtime exists.**

---

## 3. Compile-time mental model

Think in terms of **anchors**, not proximity.

A conditional group is formed around a **leading condition anchor**, typically:

* `*gvsIf`
* `*gvsSwitch`
* future: `*gvsWhen`, `*gvsMatch`

Everything that logically belongs to that condition is grouped **until the group is closed**.

---

## 4. Minimal interface

```ts
export interface GvsConditionalGroupBuilder {
  build(ctx: GvsTemplateContext): void;
}
```

That’s it.

It mutates the compilation context by **annotating nodes**.

---

## 5. Canonical metadata it produces

Each participating node gets:

```ts
interface GvsConditionalCompileMeta {
  groupId: string;
  order: number;
  role: 'if' | 'else' | 'default';
  expression?: string;
}
```

This later becomes runtime-ready `GvsConditionalMeta`.

---

## 6. Canonical implementation (conceptual but concrete)

```ts
export class DefaultGvsConditionalGroupBuilder
  implements GvsConditionalGroupBuilder
{
  private groupCounter = 0;

  build(ctx: GvsTemplateContext): void {
    const nodes = Array.from(ctx.root.childNodes);

    let activeGroup: string | null = null;
    let order = 0;

    for (const node of nodes) {
      if (!(node instanceof HTMLElement)) continue;

      if (this.isIf(node)) {
        activeGroup = this.newGroupId();
        order = 0;
        this.mark(node, activeGroup, order++, 'if');
        continue;
      }

      if (this.isElse(node) && activeGroup) {
        this.mark(node, activeGroup, order++, 'else');
        continue;
      }

      if (this.isDefault(node) && activeGroup) {
        this.mark(node, activeGroup, order++, 'default');
        activeGroup = null; // group closes here
        continue;
      }

      // Any non-conditional node breaks the group
      activeGroup = null;
    }
  }

  private newGroupId(): string {
    return `gvs-cond-${this.groupCounter++}`;
  }

  private mark(
    node: HTMLElement,
    groupId: string,
    order: number,
    role: 'if' | 'else' | 'default'
  ) {
    (node as any).__gvsConditional = {
      groupId,
      order,
      role,
      expression: node.getAttribute(`gvs-${role}`) || undefined,
    };
  }

  private isIf(node: HTMLElement): boolean {
    return node.hasAttribute('gvs-if');
  }

  private isElse(node: HTMLElement): boolean {
    return node.hasAttribute('gvs-else');
  }

  private isDefault(node: HTMLElement): boolean {
    return node.hasAttribute('gvs-default');
  }
}
```

This is intentionally **simple** — sophistication can be layered later.

---

## 7. Why this design is safe

### ✔ No cross-section leakage

Each `*gvsIf` starts its own group.

### ✔ Deterministic closure

`*gvsDefault` **closes** the group.

### ✔ Independent resolution

Runtime resolver only sees `groupId`.

### ✔ Works with your Fragment & Block model

Fragments flatten structure **before** grouping.
Blocks register templates **outside** grouping.

---

## 8. Nested & advanced cases (future-proofing)

This builder can be extended to support:

* Nested groups via stack
* `*gvsSwitch / *gvsCase`
* Scoped group inheritance
* Structural directives inside fragments
* Multiple defaults (with warnings)

None of those require changing the resolver.

---

## 9. Terminology alignment (important)

This fits your evolving vocabulary cleanly:

| Term                  | Role                   |
| --------------------- | ---------------------- |
| **Directive**         | Syntax marker          |
| **Element**           | Runtime render unit    |
| **Conditional Group** | Compile-time construct |
| **Resolver**          | Runtime activator      |
| **Block**             | Named template         |
| **Fragment**          | Structural flattening  |

No overload of *template*, *block*, or *element*.

---

## 10. Architectural checkpoint

You now have a **complete conditional pipeline**:

```
Template
  ↓
Directive detection
  ↓
GvsConditionalGroupBuilder  ← YOU ARE HERE
  ↓
GvsElementFactory
  ↓
GvsConditionalElementResolver
  ↓
DOM attach/detach
```

This is clean, extensible, and avoids Angular-style hidden magic.

---

## 11. Strongly recommended next step

To lock this in, the next high-value move is one of:

1. **Formalize group closure rules (spec-level)**
2. **Define nested conditional semantics**
3. **Write `GvsIfDirectiveService` using this pipeline**
4. **Add compile-time diagnostics (invalid chains)**

If you want, I’ll take **#2 (nested semantics)** next — that’s where most systems quietly break.

---

────────────────────────────
Date: 2026-01-24, Time: 14:12
────────────────────────────

Excellent — this is the **right layer** to formalize next.
I’ll keep this **compile-time**, **minimal**, and **mechanically precise**, and I’ll explicitly show how it avoids the ambiguity you flagged earlier.

---

# GvsConditionalGroupBuilder

*(compile-time conditional grouping)*

## 1. Responsibility (strict)

`GvsConditionalGroupBuilder` is responsible for **discovering, grouping, and labeling conditional directives** during compilation.

It **does**:

* create **stable `groupId`s**
* assign **evaluation order**
* validate conditional structure
* annotate nodes / elements with conditional metadata

It **does NOT**:

* evaluate conditions
* touch runtime DOM
* attach / detach nodes
* decide which branch wins

That is **resolver-only** territory.

---

## 2. Why this builder is mandatory

Your earlier example:

```html
<div *gvsIf="isReady1">Ready</div>
<div *gvsDefault>Loading1</div>

<div *gvsIf="isReady2">Ready</div>
<div *gvsDefault>Loading2</div>
```

Fails **unless** grouping is **explicitly assigned at compile-time**.

Runtime inference is:

* ambiguous
* non-deterministic
* impossible to scale

So:
👉 **Every conditional directive must belong to exactly one group before runtime exists.**

---

## 3. Compile-time mental model

Think in terms of **anchors**, not proximity.

A conditional group is formed around a **leading condition anchor**, typically:

* `*gvsIf`
* `*gvsSwitch`
* future: `*gvsWhen`, `*gvsMatch`

Everything that logically belongs to that condition is grouped **until the group is closed**.

---

## 4. Minimal interface

```ts
export interface GvsConditionalGroupBuilder {
  build(ctx: GvsTemplateContext): void;
}
```

That’s it.

It mutates the compilation context by **annotating nodes**.

---

## 5. Canonical metadata it produces

Each participating node gets:

```ts
interface GvsConditionalCompileMeta {
  groupId: string;
  order: number;
  role: 'if' | 'else' | 'default';
  expression?: string;
}
```

This later becomes runtime-ready `GvsConditionalMeta`.

---

## 6. Canonical implementation (conceptual but concrete)

```ts
export class DefaultGvsConditionalGroupBuilder
  implements GvsConditionalGroupBuilder
{
  private groupCounter = 0;

  build(ctx: GvsTemplateContext): void {
    const nodes = Array.from(ctx.root.childNodes);

    let activeGroup: string | null = null;
    let order = 0;

    for (const node of nodes) {
      if (!(node instanceof HTMLElement)) continue;

      if (this.isIf(node)) {
        activeGroup = this.newGroupId();
        order = 0;
        this.mark(node, activeGroup, order++, 'if');
        continue;
      }

      if (this.isElse(node) && activeGroup) {
        this.mark(node, activeGroup, order++, 'else');
        continue;
      }

      if (this.isDefault(node) && activeGroup) {
        this.mark(node, activeGroup, order++, 'default');
        activeGroup = null; // group closes here
        continue;
      }

      // Any non-conditional node breaks the group
      activeGroup = null;
    }
  }

  private newGroupId(): string {
    return `gvs-cond-${this.groupCounter++}`;
  }

  private mark(
    node: HTMLElement,
    groupId: string,
    order: number,
    role: 'if' | 'else' | 'default'
  ) {
    (node as any).__gvsConditional = {
      groupId,
      order,
      role,
      expression: node.getAttribute(`gvs-${role}`) || undefined,
    };
  }

  private isIf(node: HTMLElement): boolean {
    return node.hasAttribute('gvs-if');
  }

  private isElse(node: HTMLElement): boolean {
    return node.hasAttribute('gvs-else');
  }

  private isDefault(node: HTMLElement): boolean {
    return node.hasAttribute('gvs-default');
  }
}
```

This is intentionally **simple** — sophistication can be layered later.

---

## 7. Why this design is safe

### ✔ No cross-section leakage

Each `*gvsIf` starts its own group.

### ✔ Deterministic closure

`*gvsDefault` **closes** the group.

### ✔ Independent resolution

Runtime resolver only sees `groupId`.

### ✔ Works with your Fragment & Block model

Fragments flatten structure **before** grouping.
Blocks register templates **outside** grouping.

---

## 8. Nested & advanced cases (future-proofing)

This builder can be extended to support:

* Nested groups via stack
* `*gvsSwitch / *gvsCase`
* Scoped group inheritance
* Structural directives inside fragments
* Multiple defaults (with warnings)

None of those require changing the resolver.

---

## 9. Terminology alignment (important)

This fits your evolving vocabulary cleanly:

| Term                  | Role                   |
| --------------------- | ---------------------- |
| **Directive**         | Syntax marker          |
| **Element**           | Runtime render unit    |
| **Conditional Group** | Compile-time construct |
| **Resolver**          | Runtime activator      |
| **Block**             | Named template         |
| **Fragment**          | Structural flattening  |

No overload of *template*, *block*, or *element*.

---

## 10. Architectural checkpoint

You now have a **complete conditional pipeline**:

```
Template
  ↓
Directive detection
  ↓
GvsConditionalGroupBuilder  ← YOU ARE HERE
  ↓
GvsElementFactory
  ↓
GvsConditionalElementResolver
  ↓
DOM attach/detach
```

This is clean, extensible, and avoids Angular-style hidden magic.

---

## 11. Strongly recommended next step

To lock this in, the next high-value move is one of:

1. **Formalize group closure rules (spec-level)**
2. **Define nested conditional semantics**
3. **Write `GvsIfDirectiveService` using this pipeline**
4. **Add compile-time diagnostics (invalid chains)**

If you want, I’ll take **#2 (nested semantics)** next — that’s where most systems quietly break.

---

────────────────────────────
Date: 2026-01-24, Time: 14:12
────────────────────────────


