Now the process we are developing is inspired by Angular ways of manipulating html scripts via directives.
The example we are currently targeting is conditional directives.
So the `<script>` represent the idea of html manipulation by javascript.
We need to be able to represent the `<script>` via just OOP classes.
I would like you to represent the same effect you have created but just relying on OOP classes.
We will built on what is already in place.
MenuService.loadResource() is responsible for loading a page.
The line:

```ts
(window as any).GvsTemplateEngineService.compile({
  root: contentEl,
  controller,
});
```

... is what triggers the processing of directives.
In Angular, it would cache reference templates to process conditional directive for rendering the page conditionally.
But in our case we want a process that can interpret conditional directives, then instead of caching `<template>`s, it generates logics just like the example you did in form of `<script>`. But we need to do it without `<script>`.
The logics should be able to work for as wide case scenario for conditional directives as possible.

I have shared some reference interfaces and implementation of GvsTemplateContext which is called from the MenuService.loadResource().

Important:
You can assume the process should be able to read configuration

MenuService.loadResource()

```ts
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
     * 6️⃣ GVS TEMPLATE COMPILE (NEW, DETERMINISTIC)
     * ====================================================== */

    if ((window as any).GvsTemplateEngineService) {
      console.groupCollapsed(
        "%c[GVS][MenuService] compile() invoked",
        "color:#9C27B0;font-weight:bold",
      );
      console.log("root:", contentEl);
      console.log("controller:", controller);
      console.log("controller keys:", Object.keys(controller));
      console.groupEnd();

      (window as any).GvsTemplateEngineService.compile({
        root: contentEl,
        controller,
      });
    } else {
      console.warn("[GVS][MenuService] GvsTemplateEngineService NOT FOUND");
    }

    /* ======================================================
     * 7️⃣ DOM QUIESCENCE CHECKPOINT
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
         * 8️⃣ BINDER DOM STABLE
         * ====================================================== */

        binder.onDomStable({
          phase: "dom_stable",
          root,
          controller,
        });

        /* ======================================================
         * 9️⃣ CONTROLLER DOM STABLE (OPTIONAL)
         * ====================================================== */

        if (typeof controller.onDomStable === "function") {
          controller.onDomStable();
        }
      } catch (err) {
        console.warn("[MenuService] DOM did not stabilize in time", err);
      }
    }

    /* ======================================================
     * 🔟 COMMIT ACTIVE CONTROLLER
     * ====================================================== */

    this.activeController = controller;
  }
```

```ts
// src/CdShell/sys/cd-guig/services/gvs-template-engine.service.ts

import {
  GvsDirectiveInstance,
  GvsElementFactoryContext,
  GvsTemplateContext,
} from "../models/gvs.model";
import { GvsDirectiveRegistryService } from "./gvs-directive-registry.service";
import { GvsPipelineService } from "./gvs-pipeline.service";

export class GvsTemplateEngineService {
  static compile(ctx: GvsTemplateContext): GvsDirectiveInstance[] {
    console.log("GvsTemplateEngineService.compile called");
    console.log("[GVS][TemplateEngine] Template Context:", ctx);
    const instances: GvsDirectiveInstance[] = [];

    for (const stage of GvsDirectiveRegistryService.getStagesInOrder()) {
      const defs = GvsDirectiveRegistryService.getDefsByStage(stage);

      for (const def of defs) {
        const nodes = ctx.root.querySelectorAll(def.selector);

        nodes.forEach((anchor) => {
          instances.push({
            def,
            anchor,
          });
        });
      }
    }

    return instances;
  }
}
```

Some existing interface references

```ts
export interface GvsTemplateContext {
  root: HTMLElement;
  controller: unknown;

  /** Runtime registry populated during compilation */
  runtimes?: GvsRuntimeRegistry;
}

export interface GvsDirectiveInstance {
  readonly def: GvsDirectiveDef;
  readonly anchor: Node;

  /** Conditional participation metadata */
  readonly conditional?: GvsConditionalParticipation;
}

export interface GvsDirectiveHandler {
  selector: string;
  expand(el: HTMLElement, scope: GvsScope, controller: any): void;
}

export interface GvsDirectiveDef {
  /** Logical name used internally & for diagnostics */
  readonly name: string;

  /** CSS selector used during DOM scanning */
  readonly selector: string;

  /** Semantic category (loop, conditional, etc.) */
  readonly kind: GvsDirectiveKind;

  /** Compilation phase in which this directive participates */
  readonly stage: GvsCompileStage;
}

export interface GvsDirective {
  readonly def: GvsDirectiveDef;

  compile(ctx: GvsTemplateContext, runtime: GvsRuntimeContext): void;
}

export interface GvsDirectiveInstance {
  readonly def: GvsDirectiveDef;
  readonly anchor: Node;

  /** Conditional participation metadata */
  readonly conditional?: GvsConditionalParticipation;
}

export interface GvsDirectiveHandler {
  selector: string;
  expand(el: HTMLElement, scope: GvsScope, controller: any): void;
}

export interface GvsDirectiveDef {
  /** Logical name used internally & for diagnostics */
  readonly name: string;

  /** CSS selector used during DOM scanning */
  readonly selector: string;

  /** Semantic category (loop, conditional, etc.) */
  readonly kind: GvsDirectiveKind;

  /** Compilation phase in which this directive participates */
  readonly stage: GvsCompileStage;
}
```

```ts
// // src/CdShell/sys/cd-guig/services/gvs-directive-registry.service.ts

import {
  GvsCompileStage,
  GvsDirective,
  GvsDirectiveDef,
} from "../models/gvs.model";
export class GvsDirectiveRegistryService {
  private static directives = new Map<string, GvsDirective>();
  private static defs: GvsDirectiveDef[] = [];

  static register(directive: GvsDirective, options: { order: number }) {
    const { def } = directive;

    if (this.directives.has(def.name)) {
      throw new Error(`[GVS] Directive already registered: ${def.name}`);
    }

    this.directives.set(def.name, directive);
    this.defs.push(def);
  }

  static getDefsByStage(stage: GvsCompileStage): GvsDirectiveDef[] {
    return this.defs.filter((d) => d.stage === stage);
  }

  static resolve(def: GvsDirectiveDef): GvsDirective {
    const impl = this.directives.get(def.name);
    if (!impl) {
      throw new Error(`[GVS] No implementation for directive: ${def.name}`);
    }
    return impl;
  }

  static getStagesInOrder(): GvsCompileStage[] {
    return [
      GvsCompileStage.STRUCTURE,
      GvsCompileStage.BINDING,
      GvsCompileStage.INTERPOLATION,
    ];
  }
}
```

Configuration for gvs compilation strategy

```json
"gvp": {
    "gvs": {
      "availableStrategies": [
        {
          "name": "template",
          "ready": false,
          "priority": 10,
          "directiveScope": {
            "conditional": "Global",
            "loop": "Global"
          }
        },
        {
          "name": "inline-js",
          "ready": true,
          "priority": 1,
          "directiveScope": {
            "conditional": "GvsDirectiveKind"
          }
        }
      ]
    }
  }
```

//////////////////////////////////////////////////
You can proceed to sketch the GvsPipelineService implementation that uses the IGvsShellConfig to choose between strategies?
Below is earlier attampt. You can use what works for you and discard irrelevant codes.
Important parts:

1. All configurations are cached and managed by SysCacheService.
   The initialization here is correct and should be maintained.
2. The term fulcrum was ealier used to mean it is the GvsPipelineService that manages the choice of strategy and as such acts as a fulcrum.
3. The term reconcile (as a distinction from compile) where the 'inline-js' reconciles the rendering based choice is picked by user or process for conditional directives.
4. The term 'element' was used to represent logical representation of fragments that need to be reconciled for rendering. Much like `<template>` in Angular. But in this case it is a logical element.

```ts
export class GvsPipelineService {
  private readonly factories: GvsElementFactory[] = [];

  private svConfig = new ConfigService();
  private svSysCache = SysCacheService.getInstance(this.svConfig);

  private gvsConfig: IGvsShellConfig = { availableStrategies: [] };

  // constructor(private readonly runtime: GvsRuntimeContext) {}
  constructor(
    private logger = console,
    private readonly runtime: GvsRuntimeContext,
  ) {
    if (!this.svSysCache.hasGvsConfig()) {
      this.logger.info("[GVS][Pipeline] Running without GVS config");
    }

    this.svSysCache.subscribe("gvsConfig", (value: IGvsShellConfig, meta) => {
      this.gvsConfig = value;
      this.logger.info("[GVS][Pipeline] GVS config updated", {
        source: meta.source,
        version: meta.version,
        strategies: value.availableStrategies?.map((s) => s.name),
      });
    });
  }

  /* ------------------------------------------------------------------ */
  /* Runtime registration                                               */
  /* ------------------------------------------------------------------ */

  registerFactory(factory: GvsElementFactory): void {
    this.factories.push(factory);

    console.debug(
      "[GVS][Pipeline] Factory registered:",
      factory.constructor.name,
    );
  }

  /* ------------------------------------------------------------------ */
  /* Entry point (GVP → GVS)                                             */
  /* ------------------------------------------------------------------ */

  run(args: {
    directive: GvsDirectiveInstance;
    compileCtx: GvsCompileContextImpl;
    runtimeCtx: GvsRuntimeContext;
    anchor: Element;
  }) {
    const directiveKind = args.directive.def.kind;

    const strategy = this.resolveStrategy({ directiveKind });

    args.compileCtx.setStrategy(strategy);

    for (const factory of this.factories) {
      if (!factory.supports(ctx)) continue;

      const el = factory.create(ctx);
      ctx.compileCtx.registerElement(el);
      return;
    }

    this.logger.warn(
      "[GVS][Pipeline] No factory supports directive:",
      ctx.directive,
    );
  }

  /**
   * 🔐 NEW PHASE — called once per compile()
   */
  finalizeConditionals(compileCtx: GvsCompileContextImpl): void {
    const descriptors = compileCtx.finalizeConditionals();

    for (const descriptor of descriptors) {
      const firstBranch = descriptor.branches[0];
      const firstElement = firstBranch?.elements[0];

      if (!firstElement) {
        this.logger.warn(
          "[GVS][Pipeline] Conditional group has no elements:",
          descriptor.id,
        );
        continue;
      }

      const anchor = firstElement.anchor;

      new GvsConditionalRuntimeImpl(
        descriptor,
        anchor,
        this.runtime.runtimes, // ✅ registry provided
      );
    }

    this.logger.log(
      `[GVS][Pipeline] Finalized ${descriptors.length} conditional group(s)`,
    );
  }

  /* ------------------------------------------------------------------ */
  /* Fulcrum detection                                                   */
  /* ------------------------------------------------------------------ */

  private shouldUseInlineJs(config: GvsRuntimeConfig): boolean {
    return config.useInlineJs === true;
  }

  private logFulcrum(config: GvsRuntimeConfig): void {
    console.groupCollapsed("[GVS][Fulcrum] Runtime configuration detected");

    console.info("useInlineJs:", config.useInlineJs === true);
    console.info("useTemplate:", config.useTemplate === true);

    console.debug("Full config:", config);

    console.groupEnd();
  }

  /* ------------------------------------------------------------------ */
  /* Compile path (static / template)                                    */
  /* ------------------------------------------------------------------ */

  private compile(ctx: GvsElementFactoryContext): void {
    console.info("[GVS][Pipeline] Routing to COMPILE (template/static)");

    const element = this.createElement(ctx);

    if (!element) {
      console.warn("[GVS][Pipeline] No element created during compile");
      return;
    }

    // Static path = mount once
    element.mount(ctx.runtimeCtx);
  }

  /* ------------------------------------------------------------------ */
  /* Reconcile path (inline JS / dynamic)                                */
  /* ------------------------------------------------------------------ */

  private reconcile(ctx: GvsElementFactoryContext): void {
    console.info("[GVS][Pipeline] Routing to RECONCILE (inline JS)");

    // Elements may still be created (anchors, placeholders, etc.)
    const element = this.createElement(ctx);

    if (element) {
      element.mount(ctx.runtimeCtx);
    }

    // 🔑 Reconciliation is registry-driven, not element-driven
    console.info(
      "[GVS][Pipeline] Triggering runtime reconciliation via registry",
    );

    ctx.runtimeCtx.runtimes.reconcileAll(ctx.runtimeCtx);
  }

  /* ------------------------------------------------------------------ */
  /* Element resolution                                                  */
  /* ------------------------------------------------------------------ */

  private createElement(ctx: GvsElementFactoryContext): GvsElement | null {
    const factory = this.factories.find((f) => f.supports(ctx));

    if (!factory) {
      console.error(
        "[GVS][Pipeline] No factory supports directive:",
        ctx.directive,
      );
      return null;
    }

    console.debug("[GVS][Pipeline] Using factory:", factory.constructor.name);

    return factory.create(ctx);
  }

  resolveStrategy(options?: {
    directiveKind?: GvsDirectiveKind;
  }): GvsConfigStrategy {
    console.debug(
      "[GVS][Pipeline][resolveStrategy] directiveKind:",
      options?.directiveKind,
    );

    if (!this.gvsConfig?.availableStrategies?.length) {
      console.warn(
        "[GVS][Pipeline][resolveStrategy] No available strategies in GVS config, falling back to 'template'",
      );
      return this.getTemplateFallback();
    }

    console.debug(
      "[GVS][Pipeline][resolveStrategy] Available strategies:",
      this.gvsConfig.availableStrategies,
    );

    const strategies = this.gvsConfig.availableStrategies
      .filter((s) => s.ready)
      .filter((s) => {
        if (!options?.directiveKind) {
          return Object.values(s.directiveScope).includes(
            OperationScope.Global,
          );
        }

        return s.directiveScope[options.directiveKind] !== undefined;
      })
      .sort((a, b) => b.priority - a.priority);

    console.debug(
      "[GVS][Pipeline][resolveStrategy] Resolved strategies:",
      strategies,
    );
    return strategies[0] ?? this.getTemplateFallback();
  }

  private getTemplateFallback(): GvsConfigStrategy {
    const templateStrategy = this.gvsConfig.availableStrategies.find(
      (s) => s.name === "template",
    );

    if (!templateStrategy) {
      throw new Error(
        "[GVS][Pipeline] No 'template' strategy available in GVS config",
      );
    }

    return templateStrategy;
  }
}
```

/////////////////////////////////////////////////
The following mermaid diagram has and error:
The created participant undefined does not have an associated creating message after its declaration. Please check the sequence diagram.
Give me the correct version.

```mermaid
sequenceDiagram
    autonumber
    participant Menu as MenuService
    participant Engine as GvsTemplateEngineService
    participant Pipeline as GvsPipelineService
    participant Cache as SysCacheService
    participant Factory as GvsElementFactory
    participant Registry as GvsRuntimeRegistry

    Note over Menu, Registry: Phase 1: Strategic Compilation
    Menu->>Engine: compile({ root, controller })
    Engine->>Pipeline: run(directive, ctx)

    Pipeline->>Cache: getGvsConfig()
    Cache-->>Pipeline: IGvsShellConfig (inline-js priority)

    Note over Pipeline: Fulcrum Logic: Strategy = RECONCILE (inline-js)

    Pipeline->>Factory: create(directive, ctx)
    create Participant InlineEl as GvsInlineJsElement (OOP)
    Factory-->>Pipeline: materializedElement (InlineEl)

    Pipeline->>Registry: register(materializedElement)

    Note over Menu, Registry: Phase 2: Runtime Reconciliation
    Note right of Registry: Triggered by state change or DOM stable
    Registry->>InlineEl: evaluate(controller)
    InlineEl-->>Registry: true/false

    alt is True
        Registry->>InlineEl: mount()
    else is False
        Registry->>InlineEl: unmount()
    end

```

////////////////////////////////////////
Below is the existing GvsRuntimeRegistry model and implementation class GvsRuntimeRegistryImpl.
You are not bound by it.
But you are free to make use of what already exists.

```ts
export interface GvsRuntimeRegistry {
  /** Conditional runtimes */
  conditionals: Set<GvsConditionalRuntime>;

  /** (future) Loop runtimes */
  // loops: Set<GvsLoopRuntime>;

  /** (future) Switch runtimes */
  // switches: Set<GvsSwitchRuntime>;

  /** Reconcile all runtimes */
  reconcileAll(ctx: GvsRuntimeContext): void;

  /** Dispose all runtimes */
  disposeAll(): void;
}
```

```ts
// src/CdShell/sys/cd-guig/runtime/gvs-runtime-registry.ts

import {
  GvsConditionalRuntime,
  GvsRuntimeContext,
  GvsRuntimeRegistry,
} from "../models/gvs.model";

export class GvsRuntimeRegistryImpl implements GvsRuntimeRegistry {
  readonly conditionals = new Set<GvsConditionalRuntime>();

  // reconcileAll(ctx: GvsRuntimeContext): void {
  //   for (const runtime of this.conditionals) {
  //     runtime.reconcile(ctx);
  //   }
  // }

  reconcileAll(ctx: GvsRuntimeContext): void {
    console.groupCollapsed(
      "%c[GVS][RuntimeRegistry] reconcileAll",
      "color:#009688;font-weight:bold",
    );

    console.log("Conditionals count:", this.conditionals.size);
    console.log("State snapshot:", ctx.state);
    console.log("Config:", ctx.config);

    for (const runtime of this.conditionals) {
      runtime.reconcile(ctx);
    }

    console.groupEnd();
  }

  disposeAll(): void {
    for (const runtime of this.conditionals) {
      runtime.dispose();
    }
    this.conditionals.clear();
  }
}
```

/////////////////////////////////////////
We have an error:
Class 'GvsRuntimeRegistryImpl' incorrectly implements interface 'GvsRuntimeRegistry'.
Property 'conditionals' is missing in type 'GvsRuntimeRegistryImpl' but required in type 'GvsRuntimeRegistry'.ts(2420)

Reference:

```ts
export interface GvsRuntimeRegistry {
  /** Conditional runtimes */
  conditionals: Set<GvsConditionalRuntime>;

  /** (future) Loop runtimes */
  // loops: Set<GvsLoopRuntime>;

  /** (future) Switch runtimes */
  // switches: Set<GvsSwitchRuntime>;

  /** Reconcile all runtimes */
  reconcileAll(ctx: GvsRuntimeContext): void;

  /** Dispose all runtimes */
  disposeAll(): void;
}
```

/////////////////////////////////////////
In the line:
const isMatch = !matched && el.evaluate(ctx.controller);
...there is an error: Property 'controller' does not exist on type 'GvsRuntimeContext'
Note that 'controller' property is available in GvsTemplateContext.
It is worth mentioning that the data fed to GvsTemplateEngineService.compile() from the menu is of type GvsTemplateContext and has the controller data.

But I leave it up to you to engineer how you fix the issue mentioned above.

Following are some references.

```ts
reconcileAll(ctx: GvsRuntimeContext): void {
    console.groupCollapsed(
      "%c[GVS][RuntimeRegistry] reconcileAll",
      "color:#009688;font-weight:bold"
    );

    this.groups.forEach((elements, groupId) => {
      let matched = false;

      for (const el of elements) {
        // Evaluate against controller state (ctx.controller)
        // First true branch in the group wins
        const isMatch = !matched && el.evaluate(ctx.controller);

        if (isMatch) {
          el.mount();
          matched = true;
        } else {
          el.unmount();
        }
      }
    });

    console.groupEnd();
  }
```

```ts
export interface GvsTemplateContext {
  root: HTMLElement;
  controller: unknown;

  /** Runtime registry populated during compilation */
  runtimes?: GvsRuntimeRegistry;
}

export interface GvsRuntimeContext {
  blocks: Map<string, GvsBlockRef>;
  switches: WeakMap<HTMLElement, GvsSwitchGroup>;

  /** Runtime configuration flags */
  config: GvsRuntimeConfig;

  /** Application state / data scope */
  state: Record<string, unknown>;

  /** Runtime registry */
  runtimes: GvsRuntimeRegistry;

  /** Dependency injection or services */
  services?: Record<string, unknown>;
}

export interface GvsRuntimeConfig {
  /** Enable inline JS rendering strategy */
  useInlineJs?: boolean;

  /** Enable template-based rendering strategy */
  useTemplate?: boolean;

  /** Reserved for experimental strategies */
  [key: string]: unknown;
}

export interface GvsRuntimeRegistry {
  /** Conditional runtimes */
  conditionals: Set<GvsConditionalRuntime>;

  /** (future) Loop runtimes */
  // loops: Set<GvsLoopRuntime>;

  /** (future) Switch runtimes */
  // switches: Set<GvsSwitchRuntime>;

  /** Reconcile all runtimes */
  reconcileAll(ctx: GvsRuntimeContext): void;

  /** Dispose all runtimes */
  disposeAll(): void;
}
```

