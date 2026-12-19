
# 1. Corpdesk GVS(frontend coding mechanics):
The following codes are demonstration for corpdesk frontend coding mechanics.
It is inspired by Angular framework.
In this demonstration, sign-in.controller.js and sign-up.controller.js are used to show that multiple files in a <module-name>/views directory constitute module consolidation of programable html files. It is also important to note that while in this demonstration sign-in.controller.js and sign-up.controller.js are used like source files, in the the final implementation, they will be auto generatated from controller and service .ts files. 
The various `*.controller.ts` files are further processed to form the `index.js` displayed here. 
Note the the method _template() which is intended facilitate a concepte similar to Angular template.
We will later see how we also have directives that are used to help in formulation of the html structures.

Note how when index consolidate the controller files into a module structure via ./index.js in sync with a corresponding menu.


## 1.1: Directory structure: 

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

## 1.2.1: Sign-in Controller: 
While we are working on the version that is meant to have been compiled from src/CdNode/sys/user/controller/sign-in.controller.js, the eventual developer working version will be just typical .ts file similar to .component.ts in Angular.  This is to allow us to be able to work backwards on how the .ts files should be and how the compiler should work.
```js
// src/CdNode/sys/user/view/sign-in.controller.js

import { CdFormGroup } from "../../cd-guig/controllers/cd-form-group.control";
import { CdFormControl } from "../../cd-guig/controllers/cd-form.control";
import { CdValidators } from "../../cd-guig/controllers/cd-validators.controller";
import { CdDirectiveBinderService } from "../../cd-guig/services/cd-directive-binder.service";

export const ctlSignIn = {
  form: null,
  binder: null,

  /**
   * Initializes the controller — constructs the form and binder.
   */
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

    // Initialize binder — form selector must match template form ID
    this.binder = new CdDirectiveBinderService(this.form, "#signInForm", this);
  },

  /**
   * HTML template for the view.
   */
  __template() {
    return `
      <form id="signInForm" class="cd-form">
        <div class="cd-form-field">
          <label for="userName">Username</label>
          <input
            id="userName"
            name="userName"
            cdFormControl
            placeholder="Enter username"
          />
          <div class="error-message" data-error-for="userName"></div>
        </div>

        <div class="cd-form-field">
          <label for="password">Password</label>
          <input
            id="password"
            name="password"
            type="password"
            cdFormControl
            placeholder="Enter password"
          />
          <div class="error-message" data-error-for="password"></div>
        </div>

        <button cdButton>Sign In</button>
      </form>
    `;
  },

  /**
   * Runs after template is rendered to DOM.
   */
  __setup() {
    // Initialize form and binder if not already
    if (!this.form) this.__init();

    const form = document.querySelector("#signInForm");
    if (form) {
      form.addEventListener("submit", (event) => {
        event.preventDefault();
        this.auth();
      });
    }
  },

  /**
   * Authentication handler.
   */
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

  // 💡 NEW: Deactivation Hook - Runs when user clicks *away*
  __deactivate() {
    console.log('[ctlSignIn][__deactivate] 01')
    // Stop any active animations, remove DOM-dependent listeners, etc.
    // The binder must provide a way to remove all listeners.
    if (this.binder?.unbindAllDomEvents) {
      this.binder.unbindAllDomEvents();
    }
  },

  // 💡 NEW: Activation Hook - Runs when view is *injected*
  async __activate() {
    console.log('[ctlSignIn][__activate] 01')
    // Re-establish DOM bindings and apply current form state
    if (this.binder?.bindToDom) {
      // This method must find the newly injected DOM (#settingsForm)
      // and re-attach all form control listeners (input, change, blur)
      await this.binder.bindToDom();
    }
    // Optional: Restore scroll position, run focus logic, etc.
  },
};
```

## 1.2.2: Sign-up Controller: Similar to above.
```ts
// src/CdNode/sys/user/view/sign-up.controller.js

export const ctlSignUp = {
  username: "",
  password: "",
  binder: null,

  /**
   * Initializes the controller — constructs the form and binder.
   */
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

    // Initialize binder — form selector must match template form ID
    this.binder = new CdDirectiveBinderService(this.form, "#signUpForm", this);
  },

  __template() {
    return `
      <form id="signUpForm" class="cd-sign-up">
        <h1 class="cd-heading">Signup</h1>

        <label>Username</label>
        <input cd-model="username" placeholder="Username" />

        <label>Password</label>
        <input cd-model="password" type="password" placeholder="Password" />

        <button type="button" cd-click="auth">Signup</button>
      </form>
    `;
  },

  __setup() {
    console.log("[cd-user] Controller setup complete");
  },

  auth() {
    console.log("Signup triggered with:", this.username, this.password);
    alert(`Hello, ${this.username}!`);
  },

  // 💡 NEW: Deactivation Hook - Runs when user clicks *away*
  __deactivate() {
    // Stop any active animations, remove DOM-dependent listeners, etc.
    // The binder must provide a way to remove all listeners.
    if (this.binder?.unbindAllDomEvents) {
      this.binder.unbindAllDomEvents();
    }
  },

  // 💡 NEW: Activation Hook - Runs when view is *injected*
  async __activate() {
    // Re-establish DOM bindings and apply current form state
    if (this.binder?.bindToDom) {
      // This method must find the newly injected DOM (#settingsForm)
      // and re-attach all form control listeners (input, change, blur)
      await this.binder.bindToDom();
    }
    // Optional: Restore scroll position, run focus logic, etc.
  },
};

```


## 1.3: Module consolidation in index.js
```js
// src/CdNode/sys/user/view/index.js

// To beenerated by post-build.js
// import { ctlSession } from "./session.controller.js";
import { ctlSignIn } from "./sign-in.controller.js";
import { ctlSignUp } from "./sign-up.controller.js";
// import { ctlUser } from "./user.controller.js";

export const cdUserModule = {
  ctx: "sys",
  isDefault: true,
  moduleId: "cd-user",
  moduleName: "Auto-Generated Module",
  moduleGuid: "auto-guid",
  // controller: ctlSignIn,
  // template: ctlSignIn.__template(),
  controllers: [
    { name: "sign-in", instance: ctlSignIn, template: ctlSignIn.__template(), default: true, },
    { name: "sign-up", instance: ctlSignUp, template: ctlSignUp.__template(), default: false, },
    // { name: "session", instance: ctlSession, template: ctlSession.__template(), default: false, },
  ],
  menu: [ // Menu structure is generated separately or hardcoded
    {
      label: 'cd-user',
      route: 'sys/cd-user',
      children: [
        { label: 'sign-in', itemType: 'route',  route: 'sys/cd-user/sign-in', template: ctlSignIn.__template() },
        { label: 'sign-up', itemType: 'route', route: 'sys/cd-user/sign-up', template: ctlSignUp.__template() }
      ]
    }
  ], 
};

export const module = cdUserModule;

```


## 1.4: Views Processing Facilities



## 1.4.1: Form Group Controller
```ts
import { CdControlOptions } from "../models/ui-form.model.js";
import { CdAbstractControlModel } from "../models/cd-abstruct-control.model.js";
import { CdFormControl } from "./cd-form.control.js";

export class CdFormGroup extends CdAbstractControlModel {
  controls: Record<string, CdFormControl<any>>;
  valid = true;

  constructor(controls: Record<string, CdFormControl<any>>) {
    super();
    console.log("CdFormGroup::_constructor()/01");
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

  /**
   * Updates a subset of the form control values.
   * Does not throw an error if a key is missing.
   */
  patchValue(
    value: Record<string, any>,
    options: CdControlOptions = { emitEvent: true }
  ): void {
    Object.keys(value).forEach((key) => {
      if (this.controls[key]) {
        this.controls[key].setValue(value[key], options);
      }
    });
  }

  /**
   * Updates all values in the group.
   * Strict version: should theoretically check if all keys exist.
   */
  setValue(
    value: Record<string, any>,
    options: { emitEvent?: boolean } = {}
  ): void {
    Object.keys(this.controls).forEach((key) => {
      this.controls[key].setValue(value[key], options);
    });
  }

  /**
   * Allows the UI to disable/enable entire sections
   */
  disable(): void {
    Object.values(this.controls).forEach((c) => c.disable());
  }

  reset(): void {
    for (const control of Object.values(this.controls)) {
      control.reset();
    }
  }

  /** A group is valid only if EVERY control inside it is valid */
  // get valid(): boolean {
  //   return Object.values(this.controls).every(control => control.valid);
  // }

  /** A group is touched if ANY control inside it has been touched */
  get touched(): boolean {
    return Object.values(this.controls).some((control) => control.touched);
  }

  /** A group is dirty if ANY control inside it has been modified */
  get dirty(): boolean {
    return Object.values(this.controls).some((control) => control.dirty);
  }

  /** Bulk validation: validates all children and returns the group-level result */
  validate(): string | null {
    let hasError = false;
    for (const control of Object.values(this.controls)) {
      if (control.validate()) hasError = true;
    }
    return hasError ? "INVALID_GROUP" : null;
  }

  // --- Bulk Operations ---

  enable(): void {
    this.disabled = false;
    Object.values(this.controls).forEach((control) => control.enable());
  }
}
```


