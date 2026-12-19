# GVS — GVP View Syntax: Technical Documentation

**Document ID:** 0053-A-gvs  
**Version:** 1.0  
**Status:** Technical Reference  
**Process Name:** GVS (GVP View Syntax)  
**Parent Protocol:** GVP (Generic View Protocol) — see docs/0049-generic-view-protocol.md

---

## 1. Executive Summary

**GVS (GVP View Syntax)** is a lightweight, declarative view syntax used by the Corpdesk GUI layer (`cd-guig`) to render dynamic UI using plain HTML templates and controller state. It operates at runtime without requiring a framework runtime such as Angular, React, or Vue.

GVS is the concrete syntax implementation of the **Generic View Protocol (GVP)** — an architectural standard designed to decouple the structural and logical intent of a User Interface from its concrete platform implementation.

GVS is:

- Framework-independent
- Runtime-loaded module compatible
- Progressively enhanceable
- AI- and generator-friendly
- Free of compile-time toolchains

---

## 2. Design Philosophy

GVS adheres to the following principles:

| Principle | Description |
|-----------|-------------|
| **Declarative** | HTML describes intent, not behavior |
| **Minimal** | Only essential directives exist |
| **Explicit** | No hidden magic or implicit globals |
| **Runtime-safe** | Works with dynamic module loading |
| **Extendable** | New directives can be added without breaking templates |

---

## 3. High-Level Architecture

GVS is not a single compiler — it is a **directive-driven pipeline**.

### 3.1 Processing Flow

```
Controller → Template → GVS Compiler → DOM
```

1. A controller exposes **state and methods**
2. A template is rendered as raw HTML
3. `GvsTemplateCompilerService`:
   - Expands structural directives
   - Interpolates expressions
   - Binds attributes
4. The final DOM is attached to the page

### 3.2 Core Services

| Service | Responsibility |
|---------|----------------|
| `GvsService` | Entry point, orchestration |
| `GvsPipelineService` | Ordered execution of directives |
| `GvsDirectiveRegistryService` | Registers and resolves directives |
| `GvsTemplateEngineService` | Template lifecycle |
| `GvsTemplateCompilerService` | DOM expansion & interpolation |
| `GvsTemplateContextService` | Scope & evaluation context |
| `GvsTraceService` | Debug / directive tracing |

This design allows **new directives to be added without modifying the compiler**.

---

## 4. Basic Concepts

### 4.1 Controller

A controller is a plain JavaScript object:

```ts
export const ctlExample = {
  title: "Example",
  items: ["A", "B", "C"],
};
```

All controller properties are available to the template.

### 4.2 Template

A template is raw HTML containing directives and interpolation expressions:

```html
<h1>{{ title }}</h1>
<ul>
  <li *gvsFor="let item of items">{{ item }}</li>
</ul>
```

### 4.3 Directive Categories

GVS directives fall into **four conceptual groups**:

1. **Structural directives** — add, remove, or duplicate DOM nodes
2. **Flow-control directives** — switch/case semantics
3. **Composition directives** — template composition and layout
4. **Utility / debug directives** — infrastructure and tracing

---

## 5. Structural Directives

Structural directives **add, remove, or duplicate DOM nodes**.

### 5.1 `*gvsFor`

**Service:** `gvs-for-directive.service.ts`

```html
<li *gvsFor="let item of items">
  {{ item }}
</li>
```

- Repeats an element for each item in an iterable
- Injects:
  - loop variable
  - `$index`

**Status:** ✅ Implemented, ✅ Demo verified

### 5.2 `*gvsIf`

**Service:** `gvs-if-directive.service.ts`

```html
<div *gvsIf="isAdmin">
  Admin tools
</div>
```

- Renders element only if expression is truthy

**Status:** ✅ Implemented

### 5.3 `*gvsElseIf`

**Service:** `gvs-else-if-directive.service.ts`

```html
<div *gvsIf="mode === 'view'">View</div>
<div *gvsElseIf="mode === 'edit'">Edit</div>
```

- Must follow `*gvsIf`
- Evaluated sequentially

**Status:** ✅ Implemented

### 5.4 `*gvsElse` / `*gvsDefault`

**Service:** `gvs-default-directive.service.ts`

