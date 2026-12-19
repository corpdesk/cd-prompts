# Corpdesk Boot Sequence & Directives Activation via GVS

**Technical Documentation — Boot Lifecycle and Runtime Directive Binding**

---

## 1. Purpose and Scope

This document describes how the Corpdesk PWA boots, how the GUI layer (`cd-guig`) selects and activates a **template formation**, and — most importantly — how **GVS directives enable buttons to become dynamically active at runtime**.

It references the GVS developer guide (`0053-A-gvs.md`) for the syntax and directive architecture, and uses the actual boot trace to illustrate each stage.

The central case study is the **SOC template** (`soc`) landing on the `auth-sign-in` formation, where the sign-in button:

```html
<button (click)="auth(user, credentials)" type="submit" class="btn btn-lg btn-primary">
  Login
</button>
```

is bound to the controller at runtime — **not at build time** — by the GVS `(click)` event directive. This is the mechanism that makes GVS buttons "dynamically active."

---

## 2. Key Components

| Component | Role |
| --- | --- |
| `CdGuigTemplateSocService` | Template-dedicated service. Manages the `soc` template's formations, landing page defaults, and body lifecycle hooks (`beforeBodyInit`, `afterBodyInit`). |
| `ModuleService` | Loads independent modules. Each module owns controllers; each controller produces a menu item via `__template()`. Controllers are loaded through `MenuService.loadResource()`. |
| `ConfigService.loadConfig()` | Loads shell defaults (`shell.config.json`) — app metadata, theme, `defaultModulePath`, and `gvp` strategies. |
| `CdClientBootstrap` | Establishes client identity, environment, capabilities, and peer instance tracking. |
| `CdClientInstanceService` | Tracks each browser instance as a **peer instance** (multiple tabs = multiple peers) with heartbeat, cleanup, and shutdown handling. |
| `CdGuigController` | Owns `bootstrapApp()` — resolves the default module + controller, prepares the menu, and drives resource loading. |
| `CdGuigViewFactory` | Selects the correct template renderer (e.g., SOC) for a given template/formation pair. |
| `GvsService` | Entry point for the GVS pipeline; triggers the structural compile pass after rendering. |
| `GvsOnDirectiveService` | Compiles `(event)` bindings; parses invocation expressions and resolves arguments against the controller. |

---

## 3. Boot Sequence — Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    participant Browser as Browser (CdClient)
    participant TemplateSoc as CdGuigTemplateSocService
    participant Config as ConfigService
    participant Cache as SysCacheService
    participant Boot as CdClientBootstrap
    participant Instance as CdClientInstanceService
    participant Ctrl as CdGuigController
    participant Factory as CdGuigViewFactory
    participant Module as ModuleService
    participant Menu as MenuService
    participant CtlCache as ControllerCacheService
    participant SignIn as ctlSignInSoc
    participant Gvs as GvsService
    participant GvsOn as GvsOnDirectiveService

    Browser->>TemplateSoc: constructor()
    TemplateSoc->>TemplateSoc: set default landingPageFormation
    Browser->>Config: loadConfig()
    Config->>Config: fetch /assets/shell.config.json
    Config-->>Cache: shellConfig + gvsConfig
    Cache-->>Browser: cacheAll: { shellConfig, gvsConfig }

    Browser->>Boot: initialize()
    Boot->>Instance: establishIdentity() → initialize()
    Instance->>Instance: instanceGuid, startHeartbeat, registerShutdownHandler
    Instance->>Instance: sendHello(), getInstances()
    Boot->>Boot: discoverEnvironment() / discoverCapabilities()
    Boot-->>Browser: clientContext { bootMode: "template-gvs", template: "soc", ... }

    Browser->>TemplateSoc: getLandingPageFormation()
    Browser->>Ctrl: new CdGuigController(template, formation)
    Ctrl->>Ctrl: bootstrapApp()
    Ctrl->>Factory: select SOC renderer
    Factory->>TemplateSoc: beforeBodyInit() / afterBodyInit()
    Ctrl->>Ctrl: installHead() (template <head>)

    Ctrl->>Module: loadModule(user), loadModule(dev-sync), ...
    Module->>Module: build menu from controllers
    Ctrl->>Menu: prepareTemplateMenu(bootContext)
    Menu-->>Ctrl: preparedMenu

    Ctrl->>Menu: loadResource(default controller)
    Menu->>CtlCache: getOrInitializeController(sys/cd-user/sign-in-soc)
    CtlCache->>SignIn: __init() → __setup()
    SignIn-->>CtlCache: cached instance
    Menu->>SignIn: __activate()
    SignIn->>SignIn: __setup() registers submit handler
    Menu-->>Browser: DOM rendered into #app

    Note over Menu,GvsOn: GVS runtime phase begins
    Menu->>Gvs: compile(root, controller, clientContext)
    Gvs->>Gvs: STRUCTURAL PASS (strategy: inline-js)
    Gvs->>Gvs: GvsNodeTreeService.build() → discovery tree
    Gvs->>GvsOn: compile() for gvsOn directives
    GvsOn->>GvsOn: found (click) node → BIND
    GvsOn->>GvsOn: parseInvocation("auth(user, credentials)")
    GvsOn->>GvsOn: tokenizeTopLevel() + parseArguments()
    GvsOn-->>Browser: button now has live click handler