## 1.4.2: Form Controller
```ts
import { CdControlOptions } from "../models/ui-form.model.js";
import { CdAbstractControlModel } from "../models/cd-abstruct-control.model.js";

export class CdFormControl<T = any> extends CdAbstractControlModel {
  // private _value: T;
  // private _validators: ((value: T) => string | null)[];
  private _errors: string[] = [];

  // touched = false;
  // dirty = false;

  // constructor(
  //   value: T = null,
  //   validators: ((value: T) => string | null)[] = []
  // ) {
  //   this._value = value;
  //   this._validators = validators;
  // }

  private _value: T | null;
  private _validators: ((value: T | null) => string | null)[];
  private _onChange: (value: T | null) => void = () => {}; // <--- Initialize here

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

  // Hook for Binder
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

  // setValue(value: T): void {
  //   if (this._value !== value) {
  //     this._value = value;
  //     this.dirty = true;
  //   }
  //   this.validate();
  // }
  // setValue(value: T, options: CdControlOptions = { emitEvent: true }): void {
  //   this._value = value;
  //   this.dirty = true;

  //   if (options.emitEvent && this._onChange) {
  //     this._onChange(this._value);
  //   }
  //   this.validate();
  // }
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

## 1.4.3: Validation Controller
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


## 1.4.4: Directive Binding Controller
```ts
// src/CdNode/sys/cd-guig/services/cd-directive-binder.service.ts

import { CdFormGroup } from "../controllers/cd-form-group.control.js";

// -------------------------------------------------------------
//  UI-SYSTEM AWARE BINDER (v1.2) — Form-optional, deterministic
// -------------------------------------------------------------
export class CdDirectiveBinderService {
  private form?: CdFormGroup;
  private formElement!: HTMLElement;
  private controllerInstance: any;
  private formSelector: string;

  private uiSystem: string = "bootstrap-538";

  private eventListeners: {
    element: HTMLElement;
    event: string;
    handler: (e: Event) => void;
  }[] = [];

  private hasReboundAfterAdaptor = false;

  // Determinism guards
  private lastBoundController: any | null = null;
  private boundOnce = false;

  constructor(
    form: CdFormGroup | undefined,
    formSelector: string,
    controllerInstance: any,
  ) {
    console.log("CdDirectiveBinderService::constructor()/start");

    this.form = form;
    this.formSelector = formSelector;
    this.controllerInstance = controllerInstance;

    if (typeof window !== "undefined" && (window as any).CD_ACTIVE_UISYSTEM) {
      this.uiSystem = (window as any).CD_ACTIVE_UISYSTEM;
      console.log(
        `[Binder] UI-System set to: ${this.uiSystem} (via window.CD_ACTIVE_UISYSTEM)`,
      );
    }
  }

  // -----------------------------------------------------------------
  // DOM STABILITY SIGNAL (preferred entry point)
  // -----------------------------------------------------------------
  public async onDomStable(signal: {
    phase: "dom_stable";
    root: HTMLElement;
    controller: any;
    uiSystem?: string;
    timestamp?: number;
  }): Promise<void> {
    console.log(">>> BINDER DOM STABLE ENTERED");
    if (!signal?.root) {
      console.warn("[Binder] Ignoring invalid DOM_STABLE signal", signal);
      return;
    }

    if (this.lastBoundController === signal.controller) {
      console.log(
        "[Binder] DOM_STABLE received but controller already bound — skipping",
      );
      return;
    }

    console.log("[Binder] DOM_STABLE received — rebinding deterministically", {
      controller: signal.controller?.constructor?.name,
      uiSystem: signal.uiSystem || this.uiSystem,
    });

    this.lastBoundController = signal.controller;
    this.boundOnce = true;

    await this.rebind();
  }

  // -----------------------------------------------------------------
  // CORE BIND ENTRY
  // -----------------------------------------------------------------
  public async bindToDom(): Promise<void> {
    console.log("[Binder] bindToDom() start");

    this.formElement = document.querySelector(this.formSelector) as HTMLElement;

    if (!this.formElement) {
      console.error(
        `[Binder] CRITICAL: Root element not found: ${this.formSelector}`,
      );
      return;
    }

    this.dispatchLifecycleEvent("cd:form:bound");

    // Legacy adaptor hook (preserved)
    if (this.uiSystem === "material-design" && !this.hasReboundAfterAdaptor) {
      this.hasReboundAfterAdaptor = true;
    }

    // ------------------------------
    // 1️⃣ FORM BINDING (OPTIONAL)
    // ------------------------------
    this.bindFormControls();

    // ------------------------------
    // 2️⃣ EVENT DIRECTIVES (ALWAYS)
    // ------------------------------
    this.bindEventDirectives();

    console.log("[Binder] bindToDom() completed");
  }

  // -----------------------------------------------------------------
  // SAFE REBIND
  // -----------------------------------------------------------------
  public async rebind(): Promise<void> {
    this.unbindAllDomEvents();
    await this.bindToDom();
  }