```ts
export class GvsTemplateEngineService {
  static compile(ctx: GvsTemplateContext): GvsDirectiveInstance[] {
    console.log("GvsTemplateEngineService.compile called");
    console.log("[GVS][TemplateEngine] Template Context:", ctx);
    const instances: GvsDirectiveInstance[] = [];

    for (const stage of GvsDirectiveRegistryService.getStagesInOrder()) {
      const defs = GvsDirectiveRegistryService.getDefsByStage(stage);

      for (const def of defs) {
        const nodes = ctx.root.querySelectorAll(def.selector);

        nodes.forEach((anchor) => {
          instances.push({
            def,
            anchor,
          });
        });
      }
    }

    return instances;
  }
}
```

//////////////////////////////////

Below is existing interface for GvsElementFactory and implementation for GvsInlineJsElementFactory.
Feel free to make any modifiction to suit the design you are working on.

```ts
export interface GvsElementFactory {
  /** Can this factory handle the directive + context? */
  supports(ctx: GvsElementFactoryContext): boolean;

  /** Create the concrete element */
  create(ctx: GvsElementFactoryContext): GvsElement;
}
```

```ts
import {
  GvsElement,
  GvsElementFactory,
  GvsElementFactoryContext,
} from "../models/gvs.model";
import { GvsInlineJsElement } from "./gvs-inline-js-element.service";

export class GvsInlineJsElementFactory implements GvsElementFactory {
  supports(ctx: GvsElementFactoryContext): boolean {
    console.debug(
      "[GVS][InlineJsElementFactory] Checking support for directive:",
      ctx.directive,
    );
    console.debug(
      "[GVS][InlineJsElementFactory] Current compile strategy:",
      ctx.compileCtx.strategy,
    );
    return (
      ctx.directive.def.kind === "conditional" &&
      ctx.compileCtx.strategy?.name === "inline-js"
    );
  }

  create(ctx: GvsElementFactoryContext): GvsElement {
    return new GvsInlineJsElement(ctx);
  }
}
```

As you look into this, I can share that in the earlier attempt, which I abandonded to start this, we considered

1. having multiple sets in the same page that cannot route to another or interfere with others.
   This was done through registered groupings.
2. a situation where there in a given page there can be multiple directives that can resolve to shared element rendering.
   The idea is for the whole process not to be oversimplified until it looses logical operation.
   But should remain light footprint.

///////////////////////////////////////

So far so good. You can check this out.
In the class GvsPipelineService, we have:

In the method processConditionalGroup() on the line:
materializedEl.mount();
... there is an error with message:
Expected 1 arguments, but got 0.ts(2554)
gvs.model.ts(430, 9): An argument for 'ctx' was not provided.
(method) GvsElement.mount(ctx: GvsRuntimeContext): void

Similar issue is appearing in the method resolveStrategy() in the line:
if (el) el.mount();

Reference:

```ts
export interface GvsRuntimeContext {
  blocks: Map<string, GvsBlockRef>;
  switches: WeakMap<HTMLElement, GvsSwitchGroup>;

  /** Runtime configuration flags */
  config: GvsRuntimeConfig;

  /** Application state / data scope */
  state: Record<string, unknown>;

  /** Runtime registry */
  runtimes: GvsRuntimeRegistry;

  /** Dependency injection or services */
  services?: Record<string, unknown>;
}
```

///////////////////////////////////////

In your proposal you have indicated the following:

```ts
// Inside MenuService.loadResource()
if ((window as any).GvsTemplateEngineService) {
  // 1. Compile turns HTML into Logical Elements
  (window as any).GvsTemplateEngineService.compile(ctx);

  // 2. The registry is now full of InlineJsElements.
  // To update the view later without a full reload:
  // (window as any).GvsTemplateEngineService.reconcile(ctx);
}
```

You can also review the target test page.
Note that the method updateCodeVisibility() is also used to update the view.
This is also just to let you be aware of the sample test page.
But I also must add, the developer code page should not be aware of the mechanics behind gvs.
All there need to be is patterns of instructions on how to manipulate the html.

```js
// src/cd-guig/views/gvs-doc-if-else.controller.js

import { CdDirectiveBinderService } from "../../cd-guig/services/cd-directive-binder.service";

export const ctlGvsDocIfElse = {
  /* ==========================================================
   * INTERNAL STATE
   * ========================================================== */

  binder: null,
  showCode: false,

  /**
   * Demo state
   * NOTE:
   * This is intentionally simple and explicit.
   * Event directives (click, change, etc.) are NOT active yet.
   */
  mode: "dev", // dev | prod | unknown

  /* ==========================================================
   * LIFECYCLE
   * ========================================================== */

  async __init() {
    this.binder = new CdDirectiveBinderService(
      undefined, // no form model
      "#gvsDocIfElseForm",
      this,
    );
  },

  async __activate() {
    await this.binder?.bindToDom?.();
    this.updateCodeVisibility();
  },

  __deactivate() {
    this.binder?.unbindAllDomEvents?.();
  },

  /* ==========================================================
   * DEMO ACTIONS (SIMULATED)
   * ========================================================== */

  /**
   * IMPORTANT:
   * This method simulates interaction by:
   * 1. Mutating controller state
   * 2. Re-running the GVS compilation pipeline
   *
   * This is TEMPORARY and exists only to demonstrate
   * structural directives until event directives land.
   */
  setMode(mode) {
    console.log("[ctlGvsDocIfElse.setMode()] start");
    this.mode = mode;
    console.log("[ctlGvsDocIfElse.setMode()] mode =", mode);

    // ⚠️ Demo-only recompile
    const root = document.getElementById("cd-main-content");
    if (root && window.GvsTemplateEngineService) {
      window.GvsTemplateEngineService.compile({
        root,
        controller: this,
      });
    }
  },

  toggleCode() {
    console.log("Toggling code view");
    this.showCode = !this.showCode;
    console.log("showCode =", this.showCode);
    this.updateCodeVisibility();
  },

  updateCodeVisibility() {
    console.log("[ctlGvsDocIfElse.updateCodeVisibility()] start");
    console.log("showCode =", this.showCode);
    const el = document.getElementById("gvsDocIfElseCode");
    if (!el) {
      console.warn("[ctlGvsDocIfElse] Code element not found");
      return;
    }
    if (el) el.style.display = this.showCode ? "block" : "none";
  },

  copyCode() {
    navigator.clipboard.writeText(this.getCode());
  },

  /* ==========================================================
   * DEMO SOURCE (FOR DOCUMENTATION)
   * ========================================================== */

  getCode() {
    return `
            <div *gvsIf="mode === 'dev'" class="cd-alert cd-alert-info">
              Development mode: all log levels enabled.
            </div>

            <div *gvsElseIf="mode === 'prod'" class="cd-alert cd-alert-warning">
              Production mode: warnings and errors only.
            </div>

            <div *gvsDefault class="cd-alert cd-alert-muted">
              Unknown mode selected.
            </div>
            `.trim();
  },

  escapeHtml(str) {
    return str
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;");
  },

  /* ==========================================================
   * TEMPLATE
   * ========================================================== */

  __template() {
    return `
          <form id="gvsDocIfElseForm" class="cd-form">

            <div class="cd-panel">

              <div class="cd-panel-header">
                <h3>Conditional Rendering</h3>
                <p class="text-muted">
                  Demonstrates <code>*gvsIf</code>, <code>*gvsElseIf</code>,
                  and <code>*gvsDefault</code> structural directives.
                </p>
              </div>

              <div class="cd-panel-body">

                <!-- Demo Notice -->
                <div class="cd-alert cd-alert-warning mb-3">
                  <strong>Note:</strong> Event directives are not active yet.
                  Buttons below simulate interaction by re-running the GVS pipeline.
                </div>

                <!-- Mode Controls -->
                <div class="cd-action-bar mb-3">
                  <button cdButton type="button" (click)="setMode('dev')">
                    Dev
                  </button>
                  <button cdButton type="button" (click)="setMode('prod')">
                    Prod
                  </button>
                  <button cdButton type="button" (click)="setMode('unknown')">
                    Unknown
                  </button>
                </div>

                <!-- Live Preview -->
                <div class="cd-section-box">

                  <div *gvsIf="mode === 'dev'" class="cd-alert cd-alert-info">
                    Development mode: all log levels enabled.
                  </div>

                  <div *gvsElseIf="mode === 'prod'" class="cd-alert cd-alert-warning">
                    Production mode: warnings and errors only.
                  </div>

                  <div *gvsDefault class="cd-alert cd-alert-muted">
                    Unknown mode selected.
                  </div>

                </div>

                <!-- Actions -->
                <div class="cd-action-bar mt-3">
                  <button cdButton id="btnToggleCode" type="button" (click)="toggleCode()">
                    Show / Hide Code
                  </button>

                  <button cdButton type="button" (click)="copyCode()">
                    Copy Code
                  </button>
                </div>

                <!-- Code View -->
                <pre
                  id="gvsDocIfElseCode"
                  class="cd-code-block mt-3"
                  style="display:none"
                >
          <code class="language-html">${this.escapeHtml(this.getCode())}</code>
                </pre>

              </div>
            </div>

          </form>
`;
  },
};
```

////////////////////////////////////////////////

There is an minor issue in the GvsService arising from the changes we have made.
It is also an opportunity for you to see how main bootstrap works and how GvsService is wired to it for gvs initialization.
Issues:

1. In GvsService.init(), in the line:
   this.pipeline = new GvsPipelineService(console, runtimeCtx);
   I am noticing that both inputs are not correct as per the new GvsPipelineService.
   Reported error:
   Argument of type 'Console' is not assignable to parameter of type 'GvsRuntimeRegistryImpl'.
   Type 'Console' is missing the following properties from type 'GvsRuntimeRegistryImpl': groups, conditionals, register, reconcileAll, disposeAllts(2345)
   namespace console
   var console: Console
   The console module provides a simple debugging console that is similar to the JavaScript console mechanism provided by web browsers.

The module exports two specific components:

A Console class with methods such as console.log(), console.error() and console.warn() that can be used to write to any Node.js stream.
A global console instance configured to write to process.stdout and process.stderr. The global console can be used without importing the node:console module.
Warning: The global console object's methods are neither consistently synchronous like the browser APIs they resemble, nor are they consistently

2. In GvsService.compile(), now requires additioinal input. Note that the directives are also being registered in the same class.
   Reported error:
   Expected 2 arguments, but got 1.ts(2554)
   gvs-pipeline.service.ts(372, 49): An argument for 'ctx' was not provided.
   (method) GvsPipelineService.run(instances: GvsDirectiveInstance[], ctx: GvsTemplateContext): void

```ts
// src/CdShell/sys/cd-guig/services/gvs.service.ts

import {
  GvsAttrOptions,
  GvsCompileContext,
  GvsCompileStrategy,
  GvsDirectiveKind,
  GvsRuntimeContext,
  GvsTemplateContext,
} from "../models/gvs.model";

import { GvsTemplateCompilerService } from "./gvs-template-compiler.service";
import { GvsDirectiveRegistryService } from "./gvs-directive-registry.service";
import { GvsPipelineService } from "./gvs-pipeline.service";
import { GvsCompileContextService } from "./gvs-compile-context.service";

import { GvsRuntimeRegistryImpl } from "./gvs-runtime-registry-impl.service";

// Factories
import { GvsInlineJsElementFactory } from "./gvs-inline-js-element-factory.service";

// Directives
import { GvsForDirectiveService } from "./gvs-for-directive.service";
import { GvsIfDirectiveService } from "./gvs-if-directive.service";
import { GvsBlockDirectiveService } from "./gvs-block-directive.service";
import { GvsElseIfDirectiveService } from "./gvs-else-if-directive.service";
import { GvsDefaultDirectiveService } from "./gvs-default-directive.service";
import { GvsSwitchDirectiveService } from "./gvs-switch-directive.service";
import { GvsCaseDirectiveService } from "./gvs-case-directive.service";
import { GvsFragmentDirectiveService } from "./gvs-fragment-directive.service";
import { GvsSlotDirectiveService } from "./gvs-slot-directive.service";
import { GvsOnDirectiveService } from "./gvs-on-directive.service";
import { GvsTemplateEngineService } from "./gvs-template-engine.service";

export class GvsService {
  private static initialized = false;

  /** 🔒 Singletons owned by GVS */
  private static runtimeRegistry: GvsRuntimeRegistryImpl;
  private static pipeline: GvsPipelineService;

  /* ======================================================
   * SYSTEM INIT (ONCE PER APP)
   * ====================================================== */
  static init(): void {
    if (this.initialized) {
      console.debug("[GVS] init() skipped (already initialized)");
      return;
    }

    console.groupCollapsed("%c[GVS] init", "color:#3F51B5;font-weight:bold");

    /* --------------------------------------------------
     * 1️⃣ Register directives (deterministic order)
     * -------------------------------------------------- */
    GvsDirectiveRegistryService.register(new GvsBlockDirectiveService(), {
      order: 0,
    });
    GvsDirectiveRegistryService.register(new GvsIfDirectiveService(), {
      order: 10,
    });
    GvsDirectiveRegistryService.register(new GvsOnDirectiveService(), {
      order: 10,
    });
    GvsDirectiveRegistryService.register(new GvsElseIfDirectiveService(), {
      order: 20,
    });
    GvsDirectiveRegistryService.register(new GvsDefaultDirectiveService(), {
      order: 30,
    });
    GvsDirectiveRegistryService.register(new GvsForDirectiveService(), {
      order: 40,
    });
    GvsDirectiveRegistryService.register(new GvsSwitchDirectiveService(), {
      order: 50,
    });
    GvsDirectiveRegistryService.register(new GvsCaseDirectiveService(), {
      order: 60,
    });
    GvsDirectiveRegistryService.register(new GvsFragmentDirectiveService(), {
      order: 70,
    });
    GvsDirectiveRegistryService.register(new GvsSlotDirectiveService(), {
      order: 80,
    });

    console.log("[GVS] Directive registry ready");

    /* --------------------------------------------------
     * 2️⃣ Create runtime registry (GLOBAL)
     * -------------------------------------------------- */
    this.runtimeRegistry = new GvsRuntimeRegistryImpl();
    console.log("[GVS] Runtime registry created");

    /* --------------------------------------------------
     * 3️⃣ Create base runtime context (GLOBAL)
     * -------------------------------------------------- */
    const runtimeCtx: GvsRuntimeContext = {
      state: {},
      config: {},
      blocks: new Map(),
      switches: new WeakMap(),
      runtimes: this.runtimeRegistry,
    };

    /* --------------------------------------------------
     * 4️⃣ Create pipeline (GLOBAL)
     * -------------------------------------------------- */
    this.pipeline = new GvsPipelineService(console, runtimeCtx);

    /* --------------------------------------------------
     * 5️⃣ Register element factories (ONCE)
     * -------------------------------------------------- */
    this.pipeline.registerFactory(new GvsInlineJsElementFactory());
    console.log("[GVS] Element factories registered");

    /* --------------------------------------------------
     * 6️⃣ Expose public API (Corpdesk convention)
     * -------------------------------------------------- */
    (window as any).GvsService = this;
    (window as any).GvsTemplateEngineService = this;

    console.log("[GVS] Global APIs exposed");

    console.groupEnd();
    this.initialized = true;
  }

  /* ======================================================
   * TEMPLATE COMPILE (PER VIEW)
   * ====================================================== */
  static compile(ctx: GvsTemplateContext): void {
    console.log("GvsService.compile called");
    console.log("[GVS][Service] Template Context:", ctx);
    if (!this.initialized) this.init();

    console.groupCollapsed("%c[GVS] compile", "color:#9C27B0;font-weight:bold");

    /* --------------------------------------------------
     * 1️⃣ Expand + compile directives
     * -------------------------------------------------- */
    GvsTemplateCompilerService.expand(ctx);
    const instances = GvsTemplateEngineService.compile(ctx);

    /* --------------------------------------------------
     * 2️⃣ Overlay runtime state (PER VIEW)
     * -------------------------------------------------- */
    const runtimeCtx = this.pipeline["runtime"] as GvsRuntimeContext;
    runtimeCtx.state = ctx.controller as Record<string, unknown>;

    /* --------------------------------------------------
     * 3️⃣ Create compile context
     * -------------------------------------------------- */
    console.log(
      "[GVS][Service] Just before strategy resolution...Can we determine directiveKind?",
    );
    console.log("[GVS][Service] runtimeCtx:", runtimeCtx);
    // const strategy = this.pipeline.resolveStrategy();
    // const compileCtx = GvsCompileContextService.create({
    //   strategy: strategy as unknown as GvsCompileStrategy,
    // });
    const compileCtx = GvsCompileContextService.create();

    /* --------------------------------------------------
     * 4️⃣ Run pipeline
     * -------------------------------------------------- */
    for (const instance of instances) {
      this.pipeline.run({
        directive: instance,
        compileCtx,
        runtimeCtx,
        anchor: instance.anchor,
      });
    }

    console.groupEnd();
  }

  /* ======================================================
   * ATTR HELPER
   * ====================================================== */
  static gvsAttr(name: string, options: GvsAttrOptions = {}): string {
    if (options.event) return `[${name}]`;

    if (options.structural) {
      return `[\\*${name.toLowerCase()}], [\\*${name}]`;
    }

    if (options.binding) return `[${name}]`;

    return `[${name}]`;
  }
}
```

The Bootstrap: Main.run()
Location: src/main.ts

```ts
async run() {
    //---------------------------------------
    // SPLASH: Show immediately
    //---------------------------------------
    this.svUiSystemLoader = UiSystemLoaderService.getInstance(this.svSysCache);
    await this.svUiSystemLoader.showSplash(this.svConfig);

    this.logger.setLevel("debug");
    this.logger.debug("starting bootstrapShell()");
    diag_css("Main.run() started");

    //---------------------------------------
    // STEP 0: Load base shell config (LEGACY)
    //---------------------------------------
    const baseShellConfig: IUserShellConfig =
      await this.svConfig.loadShellConfig();

    if (baseShellConfig.logLevel) {
      this.logger.setLevel(baseShellConfig.logLevel);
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
    const fx = await this.svUser.loginAnonUser(
      baseShellConfig.envConfig.clientContext.consumerToken,
    );

    this.logger.debug("[Main.run] fx:", fx);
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

    this.logger.debug("[Main] ShellAssetLoaderService wired");

    //---------------------------------------
    // STEP 1.5: Discover & register UI adapters (CRITICAL)
    //---------------------------------------
    this.logger.debug("[Main] Discovering UI system adapters");

    UiSystemAdapterDiscoveryService.discoverAndRegister();

    const adapters = UiSystemAdapterRegistry.list();
    this.logger.debug("[Main] UI adapters registered", adapters);

    if (!adapters.length) {
      throw new Error(
        "[BOOT] No UI adapters discovered. Check discovery paths.",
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

    this.logger.debug("[Main] Shell config promoted", this.resolvedShellConfig);

    this.svSysCache.applyResolvedShellConfig(this.resolvedShellConfig);

    const shellConfig = this.resolvedShellConfig;

    if (!this.svSysCache.hasConsumerContext()) {
      this.logger.info("[UI] Running in consumer-less mode");
    }

    //---------------------------------------
    // STEP 2.5: Initialize GVS (NEW, CORE)
    //---------------------------------------
    GvsService.init();
    this.logger.debug("[Main] GVS initialized");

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
    this.logger.debug("[Main] app fully bootstrapped");
    this.svUiSystemLoader.appReady = true;
    this.svUiSystemLoader.tryHideSplash();

    diag_css("Main.run() complete");
  }
```

/////////////////////////////////////////////

There are some older codes that could complain based on the new changes or some other reason.
I need to be able to keep them quiet during build to allow me to test.
Most of them will eventually end up as dead code. So the fixes should not be something that makes them work but just to stop them from raising errors to allow compilation.

