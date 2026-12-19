# Proposal: Integrating Client Bootstrap with GVS for the Sign-In Page

**Document ID:** 0053-D-gvs-client-integration  
**Version:** 1.0  
**Status:** Architecture Proposal  
**Parent Documents:**  
- 0053-A-gvs (GVS — GVP View Syntax)  
- 0053-B-gvs-boot (GVS Boot Process & Page Rendering)  
- 0053-C-client-bootstrap (Client Bootstrap & SPA Initialization)  

**Classification:** Internal Technical Proposal

---

## 1. Executive Summary

This document proposes a concrete integration path between the **client bootstrap** (`app.ts` / `CdClientBootstrap` / `CdGuigController`) and the **GVS runtime**, using the **sign-in page** as the first proof-of-concept.

**Core proposal:** Replace the hardcoded `APP_LOGIN_SOC` string with a **GVS module** — i.e., a `user/views/` directory containing:

- `sign-in.controller.js`
- `sign-up.controller.js`
- `index.js` (module consolidation)

This aligns the client bootstrap with the GVS pattern documented in `0053-A-gvs` and `0053-B-gvs-boot`, and unlocks:

- Dynamic, controller-bound pages
- Directive-expanded templates (`*gvsFor`, `*gvsIf`, etc.)
- Lifecycle hooks (`__init`, `__activate`, `__deactivate`)
- Deterministic DOM binding (`CdDirectiveBinderService`)
- GVS compile/reconcile after DOM stability

---

## 2. The Gap Today

### 2.1 Current Flow (Static)

```
index.html
  └── app.ts
        └── CdGuigTemplateSocService
              └── CdGuigController.bootstrapApp()
                    ├── installHead()       → APP_HEAD_SOC
                    ├── app.innerHTML =     → APP_LOGIN_SOC  (static string)
                    └── activateScripts()   → re-execute <script> tags
```

**Problem:** `APP_LOGIN_SOC` is a **static HTML string**. It has:

- No controller
- No form binding
- No validation
- No lifecycle
- No GVS directives

### 2.2 Target Flow (GVS-Integrated)

```
index.html
  └── app.ts
        └── CdGuigTemplateSocService
              └── CdGuigController.bootstrapApp()
                    ├── installHead()            → APP_HEAD_SOC
                    ├── resolve GVS module       → user/views/index.js
                    ├── load controller          → sign-in.controller.js
                    ├── render template          → ctlSignIn.__template()
                    ├── app.innerHTML = html
                    ├── await DOM quiescence     → DomStabilityProbeService
                    ├── GVS compile + reconcile  → GvsTemplateEngineService
                    ├── controller.__activate()  → bind form + events
                    └── controller.__setup()     → attach submit handler
```

**Outcome:** The sign-in page becomes a **live, controller-bound GVS view**.

---

## 3. Proposed Directory Structure

### 3.1 New GVS Module for User Views

```
src/
├── app.ts                                    ← modified
├── CdNode/
│   └── sys/
│       ├── cd-client/
│       │   └── services/
│       │       └── cd-client-bootstrap.ts    ← unchanged
│       ├── cd-guig/
│       │   ├── controllers/
│       │   │   └── cd-guig.controller.ts     ← modified
│       │   ├── services/
│       │   │   ├── cd-guig.service.ts        ← modified
│       │   │   ├── cd-guig-factory.ts        ← modified
│       │   │   ├── gvs.service.ts            ← existing
│       │   │   ├── gvs-template-engine.service.ts  ← existing
│       │   │   └── ...
│       │   └── models/
│       │       └── cd-guig.model.ts          ← extended
│       └── user/
│           └── views/                        ← NEW GVS MODULE
│               ├── index.js                  ← module consolidation
│               ├── sign-in.controller.js     ← sign-in controller
│               ├── sign-up.controller.js     ← sign-up controller
│               └── module.json               ← module descriptor
```

### 3.2 Relationship to GVS Documentation

This structure mirrors the GVS pattern documented in `0053-A-gvs` §1.1:

```sh
src/CdNode/sys/user/view/
├── index.d.ts
├── index.js
├── module.json
├── session.controller.js
├── sign-in.controller.js
├── sign-up.controller.js
└── user.controller.js
```

The only change is the **path**: `user/views/` (new) vs. `user/view/` (existing). We propose **`user/views/`** to align with the plural convention used in `cd-guig/views/`.