```

---

## 4. Phase-by-Phase Walkthrough

### 4.1 Phase 1 — Template Service & Config Bootstrap

The boot begins with the template-dedicated service:

```
[CdGuigTemplateSocService][constructor()] starting
[CdGuigTemplateSocService][constructor()] setting default landingPageFormation...
```

`ConfigService.loadConfig()` then fetches `/assets/shell.config.json` and produces:

```js
{
  appName: "Corpdesk PWA",
  defaultModulePath: "sys/cd-user",
  logLevel: "debug",
  uiConfig: {…},
  gvp: {…}   // includes availableStrategies: ["inline-js", ...]
}
```

Both `shellConfig` and `gvsConfig` are cached by `SysCacheService.loadAndCacheAll()`, so the GVS compiler later knows which **strategy** to use (`inline-js` in this trace).

### 4.2 Phase 2 — Client Identity & Peer Instances

`CdClientBootstrap.initialize()` drives:

1. `establishIdentity()` — assigns a `clientGuid` to the device (browser) and an `instanceGuid` to this specific tab/window.
2. `CdClientInstanceService.initialize()` — starts the heartbeat, peer cleanup, and shutdown handler.
3. `sendHello()` + `getInstances()` — registers this **peer instance** and discovers other open instances of the same client.

The result is the `clientContext`:

```js
{
  bootMode: "template-gvs",
  template: "soc",
  uiMode: "template-gvs",
  identity: {…},
  environment: {…},
  capabilities: {…},
  instances: [ … ]   // active peer instances
}
```

This context is passed through **every subsequent stage**, including into the GVS compile pass — meaning directives can be aware of the client, its environment, and its peers.

### 4.3 Phase 3 — Controller & Formation Resolution

`CdGuigController.bootstrapApp()`:

* Loads modules via `ModuleService` (`user`, `dev-sync`, `moduleman`, `cd-guig`, …).
* Builds the menu from module controllers.
* Calls `MenuService.prepareTemplateMenu(bootContext)` — note that this stage **makes no DOM changes**; it only prepares the plan.
* Resolves the **default template controller**:

```js
{
  moduleId: "cd-user",
  route: "sys/cd-user/sign-in-soc",
  controllerName: "sign-in-soc",
  template: "soc",
  action: "load-resource"
}
```

### 4.4 Phase 4 — Resource Loading & Controller Activation

`MenuService.loadResource()` performs the controller lifecycle:

| Step | Action |
| --- | --- |
| `getOrInitializeController` | Creates the controller instance via `ControllerCacheService` |
| `ctlSignInSoc.__init()` | Initializes SOC sign-in controller |
| `ctlSignInSoc.__setup()` | Prepares form (initially: *form not found*) |
| Cache | Stores instance under `sys/cd-user/sign-in-soc` |
| `ctlSignInSoc.__activate()` | Calls `__setup()` again — **now the form exists**, so the submit handler is registered |

The template is rendered into `#app`, and then the GVS compile pass begins.

