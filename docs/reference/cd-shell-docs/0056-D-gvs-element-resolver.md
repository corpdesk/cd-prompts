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