---

## 4. Proposed GVS Module for User Views

### 4.1 `user/views/sign-in.controller.js`

```js
// src/CdNode/sys/user/views/sign-in.controller.js

import { CdFormGroup } from "../../cd-guig/controllers/cd-form-group.control.js";
import { CdFormControl } from "../../cd-guig/controllers/cd-form.control.js";
import { CdValidators } from "../../cd-guig/controllers/cd-validators.controller.js";
import { CdDirectiveBinderService } from "../../cd-guig/services/cd-directive-binder.service.js";

export const ctlSignIn = {
  form: null,
  binder: null,

  /**
   * Initializes the controller — constructs the form and binder.
   */
  __init() {
    console.log("[ctlSignIn][__init] starting");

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
    console.log("[ctlSignIn][__setup] starting");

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

  /**
   * Activation hook — runs when view is injected.
   */
  async __activate() {
    console.log("[ctlSignIn][__activate] starting");

    if (this.binder?.bindToDom) {
      await this.binder.bindToDom();
    }
  },

  /**
   * Deactivation hook — runs when user clicks away.
   */
  __deactivate() {
    console.log("[ctlSignIn][__deactivate] starting");

    if (this.binder?.unbindAllDomEvents) {
      this.binder.unbindAllDomEvents();
    }
  },
};
```

### 4.2 `user/views/sign-up.controller.js`

```js
// src/CdNode/sys/user/views/sign-up.controller.js

import { CdFormGroup } from "../../cd-guig/controllers/cd-form-group.control.js";
import { CdFormControl } from "../../cd-guig/controllers/cd-form.control.js";
import { CdValidators } from "../../cd-guig/controllers/cd-validators.controller.js";
import { CdDirectiveBinderService } from "../../cd-guig/services/cd-directive-binder.service.js";

export const ctlSignUp = {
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

    this.binder = new CdDirectiveBinderService(this.form, "#signUpForm", this);
  },

  __template() {
    return `
      <form id="signUpForm" class="cd-sign-up">
        <h1 class="cd-heading">Signup</h1>

        <label>Username</label>
        <input name="userName" cdFormControl placeholder="Username" />
        <div class="error-message" data-error-for="userName"></div>

        <label>Password</label>
        <input name="password" type="password" cdFormControl placeholder="Password" />
        <div class="error-message" data-error-for="password"></div>

        <button type="button" cdButton>Signup</button>
      </form>
    `;
  },

  __setup() {
    console.log("[ctlSignUp][__setup] starting");
  },

  auth() {
    console.log("Signup triggered with:", this.form.value);
    alert(`Hello, ${this.form.value.userName}!`);
  },

  async __activate() {
    if (this.binder?.bindToDom) {
      await this.binder.bindToDom();
    }
  },

  __deactivate() {
    if (this.binder?.unbindAllDomEvents) {
      this.binder.unbindAllDomEvents();
    }
  },
};
```

### 4.3 `user/views/index.js` — Module Consolidation

```js
// src/CdNode/sys/user/views/index.js

import { ctlSignIn } from "./sign-in.controller.js";
import { ctlSignUp } from "./sign-up.controller.js";

export const cdUserModule = {
  ctx: "sys",
  isDefault: true,
  moduleId: "cd-user",
  moduleName: "User Module",
  moduleGuid: "auto-guid",
  controllers: [
    {
      name: "sign-in",
      instance: ctlSignIn,
      template: ctlSignIn.__template(),
      default: true,
    },
    {
      name: "sign-up",
      instance: ctlSignUp,
      template: ctlSignUp.__template(),
      default: false,
    },
  ],
  menu: [
    {
      label: "cd-user",
      route: "sys/cd-user",
      children: [
        {
          label: "sign-in",
          itemType: "route",
          route: "sys/cd-user/sign-in",
          template: ctlSignIn.__template(),
          controller: ctlSignIn,
          moduleDefault: true,
        },
        {
          label: "sign-up",
          itemType: "route",
          route: "sys/cd-user/sign-up",
          template: ctlSignUp.__template(),
          controller: ctlSignUp,
        },
      ],
    },
  ],
};

export const module = cdUserModule;
```

### 4.4 `user/views/module.json` — Module Descriptor