```html
<div *gvsIf="ready">Ready</div>
<div *gvsDefault>Loading...</div>
```

- Catch-all fallback when no prior condition matched

**Status:** ✅ Implemented

---

## 6. Switch / Case Flow Control

These directives work together and **mirror `switch/case` semantics**.

### 6.1 `*gvsSwitch`

**Service:** `gvs-switch-directive.service.ts`

```html
<div *gvsSwitch="status">
  <span *gvsCase="'active'">Active</span>
  <span *gvsCase="'disabled'">Disabled</span>
  <span *gvsDefault>Unknown</span>
</div>
```

- Evaluates expression once
- Activates matching case

**Status:** ✅ Implemented

### 6.2 `*gvsCase`

**Service:** `gvs-case-directive.service.ts`

- Must be a child of `*gvsSwitch`
- Compared using strict equality

**Status:** ✅ Implemented

### 6.3 `*gvsDefault` (Switch context)

**Service:** `gvs-default-directive.service.ts`

- Used when no case matches

**Status:** ✅ Implemented

---

## 7. Composition & Layout Directives

These directives enable **template composition**, critical for systemized UI.

### 7.1 `gvs-block`

**Service:** `gvs-block-directive.service.ts`

```html
<div gvs-block="toolbar">
  <button>Save</button>
</div>
```

- Defines a named block
- Can be overridden or injected elsewhere

**Status:** ✅ Implemented

### 7.2 `gvs-slot`

**Service:** `gvs-slot-directive.service.ts`

```html
<div gvs-slot="toolbar"></div>
```

- Placeholder for a named block
- Enables layout composition

**Status:** ✅ Implemented

### 7.3 `gvs-fragment`

**Service:** `gvs-fragment-directive.service.ts`

```html
<gvs-fragment>
  <h3>Reusable Content</h3>
</gvs-fragment>
```

- Logical grouping
- Does not render a wrapper element
- Useful for reuse and clean DOM output

**Status:** ✅ Implemented

---

## 8. Utility & Infrastructure Directives

### 8.1 Directive Registry

**Service:** `gvs-directive-registry.service.ts`

- Registers directives
- Defines execution order
- Enables pluggable directives

This is the **key enabler for automation and AI integration**.

### 8.2 GVS Tracing

**Service:** `gvs-trace.service.ts`

- Directive execution logs
- Template expansion traces
- Debugging complex templates

**Example (dev mode):**

```
[GVS][Trace] gvsFor expanded (items: 4)
[GVS][Trace] gvsIf skipped (false)
```

---

## 9. Interpolation & Binding

### 9.1 Interpolation

```html
{{ user.name }}
```

- Evaluated in controller scope
- Safe fallback on errors

### 9.2 Attribute Binding

```html
<option [value]="level">
  {{ level }}
</option>
```

- Expression evaluated
- Attribute replaced
- Binding removed post-compile

### 9.3 Event Binding

```html
<button (click)="auth()">Sign In</button>
```

- Event name enclosed in parentheses
- Expression evaluated on event trigger
- Supports argument passing (`$event`, literals, numbers)

**Status:** ⏳ In progress

---

## 10. Corpdesk Frontend Coding Mechanics

The following sections document how GVS integrates with the Corpdesk frontend module system.

### 10.1 Module Structure

A Corpdesk module consolidates multiple controller files into a single module structure via `index.js`, in sync with a corresponding menu.

**Directory structure example:**

```sh
corpdesk@emp-12 ~/cd-node (main)> tree src/CdNode/sys/user/view/
src/CdNode/sys/user/view/
├── index.d.ts
├── index.js
├── module.json
├── session.controller.js
├── sign-in.controller.js
├── sign-up.controller.js
└── user.controller.js
```

> **Note:** While `sign-in.controller.js` and `sign-up.controller.js` are demonstrated as source files, in the final implementation they will be auto-generated from controller and service `.ts` files.

### 10.2 Controller Pattern

Controllers follow a consistent lifecycle pattern:

| Method | Purpose |
|--------|---------|
| `__init()` | Initialize form, binder, and state |
| `__template()` | Return HTML template string |
| `__setup()` | Run after template is rendered to DOM |
| `__activate()` | Re-establish bindings when view is injected |
| `__deactivate()` | Remove DOM-dependent listeners when view is removed |

