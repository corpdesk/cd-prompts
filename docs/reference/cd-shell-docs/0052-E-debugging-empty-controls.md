Perfect — that is **exactly** the right scientific move.
By collapsing the investigation to **one scalar field (`appName`)**, we eliminate noise and make the result **generalizable**.

Below is a **tight, falsifiable test protocol** focused *only* on `appName`.

No assumptions.
No extrapolation.
Each step either **passes** or **fails**.

---

# Single-Field Diagnostic Protocol (appName)

### Target Field

```html
<input
  type="text"
  name="appName"
  cdformcontrol
  class="cd-valid mdc-text-field__input"
/>
```

### Expected Behavior

If `CdFormControl('appName')` has a value, it **must appear** in this input.

---

## STEP 1 — Prove the Model Has the Value (State Truth)

### Action

Immediately before `bindToDom()` is called:

```ts
console.log(
  '[TEST-1] appName in model:',
  this.form.controls.appName?.value
);
```

### Pass Condition

```
[TEST-1] appName in model: "CorpDesk Enterprise"
```

### Fail Meaning

* Backend fetch failed
* `patchValue()` not called
* Wrong key name

❌ **If this fails → stop. UI is innocent.**

---

## STEP 2 — Prove Binder Finds the Element (Selector Truth)

### Action

Inside `bindToDom()` right after querying the element:

```ts
console.log(
  '[TEST-2] appName input found:',
  input,
  'tag:',
  input?.tagName
);
```

### Pass Condition

* `input` is an `HTMLInputElement`
* `tagName === "INPUT"`

❌ If null → selector mismatch
(but your HTML already proves this passes)

---

## STEP 3 — Prove Initial Value Write Happens (Critical)

This is **the most important step**.

### Action

Inside **initial sync**, right after setting the value:

```ts
console.log(
  '[TEST-3] after initial write:',
  'DOM value =',
  (input as HTMLInputElement).value,
  'MODEL value =',
  control.value
);
```

### Pass Condition

```
DOM value = "CorpDesk Enterprise"
MODEL value = "CorpDesk Enterprise"
```

### Fail Meaning (Most Likely Root)

* Initial sync not executing
* Wrong write path
* Value overwritten later

❌ **If this fails → root cause found**

---

## STEP 4 — Prove Adaptor Does NOT Reset Value (Hydration Truth)

Material Design is the **only remaining suspect** for `appName`.

### Action

After adaptor initialization (or `setTimeout 0`):

```ts
setTimeout(() => {
  const el = document.querySelector(
    'input[name="appName"]'
  ) as HTMLInputElement;

  console.log(
    '[TEST-4] post-adaptor:',
    'DOM value =',
    el.value
  );
}, 0);
```

### Pass Condition

```
DOM value = "CorpDesk Enterprise"
```

### Fail Meaning

* Adaptor reinitializes input
* MDC text-field JS resets value
* Value write occurs **before** adaptor hydration

📌 This would confirm a **write-order violation**, not a binding issue.

---

## STEP 5 — One Sanity Check (Manual Injection)

This isolates *everything* except the browser.

### Action (in DevTools console)

```js
document.querySelector('input[name="appName"]').value = 'TEST';
```

### Expected Result

* `"TEST"` appears immediately in the UI

### Interpretation

| Result     | Meaning                        |
| ---------- | ------------------------------ |
| Appears    | Browser & DOM are fine         |
| Disappears | JS is actively resetting value |

---

# Decision Table (Single Field)

| First Failing Step | Conclusion                           |
| ------------------ | ------------------------------------ |
| Step 1             | Backend / state issue                |
| Step 3             | Binder initial sync bug              |
| Step 4             | Material adaptor hydration overwrite |
| Step 5             | External script interference         |

This **cannot** fail silently — one step will break.

---

## Why This Is Sufficient for All Fields

`appName` is:

* Simple `<input type="text">`
* No custom component
* No checkbox semantics
* No select semantics

👉 If `appName` fails, **everything else must fail**
👉 If `appName` passes, remaining failures are **type-specific**

---

## What I Strongly Expect (Based on Evidence)

Given your rendered HTML and earlier code:

> **Initial value is written before Material hydration and then reset.**

That would explain:

* `cd-valid` class present
* Empty visible value
* Everything else “working”

But we don’t assume —
**the steps above will prove it.**

---

When you run this, tell me **which step fails first** (just the step number).
From that single fact, the fix becomes trivial and localized.

---

## Date: 2026-01-15, Time: 17:28