```json
{
  "moduleId": "cd-user",
  "moduleName": "User Module",
  "ctx": "sys",
  "isDefault": true,
  "version": "1.0.0",
  "entry": "index.js",
  "controllers": [
    { "name": "sign-in", "file": "sign-in.controller.js", "default": true },
    { "name": "sign-up", "file": "sign-up.controller.js", "default": false }
  ],
  "menu": {
    "label": "cd-user",
    "route": "sys/cd-user",
    "children": [
      { "label": "sign-in", "itemType": "route", "route": "sys/cd-user/sign-in" },
      { "label": "sign-up", "itemType": "route", "route": "sys/cd-user/sign-up" }
    ]
  }
}
```

---

## 5. Modified `app.ts` — Integrated Bootstrap

### 5.1 Proposed `app.ts`

```ts
// src/app.ts

import { CdClientBootstrap } from "./CdNode/sys/cd-client/services/cd-client-bootstrap.js";
import { CdGuigController } from "./CdNode/sys/cd-guig/controllers/cd-guig.controller.js";
import {
  ICdGuigFormation,
  ICdGuigTemplate,
  ICdGuigModule,
} from "./CdNode/sys/cd-guig/models/cd-guig.model.js";
import { CdGuigTemplateSocService } from "./CdNode/sys/cd-guig/services/cd-guig-template-soc.service.js";
import { CdGuigTemplateSozService } from "./CdNode/sys/cd-guig/services/cd-guig-template-soz.service.js";
import { GvsService } from "./CdNode/sys/cd-guig/services/gvs.service.js";

// ── GVS module import ──
import { cdUserModule } from "./CdNode/sys/user/views/index.js";

document.addEventListener("DOMContentLoaded", async () => {
  const app = document.getElementById("app");

  try {
    /* ──────────────────────────────────────────────
     * 1. CLIENT BOOTSTRAP
     * ────────────────────────────────────────────── */
    const clientBootstrap = new CdClientBootstrap();
    const clientContext = await clientBootstrap.initialize();

    console.log(`[app.ts] clientContext`, clientContext);
    console.log(`[app.ts] clientGuid:`, clientContext.identity.clientGuid);
    console.log(`[app.ts] instanceGuid:`, clientContext.identity.instanceGuid);
    console.log(`[app.ts] active peer instances:`, clientContext.instances);

    /* ──────────────────────────────────────────────
     * 2. GVS INIT
     * ────────────────────────────────────────────── */
    GvsService.init();
    console.log(`[app.ts] GVS initialized`);

    /* ──────────────────────────────────────────────
     * 3. TEMPLATE SELECTION
     * ────────────────────────────────────────────── */
    const template: ICdGuigTemplate = new CdGuigTemplateSocService();
    // const template: ICdGuigTemplate = new CdGuigTemplateSozService();

    /* ──────────────────────────────────────────────
     * 4. GVS MODULE REGISTRATION
     * ────────────────────────────────────────────── */
    const modules: ICdGuigModule[] = [cdUserModule];
    console.log(`[app.ts] GVS modules registered:`, modules.map(m => m.moduleId));

    /* ──────────────────────────────────────────────
     * 5. FORMATION SELECTION
     * ────────────────────────────────────────────── */
    const formation: ICdGuigFormation = template.getLandingPageFormation();
    console.log(`[app.ts] formation:`, formation);

    /* ──────────────────────────────────────────────
     * 6. GUI CONTROLLER BOOTSTRAP
     * ────────────────────────────────────────────── */
    const ctlCdGuig = new CdGuigController(template, formation, modules);
    await ctlCdGuig.bootstrapApp();

    /* ──────────────────────────────────────────────
     * 7. REVEAL APP
     * ────────────────────────────────────────────── */
    if (app) {
      app.style.visibility = "visible";
    }
  } catch (err) {
    console.error("Failed to bootstrap app:", err);
  }
});
```

### 5.2 Key Changes from Current `app.ts`

| Change | Reason |
|--------|--------|
| Import `GvsService` | Initialize GVS runtime before bootstrap |
| Import `cdUserModule` | Register GVS module for user views |
| Call `GvsService.init()` | Register directives and prepare pipeline |
| Pass `modules` to `CdGuigController` | Enable module-aware rendering |
| Log modules | Observability |

---

## 6. Modified `CdGuigController` — GVS-Aware