**Example: Sign-in Controller**

```js
export const ctlSignIn = {
  form: null,
  binder: null,

  __init() {
    this.form = new CdFormGroup({
      userName: new CdFormControl("", [
        CdValidators.required("Username is required"),
      ]),
      password: new CdFormControl("", [
        CdValidators.required("Password is required"),
        CdValidators.minLength(4, "Password must be at least 4 characters"),
      ]),
    });

    this.binder = new CdDirectiveBinderService(this.form, "#signInForm", this);
  },

  __template() {
    return `
      <form id="signInForm" class="cd-form">
        <div class="cd-form-field">
          <label for="userName">Username</label>
          <input id="userName" name="userName" cdFormControl placeholder="Enter username" />
          <div class="error-message" data-error-for="userName"></div>
        </div>
        <div class="cd-form-field">
          <label for="password">Password</label>
          <input id="password" name="password" type="password" cdFormControl placeholder="Enter password" />
          <div class="error-message" data-error-for="password"></div>
        </div>
        <button cdButton>Sign In</button>
      </form>
    `;
  },

  __setup() {
    if (!this.form) this.__init();
    const form = document.querySelector("#signInForm");
    if (form) {
      form.addEventListener("submit", (event) => {
        event.preventDefault();
        this.auth();
      });
    }
  },

  async auth() {
    const validationResult = this.form.validateAll();
    this.binder.applyValidationStyles(validationResult);
    if (!this.form.valid) {
      alert("Please correct the highlighted errors.");
      return;
    }
    const user = this.form.value;
    console.log("Authenticating:", user);
    alert(`Welcome, ${user.userName}!`);
  },

  __deactivate() {
    if (this.binder?.unbindAllDomEvents) {
      this.binder.unbindAllDomEvents();
    }
  },

  async __activate() {
    if (this.binder?.bindToDom) {
      await this.binder.bindToDom();
    }
  },
};
```

### 10.3 Module Consolidation

**`index.js`** consolidates controller files into a module structure:

```js
// src/CdNode/sys/user/view/index.js

import { ctlSignIn } from "./sign-in.controller.js";
import { ctlSignUp } from "./sign-up.controller.js";

export const cdUserModule = {
  ctx: "sys",
  isDefault: true,
  moduleId: "cd-user",
  moduleName: "Auto-Generated Module",
  moduleGuid: "auto-guid",
  controllers: [
    { name: "sign-in", instance: ctlSignIn, template: ctlSignIn.__template(), default: true },
    { name: "sign-up", instance: ctlSignUp, template: ctlSignUp.__template(), default: false },
  ],
  menu: [
    {
      label: 'cd-user',
      route: 'sys/cd-user',
      children: [
        { label: 'sign-in', itemType: 'route', route: 'sys/cd-user/sign-in', template: ctlSignIn.__template() },
        { label: 'sign-up', itemType: 'route', route: 'sys/cd-user/sign-up', template: ctlSignUp.__template() }
      ]
    }
  ],
};

export const module = cdUserModule;
```

### 10.4 View Processing Facilities

#### 10.4.1 Form Group Controller

```ts
export class CdFormGroup extends CdAbstractControlModel {
  controls: Record<string, CdFormControl<any>>;
  valid = true;

  constructor(controls: Record<string, CdFormControl<any>>) {
    super();
    this.controls = controls;
  }

  get value(): Record<string, any> {
    const result: Record<string, any> = {};
    for (const [key, control] of Object.entries(this.controls)) {
      result[key] = control.value;
    }
    return result;
  }

  validateAll(): Record<string, string | null> {
    const result: Record<string, string | null> = {};
    this.valid = true;
    for (const [key, control] of Object.entries(this.controls)) {
      const error = control.validate();
      result[key] = error;
      if (error) this.valid = false;
    }
    return result;
  }

  markAllAsTouched(): void {
    for (const control of Object.values(this.controls)) {
      control.markAsTouched();
    }
  }

  patchValue(value: Record<string, any>, options: CdControlOptions = { emitEvent: true }): void {
    Object.keys(value).forEach((key) => {
      if (this.controls[key]) {
        this.controls[key].setValue(value[key], options);
      }
    });
  }

  setValue(value: Record<string, any>, options: { emitEvent?: boolean } = {}): void {
    Object.keys(this.controls).forEach((key) => {
      this.controls[key].setValue(value[key], options);
    });
  }

  disable(): void {
    Object.values(this.controls).forEach((c) => c.disable());
  }

  reset(): void {
    for (const control of Object.values(this.controls)) {
      control.reset();
    }
  }

  get touched(): boolean {
    return Object.values(this.controls).some((control) => control.touched);
  }

  get dirty(): boolean {
    return Object.values(this.controls).some((control) => control.dirty);
  }

  validate(): string | null {
    let hasError = false;
    for (const control of Object.values(this.controls)) {
      if (control.validate()) hasError = true;
    }
    return hasError ? "INVALID_GROUP" : null;
  }

  enable(): void {
    this.disabled = false;
    Object.values(this.controls).forEach((control) => control.enable());
  }
}
```