Below is an example:
InlineJsCompileStrategy.createElement()
Error:
Expected 3 arguments, but got 0.ts(2554)
gvs-inline-js-element.service.ts(114, 5): An argument for 'content' was not provided.
(alias) new GvsInlineJsElement(content: HTMLElement, expression: string, groupId: string): GvsInlineJsElement
import GvsInlineJsElement

```ts
import {
  GvsCompileStrategy,
  GvsConfigStrategy,
  GvsDirectiveDef,
  GvsElement,
  GvsElementFactoryContext,
} from "../models/gvs.model";
import { GvsInlineJsElement } from "./gvs-inline-js-element.service";

export class InlineJsCompileStrategy implements GvsCompileStrategy {
  readonly name = "inline-js";
  readonly ready = true;
  constructor(private readonly config: GvsConfigStrategy) {}

  supportsDirective(def: GvsDirectiveDef): boolean {
    return this.config.directiveScope[def.kind] !== undefined;
  }

  createElement(ctx: GvsElementFactoryContext): GvsElement {
    const { directive } = ctx;

    // Optional safety guard (useful during bring-up)
    // if (!this.supportsDirective(directive)) {
    //   throw new Error(
    //     `[InlineJsCompileStrategy] Unsupported directive: ${directive.kind}`,
    //   );
    // }

    return new GvsInlineJsElement();
  }
}
```

Reference

```ts
// src/CdShell/sys/cd-guig/runtime/gvs-inline-js-element.ts

import { IGvsMaterializedElement } from "../models/gvs.model";

export class GvsInlineJsElement implements IGvsMaterializedElement {
  public readonly id: string;
  public readonly anchor: Node;

  constructor(
    public readonly content: HTMLElement,
    public readonly expression: string | null,
    groupId: string,
  ) {
    this.id = groupId;
    // Create an invisible anchor to mark the spot in the DOM
    this.anchor = document.createComment(
      `gvs-anchor:${this.expression || "default"}`,
    );

    // Initial DOM setup: replace the element with the anchor
    if (this.content.parentNode) {
      this.content.parentNode.replaceChild(this.anchor, this.content);
    }
  }

  /**
   * Evaluates the expression against the provided state (the controller)
   */
  evaluate(state: any): boolean {
    if (this.expression === null) return true; // Default/Else branch

    try {
      // We use 'with(state)' to allow the expression (e.g. "mode === 'dev'")
      // to access controller properties directly without 'this.'
      const resolver = new Function(
        "state",
        `with(state) { return ${this.expression} }`,
      );
      return !!resolver(state);
    } catch (err) {
      console.error(
        `[GVS][InlineJS] Evaluation error for: ${this.expression}`,
        err,
      );
      return false;
    }
  }

  mount(): void {
    if (!this.content.isConnected) {
      this.anchor.parentNode?.insertBefore(
        this.content,
        this.anchor.nextSibling,
      );
    }
  }

  unmount(): void {
    if (this.content.isConnected) {
      this.content.remove();
    }
  }
}
```

/////////////////////////////////////////////

In GvsTemplateEngineService.compile(), we have the following line:

```ts
const instances: GvsDirectiveInstance[] = this.scanDirectives(ctx);
```

But GvsTemplateEngineService.scanDirectives() is just a stub without detail implementation
But is critical in running In GvsTemplateEngineService.compile().

```ts
/**
   * Phase 1: Materialization (One-time)
   */
  static compile(ctx: GvsTemplateContext): GvsDirectiveInstance[] {
    // 1. Initialize Scoped Registry if not present
    if (!ctx.runtimes) {
      ctx.runtimes = new GvsRuntimeRegistryImpl();
    }

    // ... (Directives scanning logic from previous steps) ...
    const instances: GvsDirectiveInstance[] = this.scanDirectives(ctx);

    // 2. Instantiate Pipeline with the Scoped Registry
    const pipeline = new GvsPipelineService(
      ctx.runtimes as GvsRuntimeRegistryImpl,
    );

    // 3. Run Pipeline (Groups siblings, resolves strategies, registers elements)
    pipeline.run(instances, ctx);

    // 4. Initial Sync
    this.reconcile(ctx);

    return instances;
  }

static scanDirectives(
    ctx: GvsTemplateContext,
  ): GvsDirectiveInstance[] {
    // Standard scanning logic using GvsDirectiveRegistryService...
    return [];
  }
```

```ts
export class GvsDirectiveRegistryService {
  private static directives = new Map<string, GvsDirective>();
  private static defs: GvsDirectiveDef[] = [];

  static register(directive: GvsDirective, options: { order: number }) {
    const { def } = directive;

    if (this.directives.has(def.name)) {
      throw new Error(`[GVS] Directive already registered: ${def.name}`);
    }

    this.directives.set(def.name, directive);
    this.defs.push(def);
  }

  static getDefsByStage(stage: GvsCompileStage): GvsDirectiveDef[] {
    return this.defs.filter((d) => d.stage === stage);
  }

  static resolve(def: GvsDirectiveDef): GvsDirective {
    const impl = this.directives.get(def.name);
    if (!impl) {
      throw new Error(`[GVS] No implementation for directive: ${def.name}`);
    }
    return impl;
  }

  static getStagesInOrder(): GvsCompileStage[] {
    return [
      GvsCompileStage.STRUCTURE,
      GvsCompileStage.BINDING,
      GvsCompileStage.INTERPOLATION,
    ];
  }
}
```

Depricated/Old GvsTemplateEngineService.compile() with some hint on how scanDirectives() can be implemented.

```ts
static compile(ctx: GvsTemplateContext): GvsDirectiveInstance[] {
    // 1. Ensure this context has its own isolated registry
    if (!ctx.runtimes) {
      ctx.runtimes = new GvsRuntimeRegistryImpl();
    }

    const instances: GvsDirectiveInstance[] = [];

    // 2. Scan for directives
    for (const stage of GvsDirectiveRegistryService.getStagesInOrder()) {
      const defs = GvsDirectiveRegistryService.getDefsByStage(stage);
      for (const def of defs) {
        const nodes = ctx.root.querySelectorAll(def.selector);
        nodes.forEach(anchor => {
          instances.push({ def, anchor });
        });
      }
    }

    // 3. Hand over to the Pipeline (The Fulcrum)
    // We pass the ctx so the Pipeline knows which registry to use
    const pipeline = new GvsPipelineService(ctx.runtimes as GvsRuntimeRegistryImpl);
    pipeline.run(instances, ctx);

    // 4. Initial Reconciliation (First Draw)
    this.reconcile(ctx);

    return instances;
  }
```

As a result, we are having the following logs when loading the page:

```log
[MenuService] Menu item clicked: 
Object { label: "if-else", itemType: "route", route: "sys/gvs/if-else", template: template(), controller: {…}, moduleId: "gvs-docs", menuId: "menu-item-gvs-docs-if-else" }
index-CG6LenPB.js:31:5894
[ControllerCacheService][getInstance] start... index-CG6LenPB.js:22:6771
[ctlSignIn][__deactivate] 01 index-Cq0lz58y.js:28:436
[ControllerCacheService][getOrInitializeController] start... index-CG6LenPB.js:22:6919
[ControllerCacheService] Creating new instance for: sys/gvs/if-else index-CG6LenPB.js:22:7103
CdDirectiveBinderService::constructor()/start cd-directive-binder.service-C0T5uK84.js:1:2099
[Binder] UI-System set to: bootstrap-538 (via window.CD_ACTIVE_UISYSTEM) cd-directive-binder.service-C0T5uK84.js:1:2305
[ControllerCacheService] Cached instance for sys/gvs/if-else index-CG6LenPB.js:22:7762
[Binder] bindToDom() start cd-directive-binder.service-C0T5uK84.js:1:2940
[Binder] bindToDom() completed cd-directive-binder.service-C0T5uK84.js:1:3342
[ctlGvsDocIfElse.updateCodeVisibility()] start index-iaBvzo4I.js:122:771
showCode = false index-iaBvzo4I.js:122:833
[GVS][MenuService] compile() invoked index-CG6LenPB.js:31:6991
root: 
<main id="cd-main-content">
index-CG6LenPB.js:31:7089
controller: 
Object { binder: {…}, showCode: false, mode: "dev" }
index-CG6LenPB.js:31:7112
controller keys: 
Array(3) [ "binder", "showCode", "mode" ]
index-CG6LenPB.js:31:7141
[GVS] compile index-CG6LenPB.js:54:21053
[GVS][Engine] Reconcile skipped: No registry found. Did you call compile() first? index-CG6LenPB.js:54:20305
[MenuService] Awaiting DOM quiescence… index-CG6LenPB.js:31:7371
[JI] [INFO] [UI-ADAPTER:bootstrap-538] map:concept [Bootstrap538Adapter] mapTabs() undefined index-CG6LenPB.js:37:1940
[MenuService] DOM stabilized index-CG6LenPB.js:31:7481
[Binder] DOM_STABLE received — rebinding deterministically 
Object { controller: "Object", uiSystem: "bootstrap-538" }
cd-directive-binder.service-C0T5uK84.js:1:2653
[Binder] bindToDom() start cd-directive-binder.service-C0T5uK84.js:1:2940
[Binder] bindToDom() completed
```

/////////////////////////////////
We have now made progress...but similar issue encountered.
Could be missing another call to fetch registry data somewhere in the pipeline.
```log
[MenuService] Menu item clicked: 
Object { label: "if-else", itemType: "route", route: "sys/gvs/if-else", template: template(), controller: {…}, moduleId: "gvs-docs", menuId: "menu-item-gvs-docs-if-else" }
index-D5KNLCxZ.js:31:5894
[ControllerCacheService][getInstance] start... index-D5KNLCxZ.js:22:6771
[ctlSignIn][__deactivate] 01 index-Cq0lz58y.js:28:436
[ControllerCacheService][getOrInitializeController] start... index-D5KNLCxZ.js:22:6919
[ControllerCacheService] Creating new instance for: sys/gvs/if-else index-D5KNLCxZ.js:22:7103
CdDirectiveBinderService::constructor()/start cd-directive-binder.service-C0T5uK84.js:1:2099
[Binder] UI-System set to: bootstrap-538 (via window.CD_ACTIVE_UISYSTEM) cd-directive-binder.service-C0T5uK84.js:1:2305
[ControllerCacheService] Cached instance for sys/gvs/if-else index-D5KNLCxZ.js:22:7762
[Binder] bindToDom() start cd-directive-binder.service-C0T5uK84.js:1:2940
[Binder] bindToDom() completed cd-directive-binder.service-C0T5uK84.js:1:3342
[ctlGvsDocIfElse.updateCodeVisibility()] start index-iaBvzo4I.js:122:771
showCode = false index-iaBvzo4I.js:122:833
[GVS][MenuService] compile() invoked index-D5KNLCxZ.js:31:6991
[GVS] compile index-D5KNLCxZ.js:54:21334
[GVS][Scanner] Found 3 directive instances. index-D5KNLCxZ.js:54:20810
[GVS][InlineJsFactory] supports: true 
Object { kind: "conditional", strategy: "inline-js" }
index-D5KNLCxZ.js:54:10862
[GVS][Factory] Materializing Inline-JS Element [Group: grp_1mu3bpl] gvsIf index-D5KNLCxZ.js:54:11257
[GVS][Registry] Registered element in group: grp_1mu3bpl index-D5KNLCxZ.js:54:9794
[GVS][InlineJsFactory] supports: true 
Object { kind: "conditional", strategy: "inline-js" }
index-D5KNLCxZ.js:54:10862
[GVS][Factory] Materializing Inline-JS Element [Group: grp_yt920yv] gvsElseIf index-D5KNLCxZ.js:54:11257
[GVS][Registry] Registered element in group: grp_yt920yv index-D5KNLCxZ.js:54:9794
[GVS][InlineJsFactory] supports: true 
Object { kind: "conditional", strategy: "inline-js" }
index-D5KNLCxZ.js:54:10862
[GVS][Factory] Materializing Inline-JS Element [Group: grp_az85k5c] gvsDefault index-D5KNLCxZ.js:54:11257
[GVS][Registry] Registered element in group: grp_az85k5c index-D5KNLCxZ.js:54:9794
[GVS][Engine] Reconcile skipped: No registry found. Did you call compile() first? index-D5KNLCxZ.js:54:20305
[MenuService] Awaiting DOM quiescence… index-D5KNLCxZ.js:31:7371
[NI] [INFO] [UI-ADAPTER:bootstrap-538] map:concept [Bootstrap538Adapter] mapTabs() undefined 2 index-D5KNLCxZ.js:37:1940
[MenuService] DOM stabilized index-D5KNLCxZ.js:31:7481
[Binder] DOM_STABLE received — rebinding deterministically 
Object { controller: "Object", uiSystem: "bootstrap-538" }
cd-directive-binder.service-C0T5uK84.js:1:2653
[Binder] bindToDom() start cd-directive-binder.service-C0T5uK84.js:1:2940
[Binder] bindToDom() completed
```

/////////////////////////////////

1. Why is Reconcile skipped error persisting
2. Why is Sibling Scanning logic in GvsPipelineService is not correctly identifying that these three elements belong to the same logical chain.
3. GvsTemplateEngineService.reconcile(ctx) is looking for ctx.runtimes, but the Pipeline is likely registering elements into the Global Registry (GvsService.runtimeRegistry) instead of the Scoped Registry inside the ctx you passed
4. Actually in GvsPipelineService.processConditionalGroup() had a comment '// ... sibling scanning logic ...' suggesting this was expected to be done but was not done yet.
```ts
private processConditionalGroup(
    startInstance: GvsDirectiveInstance,
    allInstances: GvsDirectiveInstance[],
    ctx: GvsTemplateContext,
    strategy: GvsConfigStrategy,
  ): void {
    const groupId = `grp_${Math.random().toString(36).substring(2, 9)}`;
    const groupMembers: GvsDirectiveInstance[] = [startInstance];

    // ... sibling scanning logic ...

    // Create the context once for the whole group
    const runtimeCtx = this.createRuntimeContext(ctx, strategy);

    groupMembers.forEach((member) => {
      (member as any).groupId = groupId;
      const materializedEl = this.createElement(member, ctx, strategy);

      if (materializedEl) {
        if (strategy.name === "inline-js") {
          this.registry.register(groupId, materializedEl as any);
          // Note: In reconcile mode, the Registry calls mount(ctx) later
        } else {
          // ✅ FIX: Provide the context for immediate mounting
          materializedEl.mount(runtimeCtx);
        }
      }
    });
  }
```

////////////////////////////////////////////////////

The process is now loading as expected and the page is also rendering what is selected by default only.
There could be other issues that may be noticable from the logs (if any)
However, when the various buttons are clicked, no noticable change is detected. They are not responding as expected.
On a positive note, going by the initial sequence of loading the page, we seem to have succeeded unless some other issues are noticed.
It is also worth mentioning that the sequence of clicking(selecting) different buttons and how it is processed now due for closer look and actual implementation.
```log
[MenuService] Menu item clicked: 
Object { label: "if-else", itemType: "route", route: "sys/gvs/if-else", template: template(), controller: {…}, moduleId: "gvs-docs", menuId: "menu-item-gvs-docs-if-else" }
index-CyLJA0lY.js:31:5894
[ControllerCacheService][getInstance] start... index-CyLJA0lY.js:22:6771
[ctlSignIn][__deactivate] 01 index-Cq0lz58y.js:28:436
[ControllerCacheService][getOrInitializeController] start... index-CyLJA0lY.js:22:6919
[ControllerCacheService] Creating new instance for: sys/gvs/if-else index-CyLJA0lY.js:22:7103
CdDirectiveBinderService::constructor()/start cd-directive-binder.service-C0T5uK84.js:1:2099
[Binder] UI-System set to: bootstrap-538 (via window.CD_ACTIVE_UISYSTEM) cd-directive-binder.service-C0T5uK84.js:1:2305
[ControllerCacheService] Cached instance for sys/gvs/if-else index-CyLJA0lY.js:22:7762
[Binder] bindToDom() start cd-directive-binder.service-C0T5uK84.js:1:2940
[Binder] bindToDom() completed cd-directive-binder.service-C0T5uK84.js:1:3342
[ctlGvsDocIfElse.updateCodeVisibility()] start index-DXZJdxhz.js:122:878
showCode = false index-DXZJdxhz.js:122:940
[GVS][MenuService] compile() invoked index-CyLJA0lY.js:31:6991
[GVS] compile index-CyLJA0lY.js:54:21555
[GVS][Scanner] Found 3 directive instances. index-CyLJA0lY.js:54:20999
[GVS][InlineJsFactory] supports: true 
Object { kind: "conditional", strategy: "inline-js" }
index-CyLJA0lY.js:54:11051
[GVS][Factory] Materializing Inline-JS Element [Group: grp_2pap1u5] gvsIf index-CyLJA0lY.js:54:11446
[GVS][Registry] Registered element in group: grp_2pap1u5 index-CyLJA0lY.js:54:9983
[GVS][InlineJsFactory] supports: true 
Object { kind: "conditional", strategy: "inline-js" }
index-CyLJA0lY.js:54:11051
[GVS][Factory] Materializing Inline-JS Element [Group: grp_2pap1u5] gvsElseIf index-CyLJA0lY.js:54:11446
[GVS][Registry] Registered element in group: grp_2pap1u5 index-CyLJA0lY.js:54:9983
[GVS][InlineJsFactory] supports: true 
Object { kind: "conditional", strategy: "inline-js" }
index-CyLJA0lY.js:54:11051
[GVS][Factory] Materializing Inline-JS Element [Group: grp_2pap1u5] gvsDefault index-CyLJA0lY.js:54:11446
[GVS][Registry] Registered element in group: grp_2pap1u5 index-CyLJA0lY.js:54:9983
[GVS][Engine] Triggering reconciliation for state: 
Object { binder: {…}, showCode: false, mode: "dev" }
index-CyLJA0lY.js:54:20699
[MenuService] Awaiting DOM quiescence… index-CyLJA0lY.js:31:7371
[FI] [INFO] [UI-ADAPTER:bootstrap-538] map:concept [Bootstrap538Adapter] mapTabs() undefined 2 index-CyLJA0lY.js:37:1940
[MenuService] DOM stabilized index-CyLJA0lY.js:31:7481
[Binder] DOM_STABLE received — rebinding deterministically 
Object { controller: "Object", uiSystem: "bootstrap-538" }
cd-directive-binder.service-C0T5uK84.js:1:2653
[Binder] bindToDom() start cd-directive-binder.service-C0T5uK84.js:1:2940
[Binder] bindToDom() completed cd-directive-binder.service-C0T5uK84.js:1:3342
```

//////////////////////////////////////////////////
This is a very critical stage, would not want to make any confusion from your instructions.
So, it would be best if you just give me the full compile() codes.

Existing GvsService.compile() method
```ts
static compile(ctx: GvsTemplateContext): void {
    if (!this.initialized) this.init();

    // 1. Ensure ctx has a registry (The Scope)
    if (!ctx.runtimes) {
      ctx.runtimes = new GvsRuntimeRegistryImpl();
    }

    console.groupCollapsed("%c[GVS] compile", "color:#9C27B0;font-weight:bold");

    GvsTemplateCompilerService.expand(ctx);
    const instances = GvsTemplateEngineService.scanDirectives(ctx);

    // 2. IMPORTANT: Instantiate a Pipeline for THIS specific context/registry
    // This ensures that when factories call 'register', they hit ctx.runtimes
    const scopedPipeline = new GvsPipelineService(
      ctx.runtimes as GvsRuntimeRegistryImpl,
      console,
    );

    // Re-register factories for this scoped pipeline (or make factories global)
    scopedPipeline.registerFactory(new GvsInlineJsElementFactory());

    // 3. Run the scoped pipeline
    scopedPipeline.run(instances, ctx);

    // 4. Reconcile will now find ctx.runtimes populated
    GvsTemplateEngineService.reconcile(ctx);

    console.groupEnd();
  }
```

/////////////////////////////////////

When I click 'Prod', I notice the in the logs there is `[ctlGvsDocIfElse.setMode()] mode = undefined` leading to errors.
Notice from the page html: we have something like this for all the buttons:
```html
<button cdButton type="button" (click)="setMode('prod')">Prod</button>
```
It would be interesting to find which 'prod' is not ending up in the  setMode() method.
I have shared the codes for CdDirectiveBinderService.bindEventDirectives() which is in charge of managing event directives eg (click).
Another thing that needs to be taken care of is: This kind of failure should be more gracefull. We should progressively manage failures to the extent that on given failure, we have some guiding policy on what behaviour and the generated logs. But this can be tackled at a later time...during optimization.
What is your take?

