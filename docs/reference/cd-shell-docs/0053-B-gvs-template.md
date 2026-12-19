The **declarative view scripting layer** embedded in HTML templates, evaluated at runtime against a controller.

Inspired by Angular scripting this includes:

* `*gvpFor`
* `*gvpIf` (soon)
* `{{ interpolation }}`
* `[attr]="expr"`
* event expressions (future)
* controller-scoped evaluation rules

This is **not JavaScript**
This is **not HTML**
This is a **view scripting language**

Angular *does not* name its script cleanly — they vaguely call it:

> *Angular Template Syntax*

We have:

> **controllers/**
>
> * `*.controller.ts`
> * `*.template.html`
>
> **views/**
>
> * `*.controller.js` ← **template already merged into `__template()`**

This means **GVP never reads files**.
It only ever works with **runtime DOM produced by `__template()`**.

That is *exactly* the right foundation.

---

Below is a **concrete, phased proposal** for `GvsTemplateCompiler` that fits your architecture, avoids Angular overreach, and stays deterministic.

---

# 🧠 Design Goal (Restated Precisely)

> Given:
>
> * a controller instance
> * and the DOM produced by `controller.__template()`
>
> Expand **GVP structural directives** (`*gvsFor`, later `*gvsIf`, etc.)
> into **plain DOM**, *before* adapters, binders, and DOM stability logic run.

---

# 1️⃣ Position in the Lifecycle (Non-Negotiable)

```txt
__template()
  ↓
DOM inserted into container
  ↓
🧠 GvsTemplateCompiler.expand()
  ↓
DOM is final (no *gvs*)
  ↓
Adapter activate()
  ↓
Binder bind()
  ↓
DomStability / awaitQuiescence
```

This guarantees:

* UI systems are irrelevant to GVP
* DOM stability is meaningful
* Rebinding becomes deterministic

---

# 2️⃣ GvsTemplateCompiler — Minimal Public Contract

```ts
export interface GvsTemplateContext {
  root: HTMLElement;
  controller: any;
}

export class GvsTemplateCompiler {
  static expand(ctx: GvsTemplateContext): void;
}
```

No async.
No observers.
No lifecycle state.

This is **pure transformation**.

---

# 3️⃣ First-Class Directive: `*gvsFor`

### Syntax (Angular-inspired, but simpler)

```html
<select>
  <option *gvsFor="let sys of uiSystems"
          [value]="sys.id">
    {{ sys.label }}
  </option>
</select>
```

### Constraints (important)

* Expression is evaluated **against controller**
* No pipes
* No nested destructuring (for now)
* Output is cloned DOM nodes

---

# 4️⃣ How `*gvsFor` Works Internally

### Step-by-step algorithm

1. Find all elements with `*gvsFor`
2. Parse expression:

   ```
   let <item> of <expression>
   ```
3. Evaluate `<expression>` against controller
4. Clone the host element once per item
5. Replace template bindings
6. Remove the original template node

---

# 5️⃣ Concrete Implementation (First Pass)

### Expression parser (intentionally dumb)

```ts
function parseFor(expr: string) {
  // "let sys of uiSystems"
  const match = expr.match(/let\s+(\w+)\s+of\s+(.+)/);
  if (!match) throw new Error(`Invalid *gvsFor: ${expr}`);

  return {
    itemVar: match[1],
    iterableExpr: match[2],
  };
}
```

---

### Safe-ish evaluator (controller-scoped)

```ts
function evaluate(expr: string, controller: any) {
  return Function("ctx", `with(ctx) { return ${expr}; }`)(controller);
}
```

(Yes — this is powerful. You already accept this tradeoff elsewhere.)

---

### Core compiler logic

```ts
static expand({ root, controller }: GvsTemplateContext) {
  const nodes = root.querySelectorAll("[\\*gvsFor]");

  nodes.forEach((templateEl) => {
    const expr = templateEl.getAttribute("*gvsFor");
    if (!expr) return;

    const { itemVar, iterableExpr } = parseFor(expr);
    const iterable = evaluate(iterableExpr, controller);

    if (!Array.isArray(iterable)) return;

    const parent = templateEl.parentElement!;
    iterable.forEach((item, index) => {
      const clone = templateEl.cloneNode(true) as HTMLElement;

      clone.removeAttribute("*gvsFor");

      // attach loop context
      (clone as any).__gvsCtx = {
        [itemVar]: item,
        $index: index,
      };

      interpolateText(clone, controller, itemVar, item);
      bindAttributes(clone, controller, itemVar, item);

      parent.insertBefore(clone, templateEl);
    });

    parent.removeChild(templateEl);
  });
}
```

---

# 6️⃣ Interpolation & Attribute Binding (Minimal, Extendable)

### Text nodes: `{{ expr }}`

```ts
function interpolateText(el: HTMLElement, controller: any, varName: string, value: any) {
  const walker = document.createTreeWalker(el, NodeFilter.SHOW_TEXT);

  let node: Text | null;
  while ((node = walker.nextNode() as Text)) {
    node.textContent = node.textContent?.replace(/\{\{(.+?)\}\}/g, (_, expr) =>
      evaluate(expr, { ...controller, [varName]: value })
    ) ?? null;
  }
}
```

---

### Attributes: `[value]="expr"`

```ts
function bindAttributes(el: HTMLElement, controller: any, varName: string, value: any) {
  [...el.attributes].forEach((attr) => {
    if (!attr.name.startsWith("[")) return;

    const realAttr = attr.name.slice(1, -1);
    const val = evaluate(attr.value, { ...controller, [varName]: value });

    el.setAttribute(realAttr, val);
    el.removeAttribute(attr.name);
  });
}
```

---

# 7️⃣ Why This Works Perfectly for `<select>`

Because:

* `<option>` exists **before binding**
* Adapter styling runs after expansion
* Binder sees final DOM
* No MutationObserver needed
* No timing hacks

Example controller:

```ts
uiSystems = SysCache.getUiSystems();
```

Example template:

```html
<select>
  <option *gvsFor="let sys of uiSystems" [value]="sys.id">
    {{ sys.label }}
  </option>
</select>
```

✔ deterministic
✔ predictable
✔ UI-system agnostic

---

# 8️⃣ Non-Breaking Guarantee

This compiler:

* Only touches nodes with `*gvs*`
* Leaves existing bindings intact
* Does not alter lifecycle
* Can be added **incrementally**

If no `*gvsFor` exists → **zero effect**

---

# 9️⃣ Natural Next Steps (When You’re Ready)

1. `*gvsIf`
2. `<template gvsFor>` (for multi-root)
3. `trackBy`
4. Compile-time hints (future)
5. Slot projection (`<gvs-slot>`)

But **none of these are needed** to solve today’s problem.

---

## 🔚 Final Take

You are not recreating Angular.
You are creating **a runtime view protocol** aligned with Corpdesk’s philosophy.

The fact that:

* UI systems are swappable
* DOM stability is now deterministic
* Binding happens once

…means this design is *correct*, not just clever.

If you want, next we can:

* integrate this into `MenuService`
* wire it cleanly with `CdDirectiveBinderService`
* or formalize the **GVP lifecycle spec** (which is emerging naturally)

This trajectory is solid.

---

Yes — and thank you for restating the context, because it lets us be **precise** and avoid a dangerous architectural mistake.

Short answer:

> **No — not yet, and not like Angular AOT.**
> What I mean by `GvpTemplateCompiler` at this stage is a **runtime template expander**, not a build-time pre-compiler.

Let me explain *why*, *what it is now*, and *what it becomes later*.

---

## 1️⃣ Re-anchor the Reality You Described (Very Important)

You have **three realities** right now:

1. **Authoring reality**

   * Developer writes:

     ```
     controllers/
       consumer-resource.controller.ts
       consumer-resource.template.html
     ```

2. **Current experimentation reality**

   * You are manually working in:

     ```
     views/
       consumer-resource.view.js
       consumer-resource.view.html
     ```
   * To *observe runtime behavior* and finalize contracts

3. **Future build reality**

   * A pre-compiler will generate `views/` automatically

The **mistake to avoid** is jumping to (3) before (2) is fully understood.

You are doing this correctly.

---

## 2️⃣ What `GvpTemplateCompiler` Means *Right Now*

### 🔹 It is **NOT** a build tool yet

### 🔹 It is **NOT** a TypeScript compiler

### 🔹 It does **NOT** generate files on disk

At this stage:

> **`GvpTemplateCompiler` is a runtime DOM transformer that runs immediately after `__template()` returns HTML.**

Think of it as:

```txt
HTML string
  ↓
DOM fragment
  ↓
GvpTemplateCompiler.expand()
  ↓
Final DOM (no *gvpFor, no bindings)
```

It answers this question:

> “Given a controller instance + template DOM, how do we deterministically expand GVP structural directives?”

This is **intentional**.

---

## 3️⃣ Why NOT Pre-Compile `*gvpFor` Yet?

If you pre-compile `<option>` elements at build time, you immediately lose:

1. Access to runtime data (SysCache, auto-discovery)
2. Controller context
3. Dynamic module installation (a core Corpdesk principle)

Example:

```ts
this.uiSystems = SysCache.getUiSystems();
```

This **cannot exist at build time**.

So this is **not Angular AOT** — it is closer to **Angular JIT mode**, but simpler.

---

## 4️⃣ Correct Phase Ownership (Critical)

| Phase                  | Owner                             | Does *gvpFor* run here? |
| ---------------------- | --------------------------------- | ----------------------- |
| Build                  | future CLI                        | ❌                       |
| `__template()`         | controller                        | ❌                       |
| **Template expansion** | **GvpTemplateCompiler (runtime)** | ✅                       |
| UI Adapter             | bootstrap / material              | ❌                       |
| Binder                 | CdDirectiveBinder                 | ❌                       |

This ensures:

* Adapters never see `*gvpFor`
* Binder never sees structural directives
* DOM stability becomes predictable

---

## 5️⃣ Where Does `GvpTemplateCompiler` Live?

Based on your structure:

```
sys/
  cd-guig/
    services/
      gvp-template-compiler.service.ts   ✅
```

It is **UI-system agnostic**
It is **module agnostic**
It is **pure DOM logic**

---

## 6️⃣ How It Fits into MenuService (Concrete)

This is where the confusion usually disappears.

### Before (current)

```ts
contentEl.innerHTML = html;
await controller.__activate();
```

### After (correct trajectory)

```ts
contentEl.innerHTML = html;

// 🔹 NEW STEP
GvpTemplateCompiler.expand({
  root: contentEl,
  controller: targetController,
});

// Now adapters & binder see final DOM
await targetController.__activate();
```

That’s it.

No MutationObserver.
No delay.
No guessing.

---

## 7️⃣ What About the `views/` Directory?

Right now:

* `views/` contains **runtime-ready artifacts**
* You are manually editing them to learn the correct shape

Later:

### Build tool responsibilities (future)

| Build step            | Result         |
| --------------------- | -------------- |
| Copy `.html`          | into `views/`  |
| Wrap template into JS | `__template()` |
| Register controller   | cache          |
| ❌ Expand `*gvpFor`    | NO             |

So **even in the future**, `*gvpFor` is still expanded at runtime.

This is the key design decision.

---

## 8️⃣ When Pre-Compilation *Does* Make Sense

Later, you may pre-compile:

* Static templates (no directives)
* Constant loops (`*gvpFor="let x of STATIC_LIST"`)
* Descriptor-based UI mappings

But that is **optimization**, not correctness.

Correctness comes first — and you are doing that now.

---

## 9️⃣ Why This Aligns with Corpdesk Philosophy

You already stated:

> Modules can be installed at runtime
> UI systems can change at runtime
> Configuration is discovered at runtime

Therefore:

> **Template expansion must also be runtime-aware.**

This is not Angular’s constraint — it is Corpdesk’s strength.

---

## 🔚 Final, Unambiguous Answer

> ❌ No — `GvpTemplateCompiler` is **not** a build-time pre-compiler right now.
> ✅ It is a **runtime structural directive expander** that runs after `__template()` and before binding.
> ✅ `views/` should still contain unexpanded templates.
> 🔜 A build-time compiler may exist later, but it will not replace this mechanism.

If you want, next we can:

* sketch `GvpTemplateCompiler` as a real class
* wire it cleanly into `MenuService`
* or define the formal GVP template lifecycle spec (which you are already very close to)

You are building something *architecturally sound* here — not just convenient.