#### 10.4.2 Form Controller

```ts
export class CdFormControl<T = any> extends CdAbstractControlModel {
  private _errors: string[] = [];
  private _value: T | null;
  private _validators: ((value: T | null) => string | null)[];
  private _onChange: (value: T | null) => void = () => {};

  touched = false;
  dirty = false;

  constructor(
    value: T | null = null,
    validators: ((value: T | null) => string | null)[] = []
  ) {
    super();
    this._value = value;
    this._validators = validators;
  }

  registerOnChange(fn: (value: T | null) => void) {
    this._onChange = fn;
  }

  get value(): T | null {
    return this._value;
  }

  get valid(): boolean {
    return this._errors.length === 0;
  }

  get errors(): string[] {
    return this._errors;
  }

  get error(): string | null {
    return this._errors.length > 0 ? this._errors[0] : null;
  }

  setValue(value: T | null, options: CdControlOptions = { emitEvent: true }): void {
    if (this._value !== value) {
      this._value = value;
      this.dirty = true;
      if (options.emitEvent && typeof this._onChange === "function") {
        this._onChange(value);
      }
    }
    this.validate();
  }

  markAsTouched(): void {
    this.touched = true;
  }

  validate(): string | null {
    this._errors = [];
    for (const validator of this._validators) {
      const result = validator(this._value);
      if (result) this._errors.push(result);
    }
    return this.error;
  }

  reset(value: T | null = null): void {
    this._value = value;
    this._errors = [];
    this.touched = false;
    this.dirty = false;
  }
}
```

#### 10.4.3 Validation Controller

```ts
export class CdValidators {
  static required(message?: string) {
    return (value: any): string | null => {
      return value === null || value === undefined || value === ""
        ? message || "This field is required"
        : null;
    };
  }

  static minLength(length: number, message?: string) {
    return (value: string): string | null => {
      return value && value.length < length
        ? message || `Minimum length is ${length}`
        : null;
    };
  }

  static email(message?: string) {
    return (value: string): string | null => {
      return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value)
        ? null
        : message || "Invalid email address";
    };
  }
}
```

#### 10.4.4 Directive Binding Service