```log
[MenuService] Menu item clicked: 
Object { label: "if-else", itemType: "route", route: "sys/gvs/if-else", template: template(), controller: {…}, moduleId: "gvs-docs", menuId: "menu-item-gvs-docs-if-else" }
index-DEDzn0B_.js:31:5894
[ControllerCacheService][getInstance] start... index-DEDzn0B_.js:22:6771
[ctlSignIn][__deactivate] 01 index-Cq0lz58y.js:28:436
[ControllerCacheService][getOrInitializeController] start... index-DEDzn0B_.js:22:6919
[ControllerCacheService] Creating new instance for: sys/gvs/if-else index-DEDzn0B_.js:22:7103
CdDirectiveBinderService::constructor()/start cd-directive-binder.service-C0T5uK84.js:1:2099
[Binder] UI-System set to: bootstrap-538 (via window.CD_ACTIVE_UISYSTEM) cd-directive-binder.service-C0T5uK84.js:1:2305
[ControllerCacheService] Cached instance for sys/gvs/if-else index-DEDzn0B_.js:22:7762
[Binder] bindToDom() start cd-directive-binder.service-C0T5uK84.js:1:2940
[Binder] bindToDom() completed cd-directive-binder.service-C0T5uK84.js:1:3342
[ctlGvsDocIfElse.updateCodeVisibility()] start index-B5LVcMH_.js:122:856
showCode = false index-B5LVcMH_.js:122:918
[GVS][MenuService] compile() invoked index-DEDzn0B_.js:31:6991
[GVS] compile index-DEDzn0B_.js:54:21633
[MenuService] Awaiting DOM quiescence… index-DEDzn0B_.js:31:7371
[FI] [INFO] [UI-ADAPTER:bootstrap-538] map:concept [Bootstrap538Adapter] mapTabs() undefined 2 index-DEDzn0B_.js:37:1940
[MenuService] DOM stabilized index-DEDzn0B_.js:31:7481
[Binder] DOM_STABLE received — rebinding deterministically 
Object { controller: "Object", uiSystem: "bootstrap-538" }
cd-directive-binder.service-C0T5uK84.js:1:2653
[Binder] bindToDom() start cd-directive-binder.service-C0T5uK84.js:1:2940
[Binder] bindToDom() completed cd-directive-binder.service-C0T5uK84.js:1:3342
[ctlGvsDocIfElse.setMode()] mode = undefined index-B5LVcMH_.js:122:443
[Binder] Error invoking directive method TypeError: window.GvsTemplateEngineService.reconcile is not a function
    setMode http://localhost:5173/assets/index-B5LVcMH_.js:122
    invokeDirectiveMethod http://localhost:5173/assets/cd-directive-binder.service-C0T5uK84.js:1
    l http://localhost:5173/assets/cd-directive-binder.service-C0T5uK84.js:1
    bindEventDirectives http://localhost:5173/assets/cd-directive-binder.service-C0T5uK84.js:1
    bindEventDirectives http://localhost:5173/assets/cd-directive-binder.service-C0T5uK84.js:1
    bindEventDirectives http://localhost:5173/assets/cd-directive-binder.service-C0T5uK84.js:1
    bindToDom http://localhost:5173/assets/cd-directive-binder.service-C0T5uK84.js:1
    rebind http://localhost:5173/assets/cd-directive-binder.service-C0T5uK84.js:1
    onDomStable http://localhost:5173/assets/cd-directive-binder.service-C0T5uK84.js:1
    loadResource http://localhost:5173/assets/index-DEDzn0B_.js:31
    onMenuClick http://localhost:5173/assets/index-DEDzn0B_.js:31
    attachClickHandlers http://localhost:5173/assets/index-DEDzn0B_.js:31
cd-directive-binder.service-C0T5uK84.js:1:5363
```

```js
// src/cd-guig/views/gvs-doc-if-else.controller.js

import { CdDirectiveBinderService } from "../../cd-guig/services/cd-directive-binder.service";

export const ctlGvsDocIfElse = {
  /* ==========================================================
   * INTERNAL STATE
   * ========================================================== */

  binder: null,
  showCode: false,

  /**
   * Demo state
   * NOTE:
   * This is intentionally simple and explicit.
   * Event directives (click, change, etc.) are NOT active yet.
   */
  mode: "dev", // dev | prod | unknown

  /* ==========================================================
   * LIFECYCLE
   * ========================================================== */

  async __init() {
    this.binder = new CdDirectiveBinderService(
      undefined, // no form model
      "#gvsDocIfElseForm",
      this,
    );
  },

  async __activate() {
    await this.binder?.bindToDom?.();
    this.updateCodeVisibility();
  },

  __deactivate() {
    this.binder?.unbindAllDomEvents?.();
  },

  /* ==========================================================
   * DEMO ACTIONS (SIMULATED)
   * ========================================================== */

  /**
   * IMPORTANT:
   * This method simulates interaction by:
   * 1. Mutating controller state
   * 2. Re-running the GVS compilation pipeline
   *
   * This is TEMPORARY and exists only to demonstrate
   * structural directives until event directives land.
   */
  setMode(mode) {
    console.log("[ctlGvsDocIfElse.setMode()] mode =", mode);
    this.mode = mode; // 1. Update the state

    // 2. Instead of compile (which wipes the registry), use reconcile
    const root = document.getElementById("cd-main-content");

    if (window.GvsTemplateEngineService) {
      // We pass the same context.
      // The engine will find the 'runtimes' registry we built on page load
      // and just re-run the evaluate() logic.
      window.GvsTemplateEngineService.reconcile({
        root,
        controller: this,
        runtimes: this.__gvsRegistry, // Make sure this persists or is accessible
      });
    }
  },

  toggleCode() {
    console.log("Toggling code view");
    this.showCode = !this.showCode;
    console.log("showCode =", this.showCode);
    this.updateCodeVisibility();
  },

  updateCodeVisibility() {
    console.log("[ctlGvsDocIfElse.updateCodeVisibility()] start");
    console.log("showCode =", this.showCode);
    const el = document.getElementById("gvsDocIfElseCode");
    if (!el) {
      console.warn("[ctlGvsDocIfElse] Code element not found");
      return;
    }
    if (el) el.style.display = this.showCode ? "block" : "none";
  },

  copyCode() {
    navigator.clipboard.writeText(this.getCode());
  },

  /* ==========================================================
   * DEMO SOURCE (FOR DOCUMENTATION)
   * ========================================================== */

  getCode() {
    return `
            <div *gvsIf="mode === 'dev'" class="cd-alert cd-alert-info">
              Development mode: all log levels enabled.
            </div>

            <div *gvsElseIf="mode === 'prod'" class="cd-alert cd-alert-warning">
              Production mode: warnings and errors only.
            </div>

            <div *gvsDefault class="cd-alert cd-alert-muted">
              Unknown mode selected.
            </div>
            `.trim();
  },

  escapeHtml(str) {
    return str
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;");
  },

  /* ==========================================================
   * TEMPLATE
   * ========================================================== */

  __template() {
    return `
          <form id="gvsDocIfElseForm" class="cd-form">

            <div class="cd-panel">

              <div class="cd-panel-header">
                <h3>Conditional Rendering</h3>
                <p class="text-muted">
                  Demonstrates <code>*gvsIf</code>, <code>*gvsElseIf</code>,
                  and <code>*gvsDefault</code> structural directives.
                </p>
              </div>

              <div class="cd-panel-body">

                <!-- Demo Notice -->
                <div class="cd-alert cd-alert-warning mb-3">
                  <strong>Note:</strong> Event directives are not active yet.
                  Buttons below simulate interaction by re-running the GVS pipeline.
                </div>

                <!-- Mode Controls -->
                <div class="cd-action-bar mb-3">
                  <button cdButton type="button" (click)="setMode('dev')">
                    Dev
                  </button>
                  <button cdButton type="button" (click)="setMode('prod')">
                    Prod
                  </button>
                  <button cdButton type="button" (click)="setMode('unknown')">
                    Unknown
                  </button>
                </div>

                <!-- Live Preview -->
                <div class="cd-section-box">

                  <div *gvsIf="mode === 'dev'" class="cd-alert cd-alert-info">
                    Development mode: all log levels enabled.
                  </div>

                  <div *gvsElseIf="mode === 'prod'" class="cd-alert cd-alert-warning">
                    Production mode: warnings and errors only.
                  </div>

                  <div *gvsDefault class="cd-alert cd-alert-muted">
                    Unknown mode selected.
                  </div>

                </div>

                <!-- Actions -->
                <div class="cd-action-bar mt-3">
                  <button cdButton id="btnToggleCode" type="button" (click)="toggleCode()">
                    Show / Hide Code
                  </button>

                  <button cdButton type="button" (click)="copyCode()">
                    Copy Code
                  </button>
                </div>

                <!-- Code View -->
                <pre
                  id="gvsDocIfElseCode"
                  class="cd-code-block mt-3"
                  style="display:none"
                >
          <code class="language-html">${this.escapeHtml(this.getCode())}</code>
                </pre>

              </div>
            </div>

          </form>
`;
  },
};

```

src/CdShell/sys/cd-guig/services/cd-directive-binder.service.ts
CdDirectiveBinderService.bindEventDirectives()
```ts
private bindEventDirectives(): void {
    const allElements = this.formElement.querySelectorAll("*");

    allElements.forEach((el: any) => {
      Array.from(el.attributes).forEach((attr: Attr) => {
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
```

/////////////////////////////////////////////
Noted observations:
1. Now on page load we are back to all the options displaying
2. On click, the input seem to be registered but still no expected changes.
Are there strategic logs that we can arrange to be able to methodically identify source the problems by studying exact flow of process.
```ts
[MenuService] Menu item clicked: 
Object { label: "if-else", itemType: "route", route: "sys/gvs/if-else", template: template(), controller: {…}, moduleId: "gvs-docs", menuId: "menu-item-gvs-docs-if-else" }
index--KHDhfbX.js:31:5894
[ControllerCacheService][getInstance] start... index--KHDhfbX.js:22:6771
[ctlSignIn][__deactivate] 01 index-D-zIF3G_.js:28:436
[ControllerCacheService][getOrInitializeController] start... index--KHDhfbX.js:22:6919
[ControllerCacheService] Creating new instance for: sys/gvs/if-else index--KHDhfbX.js:22:7103
CdDirectiveBinderService::constructor()/start cd-directive-binder.service-B3nqwSE5.js:1:2099
[Binder] UI-System set to: bootstrap-538 (via window.CD_ACTIVE_UISYSTEM) cd-directive-binder.service-B3nqwSE5.js:1:2305
[ControllerCacheService] Cached instance for sys/gvs/if-else index--KHDhfbX.js:22:7762
[Binder] bindToDom() start cd-directive-binder.service-B3nqwSE5.js:1:2940
[Binder] bindToDom() completed cd-directive-binder.service-B3nqwSE5.js:1:3342
[ctlGvsDocIfElse.updateCodeVisibility()] start index-DdhTTc-g.js:122:856
showCode = false index-DdhTTc-g.js:122:918
[GVS][MenuService] compile() invoked index--KHDhfbX.js:31:6991
root: 
<main id="cd-main-content">
index--KHDhfbX.js:31:7089
controller: 
Object { binder: {…}, showCode: false, mode: "dev" }
index--KHDhfbX.js:31:7112
controller keys: 
Array(3) [ "binder", "showCode", "mode" ]
index--KHDhfbX.js:31:7141
[GVS][Scanner] Found 3 directive instances. index--KHDhfbX.js:54:20999
[GVS][Engine] Triggering reconciliation for state: 
Object { binder: {…}, showCode: false, mode: "dev" }
​
binder: Object { uiSystem: "bootstrap-538", hasReboundAfterAdaptor: false, boundOnce: true, … }
​
mode: "dev"
​
showCode: false
​
<prototype>: Object { binder: null, showCode: false, mode: "dev", … }
index--KHDhfbX.js:54:20699
[MenuService] Awaiting DOM quiescence… index--KHDhfbX.js:31:7371
[FI] [INFO] [UI-ADAPTER:bootstrap-538] map:concept [Bootstrap538Adapter] mapTabs() undefined index--KHDhfbX.js:37:1940
[MenuService] DOM stabilized index--KHDhfbX.js:31:7481
[Binder] DOM_STABLE received — rebinding deterministically 
Object { controller: "Object", uiSystem: "bootstrap-538" }
cd-directive-binder.service-B3nqwSE5.js:1:2653
[Binder] bindToDom() start cd-directive-binder.service-B3nqwSE5.js:1:2940
[Binder] bindToDom() completed cd-directive-binder.service-B3nqwSE5.js:1:3342
[ctlGvsDocIfElse.setMode()] mode = prod index-DdhTTc-g.js:122:443
[GVS][Engine] Reconcile skipped: No registry found. Did you call compile() first?
```

///////////////////////////////////////////

Page load process
```log
[MenuService] Menu item clicked: 
Object { label: "if-else", itemType: "route", route: "sys/gvs/if-else", template: template(), controller: {…}, moduleId: "gvs-docs", menuId: "menu-item-gvs-docs-if-else" }
index-Co39LA8Q.js:31:5894
[ControllerCacheService][getInstance] start... index-Co39LA8Q.js:22:6771
[ctlSignIn][__deactivate] 01 index-D-zIF3G_.js:28:436
[ControllerCacheService][getOrInitializeController] start... index-Co39LA8Q.js:22:6919
[ControllerCacheService] Creating new instance for: sys/gvs/if-else index-Co39LA8Q.js:22:7103
CdDirectiveBinderService::constructor()/start cd-directive-binder.service-B3nqwSE5.js:1:2099
[Binder] UI-System set to: bootstrap-538 (via window.CD_ACTIVE_UISYSTEM) cd-directive-binder.service-B3nqwSE5.js:1:2305
[ControllerCacheService] Cached instance for sys/gvs/if-else index-Co39LA8Q.js:22:7762
[Binder] bindToDom() start cd-directive-binder.service-B3nqwSE5.js:1:2940
[Binder] bindToDom() completed cd-directive-binder.service-B3nqwSE5.js:1:3342
[ctlGvsDocIfElse.updateCodeVisibility()] start index-DdhTTc-g.js:122:856
showCode = false index-DdhTTc-g.js:122:918
[GVS][MenuService] compile() invoked index-Co39LA8Q.js:31:6991
root: 
<main id="cd-main-content">
index-Co39LA8Q.js:31:7089
controller: 
Object { binder: {…}, showCode: false, mode: "dev" }
index-Co39LA8Q.js:31:7112
controller keys: 
Array(3) [ "binder", "showCode", "mode" ]
index-Co39LA8Q.js:31:7141
[GVS][Scanner] Found 3 directive instances. index-Co39LA8Q.js:54:21551
[GVS][Diag] Reconcile Attempt: 
Object { hasCtxRuntimes: true, hasControllerRegistry: false, controllerKeys: (3) […] }
​
controllerKeys: Array(3) [ "binder", "showCode", "mode" ]
​
hasControllerRegistry: false
​
hasCtxRuntimes: true
​
<prototype>: Object { … }
index-Co39LA8Q.js:54:20543
[GVS][Engine] Triggering reconciliation for state: 
Object { binder: {…}, showCode: false, mode: "dev" }
​
binder: Object { uiSystem: "bootstrap-538", hasReboundAfterAdaptor: false, boundOnce: true, … }
​
mode: "dev"
​
showCode: false
​
<prototype>: Object { binder: null, showCode: false, mode: "dev", … }
index-Co39LA8Q.js:54:21251
[MenuService] Awaiting DOM quiescence… index-Co39LA8Q.js:31:7371
[XI] [INFO] [UI-ADAPTER:bootstrap-538] map:concept [Bootstrap538Adapter] mapTabs() undefined index-Co39LA8Q.js:37:1940
[MenuService] DOM stabilized index-Co39LA8Q.js:31:7481
[Binder] DOM_STABLE received — rebinding deterministically 
Object { controller: "Object", uiSystem: "bootstrap-538" }
​
controller: "Object"
​
uiSystem: "bootstrap-538"
​
<prototype>: Object { … }
cd-directive-binder.service-B3nqwSE5.js:1:2653
[Binder] bindToDom() start cd-directive-binder.service-B3nqwSE5.js:1:2940
[Binder] bindToDom() completed cd-directive-binder.service-B3nqwSE5.js:1:3342
```

'Prod' is clicked
```ts
[ctlGvsDocIfElse.setMode()] mode = prod index-DdhTTc-g.js:122:443
[GVS][Diag] Reconcile Attempt: 
Object { hasCtxRuntimes: false, hasControllerRegistry: false, controllerKeys: (3) […] }
index-Co39LA8Q.js:54:20543
[GVS][Engine] Reconcile skipped: No registry found. index-Co39LA8Q.js:54:20945
```

/////////////////////////////////////////

Page load process
```log
[MenuService] Menu item clicked: 
Object { label: "if-else", itemType: "route", route: "sys/gvs/if-else", template: template(), controller: {…}, moduleId: "gvs-docs", menuId: "menu-item-gvs-docs-if-else" }
index-C4HyhSkF.js:31:5894
[ControllerCacheService][getInstance] start... index-C4HyhSkF.js:22:6771
[ctlSignIn][__deactivate] 01 index-D-zIF3G_.js:28:436
[ControllerCacheService][getOrInitializeController] start... index-C4HyhSkF.js:22:6919
[ControllerCacheService] Creating new instance for: sys/gvs/if-else index-C4HyhSkF.js:22:7103
CdDirectiveBinderService::constructor()/start cd-directive-binder.service-B3nqwSE5.js:1:2099
[Binder] UI-System set to: bootstrap-538 (via window.CD_ACTIVE_UISYSTEM) cd-directive-binder.service-B3nqwSE5.js:1:2305
[ControllerCacheService] Cached instance for sys/gvs/if-else index-C4HyhSkF.js:22:7762
[Binder] bindToDom() start cd-directive-binder.service-B3nqwSE5.js:1:2940
[Binder] bindToDom() completed cd-directive-binder.service-B3nqwSE5.js:1:3342
[ctlGvsDocIfElse.updateCodeVisibility()] start index-DdhTTc-g.js:122:856
showCode = false index-DdhTTc-g.js:122:918
[GVS][MenuService] compile() invoked index-C4HyhSkF.js:31:6991
[GVS][Scanner] Found 3 directive instances. index-C4HyhSkF.js:54:21551
[GVS][Diag] Reconcile Attempt: 
Object { hasCtxRuntimes: true, hasControllerRegistry: false, controllerKeys: (3) […] }
index-C4HyhSkF.js:54:20543
[GVS][Engine] Triggering reconciliation for state: 
Object { binder: {…}, showCode: false, mode: "dev" }
index-C4HyhSkF.js:54:21251
[MenuService] Awaiting DOM quiescence… index-C4HyhSkF.js:31:7371
[FI] [INFO] [UI-ADAPTER:bootstrap-538] map:concept [Bootstrap538Adapter] mapTabs() undefined index-C4HyhSkF.js:37:1940
[MenuService] DOM stabilized index-C4HyhSkF.js:31:7481
[Binder] DOM_STABLE received — rebinding deterministically 
Object { controller: "Object", uiSystem: "bootstrap-538" }
cd-directive-binder.service-B3nqwSE5.js:1:2653
[Binder] bindToDom() start cd-directive-binder.service-B3nqwSE5.js:1:2940
[Binder] bindToDom() completed cd-directive-binder.service-B3nqwSE5.js:1:3342
```

'Prod' is clicked
```log
[ctlGvsDocIfElse.setMode()] mode = prod index-DdhTTc-g.js:122:443
[GVS][Diag] Reconcile Attempt: 
Object { hasCtxRuntimes: false, hasControllerRegistry: false, controllerKeys: (3) […] }
index-C4HyhSkF.js:54:20543
[GVS][Engine] Reconcile skipped: No registry found. index-C4HyhSkF.js:54:20945
```

//////////////////////////////////////////////
Hi Chase. From our last work, we were approaching the end of POC but it was taking too long to come to the end of sequence where the conditional directives would have been proved to be working.  Even as we were approaching the end, I was overwhelmed with the number of classes that we had to create yet not reaching the end of process.
Remember corpdesk is meant to be light. Even when we are inpired by Angular, we try not to pursue the effects while implementing with light foot print.
It should also be very easy for developers to follow.
So I took time to pursue an alternative.
While we have a very few classes involve in the process.
But however so, we tried not to deviate from the original backbone.
Below is some small documentation on where we are.
Go through it to catch up with the process.
After that I will 
1. share the core codes
2. Logs from page load

