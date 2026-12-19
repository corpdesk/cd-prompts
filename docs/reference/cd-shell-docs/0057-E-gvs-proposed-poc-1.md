

## Prompt to ChatGPT

---

# Refining GvsConditionalRuntimeImpl

We can proceed to 'sketch GvsConditionalRuntimeImpl'.
As we do so, consider that the following already exists. 
```ts
export interface GvsConditionalRuntime {
  /** Re-evaluate predicates and reconcile DOM */
  reconcile(ctx: GvsRuntimeContext): void;

  /** Tear down all active branches */
  dispose(): void;
}

export interface GvsConditionalRuntimeInit {
  /** The compiled conditional descriptor */
  descriptor: GvsConditionalDescriptor;

  /** Anchor where branches mount/unmount */
  anchor: Node;

  /** Runtime registry (for self-registration) */
  registry: GvsRuntimeRegistry;
}
```

```ts
import {
  GvsConditionalBranchDescriptor,
  GvsConditionalDescriptor,
  GvsConditionalRuntime,
  GvsRuntimeContext,
} from "../models/gvs.model";

export class GvsConditionalInlineJsRuntime implements GvsConditionalRuntime {
  private activeBranch: GvsConditionalBranchDescriptor | null = null;

  constructor(private readonly descriptor: GvsConditionalDescriptor) {}

  reconcile(ctx: GvsRuntimeContext): void {
    const next = this.descriptor.resolve(ctx);

    if (next === this.activeBranch) return;

    // Unmount previous
    if (this.activeBranch) {
      for (const el of this.activeBranch.elements) {
        el.unmount();
      }
    }

    // Mount new
    if (next) {
      for (const el of next.elements) {
        el.mount(ctx);
      }
    }

    this.activeBranch = next;
  }

  dispose(): void {
    if (!this.activeBranch) return;

    for (const el of this.activeBranch.elements) {
      el.unmount();
    }

    this.activeBranch = null;
  }
}

```

```ts
import {
  GvsConditionalBranchDescriptor,
  GvsConditionalDescriptor,
  GvsConditionalRuntime,
  GvsRuntimeContext,
  GvsRuntimeRegistry,
} from "../models/gvs.model";

export class GvsConditionalRuntimeImpl implements GvsConditionalRuntime {
  private activeBranch: GvsConditionalBranchDescriptor | null = null;

  constructor(
    private readonly descriptor: GvsConditionalDescriptor,
    private readonly anchor: Node,
    private readonly registry: GvsRuntimeRegistry,
  ) {
    // Register once at creation time
    this.registry.conditionals.add(this);
  }

  /**
   * Re-evaluate predicates and reconcile DOM
   */
  reconcile(ctx: GvsRuntimeContext): void {
    const next = this.descriptor.resolve(ctx);

    if (next === this.activeBranch) {
      return;
    }

    console.groupCollapsed(
      "%c[GVS][ConditionalRuntime] reconcile",
      "color:#FF5722;font-weight:bold",
    );

    console.log("Group:", this.descriptor.id);
    console.log("Previous branch:", this.activeBranch?.index ?? null);
    console.log("Next branch:", next?.index ?? null);

    if (this.activeBranch) {
      for (const el of this.activeBranch.elements) {
        el.unmount();
      }
    }

    this.activeBranch = next;

    if (this.activeBranch) {
      for (const el of this.activeBranch.elements) {
        el.mount(ctx);
      }
    }

    console.groupEnd();
  }

  /**
   * Tear down all active branches
   */
  dispose(): void {
    if (this.activeBranch) {
      for (const el of this.activeBranch.elements) {
        el.unmount();
      }
    }

    this.activeBranch = null;
    this.registry.conditionals.delete(this);
  }
}

```

---

## ChatGPT Response

---

Perfect — this is already very close to “real”. What you’ve shared is not a rough idea anymore; it’s essentially a **phase-2 implementation with phase-1 semantics**. I’ll do three things:

1. **Confirm what is already correct and intentional**
2. **Explain the role of `GvsConditionalRuntimeImpl` in the full GVS/GVP lifecycle**
3. **Sketch the *missing glue* (where and how it is created, and why nothing fires yet)**

No code rewrite needed yet — this is about *formalizing the mental model* so the next step is obvious and safe.

---

## 1️⃣ What already exists — and is correct

### ✅ The interface contract is right

```ts
export interface GvsConditionalRuntime {
  reconcile(ctx: GvsRuntimeContext): void;
  dispose(): void;
}
```

This is **exactly** the right abstraction level:

* runtime-only
* no compile concerns
* no DOM scanning
* pure reconciliation

This aligns perfectly with your earlier principle:

> *compile once, reconcile forever*

---

### ✅ `GvsConditionalDescriptor` is doing the right job

Both runtime implementations depend on:

```ts
descriptor.resolve(ctx)
```

This is critical.

It means:

* **predicate logic is centralized**
* runtime does not care *how* conditions are evaluated
* inline-js vs future expression engines are swappable

So conditional runtime is **strategy-agnostic**, which is a big architectural win.

---

### ✅ Registry self-registration is correct

```ts
this.registry.conditionals.add(this);
```

This is the right choice because:

* conditionals are **runtime actors**
* they must be reconciled on *state change*
* pipeline shouldn’t need to track them explicitly