```ts
export class CdDirectiveBinderService {
  private form?: CdFormGroup;
  private formElement!: HTMLElement;
  private controllerInstance: any;
  private formSelector: string;
  private uiSystem: string = "bootstrap-538";
  private eventListeners: { element: HTMLElement; event: string; handler: (e: Event) => void }[] = [];
  private hasReboundAfterAdaptor = false;
  private lastBoundController: any | null = null;
  private boundOnce = false;

  constructor(form: CdFormGroup | undefined, formSelector: string, controllerInstance: any) {
    this.form = form;
    this.formSelector = formSelector;
    this.controllerInstance = controllerInstance;

    if (typeof window !== "undefined" && (window as any).CD_ACTIVE_UISYSTEM) {
      this.uiSystem = (window as any).CD_ACTIVE_UISYSTEM;
    }
  }

  public async onDomStable(signal: {
    phase: "dom_stable";
    root: HTMLElement;
    controller: any;
    uiSystem?: string;
    timestamp?: number;
  }): Promise<void> {
    if (!signal?.root) return;

    if (this.lastBoundController === signal.controller) {
      return;
    }

    this.lastBoundController = signal.controller;
    this.boundOnce = true;
    await this.rebind();
  }

  public async bindToDom(): Promise<void> {
    this.formElement = document.querySelector(this.formSelector) as HTMLElement;

    if (!this.formElement) {
      console.error(`[Binder] CRITICAL: Root element not found: ${this.formSelector}`);
      return;
    }

    this.dispatchLifecycleEvent("cd:form:bound");

    if (this.uiSystem === "material-design" && !this.hasReboundAfterAdaptor) {
      this.hasReboundAfterAdaptor = true;
    }

    this.bindFormControls();
    this.bindEventDirectives();
  }

  public async rebind(): Promise<void> {
    this.unbindAllDomEvents();
    await this.bindToDom();
  }

  private bindFormControls(): void {
    if (!this.form) return;
    if (!this.form.controls) return;

    Object.entries(this.form.controls).forEach(([key, control]) => {
      const selector = `[name="${key}"][cdFormControl]`;
      const input = this.formElement.querySelector(selector) as (HTMLElement & { value?: any; checked?: boolean }) | null;

      if (!input) return;

      control.registerOnChange((newValue: any) => {
        if (input instanceof HTMLInputElement && input.type === "checkbox") {
          input.checked = !!newValue;
        } else if ("value" in input) {
          input.value = newValue ?? "";
        }
        this.applyValidationStyles({ [key]: control.error });
      });

      const inputHandler = (e: Event) => {
        const target = e.target as HTMLInputElement;
        const value = target.type === "checkbox" ? target.checked : target.value;
        control.setValue(value, { emitEvent: false });
        this.applyValidationStyles({ [key]: control.error });
      };

      const blurHandler = () => {
        control.markAsTouched();
        this.applyValidationStyles({ [key]: control.error });
      };

      input.addEventListener("input", inputHandler);
      input.addEventListener("blur", blurHandler);

      this.eventListeners.push(
        { element: input, event: "input", handler: inputHandler },
        { element: input, event: "blur", handler: blurHandler },
      );

      if (input instanceof HTMLInputElement && input.type === "checkbox") {
        input.checked = !!control.value;
      } else if ("value" in input) {
        input.value = control.value ?? "";
      }

      this.applyValidationStyles({ [key]: control.error });
    });
  }

  private bindEventDirectives(): void {
    const allElements = this.formElement.querySelectorAll("*");

    allElements.forEach((el: any) => {
      Array.from(el.attributes).forEach((attr: any) => {
        const match = attr.name.match(/^\(([^)]+)\)$/);
        if (!match) return;

        const eventName = match[1];
        const expression = attr.value;

        const gvsKey = `__gvs_${eventName}_bound`;
        if (el[gvsKey] === expression) return;

        const handler = (e: Event) => this.invokeDirectiveMethod(expression, e);

        el.addEventListener(eventName, handler);

        this.eventListeners.push({
          element: el as HTMLElement,
          event: eventName,
          handler,
        });
      });
    });
  }

  public unbindAllDomEvents(): void {
    this.eventListeners.forEach(({ element, event, handler }) => {
      try {
        element.removeEventListener(event, handler);
      } catch {}
    });
    this.eventListeners = [];
  }

  private invokeDirectiveMethod(expression: string, event: Event): void {
    try {
      const fnMatch = expression.match(/^([a-zA-Z0-9_]+)\s*\(([^)]*)\)/);
      if (!fnMatch) return;

      const fnName = fnMatch[1];
      const rawArgsString = fnMatch[2] || "";
      const controller = this.controllerInstance;

      if (controller && typeof controller[fnName] === "function") {
        const args = rawArgsString.split(",").map((arg) => {
          const trimmed = arg.trim();
          if (trimmed === "$event") return event;
          if (/^['"].*['"]$/.test(trimmed)) {
            return trimmed.substring(1, trimmed.length - 1);
          }
          if (!isNaN(Number(trimmed)) && trimmed !== "") return Number(trimmed);
          return trimmed;
        });

        controller[fnName].apply(controller, args);
      }
    } catch (err) {
      console.error("[Binder] Error invoking directive method", err);
    }
  }

  validateAll(): void {
    if (!this.form) return;
    const result = this.form.validateAll();
    this.applyValidationStyles(result);
  }

  applyValidationStyles(result: Record<string, string | null>): void {
    if (!this.form || !this.formElement) return;

    for (const [key, error] of Object.entries(result)) {
      const input = this.formElement.querySelector(`[name="${key}"]`) as HTMLElement | null;
      const errorDiv = this.formElement.querySelector(`[data-error-for="${key}"]`) as HTMLElement | null;

      if (!input) continue;

      input.classList.remove("cd-valid", "cd-invalid");

      if (error) {
        input.classList.add("cd-invalid");
        if (errorDiv) errorDiv.textContent = error;
      } else {
        input.classList.add("cd-valid");
        if (errorDiv) errorDiv.textContent = "";
      }
    }
  }

  private dispatchLifecycleEvent(name: string): void {
    const event = new CustomEvent(name, {
      bubbles: true,
      detail: {
        formSelector: this.formSelector,
        uiSystem: this.uiSystem,
        controller: this.controllerInstance,
      },
    });

    document.dispatchEvent(event);
  }
}
```