PROCESS PHASES:

PHASE 1 (System Boot)
1. Main.run()
2. SysCacheService
3. GvsService
3. MenuService.loadResource()
4. Default page loaded

PHASE 2 (Page load via menu)
1. MenuService.loadResource() triggers GvsService.compile(ctx).
2. GvsService initializes a Scoped Registry and "tags" the Controller with it for future reference.
3. GvsScanner traverses the DOM, finding three instances: *gvsIf, *gvsElseIf, and *gvsDefault.
4. GvsPipeline performs a Sibling Scan. It realizes these three belong together and assigns them a shared groupId.
5. GvsInlineJsElementFactory is invoked. It creates three GvsInlineJsElements.
6. GvsInlineJsElement (Constructor): This is critical. Each element creates a DOM Anchor (comment node) and replaces the original div in the DOM with that anchor. The original div is now held "in memory."
7. Reconcile: The engine evaluates the current state (mode: 'dev'). It finds the "Dev" element, sees it evaluates to true, and calls .mount(), inserting it back into the DOM next to its anchor.

PHASE 3 (Switch Condition)
1. User clicks "Prod": The CdDirectiveBinder invokes controller.setMode('prod').
2. State Mutation: this.mode changes to 'prod'.
3. Reconcile Call: The controller calls GvsTemplateEngineService.reconcile().
4. Registry Recovery: The engine looks at the Controller to find the __gvsRegistry attached during Case 1.
5. Evaluation Loop: The Registry iterates through all managed elements:
6. Dev Element: evaluate('prod') returns false -> calls .unmount() (removes div from DOM).
7. Prod Element: evaluate('prod') returns true -> calls .mount() (inserts div into DOM).
8. Default Element: Evaluation logic determines it should stay unmounted.

---

## 3. GVS DIRECTIVE PROCESSING

---

### Case 1: PHASE 2 (Page load via menu) / (Materialization)

When the route changes to `sys/gvs/if-else`, the system performs a one-time "Materialization" to turn raw HTML into managed logical elements.

### The Process

1. **MenuService** triggers `GvsService.compile(ctx)`.
2. **GvsService** initializes a **Scoped Registry** and "tags" the **Controller** with it for future reference.
3. **GvsScanner** GvsTemplateEngineService.scanDirectives() traverses the DOM, finding three instances: `*gvsIf`, `*gvsElseIf`, and `*gvsDefault`.
4. **GvsPipeline** performs a **Sibling Scan**. It realizes these three belong together and assigns them a shared `groupId`.
5. **GvsInlineJsElementFactory** is invoked. It creates three **GvsInlineJsElements**.
6. **GvsInlineJsElement (Constructor)**: This is critical. Each element creates a DOM **Anchor** (comment node) and replaces the original `div` in the DOM with that anchor. The original `div` is now held "in memory."
7. **Reconcile**: The engine evaluates the current state (`mode: 'dev'`). It finds the "Dev" element, sees it evaluates to `true`, and calls `.mount()`, inserting it back into the DOM next to its anchor.

## 1. Phase 2: Materialization (Page Load)

In this phase, the system performs a one-time "up-conversion" of static HTML into smart, managed objects.

### Literature

The process begins when `GvsService.compile` is invoked. The key architectural shift here is the **detachment** of the DOM. Instead of leaving the `div` in the document, the `GvsInlineJsElement` constructor physically removes it and replaces it with a `Comment` node (the **Anchor**). This ensures that the original template is preserved in memory, safe from accidental modification by other scripts.

### Mermaid Sequence Code

```mermaid
sequenceDiagram
    participant M as MenuService
    participant S as GvsService
    participant P as GvsPipeline
    participant F as GvsFactory
    participant E as GvsInlineJsElement
    participant D as DOM

    M->>S: compile(ctx)
    S->>S: Create & Link __gvsRegistry to Controller
    S->>P: run(instances)
    loop For Each Directive Instance
        P->>F: createElement(ctx)
        F->>E: new GvsInlineJsElement()
        E->>D: createComment (Anchor)
        E->>D: replaceChild(Anchor, OriginalHTML)
        E-->>F: materializedElement
        F-->>P: materializedElement
    end
    P->>S: Registration Complete
    S->>S: Initial reconcile()

```

---

### Case 2: PHASE 3  (Button Click (Switch Condition) / Reconciliation)

Once the page is loaded, we no longer want to scan the DOM. We want to reactively update the existing elements.

### The Process

1. **User clicks "Prod"**: The **CdDirectiveBinder** invokes `controller.setMode('prod')`.
2. **State Mutation**: `this.mode` changes to `'prod'`.
3. **Reconcile Call**: The controller calls `GvsTemplateEngineService.reconcile()`.
4. **Registry Recovery**: The engine looks at the **Controller** to find the `__gvsRegistry` attached during Case 1.
5. **Evaluation Loop**: The Registry iterates through all managed elements:
* **Dev Element**: `evaluate('prod')` returns `false` -> calls `.unmount()` (removes `div` from DOM).
* **Prod Element**: `evaluate('prod')` returns `true` -> calls `.mount()` (inserts `div` into DOM).
* **Default Element**: Evaluation logic determines it should stay unmounted.



---

## Role of Key Classes

| Class | Responsibility |
| --- | --- |
| **GvsService** | The Entry Point. Orchestrates the creation of the scoped registry and ensures the Controller and Pipeline are linked. |
| **GvsPipelineService** | The "Fulcrum." Responsible for the **Sibling Scan** to group `if/else` chains so they share a single logical state. |
| **GvsRuntimeRegistryImpl** | The "Brain." Stores the materialized elements and knows how to iterate through them during reconciliation. |
| **GvsInlineJsElement** | The "Worker." Holds the reference to the original HTML and the DOM Anchor. Performs the physical `.mount()` and `.unmount()`. |
| **GvsTemplateEngineService** | The "Orchestrator." Provides the public `compile` and `reconcile` APIs used by the rest of the application. |


## 2. Phase 2: Reconciliation (Interaction)

This phase is triggered by user events. It represents the "Reactive" side of the GVS engine.

### Literature

Reconciliation is designed for **O(1) to O(n)** efficiency. Because the elements are already materialized, the engine does not look at the DOM. It simply iterates through the `__gvsRegistry` stored on the controller. The **"Fulcrum"** logic ensures that if we are switching from "Dev" to "Prod", the "Dev" element knows how to `unmount()` itself and the "Prod" element knows how to `mount()` itself relative to its unique anchor.

### Mermaid Sequence Code

```mermaid
sequenceDiagram
    participant C as Controller
    participant E as GvsEngine
    participant R as GvsRegistry
    participant EL as GvsInlineJsElement
    participant D as DOM

    C->>C: setMode('prod')
    C->>E: reconcile(ctx)
    E->>C: Look for __gvsRegistry
    C-->>E: returns Registry Instance
    E->>R: evaluateAll(state)
    loop For Each Managed Element
        R->>EL: evaluate(state)
        alt result is true
            EL->>D: mount() (Insert after Anchor)
        else result is false
            EL->>D: unmount() (Remove from DOM)
        end
    end

```

---

## Current Problem & Suspected Areas

Based on the logs, the "Circuit" is broken at the **Handshake** between Case 1 and Case 2.

### 1. The "Orphaned Registry" (Major Blocker)

* **The Symptom**: Logs show `hasControllerRegistry: false` during `setMode`.
* **The Issue**: In `GvsService.compile`, the registry is created and used locally, but it is not being successfully assigned to the controller instance (`controller.__gvsRegistry = ctx.runtimes`).
* **Result**: When `reconcile` is called later, it looks at a "clean" controller with no registry and skips the update.

### 2. Constructor "Hygiene" (Visual Issue)

* **The Symptom**: All options display on page load.
* **The Issue**: The `GvsInlineJsElement` constructor is likely failing to execute `replaceChild`.
* **Suspected Area**: If the scanner finds the nodes before they are fully attached to the `main` content parent, `parentNode` is null, and the original HTML is never swapped for an anchor.

### 3. API Mapping

* **The Symptom**: `reconcile is not a function`.
* **The Issue**: Static methods on classes are not automatically global.
* **Suspected Area**: `GvsService.init` needs to explicitly map `GvsTemplateEngineService.reconcile` to the `window` object to ensure the controller can find it.

---
Below are the core codes associated with the system boot and page load process.
Take a look at them. There was minimal but strategic changes.
From you previous comments, you can share methods where we need to add log traps to help pin point where issues are emanating from.
After this, I will share the associated logs.

TEST PAGE:
From our last work, notice some changes were made on setMode().
```js
// src/cd-guig/views/gvs-doc-if-else.controller.js

import { CdDirectiveBinderService } from "../../cd-guig/services/cd-directive-binder.service";

export const ctlGvsDocIfElse = {
  /* ==========================================================
   * INTERNAL STATE
   * ========================================================== */

  binder: null,
  showCode: false,

  /**
   * Demo state
   * NOTE:
   * This is intentionally simple and explicit.
   * Event directives (click, change, etc.) are NOT active yet.
   */
  mode: "dev", // dev | prod | unknown

  /* ==========================================================
   * LIFECYCLE
   * ========================================================== */

  async __init() {
    this.binder = new CdDirectiveBinderService(
      undefined, // no form model
      "#gvsDocIfElseForm",
      this,
    );
  },

  async __activate() {
    await this.binder?.bindToDom?.();
    this.updateCodeVisibility();
  },

  __deactivate() {
    this.binder?.unbindAllDomEvents?.();
  },

  /* ==========================================================
   * DEMO ACTIONS (SIMULATED)
   * ========================================================== */

  /**
   * IMPORTANT:
   * This method simulates interaction by:
   * 1. Mutating controller state
   * 2. Re-running the GVS compilation pipeline
   *
   * This is TEMPORARY and exists only to demonstrate
   * structural directives until event directives land.
   */
  setMode(mode) {
    console.log("[ctlGvsDocIfElse.setMode()] mode =", mode);
    this.mode = mode; // 1. Update the state

    // 2. Instead of compile (which wipes the registry), use reconcile
    const root = document.getElementById("cd-main-content");

    if (window.GvsTemplateEngineService) {
      // We pass the same context.
      // The engine will find the 'runtimes' registry we built on page load
      // and just re-run the evaluate() logic.
      window.GvsTemplateEngineService.reconcile({
        root,
        controller: this,
        runtimes: this.__gvsRegistry, // Make sure this persists or is accessible
      });
    }
  },

  toggleCode() {
    console.log("Toggling code view");
    this.showCode = !this.showCode;
    console.log("showCode =", this.showCode);
    this.updateCodeVisibility();
  },

  updateCodeVisibility() {
    console.log("[ctlGvsDocIfElse.updateCodeVisibility()] start");
    console.log("showCode =", this.showCode);
    const el = document.getElementById("gvsDocIfElseCode");
    if (!el) {
      console.warn("[ctlGvsDocIfElse] Code element not found");
      return;
    }
    if (el) el.style.display = this.showCode ? "block" : "none";
  },

  copyCode() {
    navigator.clipboard.writeText(this.getCode());
  },

  /* ==========================================================
   * DEMO SOURCE (FOR DOCUMENTATION)
   * ========================================================== */

  getCode() {
    return `
            <div *gvsIf="mode === 'dev'" class="cd-alert cd-alert-info">
              Development mode: all log levels enabled.
            </div>

            <div *gvsElseIf="mode === 'prod'" class="cd-alert cd-alert-warning">
              Production mode: warnings and errors only.
            </div>

            <div *gvsDefault class="cd-alert cd-alert-muted">
              Unknown mode selected.
            </div>
            `.trim();
  },

  escapeHtml(str) {
    return str
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;");
  },

  /* ==========================================================
   * TEMPLATE
   * ========================================================== */

  __template() {
    return `
          <form id="gvsDocIfElseForm" class="cd-form">

            <div class="cd-panel">

              <div class="cd-panel-header">
                <h3>Conditional Rendering</h3>
                <p class="text-muted">
                  Demonstrates <code>*gvsIf</code>, <code>*gvsElseIf</code>,
                  and <code>*gvsDefault</code> structural directives.
                </p>
              </div>

              <div class="cd-panel-body">

                <!-- Demo Notice -->
                <div class="cd-alert cd-alert-warning mb-3">
                  <strong>Note:</strong> Event directives are not active yet.
                  Buttons below simulate interaction by re-running the GVS pipeline.
                </div>

                <!-- Mode Controls -->
                <div class="cd-action-bar mb-3">
                  <button cdButton type="button" (click)="setMode('dev')">
                    Dev
                  </button>
                  <button cdButton type="button" (click)="setMode('prod')">
                    Prod
                  </button>
                  <button cdButton type="button" (click)="setMode('unknown')">
                    Unknown
                  </button>
                </div>

                <!-- Live Preview -->
                <div class="cd-section-box">

                  <div *gvsIf="mode === 'dev'" class="cd-alert cd-alert-info">
                    Development mode: all log levels enabled.
                  </div>

                  <div *gvsElseIf="mode === 'prod'" class="cd-alert cd-alert-warning">
                    Production mode: warnings and errors only.
                  </div>

                  <div *gvsDefault class="cd-alert cd-alert-muted">
                    Unknown mode selected.
                  </div>

                </div>

                <!-- Actions -->
                <div class="cd-action-bar mt-3">
                  <button cdButton id="btnToggleCode" type="button" (click)="toggleCode()">
                    Show / Hide Code
                  </button>

                  <button cdButton type="button" (click)="copyCode()">
                    Copy Code
                  </button>
                </div>

                <!-- Code View -->
                <pre
                  id="gvsDocIfElseCode"
                  class="cd-code-block mt-3"
                  style="display:none"
                >
          <code class="language-html">${this.escapeHtml(this.getCode())}</code>
                </pre>

              </div>
            </div>

          </form>
`;
  },
};

```
GvsService.init() is integrated in system boot.
System cache data is managed by SysCacheService. 
All components access cache data via SysCacheService.
```ts
export class GvsService {
  private static initialized = false;

  /** 🔒 Singletons owned by GVS */
  private static runtimeRegistry: GvsRuntimeRegistryImpl;
  private static pipeline: GvsPipelineService;

  /* ======================================================
   * SYSTEM INIT (ONCE PER APP)
   * ====================================================== */

  static init(): void {
    console.log("[GVS] init() called");
    if (this.initialized) return;

    console.groupCollapsed("%c[GVS] init", "color:#3F51B5;font-weight:bold");

    // 1. Register directives (No change needed here)
    this.registerDirectives();

    // 2. Create GLOBAL registry
    this.runtimeRegistry = new GvsRuntimeRegistryImpl();

    // 3. Create GLOBAL pipeline (FIXED PARAMETERS)
    // Signature: constructor(registry: GvsRuntimeRegistryImpl, logger?: Console)
    this.pipeline = new GvsPipelineService(this.runtimeRegistry, console);

    // 4. Register Factories
    this.pipeline.registerFactory(new GvsInlineJsElementFactory());

    // 5. Expose APIs
    (window as any).GvsService = this;
    (window as any).GvsTemplateEngineService = this;

    console.groupEnd();
    this.initialized = true;

    // Explicitly assign the static methods to the window-level object
    (window as any).GvsTemplateEngineService = {
      compile: (ctx: any) => GvsTemplateEngineService.compile(ctx),
      reconcile: (ctx: any) => GvsTemplateEngineService.reconcile(ctx),
    };
  }

  /* ======================================================
   * TEMPLATE COMPILE (PER VIEW)
   * ====================================================== */
  static compile(ctx: GvsTemplateContext): void {
    if (!this.initialized) this.init();

    // 1. Force the registry into the controller instance
    const controller = ctx.controller as any;

    if (!ctx.runtimes) {
      // Reuse existing if available, otherwise create new
      ctx.runtimes = controller.__gvsRegistry || new GvsRuntimeRegistryImpl();

      // 🔥 CRITICAL: Explicitly set it on the controller
      controller.__gvsRegistry = ctx.runtimes;
    }

    console.groupCollapsed("%c[GVS] compile", "color:#9C27B0;font-weight:bold");
    console.log(
      "[GVS][Diag] Registry persistent link:",
      !!controller.__gvsRegistry,
    );

    // 2. Standard flow
    GvsTemplateCompilerService.expand(ctx);
    const instances = GvsTemplateEngineService.scanDirectives(ctx);

    const scopedPipeline = new GvsPipelineService(
      ctx.runtimes as GvsRuntimeRegistryImpl,
      console,
    );
    scopedPipeline.registerFactory(new GvsInlineJsElementFactory());

    scopedPipeline.run(instances, ctx);

    // 3. Sync initial view
    GvsTemplateEngineService.reconcile(ctx);

    console.groupEnd();
  }

  private static registerDirectives() {
    console.log("[GVS] Registering directives...");
    /* --------------------------------------------------
     * 1️⃣ Register directives (deterministic order)
     * -------------------------------------------------- */
    GvsDirectiveRegistryService.register(new GvsBlockDirectiveService(), {
      order: 0,
    });
    GvsDirectiveRegistryService.register(new GvsIfDirectiveService(), {
      order: 10,
    });
    GvsDirectiveRegistryService.register(new GvsOnDirectiveService(), {
      order: 10,
    });
    GvsDirectiveRegistryService.register(new GvsElseIfDirectiveService(), {
      order: 20,
    });
    GvsDirectiveRegistryService.register(new GvsDefaultDirectiveService(), {
      order: 30,
    });
    GvsDirectiveRegistryService.register(new GvsForDirectiveService(), {
      order: 40,
    });
    GvsDirectiveRegistryService.register(new GvsSwitchDirectiveService(), {
      order: 50,
    });
    GvsDirectiveRegistryService.register(new GvsCaseDirectiveService(), {
      order: 60,
    });
    GvsDirectiveRegistryService.register(new GvsFragmentDirectiveService(), {
      order: 70,
    });
    GvsDirectiveRegistryService.register(new GvsSlotDirectiveService(), {
      order: 80,
    });
  }

  /* ======================================================
   * ATTR HELPER
   * ====================================================== */
  static gvsAttr(name: string, options: GvsAttrOptions = {}): string {
    if (options.event) return `[${name}]`;

    if (options.structural) {
      return `[\\*${name.toLowerCase()}], [\\*${name}]`;
    }

    if (options.binding) return `[${name}]`;

    return `[${name}]`;
  }
}
```

Menu.loadResource()
```ts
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
     * 6️⃣ GVS TEMPLATE COMPILE (NEW, DETERMINISTIC)
     * ====================================================== */

    if ((window as any).GvsTemplateEngineService) {
      console.groupCollapsed(
        "%c[GVS][MenuService] compile() invoked",
        "color:#9C27B0;font-weight:bold",
      );
      console.log("root:", contentEl);
      console.log("controller:", controller);
      console.log("controller keys:", Object.keys(controller));
      console.groupEnd();

      (window as any).GvsTemplateEngineService.compile({
        root: contentEl,
        controller,
      });
    } else {
      console.warn("[GVS][MenuService] GvsTemplateEngineService NOT FOUND");
    }

    /* ======================================================
     * 7️⃣ DOM QUIESCENCE CHECKPOINT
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
         * 8️⃣ BINDER DOM STABLE
         * ====================================================== */

        binder.onDomStable({
          phase: "dom_stable",
          root,
          controller,
        });

        /* ======================================================
         * 9️⃣ CONTROLLER DOM STABLE (OPTIONAL)
         * ====================================================== */

        if (typeof controller.onDomStable === "function") {
          controller.onDomStable();
        }
      } catch (err) {
        console.warn("[MenuService] DOM did not stabilize in time", err);
      }
    }

    /* ======================================================
     * 🔟 COMMIT ACTIVE CONTROLLER
     * ====================================================== */

    this.activeController = controller;
  }
```