### 6.1 Proposed `CdGuigController`

```ts
// src/CdNode/sys/cd-guig/controllers/cd-guig.controller.ts

import { CdGuigViewFactory } from "../services/cd-guig-factory.js";
import { CdGuigService } from "../services/cd-guig.sersvice.js";
import { ICdGuigView } from "../models/cd-guig.model.js";
import { ICdGuigModule } from "../models/cd-guig.model.js";
import { DomStabilityProbeService } from "../services/dom-stability-probe-service.js";
import { GvsTemplateEngineService } from "../services/gvs-template-engine.service.js";

export class CdGuigController {
  private cdViewFactory: CdGuigViewFactory;
  private service: CdGuigService;
  private vwCdGuig!: ICdGuigView;

  constructor(
    private template: ICdGuigTemplate,
    private formation: ICdGuigFormation,
    private modules: ICdGuigModule[] = [],
  ) {
    console.log(`[CdGuigController][constructor()] starting...`);
    this.service = new CdGuigService(this.template, this.formation, this.modules);
    this.cdViewFactory = new CdGuigViewFactory(this.template, this.formation);
  }

  async bootstrapApp(): Promise<HTMLElement> {
    console.log(`[CdGuigController][bootstrapApp()] starting`);

    const app = document.getElementById("app");
    if (!app) {
      throw new Error('Application mount element "#app" was not found.');
    }

    /* ── 1. Create view ── */
    this.vwCdGuig = await this.cdViewFactory.create();

    /* ── 2. Install head ── */
    await this.service.installHead();

    /* ── 3. Resolve landing controller from GVS modules ── */
    const landingController = this.resolveLandingController();
    console.log(`[CdGuigController] landing controller:`, landingController?.name);

    /* ── 4. Render template ── */
    const html = landingController
      ? landingController.template
      : await this.vwCdGuig.getBodyHtml();

    app.innerHTML = html;
    console.log(`[CdGuigController] app.innerHTML installed`);

    /* ── 5. Activate scripts (legacy) ── */
    await this.service.activateScripts(app);

    /* ── 6. DOM quiescence checkpoint ── */
    await DomStabilityProbeService.awaitQuiescence(app, {
      idleMs: 50,
      timeoutMs: 2000,
    });
    console.log(`[CdGuigController] DOM stabilized`);

    /* ── 7. GVS compile + reconcile ── */
    const ctx = { root: app, controller: landingController?.instance };
    GvsTemplateEngineService.compile(ctx);
    GvsTemplateEngineService.reconcile(ctx);
    console.log(`[CdGuigController] GVS compile + reconcile complete`);

    /* ── 8. Controller lifecycle ── */
    if (landingController?.instance) {
      const ctl = landingController.instance;

      if (typeof ctl.__setup === "function") {
        await ctl.__setup();
      }
      if (typeof ctl.__activate === "function") {
        await ctl.__activate();
      }
      if (typeof ctl.__afterInit === "function") {
        await ctl.__afterInit();
      }
    }

    /* ── 9. Binder DOM stable ── */
    const binder = landingController?.instance?.binder;
    if (binder) {
      await binder.onDomStable({
        phase: "dom_stable",
        root: app,
        controller: landingController?.instance,
      });
    }

    return app;
  }

  /**
   * Resolve the landing controller from registered GVS modules.
   * Uses the formation to determine which controller to load.
   */
  private resolveLandingController() {
    const formationName = this.formation.name;

    for (const mod of this.modules) {
      for (const controller of mod.controllers) {
        // Match by formation name or default
        if (
          controller.name === formationName ||
          (controller.default && !formationName)
        ) {
          return controller;
        }
      }
    }

    // Fallback: first default controller across all modules
    for (const mod of this.modules) {
      const def = mod.controllers.find((c) => c.default);
      if (def) return def;
    }

    return null;
  }
}
```

### 6.2 Key Changes

| Change | Reason |
|--------|--------|
| Accept `modules` in constructor | Enable module-aware rendering |
| Pass `modules` to `CdGuigService` | Service may need module context |
| Resolve landing controller from modules | Replace static `APP_LOGIN_SOC` |
| Use `landingController.template` | Dynamic template from controller |
| Add DOM quiescence checkpoint | Prepare for GVS compile |
| Add GVS compile + reconcile | Expand directives, interpolate |
| Add controller lifecycle hooks | `__setup`, `__activate`, `__afterInit` |
| Add binder `onDomStable` | Deterministic form binding |