### 10.5 Theme Service

```ts
import { cdFetch } from "../../base/services/cd-fetch.service.js";
import { ITheme } from "../models/themes.model.js";

export class ThemeService {
  static currentTheme: ITheme | null = null;

  async loadThemeConfig(themeId = "default"): Promise<ITheme> {
    const res = await cdFetch.fetch(`/themes/${themeId}/theme.json`);
    if (!res.ok) throw new Error(`Failed to load theme config: ${res.statusText}`);

    const theme = (await res.json()) as ITheme;
    ThemeService.setActiveTheme(theme);
    return theme;
  }

  static setActiveTheme(theme: ITheme) {
    ThemeService.currentTheme = theme;

    if (theme?.colors) {
      Object.entries(theme.colors).forEach(([key, value]) => {
        const val = String(value);
        document.documentElement.style.setProperty(`--cd-${key}-color`, val);
      });
    }
  }

  static get layout() {
    return ThemeService.currentTheme?.layout || {};
  }

  static get activeTheme(): ITheme | null {
    return ThemeService.currentTheme;
  }
}
```

---

## 11. Directive Summary Table

| Directive | Type | Status |
|-----------|------|--------|
| `{{ }}` | Interpolation | ✅ |
| `*gvsFor` | Structural | ✅ |
| `*gvsIf` | Structural | ✅ |
| `*gvsElseIf` | Structural | ✅ |
| `*gvsDefault` | Structural | ✅ |
| `*gvsSwitch` | Flow | ✅ |
| `*gvsCase` | Flow | ✅ |
| `gvs-block` | Composition | ✅ |
| `gvs-slot` | Composition | ✅ |
| `gvs-fragment` | Composition | ✅ |
| `(event)` | Event | ⏳ |

---

## 12. Demo Roadmap

Demos follow this order:

1. ✅ Static select
2. ✅ `*gvsFor` select
3. `*gvsIf / ElseIf / Default`
4. `*gvsSwitch / Case`
5. `gvs-block / gvs-slot`
6. `gvs-fragment`
7. Full consumer-resource page

Each demo:

- Validates one directive group
- Serves as regression test
- Extends this document

---

## 13. Key Insights

GVS is **not a templating trick**. It is:

- A **directive runtime**
- A **systemizable UI substrate**
- A **future AI-targetable DSL**

The presence of:

- a registry
- a pipeline
- trace services

puts GVS closer to **Angular's compiler phase**, but at **runtime**, which is exactly what Corpdesk needs.

---

## 14. Next Actions

| Action | Status |
|--------|--------|
| Accept this document as v1.0 | ✅ |
| Add directive-specific demos | ⏭️ |
| Use consumer-resource page as integration proof | ⏭️ |
| Formal directive lifecycle contracts | ⏭️ |
| Optional static pre-validation | ⏭️ |
| Template snapshot testing | ⏭️ |

---

## 15. References

| Document | Description |
|----------|-------------|
| `docs/0049-generic-view-protocol.md` | Generic View Protocol (GVP) specification |
| `0053-A-gvs.md` | GVS — GVP View Syntax (Developer Guide) |
| `src/CdNode/sys/cd-guig/services/` | GVS core services implementation |
| `src/CdNode/sys/user/view/` | Example module using GVS |

---

**End of Document**