```ts
// // src/CdShell/sys/cd-guig/services/gvs-template-engine.service.ts

import {
  GvsDirectiveInstance,
  GvsRuntimeContext,
  GvsTemplateContext,
} from "../models/gvs.model";
import { GvsDirectiveRegistryService } from "./gvs-directive-registry.service";
import { GvsPipelineService } from "./gvs-pipeline.service";
import { GvsRuntimeRegistryImpl } from "./gvs-runtime-registry-impl.service";

// src/CdShell/sys/cd-guig/services/gvs-template-engine.service.ts

export class GvsTemplateEngineService {
  /**
   * Phase 1: Materialization (One-time)
   */
  static compile(ctx: GvsTemplateContext): GvsDirectiveInstance[] {
    // 1. Initialize Scoped Registry if not present
    if (!ctx.runtimes) {
      ctx.runtimes = new GvsRuntimeRegistryImpl();
    }

    // ... (Directives scanning logic from previous steps) ...
    const instances: GvsDirectiveInstance[] = this.scanDirectives(ctx);

    // 2. Instantiate Pipeline with the Scoped Registry
    const pipeline = new GvsPipelineService(
      ctx.runtimes as GvsRuntimeRegistryImpl,
    );

    // 3. Run Pipeline (Groups siblings, resolves strategies, registers elements)
    pipeline.run(instances, ctx);

    // 4. Initial Sync
    this.reconcile(ctx);

    return instances;
  }

  /**
   * RECONCILE: The optimized path for state changes.
   * Developer Code -> State Change -> Reconcile -> UI Update.
   */
  static reconcile(ctx: GvsTemplateContext): void {

    console.log("%c[GVS][Diag] Reconcile Attempt:", "color: #2196F3", {
        hasCtxRuntimes: !!ctx.runtimes,
        hasControllerRegistry: !!(ctx.controller as any)?.__gvsRegistry,
        controllerKeys: Object.keys(ctx.controller || {})
    });

    // If ctx.runtimes is missing, try to recover it from the controller
    if (!ctx.runtimes && (ctx.controller as any)?.__gvsRegistry) {
        console.log("%c[GVS][Diag] Recovering registry from controller hook", "color: #FF9800");
        ctx.runtimes = (ctx.controller as any).__gvsRegistry;
    }

    if (!ctx.runtimes) {
        console.warn("[GVS][Engine] Reconcile skipped: No registry found.");
        return;
    }
    
    const registry = ctx.runtimes;

    if (!registry) {
      console.warn(
        "[GVS][Engine] Reconcile skipped: No registry found. Did you call compile() first?",
      );
      return;
    }

    // 1. Prepare the Runtime Context (The data bundle for the logic)
    const runtimeCtx: GvsRuntimeContext = {
      state: ctx.controller as Record<string, unknown>,
      runtimes: registry,
      config: { useInlineJs: true }, // Determined during compile stage
      blocks: new Map(),
      switches: new WeakMap(),
    };

    console.debug(
      "[GVS][Engine] Triggering reconciliation for state:",
      runtimeCtx.state,
    );

    // 2. Delegate to the Scoped Registry
    // This will iterate through our InlineJsElements and toggle mount/unmount
    registry.reconcileAll(runtimeCtx);
  }

  /**
   * Scans the DOM root for all registered GVS directives.
   * Returns a list of instances sorted by their compilation stage order.
   */
  static scanDirectives(ctx: GvsTemplateContext): GvsDirectiveInstance[] {
    const instances: GvsDirectiveInstance[] = [];

    // 1. Iterate through stages (STRUCTURE -> BINDING -> INTERPOLATION)
    // This ensures *gvsIf is found before any (click) events on the same node
    const stages = GvsDirectiveRegistryService.getStagesInOrder();

    for (const stage of stages) {
      const defs = GvsDirectiveRegistryService.getDefsByStage(stage);

      for (const def of defs) {
        // 2. Use the selector (e.g., '[*gvsIf]') to find all matching nodes
        const nodes = ctx.root.querySelectorAll(def.selector);

        nodes.forEach((anchor) => {
          instances.push({
            def,
            anchor: anchor as HTMLElement,
          });
        });
      }
    }

    console.debug(
      `[GVS][Scanner] Found ${instances.length} directive instances.`,
    );
    return instances;
  }
}

```

```ts
// src/CdShell/sys/cd-guig/services/gvs-pipeline.service.ts

import {
  GvsDirectiveInstance,
  GvsTemplateContext,
  GvsDirectiveKind,
  GvsConfigStrategy,
  OperationScope,
  GvsElementFactory,
  GvsRuntimeContext,
} from "../models/gvs.model";
import { GvsRuntimeRegistryImpl } from "./gvs-runtime-registry-impl.service";
// import { GvsElementFactory } from "./gvs-element-factory.service";
// import { GvsRuntimeRegistryImpl } from "../runtime/gvs-runtime-registry";

export class GvsPipelineService {
  private factories: GvsElementFactory[] = [];
  private processedNodes = new Set<Node>(); // Prevent double-processing siblings

  constructor(
    private readonly registry: GvsRuntimeRegistryImpl,
    private readonly logger = console,
  ) {}

  public run(instances: GvsDirectiveInstance[], ctx: GvsTemplateContext): void {
    this.processedNodes.clear();

    for (const instance of instances) {
      if (this.processedNodes.has(instance.anchor)) continue;

      const kind = instance.def.kind;
      const strategy = this.resolveStrategy(kind);

      if (kind === GvsDirectiveKind.CONDITIONAL) {
        this.processConditionalGroup(instance, instances, ctx, strategy);
      } else {
        this.processStandardDirective(instance, ctx, strategy);
      }
    }
  }

  /**
   * 🛡️ THE GROUPING LOGIC
   * Finds all related conditional branches and assigns them a shared Group ID.
   */
  private processConditionalGroup(
    startInstance: GvsDirectiveInstance,
    allInstances: GvsDirectiveInstance[],
    ctx: GvsTemplateContext,
    strategy: GvsConfigStrategy,
  ): void {
    const groupId = `grp_${Math.random().toString(36).substring(2, 9)}`;
    const groupMembers: GvsDirectiveInstance[] = [startInstance];

    let currentElement = (startInstance.anchor as HTMLElement)
      .nextElementSibling;

    while (currentElement) {
      // We must find the instance that matches this specific DOM element
      const siblingInstance = allInstances.find(
        (i) => i.anchor === currentElement,
      );

      // Only continue if the sibling is a GVS directive AND is an ElseIf/Default
      if (!siblingInstance || !this.isConditionalContinuation(siblingInstance))
        break;

      groupMembers.push(siblingInstance);
      this.processedNodes.add(currentElement); // Mark as handled so it's not processed as a new group
      currentElement = currentElement.nextElementSibling;
    }

    // Create the context once for the whole group
    const runtimeCtx = this.createRuntimeContext(ctx, strategy);

    groupMembers.forEach((member) => {
      (member as any).groupId = groupId;
      const materializedEl = this.createElement(member, ctx, strategy);

      if (materializedEl) {
        if (strategy.name === "inline-js") {
          this.registry.register(groupId, materializedEl as any);
          // Note: In reconcile mode, the Registry calls mount(ctx) later
        } else {
          // ✅ FIX: Provide the context for immediate mounting
          materializedEl.mount(runtimeCtx);
        }
      }
    });
  }

  /**
   * Helper to create the required Runtime Context
   */
  private createRuntimeContext(
    ctx: GvsTemplateContext,
    strategy: GvsConfigStrategy,
  ): GvsRuntimeContext {
    return {
      // Map the controller to the 'state' property as discussed
      state: ctx.controller as Record<string, unknown>,
      runtimes: this.registry,
      config: {
        useInlineJs: strategy.name === "inline-js",
        useTemplate: strategy.name === "template",
      },
      blocks: new Map(),
      switches: new WeakMap(),
      services: {}, // Can be populated from ctx if needed
    };
  }

  private isConditionalContinuation(instance: GvsDirectiveInstance): boolean {
    const name = instance.def.name;
    return name.includes("ElseIf") || name.includes("Default");
  }

  private createElement(
    instance: GvsDirectiveInstance,
    ctx: GvsTemplateContext,
    strategy: GvsConfigStrategy,
  ) {
    // Ensure the compile context knows the strategy for factory.supports()
    (ctx as any).compileCtx = { strategy };

    const factory = this.factories.find((f) =>
      f.supports({
        directive: instance,
        compileCtx: (ctx as any).compileCtx,
      } as any),
    );
    return factory
      ? factory.create({
          anchor: instance.anchor,
          directive: instance,
          compileCtx: (ctx as any).compileCtx,
        } as any)
      : null;
  }

  private resolveStrategy(kind: GvsDirectiveKind): GvsConfigStrategy {
    // Implementation of strategy resolution logic (from previous steps)
    // For now, assuming it returns the 'inline-js' strategy based on your config
    return (
      (window as any).GVS_STRATEGY_MAP?.[kind] || {
        name: "inline-js",
        priority: 1,
      }
    );
  }

  private processStandardDirective(
    instance: GvsDirectiveInstance,
    ctx: GvsTemplateContext,
    strategy: GvsConfigStrategy,
  ) {
    const runtimeCtx = this.createRuntimeContext(ctx, strategy);
    const el = this.createElement(instance, ctx, strategy);

    // ✅ FIX: Provide the context for immediate mounting
    if (el) el.mount(runtimeCtx);

    this.processedNodes.add(instance.anchor);
  }

  public registerFactory(factory: GvsElementFactory): void {
    this.factories.push(factory);
  }
}

```

```ts
// src/CdShell/sys/cd-guig/services/gvs-inline-js-element-factory.service.ts

import {
  GvsElement,
  GvsElementFactory,
  GvsElementFactoryContext,
  GvsDirectiveKind
} from "../models/gvs.model";
import { GvsInlineJsElement } from "./gvs-inline-js-element.service";

export class GvsInlineJsElementFactory implements GvsElementFactory {
  
  /**
   * The Fulcrum check: Does this directiveKind + Strategy name match?
   */
  supports(ctx: GvsElementFactoryContext): boolean {
    const isConditional = ctx.directive.def.kind === GvsDirectiveKind.CONDITIONAL;
    const isInlineStrategy = ctx.compileCtx.strategy?.name === "inline-js";

    console.debug(
      `[GVS][InlineJsFactory] supports: ${isConditional && isInlineStrategy}`,
      { kind: ctx.directive.def.kind, strategy: ctx.compileCtx.strategy?.name }
    );

    return isConditional && isInlineStrategy;
  }

  /**
   * Materialization: Turn the DOM node into a logical InlineJsElement
   */
  create(ctx: GvsElementFactoryContext): GvsElement {
    // 1. Extract the expression from the attribute (e.g., *gvsIf="mode === 'dev'")
    // If it's a gvsDefault, the expression will be null.
    const attr = (ctx.anchor as HTMLElement).getAttribute(ctx.directive.def.selector) 
              || (ctx.anchor as HTMLElement).getAttribute(ctx.directive.def.name);
    
    // 2. Identify the Group ID (to keep If/Else-If together in the Registry)
    // This is usually provided by the GvsPipelineService during the "grouping" phase
    const groupId = (ctx.directive as any).groupId || `grp_${Math.random().toString(36).substr(2, 9)}`;

    this.logCreation(ctx, groupId);

    // 3. Instantiate the OOP Logical Element
    return new GvsInlineJsElement(
      ctx.anchor as HTMLElement, 
      attr, 
      groupId
    ) as unknown as GvsElement; 
  }

  private logCreation(ctx: GvsElementFactoryContext, groupId: string) {
    console.info(
      `%c[GVS][Factory] Materializing Inline-JS Element [Group: ${groupId}]`,
      "color: #2196F3; font-weight: bold",
      ctx.directive.def.name
    );
  }
}
```

```ts
import { IGvsMaterializedElement } from "../models/gvs.model";

export class GvsInlineJsElement implements IGvsMaterializedElement {
  public readonly id: string;
  public readonly anchor: Node;

  constructor(
    public readonly content: HTMLElement,
    public readonly expression: string | null,
    groupId: string
  ) {
    this.id = groupId;
    // 1. Create the persistent anchor
    this.anchor = document.createComment(`gvs-anchor:${this.expression || 'default'}`);
    
    // 2. IMMEDIATE HYGIENE:
    // We must remove the element from the DOM immediately to prevent 
    // "flicker" or multiple branches showing at once.
    if (this.content.parentNode) {
      this.content.parentNode.replaceChild(this.anchor, this.content);
    } else {
      // Graceful Fallback: If no parent yet, we manually remove it
      // so it's ready for the first reconciliation to 'mount' it correctly.
      this.content.remove();
      console.debug("[GVS] Element materialized without parent; awaiting first reconciliation.");
    }
  }

    evaluate(state: any): boolean {
    if (this.expression === null) return true;
    try {
      const resolver = new Function(
        "state",
        `with(state) { return ${this.expression} }`,
      );
      const result = !!resolver(state);
      console.debug(
        `[GVS][Diag] Eval [${this.expression}] -> ${result}`,
        state,
      );
      return result;
    } catch (err) {
      console.error(`[GVS][Diag] Eval Error [${this.expression}]:`, err);
      return false;
    }
  }

  mount(): void {
    if (!this.content.isConnected && this.anchor.parentNode) {
        this.anchor.parentNode.insertBefore(this.content, this.anchor.nextSibling);
    }
  }

  unmount(): void {
    if (this.content.isConnected) {
        this.content.remove();
    }
  }
}

```

```ts
export interface IGvsMaterializedElement {
  readonly id: string;
  readonly anchor: Node;
  readonly expression: string | null; // null for 'else/default'
  
  // Evaluation logic
  evaluate(controller: any): boolean;
  
  // DOM Manipulation
  mount(): void;
  unmount(): void;
}

export interface GvsElementFactory {
  /** Can this factory handle the directive + context? */
  supports(ctx: GvsElementFactoryContext): boolean;

  /** Create the concrete element */
  create(ctx: GvsElementFactoryContext): GvsElement;
}
```

PHASE 2 logs:
Page load process.
Note that all the possible text display on page load instead of the default for mode='dev'.
There could just be a minor issue because it had worked ealier but started failing when some changes were made to address other seperate issues.
```ts
[MenuService] Menu item clicked: 
Object { label: "if-else", itemType: "route", route: "sys/gvs/if-else", template: template(), controller: {…}, moduleId: "gvs-docs", menuId: "menu-item-gvs-docs-if-else" }
index-BNOqwXEd.js:31:5894
[ControllerCacheService][getInstance] start... index-BNOqwXEd.js:22:6771
[ctlSignIn][__deactivate] 01 index-D-zIF3G_.js:28:436
[ControllerCacheService][getOrInitializeController] start... index-BNOqwXEd.js:22:6919
[ControllerCacheService] Creating new instance for: sys/gvs/if-else index-BNOqwXEd.js:22:7103
CdDirectiveBinderService::constructor()/start cd-directive-binder.service-B3nqwSE5.js:1:2099
[Binder] UI-System set to: bootstrap-538 (via window.CD_ACTIVE_UISYSTEM) cd-directive-binder.service-B3nqwSE5.js:1:2305
[ControllerCacheService] Cached instance for sys/gvs/if-else index-BNOqwXEd.js:22:7762
[Binder] bindToDom() start cd-directive-binder.service-B3nqwSE5.js:1:2940
[Binder] bindToDom() completed cd-directive-binder.service-B3nqwSE5.js:1:3342
[ctlGvsDocIfElse.updateCodeVisibility()] start index-DdhTTc-g.js:122:856
showCode = false index-DdhTTc-g.js:122:918
[GVS][MenuService] compile() invoked index-BNOqwXEd.js:31:6991
root: 
<main id="cd-main-content">
index-BNOqwXEd.js:31:7089
controller: 
Object { binder: {…}, showCode: false, mode: "dev" }
index-BNOqwXEd.js:31:7112
controller keys: 
Array(3) [ "binder", "showCode", "mode" ]
​
0: "binder"
​
1: "showCode"
​
2: "mode"
​
length: 3
​
<prototype>: Array []
index-BNOqwXEd.js:31:7141
[GVS][Scanner] Found 3 directive instances. index-BNOqwXEd.js:54:21671
[GVS][Diag] Reconcile Attempt: 
Object { hasCtxRuntimes: true, hasControllerRegistry: false, controllerKeys: (3) […] }
​
controllerKeys: Array(3) [ "binder", "showCode", "mode" ]
​
hasControllerRegistry: false
​
hasCtxRuntimes: true
​
<prototype>: Object { … }
index-BNOqwXEd.js:54:20663
[GVS][Engine] Triggering reconciliation for state: 
Object { binder: {…}, showCode: false, mode: "dev" }
​
binder: Object { uiSystem: "bootstrap-538", hasReboundAfterAdaptor: false, boundOnce: true, … }
​
mode: "dev"
​
showCode: false
​
<prototype>: Object { binder: null, showCode: false, mode: "dev", … }
index-BNOqwXEd.js:54:21371
[MenuService] Awaiting DOM quiescence… index-BNOqwXEd.js:31:7371
[FI] [INFO] [UI-ADAPTER:bootstrap-538] map:concept [Bootstrap538Adapter] mapTabs() undefined index-BNOqwXEd.js:37:1940
[MenuService] DOM stabilized index-BNOqwXEd.js:31:7481
[Binder] DOM_STABLE received — rebinding deterministically 
Object { controller: "Object", uiSystem: "bootstrap-538" }
cd-directive-binder.service-B3nqwSE5.js:1:2653
[Binder] bindToDom() start cd-directive-binder.service-B3nqwSE5.js:1:2940
[Binder] bindToDom() completed cd-directive-binder.service-B3nqwSE5.js:1:3342
```

PHASE 3 LOGS:
'Prod' button is clicked.
Visually nothing happens but below are log details.
Perhaps we need strategic loging around reconciliation process.
```log
[ctlGvsDocIfElse.setMode()] mode = prod index-DdhTTc-g.js:122:443
[GVS][Diag] Reconcile Attempt: 
Object { hasCtxRuntimes: false, hasControllerRegistry: false, controllerKeys: (3) […] }
index-BNOqwXEd.js:54:20663
[GVS][Engine] Reconcile skipped: No registry found. index-BNOqwXEd.js:54:21065
```

////////////////////////////////////////////////////////////

There does not seem to be any effect.
Do we strategize further logs to acertain the actual cause or bahaviour of the codes we have just implemented.
```log

[MenuService] Menu item clicked: 
Object { label: "if-else", itemType: "route", route: "sys/gvs/if-else", template: template(), controller: {…}, moduleId: "gvs-docs", menuId: "menu-item-gvs-docs-if-else" }
index-Ce7OdAaq.js:31:5894
[ControllerCacheService][getInstance] start... index-Ce7OdAaq.js:22:6771
[ctlSignIn][__deactivate] 01 index-D-zIF3G_.js:28:436
[ControllerCacheService][getOrInitializeController] start... index-Ce7OdAaq.js:22:6919
[ControllerCacheService] Creating new instance for: sys/gvs/if-else index-Ce7OdAaq.js:22:7103
CdDirectiveBinderService::constructor()/start cd-directive-binder.service-B3nqwSE5.js:1:2099
[Binder] UI-System set to: bootstrap-538 (via window.CD_ACTIVE_UISYSTEM) cd-directive-binder.service-B3nqwSE5.js:1:2305
[ControllerCacheService] Cached instance for sys/gvs/if-else index-Ce7OdAaq.js:22:7762
[Binder] bindToDom() start cd-directive-binder.service-B3nqwSE5.js:1:2940
[Binder] bindToDom() completed cd-directive-binder.service-B3nqwSE5.js:1:3342
[ctlGvsDocIfElse.updateCodeVisibility()] start index-C74srj_z.js:122:882
showCode = false index-C74srj_z.js:122:944
[GVS][MenuService] compile() invoked index-Ce7OdAaq.js:31:6991
root: 
<main id="cd-main-content">
index-Ce7OdAaq.js:31:7089
controller: 
Object { binder: {…}, showCode: false, mode: "dev" }
index-Ce7OdAaq.js:31:7112
controller keys: 
Array(3) [ "binder", "showCode", "mode" ]
index-Ce7OdAaq.js:31:7141
[GVS][Scanner] Found 3 directive instances. index-Ce7OdAaq.js:54:22677
[GVS][Pipeline] Checking instance: gvsIf 
Object { def: {…} }
​
def: Object { name: "gvsIf", selector: "[\\*gvsif], [\\*gvsIf]", kind: "conditional", … }
​
​
kind: "conditional"
​
​
name: "gvsIf"
​
​
selector: "[\\*gvsif], [\\*gvsIf]"
​
​
stage: "structure"
​
​
<prototype>: Object { … }
​
<prototype>: Object { … }
index-Ce7OdAaq.js:54:7146
[GVS][Pipeline] Factory found: NONE index-Ce7OdAaq.js:54:7395
[GVS][Diag] Reconcile Attempt: 
Object { hasCtxRuntimes: true, hasControllerRegistry: false, controllerKeys: (3) […] }
​
controllerKeys: Array(3) [ "binder", "showCode", "mode" ]
​
hasControllerRegistry: false
​
hasCtxRuntimes: true
​
<prototype>: Object { … }
index-Ce7OdAaq.js:54:21669
[GVS][Engine] Triggering reconciliation for state: 
Object { binder: {…}, showCode: false, mode: "dev" }
index-Ce7OdAaq.js:54:22377
[GVS][Registry] reconcileAll index-Ce7OdAaq.js:54:9310
[GVS][Registry] Groups count: 0 index-Ce7OdAaq.js:54:9400
[GVS][Registry] Reconcile state: 
Object { binder: {…}, showCode: false, mode: "dev" }
index-Ce7OdAaq.js:54:9464
[MenuService] Awaiting DOM quiescence… index-Ce7OdAaq.js:31:7371
[FI] [INFO] [UI-ADAPTER:bootstrap-538] map:concept [Bootstrap538Adapter] mapTabs() undefined index-Ce7OdAaq.js:37:1940
[MenuService] DOM stabilized index-Ce7OdAaq.js:31:7481
[Binder] DOM_STABLE received — rebinding deterministically 
Object { controller: "Object", uiSystem: "bootstrap-538" }
cd-directive-binder.service-B3nqwSE5.js:1:2653
[Binder] bindToDom() start cd-directive-binder.service-B3nqwSE5.js:1:2940
[Binder] bindToDom() completed cd-directive-binder.service-B3nqwSE5.js:1:3342
```