---

## 5. How GVS Makes the Button Dynamically Active

This is the core of the document. The button in the SOC template is:

```html
<button (click)="auth(user, credentials)" type="submit" class="btn btn-lg btn-primary">
  Login
</button>
```

Nothing in the HTML knows about Angular, React, or Vue. The button becomes live **only** because the GVS `(event)` directive is discovered and bound at runtime.

### 5.1 The GVS Compile Pipeline

After rendering, `MenuService` invokes:

```
[GVS][MenuService] Compile after rendering
```

`GvsService.compile()` runs the **structural pass** first:

```
[GvsService][compile()] STRUCTURAL PASS
[GvsService][Compile] shellConfig: { availableStrategies: (2) […] }
[GvsService][Compile] Using strategy: inline-js
[GvsNodeTreeService][build()] start { root: div#app }
```

The scanner discovers candidate nodes against the registered selectors:

```
[\*block], [\*gvsif], [\*gvsIf], [gvsOn], [\*gvselseif], ...
```

It produces a **hierarchical discovery tree**:

```
[GVS][Scanner] Hierarchical Discovery Tree
└── [gvsOn] default
```

### 5.2 The `(click)` Directive Pass

`GvsOnDirectiveService.compile()` runs after the structural pass:

```
[GvsOnDirectiveService][compile()] found (click) nodes: { nodes: NodeList(1) }
[GVS][(click)] BIND: Element #unnamed-0 -> expr: "auth(user, credentials)"
```

At this moment, the button's `(click)` attribute is recognized as a GVS event directive and handed to `parseInvocation()`.

### 5.3 Expression Parsing — `parseInvocation()` → `parseArguments()`

`parseInvocation("auth(user, credentials)", controller)` first identifies the method name and argument expression:

```
methodName: "auth"
argsExpr:   "user, credentials"
```

It then delegates to `parseArguments()`, which must decide what `user` and `credentials` mean — **without** using `eval` on the whole expression.

```
[GvsOnDirectiveService][parseArguments()] called with:
{ argsExpr: "user, credentials", controller: {…} }
```

### 5.4 `tokenizeTopLevel()` — Safe Top-Level Comma Splitting

The original implementation broke on nested structures. The refactor introduced `tokenizeTopLevel()`, which splits the argument string **only on commas at depth zero** — i.e., outside:

* single/double quotes,
* `{}` braces,
* `[]` brackets,
* `()` parentheses,
* escaped characters (`\`).

This means these all work correctly:

```
auth(user, credentials)
auth(user, { password: "123", consumerGuid: "123" })
auth(items[0], config.get("key"))
auth("a, b", other)     // comma inside string is preserved
```

### 5.5 Per-Token Resolution

Each token is then evaluated against the controller using a **typed fallback chain**:

| Token shape | Resolution |
| --- | --- |
| `"$event"` | Passed through as the event placeholder |
| `null` / `undefined` | Literal |
| Quoted string | Unquoted literal |
| `true` / `false` | Boolean literal |
| Numeric | Number literal |
| `{…}` or `[…]` | Parsed via `new Function("return (" + arg + ")")` |
| Property path (`user`, `user.id`) | Resolved via `arg.split(".").reduce((acc, key) => acc?.[key], controller)` |

Unresolved paths warn loudly rather than silently failing:

```
[GVS][(event)] Argument [1] 'credentials' resolved to undefined on controller
```

For our button, the trace shows both arguments resolved cleanly:

```
args: Array [
  "john-doe",
  Object { password: "123456", consumerGuid: "123456" }
]
```

### 5.6 Binding

The final parsed invocation is:

```js
{
  methodName: "auth",
  method: async auth(e, t),
  argsExpr: "user, credentials",
  args: ["john-doe", { password: "123456", consumerGuid: "123456" }]
}
```

The button now has a **real, live click handler** invoking the controller's `auth()` method with the resolved controller state. No build step, no framework runtime — the activation happened entirely from the template's `(click)` attribute plus the controller object exposed at render time.

---

## 6. Why This Matters

| Property | Consequence |
| --- | --- |
| **Runtime binding** | Modules and controllers can be loaded dynamically (e.g., `dev-sync`, `user`, `moduleman`) and their templates become interactive without rebuilding. |
| **No compile toolchain** | Matches the GVS philosophy in `0053-A-gvs.md`: framework-independent, progressive enhancement, AI/generator-friendly. |
| **Controller-driven state** | `user` and `credentials` come from the controller instance (`ctlSignInSoc`), not from globals. This is the same pattern as `*gvsFor`, `*gvsIf`, and `{{ }}` interpolation — one evaluation model across all directives. |
| **Safe by design** | `tokenizeTopLevel()` prevents naive comma-splitting bugs; per-token typed resolution avoids blanket `eval`; undefined paths warn instead of crashing. |
| **Extendable** | The `GvsDirectiveRegistryService` (see `0053-A-gvs.md` §7.1) means new event-like directives can be added without touching `GvsOnDirectiveService`. |
| **Traceable** | Every stage logs a named marker (`[GVS][(click)] BIND`, `[GvsOnDirectiveService][parseInvocation()] parsed`), enabling the boot trace to serve as a live regression record. |

---

## 7. Alignment with the GVS Directive Architecture

From `0053-A-gvs.md` §2, GVS is a **directive-driven pipeline**, not a single compiler:

```
GvsService → GvsPipelineService → GvsDirectiveRegistryService
            → GvsTemplateEngineService → GvsTemplateCompilerService
            → GvsTemplateContextService → GvsTraceService
```

The boot trace confirms each layer is present and ordered:

1. **`GvsService.compile()`** — entry point; selects strategy (`inline-js`).
2. **Structural pass** — `GvsNodeTreeService.build()` discovers `gvsOn`, `*gvsIf`, `*gvsFor`, etc.
3. **Directive passes** — `GvsOnDirectiveService.compile()` handles `(event)`.
4. **Tracing** — every node decision is logged.

The `(event)` directive, marked ⏳ in the v0.2 summary table, is now **effectively implemented** for the SOC sign-in case and can be promoted to ✅ once the consumer-resource integration proof (§10.7 of `0053-A-gvs.md`) is complete.

---

## 8. Related Documents

| Document | Relevance |
| --- | --- |
| `0053-A-gvs.md` | GVS syntax, directive categories, registry/pipeline architecture. |
| `0049-generic-view-protocol.md` | GVP architectural standard — decoupling UI intent from platform. |
| Boot trace (`index-CV5mLeMo.js` console log) | Live evidence for every stage in §3–§5. |

---

## 9. Summary

The Corpdesk boot sequence is:

1. **Template + config bootstrap** (`CdGuigTemplateSocService`, `ConfigService`).
2. **Client identity and peer instance registration** (`CdClientBootstrap`, `CdClientInstanceService`).
3. **Module load and menu preparation** (`ModuleService`, `MenuService.prepareTemplateMenu`).
4. **Default controller resolution and resource load** (`MenuService.loadResource`, `ctlSignInSoc` lifecycle).
5. **GVS runtime compile** (`GvsService` structural pass → `GvsOnDirectiveService` event binding).

The button becomes dynamically active because **step 5 parses the template's `(click)` expression at runtime** — tokenizing `user, credentials` with `tokenizeTopLevel()`, resolving each token against the live controller (`john-doe`, `{ password, consumerGuid }`), and attaching the resulting invocation to the DOM element. This is the same controller-scope evaluation model used by all other GVS directives, which is precisely why GVS can support dynamically loaded modules and AI-targetable templates without a framework runtime.