---

## 7. Modified `CdGuigService` — Module-Aware

### 7.1 Proposed `CdGuigService`

```ts
// src/CdNode/sys/cd-guig/services/cd-guig.sersvice.ts

import { CdGuigViewFactory } from "./cd-guig-factory.js";
import { ICdGuigView, ICdGuigModule } from "../models/cd-guig.model.js";

export class CdGuigService {
  private cdViewFactory!: CdGuigViewFactory;
  private vwCdGuig!: ICdGuigView;

  constructor(
    private template: ICdGuigTemplate,
    private formation: ICdGuigFormation,
    private modules: ICdGuigModule[] = [],
  ) {
    this.cdViewFactory = new CdGuigViewFactory(this.template, this.formation);
  }

  async installHead(): Promise<void> {
    this.vwCdGuig = await this.cdViewFactory.create();
    const head = await this.vwCdGuig.htmlHead();

    console.log("[installHead] template:", this.template.name);

    document.head.replaceChildren();

    const parser = document.createElement("template");
    parser.innerHTML = head.trim();

    for (const node of Array.from(parser.content.childNodes)) {
      if (node.nodeType === Node.ELEMENT_NODE) {
        document.head.appendChild(node.cloneNode(true));
      }
    }

    console.log("[installHead] head installed");
  }

  async activateScripts(root: HTMLElement): Promise<void> {
    const scripts = Array.from(root.querySelectorAll<HTMLScriptElement>("script"));

    for (const oldScript of scripts) {
      const newScript = document.createElement("script");

      for (const attribute of Array.from(oldScript.attributes)) {
        newScript.setAttribute(attribute.name, attribute.value);
      }

      newScript.textContent = oldScript.textContent;

      await new Promise<void>((resolve, reject) => {
        if (newScript.src) {
          newScript.addEventListener("load", () => resolve(), { once: true });
          newScript.addEventListener("error", () => reject(new Error(`Failed to load script: ${newScript.src}`)), { once: true });
        } else {
          resolve();
        }
        oldScript.replaceWith(newScript);
      });
    }
  }

  getHandle(selector: string): Element | null {
    return document.querySelector(selector);
  }

  getHandles(): ICdGuigHandles {
    return {
      header: document.querySelector("header"),
      main: document.querySelector("main"),
      auxiliary: document.querySelector(".d-none.d-lg-block"),
      modalCreateFeed: document.querySelector("#modalCreateFeed"),
    };
  }

  getGuiMap(): ICdGuigMap {
    return {
      header: document.querySelector("header"),
      main: document.querySelector("main"),
      auxiliary: document.querySelector(".d-none.d-lg-block"),
      overlays: {
        createFeed: document.querySelector("#modalCreateFeed"),
        feedActionPhoto: document.querySelector("#feedActionPhoto"),
        feedActionVideo: document.querySelector("#feedActionVideo"),
        createEvents: document.querySelector("#modalCreateEvents"),
      },
    };
  }

  resolveGuiPath(root: unknown, path: Array<string | number>): unknown {
    let current: any = root;
    for (const segment of path) {
      if (current == null) return undefined;
      current = current[segment];
    }
    return current;
  }
}
```

---

## 8. Proposed Model Extensions

### 8.1 `ICdGuigModule`

```ts
// src/CdNode/sys/cd-guig/models/cd-guig.model.ts

export interface ICdGuigController {
  name: string;
  instance: any;
  template: string | (() => string);
  default?: boolean;
}

export interface ICdGuigMenuItem {
  label: string;
  route?: string;
  itemType?: "route" | "template" | "action";
  template?: string | (() => string);
  controller?: any;
  moduleDefault?: boolean;
  children?: ICdGuigMenuItem[];
}

export interface ICdGuigModule {
  ctx: string;
  isDefault: boolean;
  moduleId: string;
  moduleName: string;
  moduleGuid: string;
  controllers: ICdGuigController[];
  menu: ICdGuigMenuItem[];
}
```

### 8.2 `ICdGuigFormationName` Extension

```ts
export enum ICdGuigFormationName {
  Social = "social",
  Login = "sign-in",      // ← align with controller name
  SignUp = "sign-up",     // ← align with controller name
  Blog = "blog",
  Error = "error",
}
```