///////////////////////////////////////////////////
Lets take some time to walk through this with caution.
Comment on proposed Directive Definition
```ts
{
  name: "gvsIf",
  selector: "[\\*gvsif], [\\*gvsIf]",
  kind: "conditional",
  strategy: "inline-js" // <--- Be EXPLICIT here
}
```
Unfortunatly this may not make good meaning based on what strategy means in the system.
strategy is a variable meaning the strategy adopted to process directives at a given time.
So unless we have some property like currentStrategy.
But again, we may not reduce strategy to a string loosely.
We would rather then say currentStrategyName: "inline-js".
Another dimension is that when one configures current strategy, there are more than one field to set.
Hence "we may not reduce strategy to a string loosely".
To specify strategy, GvsConfigStrategy is used.
It is the interface used to specify strategy in the configurations.
Note that one can spacify as strategy for a given scope. 

Below are some relevant interfaces.
```ts
export interface GvsDirectiveDef {
  /** Logical name used internally & for diagnostics */
  readonly name: string;

  /** CSS selector used during DOM scanning */
  readonly selector: string;

  /** Semantic category (loop, conditional, etc.) */
  readonly kind: GvsDirectiveKind;

  /** Compilation phase in which this directive participates */
  readonly stage: GvsCompileStage;
}
```


```ts
export interface IGvsShellConfig {
  availableStrategies: GvsConfigStrategy[];
}

export interface GvsConfigStrategy {
  name: string;
  ready: boolean;
  priority: number;

  directiveScope: Partial<Record<GvsDirectiveKind, OperationScope>>;
}

export enum GvsDirectiveKind {
  BLOCK = "block",
  CONDITIONAL = "conditional",
  LOOP = "loop",
  FRAGMENT = "fragment",
  SLOT = "slot",
  EVENT = "event",
}

export enum OperationScope {
  Global = "Global",
  GvsDirectiveKind = "GvsDirectiveKind",
  GvsDirective = "GvsDirective",
}
```

//////////////////////////////////////////////

That is good direction.
Just not to duplicate effort, below are two interfaces that have 'supports'x.
There may be some opportunity to use what exists.
Besides that, I have shared gvs.model.ts which consolidates all the existing interfaces.
You may find something that can be reused as is or something that can be modified for extended use.

```ts
export interface GvsCompileStrategy {
  readonly name: string;
  readonly ready: boolean;

  supportsDirective(def: GvsDirectiveDef): boolean;
  createElement(ctx: GvsElementFactoryContext): GvsElement;
}

export interface GvsElementFactory {
  /** Can this factory handle the directive + context? */
  supports(ctx: GvsElementFactoryContext): boolean;

  /** Create the concrete element */
  create(ctx: GvsElementFactoryContext): GvsElement;
}
```

Full list of interfaces
```ts
export interface IGvsShellConfig {
  availableStrategies: GvsConfigStrategy[];
}

export interface GvsConfigStrategy {
  name: string;
  ready: boolean;
  priority: number;

  directiveScope: Partial<Record<GvsDirectiveKind, OperationScope>>;
}

export enum OperationScope {
  Global = "Global",
  GvsDirectiveKind = "GvsDirectiveKind",
  GvsDirective = "GvsDirective",
}

export interface GvsResolvedStrategy {
  name: string;
  mode: "compile" | "runtime";
}

export enum GvsDirectiveKind {
  BLOCK = "block",
  CONDITIONAL = "conditional",
  LOOP = "loop",
  FRAGMENT = "fragment",
  SLOT = "slot",
  EVENT = "event",
}

export interface GvsAttrOptions {
  structural?: boolean;
  event?: boolean;
  binding?: boolean;

  /** Explicit override (rare) */
  syntax?: "*" | "()" | "[]";
}

export enum GvsCompileStage {
  STRUCTURE = "structure",
  BINDING = "binding",
  INTERPOLATION = "interpolation",
}

export interface GvsCompileContext {
  /** Generate a globally unique element id */
  nextId(): string;

  /** Active compilation strategy (template / inline-js / etc) */
  strategy?: GvsCompileStrategy;

  /** Emit compile-time diagnostics */
  report(issue: GvsCompileIssue): void;

  /** Register an element for later resolution (e.g. conditionals) */
  registerElement(el: GvsElement): void;
}

// export type GvsCompileStrategy = "useTemplate" | "useInlineJs";
export interface GvsCompileStrategy {
  readonly name: string;
  readonly ready: boolean;

  supportsDirective(def: GvsDirectiveDef): boolean;
  createElement(ctx: GvsElementFactoryContext): GvsElement;
}

export interface GvsFeatureFlag {
  enabled: boolean;
  ready: boolean;
  reason?: string;
}

export interface GvsCompileIssue {
  level: "error" | "warning" | "info";
  message: string;
  elementId?: string;
  directiveKind?: GvsDirectiveKind;
}

export interface GvsTemplateContext {
  root: HTMLElement;
  controller: unknown;

  /** Runtime registry populated during compilation */
  runtimes?: GvsRuntimeRegistry;
}

export interface GvsBlockRef {
  name: string;
  template: HTMLTemplateElement;
}

export interface GvsRuntimeContext {
  blocks: Map<string, GvsBlockRef>;
  switches: WeakMap<HTMLElement, GvsSwitchGroup>;

  /** Runtime configuration flags */
  config: GvsRuntimeConfig;

  /** Application state / data scope */
  state: Record<string, unknown>;

  /** Runtime registry */
  runtimes: GvsRuntimeRegistry;

  /** Dependency injection or services */
  services?: Record<string, unknown>;
}


export interface GvsRuntimeConfig {
  /** Enable inline JS rendering strategy */
  useInlineJs?: boolean;

  /** Enable template-based rendering strategy */
  useTemplate?: boolean;

  /** Reserved for experimental strategies */
  [key: string]: unknown;
}

export interface GvsRuntimeRegistry {
  /** Conditional runtimes */
  conditionals: Set<GvsConditionalRuntime>;

  /** (future) Loop runtimes */
  // loops: Set<GvsLoopRuntime>;

  /** (future) Switch runtimes */
  // switches: Set<GvsSwitchRuntime>;

  /** Reconcile all runtimes */
  reconcileAll(ctx: GvsRuntimeContext): void;

  /** Dispose all runtimes */
  disposeAll(): void;
}

export interface IGvsMaterializedElement {
  readonly id: string;
  readonly anchor: Node;
  readonly expression: string | null; // null for 'else/default'
  
  // Evaluation logic
  evaluate(controller: any): boolean;
  
  // DOM Manipulation
  mount(): void;
  unmount(): void;
}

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

export interface GvsScope {
  $parent?: GvsScope;
  [key: string]: any;
}

export interface GvsDirective {
  readonly def: GvsDirectiveDef;

  compile(ctx: GvsTemplateContext, runtime: GvsRuntimeContext): void;
}

export interface GvsDirectiveInstance {
  readonly def: GvsDirectiveDef;
  readonly anchor: Node;

  /** Conditional participation metadata */
  readonly conditional?: GvsConditionalParticipation;
}

export interface GvsDirectiveHandler {
  selector: string;
  expand(el: HTMLElement, scope: GvsScope, controller: any): void;
}

export interface GvsDirectiveDef {
  /** Logical name used internally & for diagnostics */
  readonly name: string;

  /** CSS selector used during DOM scanning */
  readonly selector: string;

  /** Semantic category (loop, conditional, etc.) */
  readonly kind: GvsDirectiveKind;

  /** Compilation phase in which this directive participates */
  readonly stage: GvsCompileStage;
}

export interface GvsBlockRegistry {
  register(name: string, el: HTMLElement): void;
  get(name: string): HTMLElement | undefined;
}

export type GvsConditionalGroupId = string;

export enum GvsConditionalBranchKind {
  IF = "if",
  ELSE_IF = "else-if",
  ELSE = "else",
}

export interface GvsConditionalBranchDescriptor {
  /** Branch classification */
  kind: GvsConditionalBranchKind;

  /** Original expression (undefined for ELSE) */
  expression?: string;

  /** Precompiled predicate (strategy-specific) */
  predicate?: (ctx: GvsRuntimeContext) => boolean;

  /** Element(s) controlled by this branch */
  elements: GvsElement[];

  /** Stable ordering within the group */
  index: number;
}


export interface GvsConditionalDescriptor {
  /** Stable identity for diagnostics & grouping */
  readonly id: GvsConditionalGroupId;

  /** Branches in evaluation order */
  readonly branches: readonly GvsConditionalBranchDescriptor[];

  /** Compilation semantics */
  readonly semantics: {
    exclusive: true;
    ordered: true;
    allowDefault: boolean;
  };

  /** Pure resolution (no DOM, no state) */
  resolve(ctx: GvsRuntimeContext): GvsConditionalBranchDescriptor | null;
}

export interface GvsConditionalParticipation {
  /** Owning conditional group */
  readonly groupId: GvsConditionalGroupId;

  /** Branch this element belongs to */
  readonly branchKind: GvsConditionalBranchKind;

  /** Branch index (stable ordering) */
  readonly branchIndex: number;
}

export interface GvsIfExpression {
  condition: string;
  elseBlock?: string;
}

export interface GvsIfChain {
  branches: {
    condition?: string; // undefined = else
    element: HTMLElement;
  }[];
}

export interface GvsSwitchGroup {
  value: any;
  matched: boolean;
  defaultBlock?: HTMLElement;
}

export interface GvsSlot {
  name: string;
  element: HTMLElement;
}

export interface GvsSlotRegistry {
  slots: Map<string, HTMLElement>;
  providers: Map<string, HTMLElement[]>;
}

export interface GvsForExpr {
  itemVar: string;
  iterableExpr: string;
  indexAlias?: string;
}

export interface GvsDirectiveRegistryEntry {
  directive: GvsDirective;
  stage: GvsCompileStage;
  order: number;
}

// src/CdShell/sys/cd-guig/models/gvs-debug.model.ts

export enum GvsDebugLevel {
  NONE = 0,
  STAGE = 1,
  DIRECTIVE = 2,
  DOM = 3,
  VERBOSE = 4,
}

export interface GvsDebugConfig {
  enabled: boolean;
  level: GvsDebugLevel;
}

export interface GvsTraceEvent {
  timestamp: number;
  stage: GvsCompileStage;
  directive: string;
  selector?: string;
  message: string;
  durationMs?: number;
  elementCount?: number;
}

export interface GvsElement {
  id: string;
  kind: GvsDirectiveKind;

  /** Conditional participation (if any) */
  conditional?: GvsConditionalParticipation;

  anchor: Node;

  mount(ctx: GvsRuntimeContext): void;
  update?(ctx: GvsRuntimeContext): void;
  unmount(): void;
}

export type GvsConditionalRole = "if" | "else" | "default";

export type GvsConditionalEval =
  | "expression" // evaluate an expression
  | "fallback"; // no condition, depends on group state


export interface GvsElementFactoryContext {
  directive: GvsDirectiveInstance;
  compileCtx: GvsCompileContext;
  runtimeCtx: GvsRuntimeContext;

  anchor: Node;

  /** Resolved conditional participation */
  conditional?: GvsConditionalParticipation;
}

export interface GvsElementFactory {
  /** Can this factory handle the directive + context? */
  supports(ctx: GvsElementFactoryContext): boolean;

  /** Create the concrete element */
  create(ctx: GvsElementFactoryContext): GvsElement;
}

export interface GvsConditionalElement extends GvsElement {
  test(ctx: GvsRuntimeContext): boolean;
  priority: number; // if=0, elseIf=1, default=99
}

export interface GvsConditionalMeta {
  groupId: string;
  order: number; // evaluation order
  predicate?: () => boolean;
  isDefault?: boolean;
}

export interface GvsConditionalElementResolver {
  resolve(elements: GvsElement[], runtime: GvsRuntimeContext): void;
}

// Replaced by GvsConditionalDescriptorBuilder:
// --------------------------------------------
/** @deprecated — do not use */
export interface GvsConditionalGroupBuilder {
  build(ctx: GvsTemplateContext): void;
}

export interface GvsConditionalDescriptorBuilder {
  readonly id: GvsConditionalGroupId;

  addElement(participation: GvsConditionalParticipation, el: GvsElement): void;

  build(strategy: GvsCompileStrategy): GvsConditionalDescriptor;
}

export interface GvsConditionalCompileMeta {
  groupId: string;
  order: number;
  role: "if" | "else" | "default";
  expression?: string;
}

export interface GvsConditionalGroup {
  groupId: string;
  branches: GvsConditionalElement[];
}

export interface GvsDomBindingController {
  binder?: {
    registerDomListener(
      el: Element,
      event: string,
      listener: EventListener,
    ): void;
  };
}

```

/////////////////////////////////////
As you propose GvsInlineJsElementFactory, this is an existing one for your consideration.
```ts
export class GvsInlineJsElementFactory implements GvsElementFactory {
  /**
   * The Fulcrum check: Does this directiveKind + Strategy name match?
   */
  supports(config: any): boolean {
    // Add defensive logging to see what the config actually looks like
    const isMatch =
      config.kind === "conditional" &&
      (config.strategy === "inline-js" ||
        config.strategy === "js" ||
        !config.strategy);

    if (!isMatch) {
      console.warn("[GVS][Factory] Support check failed for config:", config);
    }

    return isMatch;
  }

  /**
   * Materialization: Turn the DOM node into a logical InlineJsElement
   */
  create(ctx: GvsElementFactoryContext): GvsElement {
    console.debug(
      "[GVS][InlineJsFactory] Creating InlineJsElement for directive:",
      ctx.directive.def.name,
    );
    // 1. Extract the expression from the attribute (e.g., *gvsIf="mode === 'dev'")
    // If it's a gvsDefault, the expression will be null.
    const attr =
      (ctx.anchor as HTMLElement).getAttribute(ctx.directive.def.selector) ||
      (ctx.anchor as HTMLElement).getAttribute(ctx.directive.def.name);

    // 2. Identify the Group ID (to keep If/Else-If together in the Registry)
    // This is usually provided by the GvsPipelineService during the "grouping" phase
    const groupId =
      (ctx.directive as any).groupId ||
      `grp_${Math.random().toString(36).substr(2, 9)}`;

    this.logCreation(ctx, groupId);

    // 3. Instantiate the OOP Logical Element
    return new GvsInlineJsElement(
      ctx.anchor as HTMLElement,
      attr,
      groupId,
    ) as unknown as GvsElement;
  }

  private logCreation(ctx: GvsElementFactoryContext, groupId: string) {
    console.info(
      `%c[GVS][Factory] Materializing Inline-JS Element [Group: ${groupId}]`,
      "color: #2196F3; font-weight: bold",
      ctx.directive.def.name,
    );
  }
}
```

```ts
// src/CdShell/sys/cd-guig/factories/gvs-inline-js-element-factory.ts

export class GvsInlineJsElementFactory implements GvsElementFactory {
  /**
   * Safe, explicit check using your model's GvsElementFactoryContext.
   */
  supports(ctx: GvsElementFactoryContext): boolean {
    // 1. Check if the active compile strategy is 'inline-js'
    const isCorrectStrategy = ctx.compileCtx.strategy?.name === 'inline-js';

    // 2. Ensure it's a structural/conditional directive this factory can build
    const isConditional = ctx.directive.def.kind === GvsDirectiveKind.CONDITIONAL;

    console.debug(`[GVS][Diag] Factory supports check:`, { 
        strategy: ctx.compileCtx.strategy?.name, 
        isCorrectStrategy, 
        isConditional 
    });

    return isCorrectStrategy && isConditional;
  }

  create(ctx: GvsElementFactoryContext): GvsElement {
    // Note: GvsInlineJsElement will now implement your 'GvsElement' interface
    return new GvsInlineJsElement(
      ctx.directive, // Pass the instance
      ctx.anchor,    // Use the anchor from context
      ctx.compileCtx // Use context for ID generation
    );
  }
}
```

/////////////////////////////////////////

