Yes — there **is** a simple, clean, internationally accepted way to achieve this **without breaking your current architecture** and without pulling in a heavyweight framework.

What you’re describing maps *exactly* to the problem space already solved by **static syntax highlighters**.

Below is a **practical, minimal, production-grade recommendation**, aligned with Corpdesk’s philosophy.

---

## 🎯 What we need (restated precisely)

You want a code viewer that:

1. ✅ Does syntax colouring
2. ✅ Formats code cleanly
3. ✅ Works based on declared language
4. ✅ Is lightweight
5. ✅ Does **not** interfere with DOM lifecycle, binder, or UI-system switching
6. ✅ Can live inside `views/*.controller.js`

This eliminates:

* Monaco Editor (too heavy)
* CodeMirror (too interactive, heavier)
* Anything requiring virtual DOM

---

## ✅ Best Fit: **Prism.js**

### Why Prism is the right choice here

| Criteria                                     | Prism                    |
| -------------------------------------------- | ------------------------ |
| Lightweight                                  | ✅ Very                   |
| Static HTML friendly                         | ✅ Designed for this      |
| No virtual DOM                               | ✅                        |
| Declarative (`<code class="language-html">`) | ✅                        |
| Works post-render                            | ✅                        |
| Widely used                                  | ✅ International standard |
| Easy to explain to developers                | ✅                        |

Prism is *perfect* for documentation and demo pages.

---

## 🧠 How Prism Works (important to understand)

Prism:

* Does **not** manage state
* Does **not** alter your app lifecycle
* Just:

  1. Looks for `<pre><code class="language-xxx">`
  2. Highlights it
  3. Done

That means:

* You control **when** highlighting happens
* You call it after DOM is stable
* It fits *perfectly* with your existing `DomStabilityProbeService`

---

## 🧩 Minimal Integration Strategy (Corpdesk-friendly)

### 1️⃣ Include Prism (once, globally)

You can load it via CDN **or bundle it later**.

**CSS (theme):**

```html
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/npm/prismjs/themes/prism.css"
/>
```

**JS core + languages you need:**

```html
<script src="https://cdn.jsdelivr.net/npm/prismjs/prism.js"></script>
<script src="https://cdn.jsdelivr.net/npm/prismjs/components/prism-markup.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/prismjs/components/prism-javascript.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/prismjs/components/prism-typescript.min.js"></script>
```

> Later, this can be moved into Corpdesk assets.

---

### 2️⃣ Mark code blocks with language

In your controller template:

```html
<pre
  id="gvsDocCodeBlock"
  class="cd-code-block mt-3"
  style="display:none"
>
<code class="language-html">
${this.escapeHtml(this.getCode())}
</code>
</pre>
```

That’s it structurally.

---

### 3️⃣ Trigger highlighting explicitly (observable + debuggable)

Add this method to your controller:

```js
highlightCode() {
  if (window.Prism) {
    console.log("[gvs-docs] Highlighting code block");
    Prism.highlightAll();
  } else {
    console.warn("[gvs-docs] Prism not loaded");
  }
}
```

---

### 4️⃣ Call it at the right time

Modify `updateCodeVisibility()`:

```js
updateCodeVisibility() {
  const codeEl = document.getElementById("gvsDocCodeBlock");
  if (!codeEl) return;

  codeEl.style.display = this.showCode ? "block" : "none";

  if (this.showCode) {
    // Allow DOM to settle before highlighting
    setTimeout(() => this.highlightCode(), 0);
  }
}
```

This:

* avoids race conditions
* respects DOM stability
* is fully traceable

---

## 🧪 Resulting UX (what developers see)

* Clean syntax colouring
* Correct HTML indentation
* Language-aware rendering
* Works in:

  * Bootstrap 5
  * Material Design
* Zero coupling to GVS
* Zero coupling to binder

This is **exactly** how VuePress, Docusaurus, and many MD engines do it.

---

## 🧠 Formatting (important clarification)

> “code formatting”

Prism:

* **does not auto-format code**
* it **renders what you give it**

This is a feature, not a limitation.

### Best practice:

* Keep `getCode()` formatted properly
* (Optional later) run it through Prettier **offline** or build-time

This keeps runtime light.

---

## 🚀 Future-proofing (GVS synergy)

Later, GVS can add:

```html
<gvs-code language="html">
  ...
</gvs-code>
```

Internally:

* outputs `<pre><code class="language-html">`
* calls Prism automatically

Your current solution becomes the **reference implementation**.

---

## ✅ Final Recommendation

**Use Prism.js**
It is:

* simple
* standard
* teachable
* production-safe
* aligned with Corpdesk’s architecture

If you want, next we can:

* package Prism as `CdCodeHighlighterService`
* add theme switching
* add line numbers
* integrate copy-button overlay

But for now — this hits **international documentation standards** with minimal complexity.