**Rationale:** Formation names should **map directly** to controller names for deterministic resolution.

---

## 9. Integration Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant Browser
    participant Index as index.html
    participant App as app.ts
    participant Boot as CdClientBootstrap
    participant GVS as GvsService
    participant Tmpl as CdGuigTemplateSocService
    participant Ctl as CdGuigController
    participant Fac as CdGuigViewFactory
    participant Svc as CdGuigService
    participant UserMod as user/views/index.js
    participant SignIn as sign-in.controller.js
    participant DSP as DomStabilityProbeService
    participant Engine as GvsTemplateEngineService

    Browser->>Index: Load index.html
    Index->>App: <script type="module" src="./src/app.ts">
    App->>Browser: DOMContentLoaded
    Browser-->>App: DOMContentLoaded fires

    Note over App: ── 1. CLIENT BOOTSTRAP ──
    App->>Boot: new CdClientBootstrap()
    App->>Boot: initialize()
    Boot-->>App: clientContext (clientGuid, instanceGuid, instances)

    Note over App: ── 2. GVS INIT ──
    App->>GVS: init()
    GVS-->>App: directives registered

    Note over App: ── 3. TEMPLATE SELECTION ──
    App->>Tmpl: new CdGuigTemplateSocService()
    Tmpl-->>App: template (name: "soc")

    Note over App: ── 4. GVS MODULE REGISTRATION ──
    App->>UserMod: import cdUserModule
    UserMod-->>App: cdUserModule

    Note over App: ── 5. FORMATION SELECTION ──
    App->>Tmpl: getLandingPageFormation()
    Tmpl-->>App: formation (name: "sign-in")

    Note over App: ── 6. GUI CONTROLLER BOOTSTRAP ──
    App->>Ctl: new CdGuigController(template, formation, [cdUserModule])
    App->>Ctl: bootstrapApp()

    Ctl->>Fac: create()
    Fac->>Fac: switch(template.name) → "soc"
    Fac-->>Ctl: vwCdGuig

    Ctl->>Svc: installHead()
    Svc->>Fac: create()
    Svc->>Browser: document.head.replaceChildren()
    Svc-->>Ctl: head installed

    Ctl->>Ctl: resolveLandingController()
    Note over Ctl: Match formation.name "sign-in"<br/>to cdUserModule.controllers
    Ctl->>UserMod: find controller "sign-in"
    UserMod-->>Ctl: { instance: ctlSignIn, template: ctlSignIn.__template() }

    Ctl->>SignIn: __template()
    SignIn-->>Ctl: HTML string

    Ctl->>Browser: app.innerHTML = html

    Ctl->>Svc: activateScripts(app)
    Svc-->>Ctl: scripts activated

    Note over Ctl: ── 7. DOM QUIESCENCE ──
    Ctl->>DSP: awaitQuiescence(app)
    DSP-->>Ctl: DOM stabilized

    Note over Ctl: ── 8. GVS COMPILE ──
    Ctl->>Engine: compile({ root: app, controller: ctlSignIn })
    Engine->>SignIn: __template() expanded
    Engine-->>Ctl: directives expanded
    Ctl->>Engine: reconcile({ root: app, controller: ctlSignIn })
    Engine-->>Ctl: reconciled

    Note over Ctl: ── 9. CONTROLLER LIFECYCLE ──
    Ctl->>SignIn: __setup()
    SignIn-->>Ctl: submit handler attached
    Ctl->>SignIn: __activate()
    SignIn->>SignIn: binder.bindToDom()
    SignIn-->>Ctl: form bound

    Ctl->>SignIn: binder.onDomStable({ root: app, controller: ctlSignIn })
    SignIn-->>Ctl: bound

    Ctl-->>App: app element
    App->>Browser: app.style.visibility = "visible"

    Note over Browser: ── SIGN-IN PAGE RENDERED ──
```

---

## 10. Comparison: Before vs. After

### 10.1 Before (Static)

```ts
// app.ts (current)
const formation = template.getLandingPageFormation();
const ctlCdGuig = new CdGuigController(template, formation);
await ctlCdGuig.bootstrapApp();

// cd-guig-factory.ts (current)
case "soc":
  this.cdGuigStrut = {
    appHead: APP_HEAD_SOC,
    appBody: APP_SOCIAL_SOC,
    appAuthSignIn: APP_LOGIN_SOC,  // ← static string
  };