const pipeline = new GvsPipelineService(registry, compileCtx);
Error:
Argument of type 'GvsCompileContext' is not assignable to parameter of type 'Console'.
  Type 'GvsCompileContext' is missing the following properties from type 'Console': assert, clear, count, countReset, and 19 more.ts(2345

Legacy equivalent:
const pipeline = new GvsPipelineService(registry, console);

Below is the current definition of GvsPipelineSersvice.constructor()
```ts
constructor(
    private readonly registry: GvsRuntimeRegistryImpl,
    private readonly logger = console,
  ) {}
```

////////////////////////////////////////////////
Yes please. Below is the current state
```ts
// src/CdShell/sys/cd-guig/services/gvs-runtime.service.ts

import {
  GvsDirectiveInstance,
  GvsTemplateContext,
  GvsDirectiveKind,
  GvsConfigStrategy,
  OperationScope,
  GvsElementFactory,
  GvsRuntimeContext,
} from "../models/gvs.model";
import { GvsDirectiveRegistryService } from "./gvs-directive-registry.service";
import { GvsRuntimeRegistryImpl } from "./gvs-runtime-registry-impl.service";

export class GvsPipelineService {
  private factories: GvsElementFactory[] = [];
  private processedNodes = new Set<Node>(); // Prevent double-processing siblings

  constructor(
    private readonly registry: GvsRuntimeRegistryImpl,
    private readonly logger = console,
  ) {}

  public run(instances: GvsDirectiveInstance[], ctx: GvsTemplateContext): void {
    this.processedNodes.clear();

    for (const instance of instances) {
      if (this.processedNodes.has(instance.anchor)) continue;

      // DIAGNOSTIC 1: What is the config for this instance?
      const config = GvsDirectiveRegistryService.resolve(instance.def);
      console.log(
        `[GVS][Pipeline] Checking instance: ${instance.def.name}`,
        config,
      );

      // Determine kind/strategy up-front so we can construct a factory context
      const kind = instance.def.kind;
      const strategy = this.resolveStrategy(kind);

      // Build a minimal factory context that matches GvsElementFactoryContext shape
      const factoryCtx = {
        directive: instance,
        compileCtx: { strategy },
        runtimeCtx: this.createRuntimeContext(ctx, strategy),
        anchor: instance.anchor,
      } as any;

      // DIAGNOSTIC 2: Can any factory handle this?
      const factory = this.factories.find((f) => f.supports(factoryCtx));
      console.log(
        `[GVS][Pipeline] Factory found:`,
        factory?.constructor.name || "NONE",
      );

      if (this.processedNodes.has(instance.anchor)) continue;

      if (config.def.kind === "conditional") {
        this.processConditionalGroup(instance, instances, ctx, strategy);
      }

      if (kind === GvsDirectiveKind.CONDITIONAL) {
        this.processConditionalGroup(instance, instances, ctx, strategy);
      } else {
        this.processStandardDirective(instance, ctx, strategy);
      }
    }
  }

  /**
   * 🛡️ THE GROUPING LOGIC
   * Finds all related conditional branches and assigns them a shared Group ID.
   */

  private processConditionalGroup(
    startInstance: GvsDirectiveInstance,
    allInstances: GvsDirectiveInstance[],
    ctx: GvsTemplateContext,
    strategy: GvsConfigStrategy,
  ): void {
    const groupId = `grp_${Math.random().toString(36).substring(2, 9)}`;
    const groupMembers: GvsDirectiveInstance[] = [startInstance];

    let currentElement = (startInstance.anchor as HTMLElement)
      .nextElementSibling;

    while (currentElement) {
      // We must find the instance that matches this specific DOM element
      const siblingInstance = allInstances.find(
        (i) => i.anchor === currentElement,
      );

      // Only continue if the sibling is a GVS directive AND is an ElseIf/Default
      if (!siblingInstance || !this.isConditionalContinuation(siblingInstance))
        break;

      groupMembers.push(siblingInstance);
      this.processedNodes.add(currentElement); // Mark as handled so it's not processed as a new group
      currentElement = currentElement.nextElementSibling;
    }

    // Create the context once for the whole group
    const runtimeCtx = this.createRuntimeContext(ctx, strategy);

    groupMembers.forEach((member) => {
      (member as any).groupId = groupId;
      const materializedEl = this.createElement(member, ctx, strategy);

      if (materializedEl) {
        if (strategy.name === "inline-js") {
          this.registry.register(groupId, materializedEl as any);
          // Note: In reconcile mode, the Registry calls mount(ctx) later
        } else {
          // ✅ FIX: Provide the context for immediate mounting
          materializedEl.mount(runtimeCtx);
        }
      }
    });
  }

  /**
   * Helper to create the required Runtime Context
   */
  private createRuntimeContext(
    ctx: GvsTemplateContext,
    strategy: GvsConfigStrategy,
  ): GvsRuntimeContext {
    return {
      // Map the controller to the 'state' property as discussed
      state: ctx.controller as Record<string, unknown>,
      runtimes: this.registry,
      config: {
        useInlineJs: strategy.name === "inline-js",
        useTemplate: strategy.name === "template",
      },
      blocks: new Map(),
      switches: new WeakMap(),
      services: {}, // Can be populated from ctx if needed
    };
  }

  private isConditionalContinuation(instance: GvsDirectiveInstance): boolean {
    const name = instance.def.name;
    return name.includes("ElseIf") || name.includes("Default");
  }

  private createElement(
    instance: GvsDirectiveInstance,
    ctx: GvsTemplateContext,
    strategy: GvsConfigStrategy,
  ) {
    // Ensure the compile context knows the strategy for factory.supports()
    (ctx as any).compileCtx = { strategy };

    const factory = this.factories.find((f) =>
      f.supports({
        directive: instance,
        compileCtx: (ctx as any).compileCtx,
      } as any),
    );
    return factory
      ? factory.create({
          anchor: instance.anchor,
          directive: instance,
          compileCtx: (ctx as any).compileCtx,
        } as any)
      : null;
  }

  private resolveStrategy(kind: GvsDirectiveKind): GvsConfigStrategy {
    // Implementation of strategy resolution logic (from previous steps)
    // For now, assuming it returns the 'inline-js' strategy based on your config
    return (
      (window as any).GVS_STRATEGY_MAP?.[kind] || {
        name: "inline-js",
        priority: 1,
      }
    );
  }

  private processStandardDirective(
    instance: GvsDirectiveInstance,
    ctx: GvsTemplateContext,
    strategy: GvsConfigStrategy,
  ) {
    const runtimeCtx = this.createRuntimeContext(ctx, strategy);
    const el = this.createElement(instance, ctx, strategy);

    // ✅ FIX: Provide the context for immediate mounting
    if (el) el.mount(runtimeCtx);

    this.processedNodes.add(instance.anchor);
  }

  public registerFactory(factory: GvsElementFactory): void {
    console.debug(
      "[GVS][Pipeline] Registering factory:",
      factory.constructor.name,
    );
    this.factories.push(factory);
  }
}

```

/////////////////////////////////////////////
When I replace the existing version with the one you have proposed, it goes back to the old issue where all options are displayed on page load.
You can revisit the proposal.
Existing version
```ts
reconcileAll(ctx: GvsRuntimeContext): void {
    console.groupCollapsed(
      "%c[GVS][Registry] reconcileAll",
      "color:#4CAF50;font-weight:bold",
    );

    console.debug("[GVS][Registry] Groups count:", this.groups.size);
    console.debug("[GVS][Registry] Reconcile state:", ctx.state);

    this.groups.forEach((elements, groupId) => {
      console.groupCollapsed(`[GVS][Registry][Group ${groupId}]`);

      let matched = false;

      for (const el of elements) {
        const result = el.evaluate(ctx.state);
        const isMatch = !matched && result;

        console.debug("[GVS][Eval]", {
          directive: el.id ?? el.expression,
          evaluated: result,
          matchedBefore: matched,
          willMount: isMatch,
        });

        if (isMatch) {
          el.mount();
          matched = true;
        } else {
          el.unmount();
        }
      }

      if (!matched) {
        console.warn(
          `[GVS][Registry][Group ${groupId}] No directive matched state`,
        );
      }

      console.groupEnd();
    });

    console.groupEnd();
  }
```

//////////////////////////////////

For the first time we have a successfull gvs conditional demo working as expected.
Optimization can follow later.
For now we need to have very clear documentation on how the process is built.

So far we have only worked with two diagrams. But they are supposed to be 3 that are related.
Below is the 3 sets of PHASES.

PROCESS PHASES:

PHASE 1 (System Boot)
1. Main.run()
2. SysCacheService
3. GvsService
3. MenuService.loadResource()
4. Default page loaded

PHASE 2 (Page load via menu)
1. MenuService.loadResource() triggers GvsService.compile(ctx).
2. GvsService initializes a Scoped Registry and "tags" the Controller with it for future reference.
3. GvsScanner traverses the DOM, finding three instances: *gvsIf, *gvsElseIf, and *gvsDefault.
4. GvsPipeline performs a Sibling Scan. It realizes these three belong together and assigns them a shared groupId.
5. GvsInlineJsElementFactory is invoked. It creates three GvsInlineJsElements.
6. GvsInlineJsElement (Constructor): This is critical. Each element creates a DOM Anchor (comment node) and replaces the original div in the DOM with that anchor. The original div is now held "in memory."
7. Reconcile: The engine evaluates the current state (mode: 'dev'). It finds the "Dev" element, sees it evaluates to true, and calls .mount(), inserting it back into the DOM next to its anchor.

PHASE 3 (Switch Condition)
1. User clicks "Prod": The CdDirectiveBinder invokes controller.setMode('prod').
2. State Mutation: this.mode changes to 'prod'.
3. Reconcile Call: The controller calls GvsTemplateEngineService.reconcile().
4. Registry Recovery: The engine looks at the Controller to find the __gvsRegistry attached during Case 1.
5. Evaluation Loop: The Registry iterates through all managed elements:
6. Dev Element: evaluate('prod') returns false -> calls .unmount() (removes div from DOM).
7. Prod Element: evaluate('prod') returns true -> calls .mount() (inserts div into DOM).
8. Default Element: Evaluation logic determines it should stay unmounted.

What follows is the last version of the documentation.
I need you to do one that covers the state of the system as it is now:
- first bring out the the 3 phases clearly
- update all the architectural update that we did after the last document update. For example, remember we needed a more descriptive interface for directives and we ended up adopting GvsElementFactoryContext. This is an example among countable.
- This version should be considered conclusive in laying out the fundumentals but should be as detailed as possible.
- sequence diagrams should act as condensed version of the whole picture.

---

## 3. GVS DIRECTIVE PROCESSING

---

### Case 1: PHASE 2 (Page load via menu) / (Materialization)

When the route changes to `sys/gvs/if-else`, the system performs a one-time "Materialization" to turn raw HTML into managed logical elements.

### The Process

1. **MenuService** triggers `GvsService.compile(ctx)`.
2. **GvsService** initializes a **Scoped Registry** and "tags" the **Controller** with it for future reference.
3. **GvsScanner** GvsTemplateEngineService.scanDirectives() traverses the DOM, finding three instances: `*gvsIf`, `*gvsElseIf`, and `*gvsDefault`.
4. **GvsPipeline** performs a **Sibling Scan**. It realizes these three belong together and assigns them a shared `groupId`.
5. **GvsInlineJsElementFactory** is invoked. It creates three **GvsInlineJsElements**.
6. **GvsInlineJsElement (Constructor)**: This is critical. Each element creates a DOM **Anchor** (comment node) and replaces the original `div` in the DOM with that anchor. The original `div` is now held "in memory."
7. **Reconcile**: The engine evaluates the current state (`mode: 'dev'`). It finds the "Dev" element, sees it evaluates to `true`, and calls `.mount()`, inserting it back into the DOM next to its anchor.

## 1. Phase 2: Materialization (Page Load)

In this phase, the system performs a one-time "up-conversion" of static HTML into smart, managed objects.

### Literature

The process begins when `GvsService.compile` is invoked. The key architectural shift here is the **detachment** of the DOM. Instead of leaving the `div` in the document, the `GvsInlineJsElement` constructor physically removes it and replaces it with a `Comment` node (the **Anchor**). This ensures that the original template is preserved in memory, safe from accidental modification by other scripts.

### Mermaid Sequence Code

```mermaid
sequenceDiagram
    participant M as MenuService
    participant S as GvsService
    participant P as GvsPipeline
    participant F as GvsFactory
    participant E as GvsInlineJsElement
    participant D as DOM

    M->>S: compile(ctx)
    S->>S: Create & Link __gvsRegistry to Controller
    S->>P: run(instances)
    loop For Each Directive Instance
        P->>F: createElement(ctx)
        F->>E: new GvsInlineJsElement()
        E->>D: createComment (Anchor)
        E->>D: replaceChild(Anchor, OriginalHTML)
        E-->>F: materializedElement
        F-->>P: materializedElement
    end
    P->>S: Registration Complete
    S->>S: Initial reconcile()

```

---

### Case 2: PHASE 3  (Button Click (Switch Condition) / Reconciliation)

Once the page is loaded, we no longer want to scan the DOM. We want to reactively update the existing elements.

### The Process

1. **User clicks "Prod"**: The **CdDirectiveBinder** invokes `controller.setMode('prod')`.
2. **State Mutation**: `this.mode` changes to `'prod'`.
3. **Reconcile Call**: The controller calls `GvsTemplateEngineService.reconcile()`.
4. **Registry Recovery**: The engine looks at the **Controller** to find the `__gvsRegistry` attached during Case 1.
5. **Evaluation Loop**: The Registry iterates through all managed elements:
* **Dev Element**: `evaluate('prod')` returns `false` -> calls `.unmount()` (removes `div` from DOM).
* **Prod Element**: `evaluate('prod')` returns `true` -> calls `.mount()` (inserts `div` into DOM).
* **Default Element**: Evaluation logic determines it should stay unmounted.



---

## Role of Key Classes

| Class | Responsibility |
| --- | --- |
| **GvsService** | The Entry Point. Orchestrates the creation of the scoped registry and ensures the Controller and Pipeline are linked. |
| **GvsPipelineService** | The "Fulcrum." Responsible for the **Sibling Scan** to group `if/else` chains so they share a single logical state. |
| **GvsRuntimeRegistryImpl** | The "Brain." Stores the materialized elements and knows how to iterate through them during reconciliation. |
| **GvsInlineJsElement** | The "Worker." Holds the reference to the original HTML and the DOM Anchor. Performs the physical `.mount()` and `.unmount()`. |
| **GvsTemplateEngineService** | The "Orchestrator." Provides the public `compile` and `reconcile` APIs used by the rest of the application. |


## 2. Phase 2: Reconciliation (Interaction)

This phase is triggered by user events. It represents the "Reactive" side of the GVS engine.

### Literature

Reconciliation is designed for **O(1) to O(n)** efficiency. Because the elements are already materialized, the engine does not look at the DOM. It simply iterates through the `__gvsRegistry` stored on the controller. The **"Fulcrum"** logic ensures that if we are switching from "Dev" to "Prod", the "Dev" element knows how to `unmount()` itself and the "Prod" element knows how to `mount()` itself relative to its unique anchor.

### Mermaid Sequence Code

```mermaid
sequenceDiagram
    participant C as Controller
    participant E as GvsEngine
    participant R as GvsRegistry
    participant EL as GvsInlineJsElement
    participant D as DOM

    C->>C: setMode('prod')
    C->>E: reconcile(ctx)
    E->>C: Look for __gvsRegistry
    C-->>E: returns Registry Instance
    E->>R: evaluateAll(state)
    loop For Each Managed Element
        R->>EL: evaluate(state)
        alt result is true
            EL->>D: mount() (Insert after Anchor)
        else result is false
            EL->>D: unmount() (Remove from DOM)
        end
    end

```

---

## Current Problem & Suspected Areas

Based on the logs, the "Circuit" is broken at the **Handshake** between Case 1 and Case 2.

### 1. The "Orphaned Registry" (Major Blocker)

* **The Symptom**: Logs show `hasControllerRegistry: false` during `setMode`.
* **The Issue**: In `GvsService.compile`, the registry is created and used locally, but it is not being successfully assigned to the controller instance (`controller.__gvsRegistry = ctx.runtimes`).
* **Result**: When `reconcile` is called later, it looks at a "clean" controller with no registry and skips the update.

### 2. Constructor "Hygiene" (Visual Issue)

* **The Symptom**: All options display on page load.
* **The Issue**: The `GvsInlineJsElement` constructor is likely failing to execute `replaceChild`.
* **Suspected Area**: If the scanner finds the nodes before they are fully attached to the `main` content parent, `parentNode` is null, and the original HTML is never swapped for an anchor.

### 3. API Mapping

* **The Symptom**: `reconcile is not a function`.
* **The Issue**: Static methods on classes are not automatically global.
* **Suspected Area**: `GvsService.init` needs to explicitly map `GvsTemplateEngineService.reconcile` to the `window` object to ensure the controller can find it.

///////////////////////////////////////////

Below is the page for testing and demo for gvs basic conditional directives.
Use the format to do a similar page for *gvsSwitch directive
```js
// src/cd-guig/views/gvs-doc-if-else.controller.js

import { CdDirectiveBinderService } from "../../cd-guig/services/cd-directive-binder.service";

export const ctlGvsDocIfElse = {
  /* ==========================================================
   * INTERNAL STATE
   * ========================================================== */

  binder: null,
  showCode: false,

  /**
   * Demo state
   * NOTE:
   * This is intentionally simple and explicit.
   * Event directives (click, change, etc.) are NOT active yet.
   */
  mode: "dev", // dev | prod | unknown

  /* ==========================================================
   * LIFECYCLE
   * ========================================================== */

  async __init() {
    this.binder = new CdDirectiveBinderService(
      undefined, // no form model
      "#gvsDocIfElseForm",
      this,
    );
  },

  async __activate() {
    await this.binder?.bindToDom?.();
    this.updateCodeVisibility();
  },

  __deactivate() {
    this.binder?.unbindAllDomEvents?.();
  },

  /* ==========================================================
   * DEMO ACTIONS (SIMULATED)
   * ========================================================== */

  setMode(mode) {
    if (!mode) return;
    this.mode = mode;

    // Use the GvsService bridge to find this controller's registry
    const registry = window.GvsService.getRegistryFor(this);

    if (registry) {
      window.GvsTemplateEngineService.reconcile({
        root: document.getElementById("cd-main-content"),
        controller: this,
        runtimes: registry,
      });
    } else {
      console.error(
        "[GVS] No registry found for controller. Did compile() run?",
      );
    }
  },

  toggleCode() {
    console.log("Toggling code view");
    this.showCode = !this.showCode;
    console.log("showCode =", this.showCode);
    this.updateCodeVisibility();
  },

  updateCodeVisibility() {
    console.log("[ctlGvsDocIfElse.updateCodeVisibility()] start");
    console.log("showCode =", this.showCode);
    const el = document.getElementById("gvsDocIfElseCode");
    if (!el) {
      console.warn("[ctlGvsDocIfElse] Code element not found");
      return;
    }
    if (el) el.style.display = this.showCode ? "block" : "none";
  },

  copyCode() {
    navigator.clipboard.writeText(this.getCode());
  },

  /* ==========================================================
   * DEMO SOURCE (FOR DOCUMENTATION)
   * ========================================================== */

  getCode() {
    return `
            <div *gvsIf="mode === 'dev'" class="cd-alert cd-alert-info">
              Development mode: all log levels enabled.
            </div>

            <div *gvsElseIf="mode === 'prod'" class="cd-alert cd-alert-warning">
              Production mode: warnings and errors only.
            </div>

            <div *gvsDefault class="cd-alert cd-alert-muted">
              Unknown mode selected.
            </div>
            `.trim();
  },

  escapeHtml(str) {
    return str
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;")
      .replace(/>/g, "&gt;");
  },

  /* ==========================================================
   * TEMPLATE
   * ========================================================== */

  __template() {
    return `
          <form id="gvsDocIfElseForm" class="cd-form">

            <div class="cd-panel">

              <div class="cd-panel-header">
                <h3>Conditional Rendering</h3>
                <p class="text-muted">
                  Demonstrates <code>*gvsIf</code>, <code>*gvsElseIf</code>,
                  and <code>*gvsDefault</code> structural directives.
                </p>
              </div>

              <div class="cd-panel-body">

                <!-- Demo Notice -->
                <div class="cd-alert cd-alert-warning mb-3">
                  <strong>Note:</strong> Event directives are not active yet.
                  Buttons below simulate interaction by re-running the GVS pipeline.
                </div>

                <!-- Mode Controls -->
                <div class="cd-action-bar mb-3">
                  <button cdButton type="button" (click)="setMode('dev')">
                    Dev
                  </button>
                  <button cdButton type="button" (click)="setMode('prod')">
                    Prod
                  </button>
                  <button cdButton type="button" (click)="setMode('unknown')">
                    Unknown
                  </button>
                </div>

                <!-- Live Preview -->
                <div class="cd-section-box">

                  <div *gvsIf="mode === 'dev'" class="cd-alert cd-alert-info">
                    Development mode: all log levels enabled.
                  </div>

                  <div *gvsElseIf="mode === 'prod'" class="cd-alert cd-alert-warning">
                    Production mode: warnings and errors only.
                  </div>

                  <div *gvsDefault class="cd-alert cd-alert-muted">
                    Unknown mode selected.
                  </div>

                </div>

                <!-- Actions -->
                <div class="cd-action-bar mt-3">
                  <button cdButton id="btnToggleCode" type="button" (click)="toggleCode()">
                    Show / Hide Code
                  </button>

                  <button cdButton type="button" (click)="copyCode()">
                    Copy Code
                  </button>
                </div>

                <!-- Code View -->
                <pre
                  id="gvsDocIfElseCode"
                  class="cd-code-block mt-3"
                  style="display:none"
                >
          <code class="language-html">${this.escapeHtml(this.getCode())}</code>
                </pre>

              </div>
            </div>

          </form>
`;
  },
};

```

////////////////////////////////////////////

src/CdShell
├── app
│   ├── cd-ai
│   │   ├── controllers
│   │   ├── models
│   │   ├── services
│   │   └── view
│   ├── cd-geo
│   │   ├── controllers
│   │   ├── models
│   │   ├── services
│   │   └── view
│   ├── coops
│   │   ├── controllers
│   │   ├── extra
│   │   │   ├── africa-coop-data
│   │   │   ├── geo-data
│   │   │   └── sub-division-data
│   │   ├── models
│   │   ├── services
│   │   └── view
│   └── ui-adaptor-port
│       ├── controllers
│       ├── models
│       ├── services
│       └── view
├── sys
│   ├── base
│   │   └── view
│   ├── cd-admin
│   │   ├── controllers
│   │   ├── models
│   │   ├── services
│   │   └── view
│   ├── cd-comm
│   │   ├── controllers
│   │   ├── models
│   │   ├── services
│   │   └── view
│   ├── cd-guig
│   │   ├── controllers
│   │   ├── models
│   │   ├── services
│   │   └── view
... more modules





