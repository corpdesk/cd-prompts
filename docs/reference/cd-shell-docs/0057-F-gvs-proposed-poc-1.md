Perfect — this is exactly the right moment to **formalize the Conditional Descriptor Builder** and *anchor it inside `GvsCompileContext`*, not in factories or runtimes.

I’ll proceed in four tight steps:

1. **Clarify the role of `GvsCompileContext` (new responsibility)**
2. **Define the Conditional Descriptor Builder contract**
3. **Design `GvsCompileContextImpl` conditional internals**
4. **Show how existing pieces snap into this without churn**

No hand-waving, no premature runtime logic.

---

## 1️⃣ Re-centering `GvsCompileContext`

Right now, `GvsCompileContext` does three things:

* ID generation
* Strategy exposure
* Element registration

What’s *missing* — and what conditionals require — is this:

> **Compile-time grouping and synthesis of conditional semantics**

That means:

* Group elements by `GvsConditionalGroupId`
* Order branches deterministically
* Build a **single immutable `GvsConditionalDescriptor` per group**
* Defer runtime instantiation

📌 **Key rule**
`GvsCompileContext` is the *only* place where conditional groups are assembled.

Factories and elements merely *declare participation*.

---

## 2️⃣ Conditional Descriptor Builder — Formal Contract

We do **not** expose this as a public service.

Instead, it becomes a **private subsystem of `GvsCompileContextImpl`**.

### 2.1 Builder responsibilities

For each conditional group:

* Track branches (`if`, `else-if`, `else`)
* Track elements belonging to each branch
* Validate semantic correctness
* Produce exactly one `GvsConditionalDescriptor`

### 2.2 Internal builder model (conceptual)

```ts
interface ConditionalGroupBuilder {
  readonly id: GvsConditionalGroupId;

  addElement(
    participation: GvsConditionalParticipation,
    el: GvsElement,
  ): void;

  build(
    strategy: GvsCompileStrategy,
  ): GvsConditionalDescriptor;
}
```

This is *not exported* — it is compile-context internal state.

---

## 3️⃣ Formalizing `GvsCompileContextImpl`

### 3.1 Extended internal state

```ts
export class GvsCompileContextImpl implements GvsCompileContext {
  readonly strategy: GvsCompileStrategy;

  private idSeq = 0;

  /** All elements (for diagnostics / future phases) */
  private readonly elements = new Set<GvsElement>();

  /** Conditional group builders */
  private readonly conditionalGroups =
    new Map<GvsConditionalGroupId, ConditionalGroupBuilder>();

  constructor(opts: { strategy: GvsCompileStrategy }) {
    this.strategy = opts.strategy;
  }

  nextId(): string {
    return `gvs-el-${++this.idSeq}`;
  }

  report(issue: GvsCompileIssue): void {
    console.warn("[GVS][Compile]", issue);
  }

  registerElement(el: GvsElement): void {
    this.elements.add(el);

    if (el.conditional) {
      this.registerConditionalElement(el);
    }
  }

  /* ---------------------------------------------
   * CONDITIONAL HANDLING (INTERNAL)
   * --------------------------------------------- */

  private registerConditionalElement(el: GvsElement): void {
    const part = el.conditional!;
    let group = this.conditionalGroups.get(part.groupId);

    if (!group) {
      group = new ConditionalGroupBuilderImpl(part.groupId);
      this.conditionalGroups.set(part.groupId, group);
    }

    group.addElement(part, el);
  }

  /**
   * Finalize conditionals after compilation
   * Called explicitly by pipeline (once)
   */
  finalizeConditionals(
    registry: GvsRuntimeRegistry,
    anchorResolver: (groupId: GvsConditionalGroupId) => Node,
  ): void {
    for (const group of this.conditionalGroups.values()) {
      const descriptor = group.build(this.strategy);

      new GvsConditionalRuntimeImpl(
        descriptor,
        anchorResolver(descriptor.id),
        registry,
      );
    }
  }
}
```

📌 **Important architectural decision**
Conditional runtime creation happens **after all elements are registered**, not during factory execution.

This avoids partial descriptors and ordering bugs.

---

## 4️⃣ ConditionalGroupBuilder — Formal Sketch

```ts
class ConditionalGroupBuilderImpl implements ConditionalGroupBuilder {
  private readonly branches =
    new Map<number, GvsConditionalBranchDescriptor>();

  constructor(readonly id: GvsConditionalGroupId) {}

  addElement(
    part: GvsConditionalParticipation,
    el: GvsElement,
  ): void {
    let branch = this.branches.get(part.branchIndex);

    if (!branch) {
      branch = {
        kind: part.branchKind,
        index: part.branchIndex,
        elements: [],
      };
      this.branches.set(part.branchIndex, branch);
    }

    branch.elements.push(el);
  }

  build(strategy: GvsCompileStrategy): GvsConditionalDescriptor {
    const ordered = [...this.branches.values()].sort(
      (a, b) => a.index - b.index,
    );

    // Predicate compilation (strategy-aware)
    for (const branch of ordered) {
      if (
        branch.kind !== GvsConditionalBranchKind.ELSE &&
        branch.expression
      ) {
        branch.predicate =
          this.compilePredicate(branch.expression, strategy);
      }
    }

    return new GvsConditionalDescriptorImpl(this.id, ordered);
  }

  private compilePredicate(
    expr: string,
    strategy: GvsCompileStrategy,
  ): (ctx: GvsRuntimeContext) => boolean {
    // Inline-JS strategy example
    if (strategy === "inline-js") {
      return Function(
        "ctx",
        `with(ctx.state){ return !!(${expr}); }`,
      ) as any;
    }

    throw new Error(
      `[GVS] No predicate compiler for strategy: ${strategy}`,
    );
  }
}
```

This locks in:

* deterministic branch order
* single descriptor per group
* strategy-specific predicate compilation
* no DOM access

---

## 5️⃣ How This Integrates With What You Already Have

### ✔ `GvsConditionalBranchElement`

* Calls `compileCtx.registerElement(this)`
* Does **nothing else**

### ✔ `GvsPipelineService`

* After running factories:

  ```ts
  compileCtx.finalizeConditionals(
    runtimeRegistry,
    resolveAnchor,
  );
  ```

### ✔ `GvsConditionalRuntimeImpl`

* Already correct
* Receives finalized descriptor
* Registers itself once

### ✔ No changes needed in:

* `GvsDirectiveInstance`
* `GvsConditionalDescriptor` interface
* `GvsConditionalRuntime` interface

---

## 6️⃣ Why this design is correct (Corpdesk-level reasoning)

| Concern               | Phase   |
| --------------------- | ------- |
| Grouping              | Compile |
| Ordering              | Compile |
| Predicate compilation | Compile |
| Branch resolution     | Runtime |
| DOM mutation          | Runtime |
| State evaluation      | Runtime |

No phase leakage.
No circular ownership.
No premature runtime creation.

---

## 7️⃣ What we unlocked next (intentionally)

You can now **safely** move to any of these without refactors:

1. Wire `finalizeConditionals()` into `GvsPipelineService`
2. Implement first real `gvsIf / gvsElseIf / gvsElse` directives
3. Activate runtime reconciliation on state change
4. Add diagnostics for invalid branch layouts

If you want, next we can:

* wire the pipeline finalization step, **or**
* formalize `GvsIfDirectiveService` now that compile semantics are locked.

---

## Date: 2026-01-31, Time: 07:02