```

**Characteristics:**

- `APP_LOGIN_SOC` is a static string
- No controller, no form binding, no validation
- No lifecycle hooks
- No GVS directives
- No dynamic behavior

### 10.2 After (GVS-Integrated)

```ts
// app.ts (proposed)
GvsService.init();
const modules = [cdUserModule];
const ctlCdGuig = new CdGuigController(template, formation, modules);
await ctlCdGuig.bootstrapApp();

// cd-guig.controller.ts (proposed)
const landingController = this.resolveLandingController();
app.innerHTML = landingController.template;
await DomStabilityProbeService.awaitQuiescence(app, { idleMs: 50, timeoutMs: 2000 });
GvsTemplateEngineService.compile({ root: app, controller: landingController.instance });
GvsTemplateEngineService.reconcile({ root: app, controller: landingController.instance });
await landingController.instance.__setup();
await landingController.instance.__activate();
await landingController.instance.binder.onDomStable({ root: app, controller: landingController.instance });
```

**Characteristics:**

- Controller is a **live object** (`ctlSignIn`)
- Form is **bound** via `CdDirectiveBinderService`
- Validation is **active** (`CdValidators`)
- Lifecycle hooks are **invoked**
- GVS directives are **expanded**
- Page is **dynamic and responsive**

### 10.3 Feature Matrix

| Feature | Before | After |
|---------|--------|-------|
| Static HTML | ✅ | ❌ (replaced) |
| Controller | ❌ | ✅ |
| Form binding | ❌ | ✅ |
| Validation | ❌ | ✅ |
| Lifecycle hooks | ❌ | ✅ |
| GVS directives | ❌ | ✅ |
| DOM quiescence | ❌ | ✅ |
| GVS compile | ❌ | ✅ |
| Dynamic behavior | ❌ | ✅ |
| Module registration | ❌ | ✅ |

---

## 11. Migration Path

### 11.1 Phase 1: Create GVS Module (No Behavior Change)

1. Create `user/views/sign-in.controller.js`
2. Create `user/views/sign-up.controller.js`
3. Create `user/views/index.js`
4. Create `user/views/module.json`

**No changes to `app.ts` yet.** The module exists but is not consumed.

### 11.2 Phase 2: Extend Models

1. Add `ICdGuigModule`, `ICdGuigController`, `ICdGuigMenuItem` to `cd-guig.model.ts`
2. Extend `ICdGuigFormationName` to include `Login`, `SignUp`

### 11.3 Phase 3: Extend Controller & Service

1. Modify `CdGuigController` to accept `modules`
2. Add `resolveLandingController()` method
3. Modify `bootstrapApp()` to:
   - Render `landingController.template`
   - Await DOM quiescence
   - GVS compile + reconcile
   - Invoke lifecycle hooks
   - Call binder `onDomStable`

### 11.4 Phase 4: Modify `app.ts`

1. Import `GvsService`
2. Import `cdUserModule`
3. Call `GvsService.init()`
4. Pass `modules` to `CdGuigController`

### 11.5 Phase 5: Remove Static `APP_LOGIN_SOC`

1. Once GVS integration is proven, remove `APP_LOGIN_SOC` from `index-soc.view.ts`
2. Keep `APP_HEAD_SOC` for head installation
3. Keep `APP_SOCIAL_SOC` for social formation (to be migrated later)

### 11.6 Migration Flow Diagram

```mermaid
flowchart TD
    P1[Phase 1: Create GVS Module] --> P2[Phase 2: Extend Models]
    P2 --> P3[Phase 3: Extend Controller & Service]
    P3 --> P4[Phase 4: Modify app.ts]
    P4 --> P5[Phase 5: Remove Static APP_LOGIN_SOC]

    P1 -.- P1D[user/views/<br/>sign-in.controller.js<br/>sign-up.controller.js<br/>index.js<br/>module.json]
    P2 -.- P2D[cd-guig.model.ts<br/>ICdGuigModule<br/>ICdGuigController<br/>ICdGuigMenuItem]
    P3 -.- P3D[cd-guig.controller.ts<br/>resolveLandingController<br/>GVS compile<br/>lifecycle hooks]
    P4 -.- P4D[app.ts<br>]