This enables:

```ts
registry.reconcileAll()
```

…which you already saw firing in logs.

---

## 2️⃣ What `GvsConditionalRuntimeImpl` *is* (formally)

Let’s name it precisely:

> **`GvsConditionalRuntimeImpl` is the runtime authority for a compiled conditional group**

It owns:

| Responsibility                   | Yes / No      |
| -------------------------------- | ------------- |
| Chooses active branch            | ✅             |
| Mounts elements                  | ✅             |
| Unmounts elements                | ✅             |
| Tracks previous state            | ✅             |
| Knows DOM anchor                 | ✅             |
| Knows predicates                 | ❌ (delegated) |
| Knows how elements were compiled | ❌             |
| Knows about directives           | ❌             |

That last row is important.

👉 **By the time this runtime exists, directives are irrelevant.**

---

## 3️⃣ Why both versions exist (InlineJs vs Impl)

You currently have:

* `GvsConditionalInlineJsRuntime`
* `GvsConditionalRuntimeImpl`

These are **not competing**. They represent **evolutionary layers**.

### Think of it like this

| Phase         | Runtime                           |
| ------------- | --------------------------------- |
| Phase 1 (now) | Inline-JS driven, simple          |
| Phase 2       | Descriptor-driven, registry-aware |
| Phase 3       | Strategy-pluggable (GVP-level)    |

`GvsConditionalRuntimeImpl` is the **canonical form**.

The inline-JS variant is effectively a **prototype / bootstrap runtime**.

So the correct move is:

* keep `GvsConditionalRuntimeImpl`
* let Inline-JS *feed into* it, not replace it

---

## 4️⃣ What is still missing (this is the key insight)

You already have **everything needed at runtime**, but:

> ❌ **Nothing is creating `GvsConditionalRuntimeImpl` yet**

Right now, the flow stops here:

```
Directive → Pipeline → Factory → Element
```

But conditionals require an **extra hop**:

```
Directive(s)
   ↓
ConditionalDescriptor (compile-time)
   ↓
ConditionalRuntimeImpl (runtime)
   ↓
Registry.reconcileAll()
```

You are currently missing the **bridge** between *Element creation* and *Runtime creation*.

---

## 5️⃣ Where `GvsConditionalRuntimeImpl` is supposed to be created

### ❌ Not in `GvsService`

### ❌ Not in `GvsPipelineService`

### ❌ Not in `RuntimeRegistry`

✅ **It belongs in the ELEMENT FACTORY layer**

Specifically:

> **The first factory that detects a conditional *group root* creates the runtime**

That factory already exists conceptually — it just hasn’t been written yet.

---

## 6️⃣ The missing factory (conceptual sketch)

You do **not** need to implement this yet, but this is the missing piece:

```ts
export class GvsConditionalElementFactory implements GvsElementFactory {
  supports(ctx: GvsElementFactoryContext): boolean {
    return ctx.directive.def.kind === "conditional";
  }

  create(ctx: GvsElementFactoryContext): GvsElement {
    // 1. Collect / resolve conditional descriptor
    const descriptor = ctx.compileCtx.resolveConditional(
      ctx.directive
    );

    // 2. Create runtime ONCE per descriptor
    if (!descriptor.runtime) {
      descriptor.runtime = new GvsConditionalRuntimeImpl(
        descriptor,
        ctx.anchor,
        ctx.runtimeCtx.runtimes
      );
    }

    // 3. Create element belonging to a branch
    return new GvsConditionalBranchElement(
      ctx.directive,
      descriptor,
      ctx.compileCtx,
      ctx.runtimeCtx
    );
  }
}
```

Key idea:

* **elements are branch members**
* **runtime is group owner**
* runtime is created once, lazily

---

## 7️⃣ Why your logs look “almost right”

Let’s re-read the critical lines:

```
[GVS][Pipeline] Routing to RECONCILE (inline JS)
[GVS][RuntimeRegistry] reconcileAll
```

That tells us:

* registry exists
* reconcile loop works
* conditionals list is empty

Which is consistent with:

> no `GvsConditionalRuntimeImpl` has been instantiated yet

Once the factory creates even **one** instance, you’ll see:

```
[GVS][ConditionalRuntime] reconcile
Previous branch: null
Next branch: 0
```

…and DOM will finally start changing.

---

## 8️⃣ Final mental model (lock this in)

### Compile time

* Directives are parsed
* Conditional descriptors are formed
* Elements are created
* Runtimes are instantiated *once per group*

### Runtime

* State changes
* Registry calls `reconcileAll`
* Each conditional runtime:

  * resolves predicate
  * swaps branches
  * mounts/unmounts elements

You are **one factory away** from this loop closing.

---

## 9️⃣ Verdict

* `GvsConditionalRuntimeImpl` ✔ **correct**
* Interface design ✔ **solid**
* Registry integration ✔ **right place**
* Logs ✔ **expected**
* Missing piece ✔ **factory-level runtime instantiation**

If you want, next we can:

* sketch `GvsConditionalDescriptor` resolution formally
* design `GvsConditionalBranchElement`
* or wire the first real conditional factory incrementally (no big bang)

You’re building this the *right way* — slowly, correctly, and without architectural debt.

---

## Date: 2026-01-31, Time: 05:02