  // -----------------------------------------------------------------
  // FORM CONTROL BINDING (SAFE / OPTIONAL)
  // -----------------------------------------------------------------
  private bindFormControls(): void {
    if (!this.form) return;

    if (!this.form.controls) {
      console.warn("[Binder] Form provided but has no controls");
      return;
    }

    Object.entries(this.form.controls).forEach(([key, control]) => {
      const selector = `[name="${key}"][cdFormControl]`;
      const input = this.formElement.querySelector(selector) as
        | (HTMLElement & {
            value?: any;
            checked?: boolean;
          })
        | null;

      if (!input) {
        console.warn(
          `[Binder] No DOM element found for control key "${key}". Expected ${selector}`,
        );
        return;
      }

      console.log(
        `[Binder] Linking control "${key}" → <${input.tagName.toLowerCase()}>`,
      );

      // MODEL → DOM
      control.registerOnChange((newValue: any) => {
        if (input instanceof HTMLInputElement && input.type === "checkbox") {
          input.checked = !!newValue;
        } else if ("value" in input) {
          input.value = newValue ?? "";
        }

        this.applyValidationStyles({ [key]: control.error });
      });

      // DOM → MODEL
      const inputHandler = (e: Event) => {
        const target = e.target as HTMLInputElement;
        const value =
          target.type === "checkbox" ? target.checked : target.value;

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

      // Initial sync
      if (input instanceof HTMLInputElement && input.type === "checkbox") {
        input.checked = !!control.value;
      } else if ("value" in input) {
        input.value = control.value ?? "";
      }

      this.applyValidationStyles({ [key]: control.error });
    });
  }

  // -----------------------------------------------------------------
  // TEMPLATE EVENT DIRECTIVES (click, change, etc.)
  // -----------------------------------------------------------------

  private bindEventDirectives(): void {
    const allElements = this.formElement.querySelectorAll("*");

    allElements.forEach((el: any) => {
      Array.from(el.attributes).forEach((attr: any) => {
        const match = attr.name.match(/^\(([^)]+)\)$/);
        if (!match) return;

        const eventName = match[1];
        const expression = attr.value;

        // 🚩 INTEGRATION GUARD: Check if GVS already bound this event
        // We use a dynamic key check to be compatible with the GVS service
        const gvsKey = `__gvs_${eventName}_bound`;
        if (el[gvsKey] === expression) {
          console.debug(
            `[Binder] Skipping ${eventName} - already bound by GVS`,
          );
          return;
        }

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

  // -----------------------------------------------------------------
  // UNBIND ALL EVENTS
  // -----------------------------------------------------------------
  public unbindAllDomEvents(): void {
    this.eventListeners.forEach(({ element, event, handler }) => {
      try {
        element.removeEventListener(event, handler);
      } catch {}
    });
    this.eventListeners = [];
  }

  // -----------------------------------------------------------------
  // DIRECTIVE INVOCATION
  // -----------------------------------------------------------------
  
  private invokeDirectiveMethod(expression: string, event: Event): void {
    try {
      const fnMatch = expression.match(/^([a-zA-Z0-9_]+)\s*\(([^)]*)\)/);
      if (!fnMatch) return;

      const fnName = fnMatch[1];
      const rawArgsString = fnMatch[2] || "";
      const controller = this.controllerInstance;

      if (controller && typeof controller[fnName] === "function") {
        // 1. Split arguments by comma and clean them up
        const args = rawArgsString.split(",").map((arg) => {
          const trimmed = arg.trim();

          // Handle $event keyword
          if (trimmed === "$event") return event;

          // Handle string literals (strip quotes)
          if (/^['"].*['"]$/.test(trimmed)) {
            return trimmed.substring(1, trimmed.length - 1);
          }

          // Handle numbers
          if (!isNaN(Number(trimmed)) && trimmed !== "") return Number(trimmed);

          return trimmed;
        });

        // 2. Call the method with all extracted arguments
        // If there were no args, it calls with empty array
        controller[fnName].apply(controller, args);
      }
    } catch (err) {
      console.error("[Binder] Error invoking directive method", err);
    }
  }

  // -----------------------------------------------------------------
  // VALIDATION (SAFE)
  // -----------------------------------------------------------------
  validateAll(): void {
    if (!this.form) return;
    const result = this.form.validateAll();
    this.applyValidationStyles(result);
  }

  applyValidationStyles(result: Record<string, string | null>): void {
    if (!this.form || !this.formElement) return;

    for (const [key, error] of Object.entries(result)) {
      const input = this.formElement.querySelector(
        `[name="${key}"]`,
      ) as HTMLElement | null;

      const errorDiv = this.formElement.querySelector(
        `[data-error-for="${key}"]`,
      ) as HTMLElement | null;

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

  // -----------------------------------------------------------------
  // LIFECYCLE EVENT
  // -----------------------------------------------------------------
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



## 1.4.1: Module consolidation in index.js
```ts
/////////////////////////////////////////////////////////////////////////////////////////

import { cdFetch } from "../../base/services/cd-fetch.service.js";
import { ITheme } from "../models/themes.model.js";

export class ThemeService {
  // Define static field with proper type
  static currentTheme: ITheme | null = null;

  async loadThemeConfig(themeId = "default"): Promise<ITheme> {
    console.debug(`ThemeService::loadThemeConfig(${themeId})`);
    const res = await cdFetch.fetch(`/themes/${themeId}/theme.json`);
    if (!res.ok) throw new Error(`Failed to load theme config: ${res.statusText}`);

    const theme = (await res.json()) as ITheme;
    ThemeService.setActiveTheme(theme);
    return theme;
  }

  static setActiveTheme(theme: ITheme) {
    ThemeService.currentTheme = theme;

    // Apply colors as CSS variables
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





## 2: Booting Process
From the previous section on GVS, the booting process impliments how the module is rendered on the browser.
The first phase of booting involves preparing of anon session from server, UI themes and assets loading from shell configurations.
For details for the booting design and process, refer to docs/reference/cd-shell-docs/0063 1-cd-shell-bootstrap-design.md.
It is after the preliminary preparations that we invoke the line:
```ts
const { preparedMenu, defaultModule } = await this.svMenu.structMenu();
```
Which is then used to populate the sidebar:
```ts
await this.svUiSystemLoader.renderSidebar(
      this.svMenu,
      preparedMenu,
      shellConfig,
    );
```

Thereafter, we load default controller:
```ts
await this.svController.loadDefaultController(
      this.svMenu,
      preparedMenu,
      defaultModule,
    );
```

The associated classes are shared here for reference.


## 2.1 PwaBoot: Booting orchestration
```ts

// src/boot/pwa-boot.ts

// console.log("[TRACE] pwa-boot.ts ENTER");
// console.trace("[TRACE] pwa-boot.ts STACK");

// import { ICdBoot } from "../CdNode/sys/runtime/models/boot.model.js";

import { ICdLogger } from "../CdNode/sys/base/models/cd-logger.model.js";
import { GvsService } from "../CdNode/sys/cd-guig/services/gvs.service.js";
import { ShellAssetLoaderService } from "../CdNode/sys/cd-guig/services/shell-asset-loader.service.js";
import { UiSystemAdapterDiscoveryService } from "../CdNode/sys/cd-guig/services/ui-system-adaptor-discovery.service.js";
import { UiSystemLoaderService } from "../CdNode/sys/cd-guig/services/ui-system-loader.service.js";
import { UiSystemAdapterRegistry } from "../CdNode/sys/cd-guig/services/ui-system-registry.service.js";
import { UiThemeLoaderService } from "../CdNode/sys/cd-guig/services/ui-theme-loader.service.js";
import { CdAppDescriptor } from "../CdNode/sys/dev-descriptor/index.js";
import { ICdExecutionContext } from "../CdNode/sys/dev-descriptor/models/runtime-descriptor.model.js";
import { IConsumerProfile } from "../CdNode/sys/moduleman/models/consumer.model.js";
import { ConfigService } from "../CdNode/sys/moduleman/services/config.service.js";
import { ControllerService } from "../CdNode/sys/moduleman/services/controller.service.js";
import { MenuService } from "../CdNode/sys/moduleman/services/menu.service.js";
import { ModuleService } from "../CdNode/sys/moduleman/services/module.service.js";
import { SysCacheService } from "../CdNode/sys/moduleman/services/sys-cache.service.js";
import { ICdBoot } from "../CdNode/sys/run-time/models/runtime-bootstrap.model.js";
import { ThemeService } from "../CdNode/sys/theme/services/theme.service.js";
import {
  IUserProfile,
  IUserShellConfig,
  UserService,
} from "../CdNode/sys/user/index.js";
import { diag_css } from "../CdNode/sys/utils/diagnosis.js";
// import { LoggerService } from "../CdNode/sys/utils/logger.service.js";

export class PwaBoot implements ICdBoot {

  private svSysCache!: SysCacheService;
  private svUiSystemLoader!: UiSystemLoaderService;
  // private logger: ICdLogger = this.svSysCache.get("runtime.logger");
  private svConfig!: ConfigService;
  private svModule!: ModuleService;
  private svMenu!: MenuService;
  private svController!: ControllerService;
  private svUiThemeLoader!: UiThemeLoaderService;
  private svTheme!: ThemeService;
  private svShellAssetLoader!: ShellAssetLoaderService;
  // private logger = new LoggerService();

  // private splashAnimDone = false;
  // private appReady = false;

  private svUser = new UserService();
  private consumerProfile?: IConsumerProfile;
  private userProfile?: IUserProfile;

  private resolvedShellConfig?: IUserShellConfig;

  // private ready: Promise<void>;

  constructor(
    private execCtx: ICdExecutionContext,
    private descriptor: CdAppDescriptor,
  ) {
    // intentionally empty — setup moved to init()
    this.svConfig = new ConfigService();
    // this.svSysCache = new SysCacheService(this.svConfig);
    this.svSysCache = SysCacheService.getInstance(this.svConfig);

    // this.ready = this.init();
  }

  private get logger(): ICdLogger {
    return this.svSysCache.get("runtime.logger") ?? console;
  }

  /**
   * Unified initializer: sets up services and shell config.
   * Backward-compatible: replaces initialize() + init().
   */
  async init() {
    this.logger.debug("[PwaBoot] init(): starting");
    console.log("[PwaBoot][init()] starting");
    
    // 1. Instantiate the ConfigService first
    this.svConfig = new ConfigService();
    // 2. Use getInstance to ensure we are using/initializing the global singleton
    this.svSysCache = SysCacheService.getInstance(this.svConfig);

    // ✅ Instantiate services
    this.svConfig = new ConfigService();
    // this.svSysCache = new SysCacheService(this.svConfig);
    this.svSysCache = SysCacheService.getInstance(this.svConfig);
    this.svModule = new ModuleService();
    this.svMenu = new MenuService();
    this.svController = new ControllerService();
    this.svTheme = new ThemeService();
    // this.svUiSystemLoader = UiSystemLoaderService.getInstance(this.svSysCache);

    // ✅ Load shell config and apply log level
    const shellConfig = await this.svConfig.loadConfig();
    if (shellConfig.logLevel) {
      // this.logger.setLevel(shellConfig.logLevel);
    }

    this.logger.debug("[PwaBoot] init(): completed");
    console.log("[PwaBoot][init()] completed");
  }

  async run() {
    console.log(`[PwaBoot][run()] starting...`)
    await this.init();
    //---------------------------------------
    // SPLASH: Show immediately
    //---------------------------------------
    this.svUiSystemLoader = UiSystemLoaderService.getInstance(this.svSysCache);
    await this.svUiSystemLoader.showSplash(this.svConfig);

    // this.logger.setLevel("debug");
    this.logger.debug("starting bootstrapShell()");
    diag_css("PwaBoot.run() started");

    //---------------------------------------
    // STEP 0: Load base shell config (LEGACY)
    //---------------------------------------
    const baseShellConfig: IUserShellConfig =
      await this.svConfig.loadShellConfig();

    if (baseShellConfig.logLevel) {
      // this.logger.setLevel(baseShellConfig.logLevel);
    }

    //---------------------------------------
    // PHASE 1: Observe cache (non-invasive)
    //---------------------------------------
    this.svSysCache.subscribe("shellConfig", (value, meta) => {
      console.log("%c[PHASE][Cache] shellConfig", "color:#4CAF50", {
        source: meta.source,
        version: meta.version,
      });
    });

    //---------------------------------------
    // STEP 0.5: Anonymous login
    //---------------------------------------
    const consumerToken =
      baseShellConfig.envConfig?.clientContext?.consumerToken;
    if (!consumerToken) {
      throw new Error(
        "[PwaBoot] Missing consumer token in shell config envConfig.clientContext",
      );
    }

    const fx = await this.svUser.loginAnonUser(consumerToken);

    this.logger.debug("[PwaBoot.run] fx:", fx);
    if (fx?.state && fx.data) {
      this.consumerProfile = fx.data.data.consumer.consumerProfile || null;
      this.userProfile = fx.data.data.userData.userProfile || null;
    }

    //---------------------------------------
    // STEP 1: Core service instantiation
    //---------------------------------------
    this.svUiSystemLoader = UiSystemLoaderService.getInstance(this.svSysCache);
    this.svUiThemeLoader = UiThemeLoaderService.getInstance(this.svSysCache);

    this.svSysCache.setLoaders(this.svUiSystemLoader, this.svUiThemeLoader);

    //---------------------------------------
    // STEP 1.1: Wire Shell Asset Loader (NEW)
    //---------------------------------------
    this.svShellAssetLoader = new ShellAssetLoaderService(
      this.svSysCache,
      this.svUiSystemLoader,
    );

    this.svShellAssetLoader.wire();

    this.logger.debug("[PwaBoot] ShellAssetLoaderService wired");

    //---------------------------------------
    // STEP 1.5: Discover & register UI adapters (CRITICAL)
    //---------------------------------------
    this.logger.debug("[PwaBoot] Discovering UI system adapters");

    UiSystemAdapterDiscoveryService.discoverAndRegister();

    const adapters = UiSystemAdapterRegistry.list();
    this.logger.debug("[PwaBoot] UI adapters registered", adapters);

    if (!adapters.length) {
      throw new Error(
        "[PwaBoot] No UI adapters discovered. Check discovery paths.",
      );
    }

    //---------------------------------------
    // STEP 2: Load STATIC cache (CRITICAL)
    //---------------------------------------
    await this.svSysCache.loadAndCacheAll();
    diag_css("Cache loaded (static)");

    //---------------------------------------
    // PHASE 2: Promote ACL-resolved shell config
    //---------------------------------------
    this.resolvedShellConfig = await this.svConfig.promoteResolvedShellConfig(
      this.svSysCache,
      this.consumerProfile,
      this.userProfile,
    );

    this.logger.debug("[PwaBoot] Shell config promoted", this.resolvedShellConfig);

    this.svSysCache.applyResolvedShellConfig(this.resolvedShellConfig);

    const shellConfig = this.resolvedShellConfig;

    if (!this.svSysCache.hasConsumerContext()) {
      this.logger.info("[UI] Running in consumer-less mode");
    }

    //---------------------------------------
    // STEP 2.5: Initialize GVS (NEW, CORE)
    //---------------------------------------
    GvsService.init();
    this.logger.debug("[PwaBoot] GVS initialized");

    //---------------------------------------
    // STEP 3: Apply UI-System + Theme pipeline
    //---------------------------------------
    await this.svUiSystemLoader.bootstrapUiSystemAndTheme(this.svSysCache);

    //---------------------------------------
    // STEP 4: Theme config (logo + title)
    //---------------------------------------
    const themeConfig = await this.svTheme.loadThemeConfig();
    diag_css("ThemeConfig loaded", themeConfig);

    document.title =
      shellConfig.appName || shellConfig.fallbackTitle || "Corpdesk";

    const logoEl = document.getElementById("cd-logo") as HTMLImageElement;
    if (logoEl && themeConfig.logo) {
      logoEl.src = themeConfig.logo;
    }

    //---------------------------------------
    // STEP 5: Prepare menu
    //---------------------------------------
    const { preparedMenu, defaultModule } = await this.svMenu.structMenu();

    //---------------------------------------
    // STEP 6: Sidebar render
    //---------------------------------------
    await this.svUiSystemLoader.renderSidebar(
      this.svMenu,
      preparedMenu,
      shellConfig,
    );

    //---------------------------------------
    // STEP 7: Auto-load default controller
    //---------------------------------------
    await this.svController.loadDefaultController(
      this.svMenu,
      preparedMenu,
      defaultModule,
    );

    //---------------------------------------
    // STEP 8: Mobile UX config
    //---------------------------------------
    this.svUiSystemLoader.setupMobileUx();

    //---------------------------------------
    // APP READY
    //---------------------------------------
    this.logger.debug("[PwaBoot] app fully bootstrapped");
    this.svUiSystemLoader.appReady = true;
    this.svUiSystemLoader.tryHideSplash();

    diag_css("Main.run() complete");
  }
}
```



## 2.2 MenuService
```ts
import { ICdXRequest, ICdXResponse } from "../../base/models/cd-express.model.js";
import { CacheContainer } from "node-ts-cache";
import { MemoryStorage } from "node-ts-cache-storage-memory";
import {
  Observable,
  map,
  mergeMap,
  of,
  bufferCount,
  tap,
  forkJoin,
  switchMap,
  defaultIfEmpty,
} from "rxjs";
import { SessionService } from "../../user/services/session.service.js";
import { AclService } from "./acl.service.js";
import { GroupMemberService } from "../../user/services/group-member.service.js";
import { BaseService } from "../../base/base.service.js";
import { GroupService } from "../../user/services/group.service.js";
import { MenuViewModel } from "../models/menu-view.model.js";
import {
  IExtServiceInput,
  IAllowedModules,
  IMenuRelations,
  IQuery,
  ISelectedMenu,
  IServiceInput,
  ISessionDataExt,
} from "../../base/i-base.js";
import { IMenuAdapter, MenuItem, MenuModel } from "../models/menu.model.js";
import { CdObjService } from "./cd-obj.service.js";
import { CdObjModel } from "../models/cd-obj.model.js";
// // // import { Logging }  from "../../base/winston.log.js";
import { GenericController } from "../../base/generic-controller.js";
import { GenericService } from "../../base/generic-service.js";
import { ITheme } from "../../theme/models/themes.model.js";
import { DomObservabilityService } from "../../cd-guig/services/dom-observability.service.js";
import { ControllerCacheService } from "./controller-cache.service.js";
import { DomStabilityProbeService } from "../../cd-guig/services/dom-stability-probe-service.js";
import { MetisMenuAdapter } from "./metismenu-adaptor.service.js";
import { ICdModule } from "../models/module.model.js";
import { ModuleService } from "./module.service.js";
import { ControllerService } from "./controller.service.js";
import { diag_css } from "../../utils/diagnosis.js";

import { Mod } from "../models/module-registry.model.js";
import { ConfigService } from "./config.service.js";
import { SysCacheService } from "./sys-cache.service.js";
import { ICdLogger } from "../../base/models/cd-logger.model.js";
import { getGuid } from "../../utils/cd-cli-crypt-helper.js";
import { inspect } from "../../utils/cd-util.js";
import { sessResp } from "../../user/index.js";
// import { ICdModule } from "../models/module.model.js";

// const util: any = await Mod.utility.util.import();

// const { inspect } = util;

const menuCache = new CacheContainer(new MemoryStorage());

// export class MenuService {
export class MenuService extends GenericService<MenuModel> {
  cdToken: string = "";
  cuid = "";
  userGroupsArr = [];
  menuArrDb = [];
  serviceModel = MenuModel;
  docName: string = "";

  /*
   * create rules
   */
  cRules = {
    required: ["menuName", "menuParentId"],
    noDuplicate: ["menuName", "menuParentId"],
  };

  /////////////////////////////////
  // FRONT END PROPERTIES:
  private svModule!: ModuleService;
  private svController!: ControllerService;
  currentAdapter: any = null;

  private activeController: any | null = null;

  
  // 🔬 MODIFIED: Keep the property reference, but do NOT instantiate immediately
  // private domObservability = new DomObservabilityService(document.body);
  private domObservability: DomObservabilityService | null = null;

  constructor() {
    super(MenuModel);
    // 🌟 THE FIX: Wrap browser-only allocations inside a runtime check.
    // This allows the class to safely instantiate under your backend http-api mode.
    if (typeof globalThis.document !== "undefined") {
      this.domObservability = new DomObservabilityService(document.body);
    }
  }


  // /////////////////////////////////////////////////////////
  // // START FRONTEND MENU
  // /* ======================================================
  //  * MENU RENDERING (UNCHANGED)
  //  * ====================================================== */

  renderMenuWithSystem(
    menu: MenuItem[],
    theme: ITheme,
    containerId = "cd-sidebar",
  ): void {
    this.renderPlainMenu(menu, containerId);

    const system = theme?.layout?.sidebar?.menu?.menuSystem || "plain";
    const adapter = this.menuAdapterFactory(system);

    if (this.currentAdapter?.destroy) {
      this.currentAdapter.destroy();
    }

    if (adapter) {
      adapter.initialize(containerId, theme.id);
      this.currentAdapter = adapter;
    }
  }

  renderPlainMenu(
    menu: MenuItem[],
    containerId: string = "sidebar",
    cdToken?: string,
  ) {
    const container = document.getElementById(containerId);
    if (!container) return;

    container.innerHTML = `<ul class="cd-menu-root">${this.renderMenuHtml(
      menu,
    )}</ul>`;

    this.attachClickHandlers(container, menu, cdToken);
  }

  attachClickHandlers(
    container: HTMLElement,
    menu: MenuItem[],
    cdToken?: string,
  ) {
    const links = container.querySelectorAll(".cd-menu-link");

    links.forEach((linkEl) => {
      linkEl.addEventListener("click", (e) => {
        e.preventDefault();
        e.stopPropagation();

        const id = linkEl.getAttribute("data-id");
        if (!id) return;

        const item = this.findMenuItemById(menu, id);
        if (item) this.onMenuClick(item, cdToken);
      });
    });
  }

  findMenuItemById(menu: MenuItem[], id: string): MenuItem | null {
    for (const item of menu) {
      if (item.menuId === id) return item;
      if (item.children) {
        const found = this.findMenuItemById(item.children, id);
        if (found) return found;
      }
    }
    return null;
  }

  /* ======================================================
   * MENU INTERACTION
   * ====================================================== */

  onMenuClick(item: MenuItem, cdToken?: string) {
    console.debug("[MenuService] Menu item clicked:", item);
    if (item.itemType === "action" && item.action) {
      item.action();
      return;
    }

    if (
      (item.itemType === "route" || item.itemType === "template") &&
      item.controller
    ) {
      this.loadResource({ cdToken, item });
      return;
    }

    if (item.children?.length) {
      const nodeEl = document
        .querySelector(`[data-id="${item.menuId}"]`)
        ?.closest("li.cd-menu-item");

      nodeEl?.classList.toggle("expanded");
      nodeEl?.querySelector(".cd-submenu")?.classList.toggle("open");
    }
  }

  /* ======================================================
   * 🔬 DETERMINISTIC RESOURCE LOADING
   * ====================================================== */

  async loadResource(options: { cdToken?: string; item?: MenuItem } = {}) {
    const { item } = options;
    if (!item) return;

    const cacheService = ControllerCacheService.getInstance();
    const contentEl = document.getElementById("cd-main-content");
    if (!contentEl) return;

    /* ======================================================
     * 1️⃣ DEACTIVATE PREVIOUS CONTROLLER
     * ====================================================== */

    if (
      this.activeController &&
      typeof this.activeController.__deactivate === "function"
    ) {
      await this.activeController.__deactivate();
    }

    /* ======================================================
     * 2️⃣ RESOLVE CONTROLLER
     * ====================================================== */

    const controller = await cacheService.getOrInitializeController(
      item.route || item.label,
      item.controller,
    );

    if (!controller) return;

    /* ======================================================
     * 3️⃣ RENDER TEMPLATE
     * ====================================================== */

    let html = "";

    if (typeof item.template === "function") {
      html = item.template.call(controller);
    } else if (typeof controller.__template === "function") {
      html = controller.__template.call(controller);
    }

    contentEl.innerHTML = html;

    /* ======================================================
     * 4️⃣ CONTROLLER ACTIVATE
     * ====================================================== */

    if (typeof controller.__activate === "function") {
      await controller.__activate();
    }

    /* ======================================================
     * 5️⃣ CONTROLLER AFTER INIT
     * ====================================================== */

    if (typeof controller.__afterInit === "function") {
      await controller.__afterInit();
    }

    /* ======================================================
     * 6️⃣ DOM QUIESCENCE CHECKPOINT
     * ====================================================== */

    const binder = controller.binder;
    const root = contentEl;

    if (binder) {
      try {
        console.debug("[MenuService] Awaiting DOM quiescence…");

        await DomStabilityProbeService.awaitQuiescence(root, {
          idleMs: 50,
          timeoutMs: 2000,
        });

        console.info("[MenuService] DOM stabilized");

        /* ======================================================
         * 7️⃣ BINDER DOM STABLE
         * ====================================================== */

        binder.onDomStable({
          phase: "dom_stable",
          root,
          controller,
        });

        /* ======================================================
         * 8️⃣ CONTROLLER DOM STABLE (OPTIONAL)
         * ====================================================== */

        if (typeof controller.onDomStable === "function") {
          controller.onDomStable();
        }
      } catch (err) {
        console.warn("[MenuService] DOM did not stabilize in time", err);
      }
    }

    /* ======================================================
     * 9️⃣ GVS TEMPLATE COMPILE (NOW SAFE & DETERMINISTIC)
     * ====================================================== */

    if ((window as any).GvsTemplateEngineService) {
      console.groupCollapsed(
        "%c[GVS][MenuService] compile() invoked AFTER DOM stabilization",
        "color:#9C27B0;font-weight:bold",
      );

      const ctx = {
        root: contentEl,
        controller,
      };

      console.log("root:", contentEl);
      console.log("controller:", controller);
      console.log(">>> CALLING GVS COMPILE NOW");
      (window as any).GvsTemplateEngineService.compile(ctx);

      /* ======================================================
       * 🔟 INITIAL RECONCILIATION (EXPLICIT)
       * ====================================================== */

      (window as any).GvsTemplateEngineService.reconcile(ctx);

      console.groupEnd();
    } else {
      console.warn("[GVS][MenuService] GvsTemplateEngineService NOT FOUND");
    }

    /* ======================================================
     * 1️⃣1️⃣ COMMIT ACTIVE CONTROLLER
     * ====================================================== */

    this.activeController = controller;
  }

  /* ======================================================
   * MENU PREP (UNCHANGED)
   * ====================================================== */

  renderMenuHtml(menu: MenuItem[]): string {
    return menu
      .map((item, index) => {
        const hasChildren = item.children?.length;
        const itemId =
          item.menuId ||
          `auto-${index}-${Math.random().toString(36).slice(2, 8)}`;

        item.menuId = itemId;

        return `
        <li class="cd-menu-item" data-id="${itemId}">
          <a href="#" class="cd-menu-link" data-id="${itemId}">
            <span>${item.label}</span>
          </a>
          ${
            hasChildren
              ? `<ul class="cd-submenu">${this.renderMenuHtml(
                  item.children!,
                )}</ul>`
              : ""
          }
        </li>`;
      })
      .join("");
  }

  menuAdapterFactory(system: string): IMenuAdapter | null {
    switch (system) {
      case "metismenu":
        return new MetisMenuAdapter();
      default:
        return null;
    }
  }

  public getActiveController(): any | null {
    return this.activeController;
  }

  /* structMenu() and helpers unchanged */

  /**
   * STEP 5
   * Purpose:
   * Prepare application menu structure.
   *
   * IMPORTANT:
   * - Pure extraction
   * - No rendering
   * - No side effects beyond data preparation
   */
  async structMenu(): Promise<{
    preparedMenu: MenuItem[];
    defaultModule?: ICdModule;
  }> {
    const allowedModules: ICdModule[] = await this.svModule.getAllowedModules();

    const defaultModule = allowedModules.find((m) => m.isDefault);
    const defaultControllerName = defaultModule?.controllers.find(
      (c) => c.default,
    )?.name;

    diag_css("Modules Loaded", { allowedModules });

    const rawMenu: MenuItem[] = allowedModules.flatMap((mod) => {
      const recursive = (items: MenuItem[]): MenuItem[] =>
        items.map((item) => {
          if (item.itemType === "route" && item.route) {
            const cinfo = this.svController.findControllerInfoByRoute(
              mod,
              item.route,
            );

            if (cinfo) {
              (item as any).controller = cinfo.instance;
              (item as any).template =
                typeof cinfo.template === "function"
                  ? cinfo.template
                  : () => cinfo.template;

              (item as any).moduleId = mod.moduleId;

              if (mod.isDefault && cinfo.name === defaultControllerName) {
                (item as any).moduleDefault = true;
              }
            }
          }

          if (item.children) {
            item.children = recursive(item.children);
          }

          return item;
        });

      return recursive(mod.menu || []);
    });

    const preparedMenu = this.prepareMenu(rawMenu);
    diag_css("Menu prepared", preparedMenu);

    return { preparedMenu, defaultModule };
  }

  // 🚀 High-level helper to prepare full menu
  public prepareMenu(menu: MenuItem[]): MenuItem[] {
    // 1️⃣ Assign stable menu IDs
    const menuWithIds = this.assignMenuIds(menu);

    // 2️⃣ Normalize item types (route, template, action, etc.)
    const normalizedMenu = this.ensureItemTypes(menuWithIds);

    // 3️⃣ Return fully prepared structure
    return normalizedMenu;
  }

  // 🧩 Recursively assign deterministic menu IDs
  public assignMenuIds(menu: MenuItem[], parentId: string = ""): MenuItem[] {
    return menu.map((item) => {
      const baseName = item.label || item.route || "item";
      const itemId = `menu-item-${parentId ? parentId + "-" : ""}${this.toKebabCase(baseName)}`;

      const withId: MenuItem = {
        ...item,
        menuId: itemId,
      };

      if (item.children && item.children.length > 0) {
        withId.children = this.assignMenuIds(
          item.children,
          this.toKebabCase(baseName),
        );
      }

      return withId;
    });
  }

  /**
   * Ensures that each menu item has an explicit itemType based on its properties.
   */
  private ensureItemTypes(menu: MenuItem[]): MenuItem[] {
    return menu.map((item) => {
      // Restrict inferredType to the same union used by MenuItem.itemType and default to "route"
      let inferredType: "route" | "template" | "action" = "route";

      if (item.itemType) {
        inferredType = item.itemType; // respect explicit type
      } else if (item.action) {
        inferredType = "action";
      } else if (item.template) {
        inferredType = "template";
      } else if (item.route) {
        inferredType = "route";
      }

      const normalizedItem: MenuItem = {
        ...item,
        itemType: inferredType,
      };

      if (item.children && item.children.length > 0) {
        normalizedItem.children = this.ensureItemTypes(item.children);
      }

      return normalizedItem;
    });
  }

  // 🧠 Convert string to kebab-case
  private toKebabCase(str: string): string {
    return str
      .replace(/([a-z])([A-Z])/g, "$1-$2")
      .replace(/[\s_]+/g, "-")
      .toLowerCase();
  }
}

```

## 2.3 UiSystemLoaderService: Page rendering management
```ts
// import { LoggerService } from "../../utils/logger.service.js";
import { IShellConfig, ThemeShellConfig } from "../../base/i-base.js";
import { UiSystemDescriptor } from "../../dev-descriptor/models/ui-system-descriptor.model.js";
import { UiConfig } from "../models/ui-system-schema.model.js";
// import { MenuItem } from "../../moduleman/models/menu.model.js";
import { ConfigService } from "../../moduleman/services/config.service.js";
import { MenuService } from "../../moduleman/services/menu.service.js";
import { SysCacheService } from "../../moduleman/services/sys-cache.service.js";
// import { ITheme } from "../../theme/models/themes.model.js";
import { diag_css, diag_sidebar } from "../../utils/diagnosis.js";
import { DEFAULT_SYSTEM } from "../models/ui-system-adaptor.model.js";
import { UiSystemAdapterRegistry } from "./ui-system-registry.service.js";
import { UiThemeLoaderService } from "./ui-theme-loader.service.js";
import { UiThemeNormalizer } from "./ui-theme-normailizer.service.js";
import { MenuItem } from "../../moduleman/models/menu.model.js";
import { ITheme } from "../../theme/models/themes.model.js";
import { ICdLogger } from "../../base/models/cd-logger.model.js";
import { cdFetch } from "../../base/services/cd-fetch.service.js";

export class UiSystemLoaderService {
  private svConfig = new ConfigService();
  private svSysCache = SysCacheService.getInstance(this.svConfig);
  private logger: ICdLogger = this.svSysCache.get("runtime.logger");
  private static instance: UiSystemLoaderService | null = null;
  private activeSystem: UiSystemDescriptor | null = null;
  private sysCache!: SysCacheService;
  splashAnimDone = false;
  appReady = false;
  uiReady = false;
  private uiMutationTimer: number | null = null;

  constructor(sysCache: SysCacheService) {
    this.sysCache = sysCache;
  }

  public static getInstance(sysCache?: SysCacheService): UiSystemLoaderService {
    if (!UiSystemLoaderService.instance) {
      if (!sysCache)
        throw new Error(
          "UiSystemLoaderService.getInstance requires SysCacheService on first call.",
        );
      UiSystemLoaderService.instance = new UiSystemLoaderService(sysCache);
    }
    return UiSystemLoaderService.instance;
  }

  async fetchAvailableSystems(
    uiConfig: UiConfig,
  ): Promise<UiSystemDescriptor[]> {
    const baseFolder =
      uiConfig.uiSystemBasePath || "/public/assets/ui-systems/";

    const systemIds = UiSystemAdapterRegistry.list();
    console.log("[UiSystemLoaderService] Registered UI Systems:", systemIds);

    const descriptors: UiSystemDescriptor[] = [];

    for (const id of systemIds) {
      const descriptorUrl = `${baseFolder}${id}/descriptor.json`;

      try {
        console.log(
          `[UiSystemLoaderService] Loading descriptor: ${descriptorUrl}`,
        );

        const res = await cdFetch.fetch(descriptorUrl);
        if (!res.ok) throw new Error(`HTTP ${res.status}`);

        const json = await res.json();

        // Build absolute path prefix
        const prefix = `${baseFolder}${id}/`;

        descriptors.push({
          ...json,

          // ensure id (in case descriptor uses a different internal id)
          id,

          // Expand asset URLs
          cssUrl: json.cssUrl ? prefix + json.cssUrl : undefined,
          jsUrl: json.jsUrl ? prefix + json.jsUrl : undefined,

          stylesheets: (json.stylesheets || []).map(
            (file: string) => prefix + file,
          ),

          scripts: (json.scripts || []).map((file: string) => prefix + file),

          // keep themes as-is, they already define absolute paths typically
          themesAvailable: json.themesAvailable || [],
          themeActive: json.themeActive || null,

          conceptMappings: json.conceptMappings || {},
          directiveMap: json.directiveMap || {},
        });
      } catch (err) {
        console.warn(
          `[UiSystemLoaderService] Failed to load ${descriptorUrl}`,
          err,
        );

        // fallback minimal descriptor (bootstrap-538 had wrong mappings before)
        const prefix = `${baseFolder}${id}/`;

        descriptors.push({
          id,
          name: id,
          version: "unknown",

          cssUrl: `${prefix}${id}.min.css`,
          jsUrl: `${prefix}${id}.min.js`,

          stylesheets: [],
          scripts: [],
          conceptMappings: {},
          themesAvailable: [],
          themeActive: undefined,
        });
      }
    }

    return descriptors;
  }

  list(): UiSystemDescriptor[] {
    return this.sysCache.get("uiSystems") || [];
  }

  getSystemById(id: string): UiSystemDescriptor | undefined {
    const available = this.sysCache.get("uiSystems") || [];
    return available.find((s: any) => s.id === id);
  }

  public async activate(id: string): Promise<void> {
    diag_css("[UiSystemLoaderService.activate] START", { id });

    await this.sysCache.ensureReady();

    if (!id) {
      const auto = (this as any).detectUiSystem?.();
      if (auto?.id) id = auto.id;
    }

    // 🔥 FIXED: USE FULL DESCRIPTOR
    const descriptorFromCache = this.getFullDescriptor(id);

    console.log(
      "[UiSystemLoaderService.activate] descriptorFromCache:",
      descriptorFromCache,
    );

    const fallbackDescriptor: any = {
      id,
      cssUrl: `/assets/ui-systems/${id}/${id}.min.css`,
      jsUrl: `/assets/ui-systems/${id}/${id}.min.js`,
      assetPath: `/assets/ui-systems/${id}`,
      stylesheets: [],
      scripts: [],
      conceptMappings: {}, // included for safety
      directiveMap: {},
      metadata: {},
      extensions: {},
    };

    const descriptor = descriptorFromCache || fallbackDescriptor;
    this.activeSystem = descriptor;

    const adapter = UiSystemAdapterRegistry.get(id);

    adapter?.setMeta({
      id: descriptor.id,
      name: descriptor.name,
      version: descriptor.version,
      status: descriptor.deprecated ? "MARKED_FOR_DEPRECATION" : "ACTIVE",
    });

    // Expose runtime descriptor (adapters/services read this)
    try {
      (window as any).CdActiveUiDescriptor = descriptor;
      (window as any).CD_ACTIVE_UISYSTEM = id;
      (window as any).CdShellActiveUiSystem = id;
    } catch (err) {
      console.warn(
        "[UiSystemLoaderService.activate] Could not set global descriptor",
        err,
      );
    }

    // 3) Remove previous ui-system assets
    document
      .querySelectorAll("link[data-cd-uisystem], script[data-cd-uisystem]")
      .forEach((el) => el.remove());
    diag_css("[UiSystemLoaderService.activate] REMOVED OLD SYSTEM ASSETS", {});

    // 4) Resolve paths
    const cssPath =
      descriptor.cssUrl ||
      `${descriptor.assetPath || `/assets/ui-systems/${id}`}/bootstrap.min.css`;
    const jsPath =
      descriptor.jsUrl ||
      `${descriptor.assetPath || `/assets/ui-systems/${id}`}/${id}.min.js`;
    const bridgeCssPath = `${descriptor.assetPath || `/assets/ui-systems/${id}`}/bridge.css`;

    diag_css("[UiSystemLoaderService.activate] RESOLVED PATHS", {
      cssPath,
      jsPath,
      bridgeCssPath,
    });

    // 5) Load main CSS
    try {
      await this.loadCSS(cssPath, id);
      diag_css("[UiSystemLoaderService.activate] CSS LOADED", { cssPath });
    } catch (err) {
      diag_css("[UiSystemLoaderService.activate] CSS LOAD FAILED", {
        cssPath,
        err,
      });
    }

    // 6) Load optional bridge.css (non-fatal)
    try {
      await this.loadCSS(bridgeCssPath, `${id}-bridge`);
      diag_css("[UiSystemLoaderService.activate] BRIDGE CSS LOADED", {
        bridgeCssPath,
      });
    } catch (err) {
      console.log(
        `[UiSystemLoaderService.activate] bridge.css not found for ${id} (optional)`,
      );
      diag_css("[UiSystemLoaderService.activate] BRIDGE CSS LOAD FAILED", {
        bridgeCssPath,
        err,
      });
    }

    // 7) Load system JS (optional)
    try {
      await this.loadScript(jsPath, id);
      diag_css("[UiSystemLoaderService.activate] SCRIPT LOADED", { jsPath });
    } catch (err) {
      console.warn("[UiSystemLoaderService.activate] script load failed", err);
      diag_css("[UiSystemLoaderService.activate] SCRIPT LOAD FAILED", {
        jsPath,
        err,
      });
    }

    // 8) Tell the in-app adapter (registered via UiSystemAdapterRegistry) to activate
    try {
      // UiSystemAdapterRegistry should expose a `get(id)` (or similar) that returns a registered adapter instance
      // const { UiSystemAdapterRegistry } =
      //   await import("./ui-system-registry.service.js");
      const adapter = UiSystemAdapterRegistry.get(id);

      if (adapter && typeof adapter.activate === "function") {
        await adapter.activate(descriptor);
        diag_css("[UiSystemLoaderService.activate] ADAPTER ACTIVATED", { id });
      } else {
        console.log(
          `[UiSystemLoaderService.activate] No in-app adapter registered for ${id} (skipping)`,
        );
      }
    } catch (err) {
      console.warn(
        "[UiSystemLoaderService.activate] adapter activation failed",
        err,
      );
    }

    // 9) Done
    diag_css("[UiSystemLoaderService.activate] COMPLETE", { activeSystem: id });
  }

  /**
   * applyTheme(systemId, themeId)
   * - find adapter for systemId, fetch theme descriptor via SysCacheService / UiThemeLoaderService
   * - call adapter.applyTheme(themeDescriptor)
   */
  public async applyTheme(systemId: string, themeId: string): Promise<void> {
    diag_css("[UiSystemLoaderService.applyTheme] start", { systemId, themeId });
    // const adapter = UiSystemAdapterFactory.getAdapter(systemId);
    const adapter = UiSystemAdapterRegistry.get(systemId);
    console.log(
      "[UiSystemLoaderService.applyTheme] adapter received:",
      adapter,
    );
    if (!adapter) {
      console.warn(
        "[UiSystemLoaderService.applyTheme] no adapter for",
        systemId,
      );
      return;
    }

    // get theme descriptor from cache
    const descriptors = this.sysCache.get("themeDescriptors") || [];
    console.log(
      "[UiSystemLoaderService][applyTheme] descriptors:",
      descriptors,
    );
    const themeDescriptor = descriptors.find((d: any) => d.id === themeId);
    console.log(
      "[UiSystemLoaderService][applyTheme] descriptors:",
      themeDescriptor,
    );

    // supply descriptor if found, else just themeId
    await adapter.applyTheme(themeDescriptor || themeId);
    diag_css("[UiSystemLoaderService.applyTheme] done", { systemId, themeId });
  }

  public async loadCSS(path: string, id: string): Promise<string> {
    diag_css("[UiSystemLoaderService.loadCSS] REQUEST", { path, id });

    return new Promise((resolve, reject) => {
      try {
        const head = document.head || document.getElementsByTagName("head")[0];
        if (!head) return reject(new Error("document.head missing"));

        const link = document.createElement("link");
        link.rel = "stylesheet";
        link.href = path;
        link.setAttribute("data-cd-uisystem", id);
        link.setAttribute("data-cd-origin", "ui-system");

        link.onload = () => {
          const resolved = (link as HTMLLinkElement).href;
          diag_css("[UiSystemLoaderService.loadCSS] LOADED", {
            path,
            id,
            resolved,
            order: Array.from(head.querySelectorAll("link")).map(
              (l) => (l as HTMLLinkElement).href,
            ),
          });
          resolve(resolved);
        };

        link.onerror = (ev) => {
          diag_css("[UiSystemLoaderService.loadCSS] ERROR", { path, id, ev });
          reject(new Error(`Failed to load CSS: ${path}`));
        };

        head.insertAdjacentElement("beforeend", link);
      } catch (err) {
        diag_css("[UiSystemLoaderService.loadCSS] EXCEPTION", {
          path,
          id,
          err,
        });
        reject(err);
      }
    });
  }

  public async loadScript(path: string, id: string): Promise<void> {
    return new Promise((resolve, reject) => {
      try {
        const script = document.createElement("script");
        script.src = path;
        script.async = true;
        script.setAttribute("data-cd-uisystem", id);
        script.setAttribute("data-cd-origin", "ui-system");
        script.onload = () => resolve();
        script.onerror = (ev) => reject(ev);

        const body = document.body || document.getElementsByTagName("body")[0];
        if (!body) return reject(new Error("document.body missing"));
        body.appendChild(script);
      } catch (err) {
        reject(err);
      }
    });
  }

  getActive(): UiSystemDescriptor | null {
    console.log(`[UiSystemLoaderService][getActive] start.`);
    return this.activeSystem;
  }

  private detectFromRuntime(): string | null {
    return (
      (window as any).CdShellActiveUiSystem ||
      (window as any).CD_ACTIVE_UISYSTEM ||
      null
    );
  }

  private detectFromMeta(): string | null {
    const meta = document.querySelector(
      'meta[name="cd-uiform"]',
    ) as HTMLMetaElement | null;

    return meta?.content || null;
  }

  public detectUiSystem(): UiSystemDescriptor {
    const runtimeId = this.detectFromRuntime();
    if (runtimeId) {
      return { ...DEFAULT_SYSTEM, id: runtimeId };
    }

    const metaId = this.detectFromMeta();
    if (metaId) {
      return { ...DEFAULT_SYSTEM, id: metaId };
    }

    return DEFAULT_SYSTEM;
  }

  private getFullDescriptor(id: string): UiSystemDescriptor | undefined {
    this.logger.debug("[UiSystemLoaderService.getFullDescriptor()] start");
    const list = this.sysCache.get("uiSystemDescriptors") || [];
    return list.find((d: any) => d.id === id);
  }

  async applyStartupUiSettings(svSysCache: SysCacheService): Promise<void> {
    this.logger.debug("[UiSystemLoaderService.applyStartupUiSettings()] start");

    // ------------------------------------------------------------------
    // 0) Ensure cache readiness
    // ------------------------------------------------------------------
    await svSysCache.ensureReady();

    const uiConfig = svSysCache.get("uiConfig") as UiConfig;
    if (!uiConfig) {
      this.logger.warn("[applyStartupUiSettings] uiConfig missing");
      return;
    }

    const systemId = uiConfig.defaultUiSystemId;
    const themeId = uiConfig.defaultThemeId;

    diag_css("[MAIN.applyStartupUiSettings] start", { systemId, themeId });

    const uiSystemLoader = UiSystemLoaderService.getInstance(svSysCache);
    const uiThemeLoader = UiThemeLoaderService.getInstance(svSysCache);

    // ------------------------------------------------------------------
    // 1) Activate UI system
    // ------------------------------------------------------------------
    try {
      await uiSystemLoader.activate(systemId);
      diag_css("[MAIN.applyStartupUiSettings] ui-system activated", {
        systemId,
      });
    } catch (err) {
      this.logger.error("[applyStartupUiSettings] activate failed", err);
      return;
    }

    // ------------------------------------------------------------------
    // 2) Structural shell CSS
    // ------------------------------------------------------------------
    try {
      await uiSystemLoader.loadCSS("/themes/common/base.css", "shell-base");
      await uiSystemLoader.loadCSS("/assets/css/index.css", "shell-index");
      diag_css("[MAIN.applyStartupUiSettings] shell CSS loaded");
    } catch (err) {
      this.logger.warn("[applyStartupUiSettings] shell CSS load failed", err);
    }

    // ------------------------------------------------------------------
    // 3) Load raw theme assets (CSS only)
    // ------------------------------------------------------------------
    try {
      await uiThemeLoader.loadThemeById(themeId);
      diag_css("[MAIN.applyStartupUiSettings] theme assets loaded", {
        themeId,
      });
    } catch (err) {
      this.logger.warn("[applyStartupUiSettings] theme load failed", err);
    }

    // ------------------------------------------------------------------
    // 4) 🔑 Normalize ONCE (new architecture)
    // ------------------------------------------------------------------
    const rawTheme = svSysCache.getThemeById(themeId);
    if (!rawTheme) {
      this.logger.warn(
        "[applyStartupUiSettings] theme descriptor missing",
        themeId,
      );
    }

    const normalizedTheme = rawTheme
      ? UiThemeNormalizer.normalize(rawTheme, {
          uiSystemId: systemId,
          source: "static",
        })
      : null;

    // Cache normalized theme for downstream legacy use
    if (normalizedTheme) {
      svSysCache.set("theme:normalized", normalizedTheme, "runtime");
    }

    // ------------------------------------------------------------------
    // 5) Legacy-compatible applyTheme (TRANSITION POINT)
    // ------------------------------------------------------------------
    try {
      await uiSystemLoader.applyTheme(systemId, themeId);
      diag_css("[MAIN.applyStartupUiSettings] system applyTheme complete");
    } catch (err) {
      this.logger.warn("[applyStartupUiSettings] applyTheme failed", err);
    }

    diag_css("[MAIN.applyStartupUiSettings] done");
  }

  async showSplash(svConfig: ConfigService): Promise<void> {
    return new Promise(async (resolve) => {
      const splash = document.getElementById("cd-splash");
      if (!splash) return resolve();

      const shellConfig = await svConfig.loadConfig();
      const path = shellConfig.splash?.path;
      const minDuration = shellConfig.splash?.minDuration ?? 3000;

      this.logger.debug("[Splash] loading", { path, minDuration });

      const html = await cdFetch.fetch(path).then((r: any) => r.text());
      splash.innerHTML = html;
      splash.style.display = "block";

      // Animation latch
      setTimeout(() => {
        this.logger.debug("[Splash] animation completed");
        this.splashAnimDone = true;
        this.tryHideSplash();
      }, minDuration);

      resolve();
    });
  }

  async tryHideSplash() {
    if (!this.splashAnimDone || !this.appReady) {
      this.logger.debug("[Splash] waiting", {
        splashAnimDone: this.splashAnimDone,
        appReady: this.appReady,
      });
      return;
    }

    this.logger.debug("[Splash] conditions met → hiding splash");
    await this.hideSplash();
  }

  async hideSplash(): Promise<void> {
    return new Promise<void>((resolve) => {
      const splash = document.getElementById("cd-splash");
      const root = document.getElementById("cd-root");

      if (!splash) return resolve();

      const container = splash.querySelector(
        "#splash-container",
      ) as HTMLElement;
      container?.classList.add("fade-out");

      setTimeout(() => {
        splash.remove();
        if (root) root.style.visibility = "visible";
        this.logger.debug("[Splash] removed, app revealed");
        resolve();
      }, 800);
    });
  }

  revealApp() {
    const root = document.getElementById("cd-root");
    if (root) {
      root.style.visibility = "visible";
    }
  }

  /////////////////////////////////////////
  // new decomposed methods go here
  /////////////////////////////////////////
  /**
   * STEP 3
   * Purpose:
   * Apply UI-System and Theme pipeline.
   *
   * IMPORTANT:
   * - This method is a PURE extraction.
   * - It must remain behavior-identical to the original inline code.
   * - Do not add logic here.
   */
  async bootstrapUiSystemAndTheme(svSysCache: SysCacheService): Promise<void> {
    this.logger.debug(
      "[UiSystemLoaderService.bootstrapUiSystemAndTheme()] start",
    );
    await this.applyStartupUiSettings(svSysCache);
    diag_css("UI-System + Theme applied");
  }

  /**
   * STEP 6
   * Purpose:
   * Render sidebar menu.
   *
   * CRITICAL:
   * - Must execute AFTER UI system + theme CSS
   * - Must execute BEFORE default controller load
   */
  async renderSidebar(
    svMenu: MenuService,
    preparedMenu: MenuItem[],
    shellConfig: IShellConfig,
  ): Promise<void> {
    try {
      const resTheme = await cdFetch.fetch(
        (shellConfig.themeConfig as ThemeShellConfig).currentThemePath,
      );
      const theme = (await resTheme.json()) as ITheme;

      svMenu.renderMenuWithSystem(preparedMenu, theme);

      const sidebarEl = document.getElementById("cd-sidebar");
      if (
        sidebarEl &&
        (!sidebarEl.innerHTML || sidebarEl.innerHTML.trim() === "")
      ) {
        svMenu.renderPlainMenu(preparedMenu, "cd-sidebar");
      }

      diag_css("Sidebar rendered");
      diag_sidebar();
    } catch (err) {
      console.error("[Main] Failed rendering menu", err);
    }
  }

  /**
   * STEP 8
   * Purpose:
   * Wire up mobile sidebar UX (burger menu + overlay).
   *
   * Characteristics:
   * - DOM-only
   * - No async
   * - Safe to call once
   */
  setupMobileUx(): void {
    const burger = document.getElementById("cd-burger");
    const sidebar = document.getElementById("cd-sidebar");
    const overlay = document.getElementById("cd-overlay");

    if (!burger || !sidebar || !overlay) return;

    const isMobile = () => window.matchMedia("(max-width: 900px)").matches;

    const applyMobileState = () => {
      if (!isMobile()) {
        sidebar.classList.remove("open");
        overlay.classList.add("hidden");
        burger.classList.remove("open");
      }
    };

    burger.addEventListener("click", () => {
      burger.classList.toggle("open");
      sidebar.classList.toggle("open");
      overlay.classList.toggle("hidden");
    });

    overlay.addEventListener("click", () => {
      burger.classList.remove("open");
      sidebar.classList.remove("open");
      overlay.classList.add("hidden");
    });

    window.addEventListener("resize", applyMobileState);
    applyMobileState();
  }

  notifyUiMutation() {
    if (this.uiMutationTimer) {
      clearTimeout(this.uiMutationTimer);
    }

    this.uiMutationTimer = window.setTimeout(() => {
      this.uiReady = true;
      this.tryReveal();
    }, 150); // 100–200ms works well
  }

  tryReveal() {
    if (this.appReady && this.uiReady) {
      this.hideSplash();
      this.revealApp();
    }
  }
}

```


## 2.4 ControllerService: Renders selected menu items:
Menu items are in represent link to module controllers
```ts

import { ICdModule } from "../models/module.model.js";
import { IControllerInfo } from "../models/controller.model.js";
import { MenuService } from "./menu.service.js";
import { MenuItem } from "../models/menu.model.js";
import { diag_css } from "../../utils/diagnosis.js";
import { inspect } from "../../utils/cd-util.js";

export class ControllerService {
  findControllerInfoByRoute(
    mod: ICdModule,
    route: string
  ): IControllerInfo | undefined {
    // Assuming route format is: ctx/moduleId/controllerName
    const parts = route.split("/");
    const controllerName = parts[parts.length - 1];
    console.log('[ControllerService][findControllerInfoByRoute] controllerName:', controllerName)
    console.log('[ControllerService][findControllerInfoByRoute] mod:', inspect(mod, {depth: 2}))
    return mod.controllers.find((c) => c.name === controllerName);
  }

  /**
   * STEP 7
   * Purpose:
   * Auto-load the default controller view after menu render.
   *
   * CRITICAL:
   * - Must execute AFTER sidebar render
   * - Must execute BEFORE mobile UX wiring
   */
  async loadDefaultController(
    svMenu: MenuService,
    preparedMenu: MenuItem[],
    defaultModule?: ICdModule
  ): Promise<void> {
    try {
      const defaultModuleMenu = preparedMenu.find(
        (m) => m.label === defaultModule?.moduleId
      );

      const defaultMenuItem = defaultModuleMenu?.children?.find(
        (it) => it.moduleDefault
      );

      if (defaultMenuItem) {
        await svMenu.loadResource({ item: defaultMenuItem });
      }

      diag_css("Default controller loaded");
    } catch (err) {
      console.warn("[Main] auto-load default view failed", err);
    }
  }
}

```


```ts
// import { LoggerService } from "../../utils/logger.service.js";
// import { LoadedAssetInfo, ShellAsset, ShellAssetsConfig } from "../../base/i-base.js";
import { SysCacheService } from "../../moduleman/services/sys-cache.service.js";
import { UiSystemLoaderService } from "./ui-system-loader.service.js";
import { ShellAsset, ShellAssetsConfig } from "../../base/i-base.js";
import { ConfigService } from "../../moduleman/services/config.service.js";
import { ICdLogger } from "../../base/models/cd-logger.model.js";

export class ShellAssetLoaderService {
  private svConfig = new ConfigService();
private svSysCache = SysCacheService.getInstance(this.svConfig);
private logger: ICdLogger = this.svSysCache.get("runtime.logger");

  private loadedAssets = new Set<string>();

  constructor(
    private sysCache: SysCacheService,
    private uiSystemLoader: UiSystemLoaderService,
  ) {}

  // --------------------------------------------------
  // BOOTSTRAP
  // --------------------------------------------------
  public wire(): void {
    this.logger.debug("[ShellAssetLoaderService.wire] starting");

    this.sysCache.subscribe<ShellAssetsConfig>(
      "assets",
      (assets:any, meta:any) => {
        this.logger.debug("Assets update received", {
          source: meta.source,
          version: meta.version,
        });
        this.logger.debug(
          "[ShellAssetLoaderService] assets updated",
          meta,
          assets,
        );
        this.logger.debug("[ShellAssetLoaderService.wire] assets:", assets);
        this.loadAssets(assets);
      },
      true, // immediate
    );
  }

  // --------------------------------------------------
  // CORE
  // --------------------------------------------------
  private async loadAssets(assets?: ShellAssetsConfig): Promise<void> {
    if (!assets) return;

    await this.loadStyles(assets.styles || []);
    await this.loadScripts(assets.scripts || []);
  }

  // --------------------------------------------------
  // STYLES
  // --------------------------------------------------
  private async loadStyles(styles: ShellAsset[]): Promise<void> {
    for (const asset of styles) {
      if (this.isLoaded(asset)) continue;

      try {
        this.logger.debug("Loading style", asset);

        await this.uiSystemLoader.loadCSS(asset.path, asset.id);

        this.markLoaded(asset);
      } catch (err) {
        this.logger.error("Failed to load style", asset, err);
      }
    }
  }

  // --------------------------------------------------
  // SCRIPTS
  // --------------------------------------------------
  private async loadScripts(scripts: ShellAsset[]): Promise<void> {
    for (const asset of scripts) {
      if (this.isLoaded(asset)) continue;

      try {
        this.logger.debug("Loading script", asset);

        await this.uiSystemLoader.loadScript(asset.path, asset.id);

        this.markLoaded(asset);
      } catch (err) {
        this.logger.error("Failed to load script", asset, err);
      }
    }
  }

  // --------------------------------------------------
  // STATE
  // --------------------------------------------------
  private isLoaded(asset: ShellAsset): boolean {
    return this.loadedAssets.has(asset.id);
  }

  private markLoaded(asset: ShellAsset): void {
    this.loadedAssets.add(asset.id);
  }
}

```



```ts
/////////////////////////////////////////////////////////////////////////////////////////

import { UiConfig } from "../models/ui-system-schema.model.js";
import { ConfigService } from "../../moduleman/services/config.service.js";
import { SysCacheService } from "../../moduleman/services/sys-cache.service.js";
import { diag_css } from "../../utils/diagnosis.js";
import { cdFetch } from "../../base/services/cd-fetch.service.js";


export class UiThemeLoaderService {
  private static readonly ACTIVE_THEME_KEY = "cd-active-theme-id";
  private static readonly ACTIVE_FORM_VARIANT_KEY = "cd-active-form-variant";
  private static instance: UiThemeLoaderService | null = null;
  private configService = ConfigService.getInstance();
  private sysCache!: SysCacheService;

  constructor(sysCache: SysCacheService) {
    this.sysCache = sysCache;
  }

  public static getInstance(sysCache?: SysCacheService): UiThemeLoaderService {
    if (!UiThemeLoaderService.instance) {
      if (!sysCache)
        throw new Error(
          "UiThemeLoaderService.getInstance requires SysCacheService on first call."
        );
      UiThemeLoaderService.instance = new UiThemeLoaderService(sysCache);
    }
    return UiThemeLoaderService.instance;
  }

  /**
   * Fetch available themes:
   * - Read uiConfig.accessibleThemes or infer
   * - For each theme id, fetch /themes/<id>/theme.json (descriptor)
   * - Return shape: { themes: [{id,name}], variants: [...], descriptors: [full objects], uiConfig }
   */
  public async fetchAvailableThemes(uiConfig: UiConfig): Promise<any> {
    console.log("[UiThemeLoaderService][fetchAvailableThemes] start", uiConfig);

    const accessible = (uiConfig && uiConfig.accessibleThemes) ||
      (this.configService as any).config?.themeConfig?.accessibleThemes || [
        "default",
        "dark",
      ];
    const descriptors: any[] = [];

    for (const id of accessible) {
      const path = `/themes/${id}/theme.json`;
      try {
        const res = await cdFetch.fetch(path);
        if (!res.ok) {
          console.warn(
            `[UiThemeLoaderService] theme descriptor not found: ${path}`
          );
          continue;
        }
        const desc = await res.json();
        descriptors.push(desc);
      } catch (err) {
        console.warn(
          `[UiThemeLoaderService] error fetching theme descriptor ${path}`,
          err
        );
      }
    }

    // produce lightweight lists
    const themes = descriptors.map((d) => ({ id: d.id, name: d.name }));
    const variants = [
      { id: "standard", name: "Standard" },
      { id: "compact", name: "Compact" },
      { id: "floating", name: "Floating" },
    ];

    return {
      themes,
      variants,
      descriptors,
      uiConfig,
    };
  }

  /**
   * loadThemeById - injects ONLY the theme override CSS (theme.css)
   * base + index should be loaded by Main (or UiSystemLoader) earlier
   */
  public async loadThemeById(themeId: string): Promise<void> {
    diag_css("[UiThemeLoaderService.loadThemeById] start", { themeId });
    // remove previous theme links (data-cd-theme)
    document.querySelectorAll("link[data-cd-theme]").forEach((l) => l.remove());

    const desc = this.getThemeDescriptor(themeId);
    if (!desc) {
      diag_css("[UiThemeLoaderService.loadThemeById] descriptor not found", {
        themeId,
      });
      // still try fallback path
      const fallback = `/themes/${themeId}/theme.css`;
      await this.injectStyle(fallback, themeId, "theme");
      return;
    }

    // prefer descriptor.css or descriptor.css path
    const cssPath = desc.css || desc.cssPath || `/themes/${themeId}/theme.css`;
    await this.injectStyle(cssPath, themeId, "theme");

    diag_css("[UiThemeLoaderService.loadThemeById] loaded", {
      themeId,
      cssPath,
    });
  }

  /**
   * Return full descriptor previously cached in SysCacheService
   */
  public getThemeDescriptor(themeId: string): any | undefined {
    const descriptors = this.sysCache.get("themeDescriptors") || [];
    return descriptors.find((d: any) => d.id === themeId);
  }

  public async loadFormVariant(formType = "standard"): Promise<void> {
    document
      .querySelectorAll("link[data-cd-form]")
      .forEach((el) => el.remove());
    const path = `/themes/common/forms/variants/cd-form-${formType}.css`;
    await this.injectStyle(path, formType, "form");
  }

  private async injectStyle(
    path: string,
    key: string,
    type: "theme" | "form" = "theme"
  ): Promise<void> {
    return new Promise((resolve, reject) => {
      try {
        const head = document.head || document.getElementsByTagName("head")[0];
        if (!head) return reject(new Error("document.head missing"));

        const link = document.createElement("link");
        link.rel = "stylesheet";
        link.href = path;

        if (type === "theme") link.setAttribute("data-cd-theme", key);
        else link.setAttribute("data-cd-form", key);

        link.onload = () => resolve();
        link.onerror = (ev) => reject(new Error(`failed to load ${path}`));

        // preserve order: append to head end
        head.insertAdjacentElement("beforeend", link);
      } catch (err) {
        reject(err);
      }
    });
  }

  getActiveThemeId(): string {
    console.log(`[UiThemeLoaderService][getActiveThemeId] start.`);
    return localStorage.getItem(UiThemeLoaderService.ACTIVE_THEME_KEY) || "";
  }

  getActiveFormVariantId(): string {
    return (
      localStorage.getItem(UiThemeLoaderService.ACTIVE_FORM_VARIANT_KEY) ||
      "standard"
    );
  }
}

```

