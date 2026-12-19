Following are files associated with launching a monorepo project(cd-node) consisting of selected applications(see enum CdNodeRole defined below).
`cd` stands for CorpDesk system.
Here we focus on launching the PWA application identified by CdNodeRole.CD_SHELL.

I would like you to study the codes and do a documentation on design of the process.

We will later do a detailed one specific for the 

```ts
export enum CdNodeRole {
  CD_API = "cd-api",
  CD_RPC = "cd-rpc",
  CD_CLI = "cd-cli",
  CD_SHELL = "cd-shell",
}
```

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Corpdesk Shell</title>

    <!-- Vendor-only static dependencies -->
    <link
      rel="stylesheet"
      href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"
    />
  </head>

  <body>
    <div id="cd-splash"></div>
    <div id="cd-root" style="visibility: hidden">
      <header id="cd-header">
        <button id="cd-burger" aria-label="Menu toggle">
          <span class="bar top"></span>
          <span class="bar middle"></span>
          <span class="bar bottom"></span>
        </button>

        <img id="cd-logo" alt="Logo" />
        <span id="cd-app-name">Corpdesk Shell</span>
      </header>

      <div id="cd-layout">
        <div id="cd-overlay" class="hidden"></div>
        <aside id="cd-sidebar"></aside>
        <main id="cd-main-content"></main>
      </div>
    </div>

    <script type="module" src="/src/index.ts"></script>
  </body>
</html>

```

```ts
// src/index.ts
// console.log("[TRACE] index.ts ENTER");
// console.trace("[TRACE] index.ts STACK");
// console.log(`[src/index.js] start...`);
import { Main } from "./main.js";
import { CD_NODE_ROLES, CdNodeRole, } from "./CdNode/sys/run-time/models/runtime-bootstrap.model.js";
import { ExecutionContextFactory } from "./CdNode/sys/run-time/services/execution-context-factory.js";
import { CdEnv } from "./CdNode/sys/base/services/cd-env.service.js";
const isBrowser = typeof window !== "undefined" && typeof window.document !== "undefined";
console.log("[src/index.ts] start");
let roleKey = CdNodeRole.CD_API;
if (!isBrowser) {
    const binaryExecuted = CdEnv.get("CD_NODE_ROLE");
    console.log(`[src/index.ts] binaryExecuted1: ${binaryExecuted}`);
    if (binaryExecuted === "cd-cli") {
        roleKey = CdNodeRole.CD_CLI;
    }
    else {
        roleKey =
            CdEnv.get("CD_NODE_ROLE") ??
                CdNodeRole.CD_API;
    }
}
if (isBrowser) {
    roleKey = CdNodeRole.CD_SHELL;
}
const role = CD_NODE_ROLES[roleKey];
if (!role) {
    throw new Error(`Unknown role: ${roleKey}`);
}
const execCtx = await ExecutionContextFactory.create(role);
const app = new Main(execCtx);
await app.run(execCtx);
//# sourceMappingURL=index.js.map
```

```ts
// src/main.ts

// console.log("[TRACE] main.ts ENTER");
// console.trace("[TRACE] main.ts STACK");

import { ICdExecutionContext } from "./CdNode/sys/dev-descriptor/models/runtime-descriptor.model.js";
import { CdAppService } from "./CdNode/sys/dev-descriptor/index.js";
import { RuntimeInitializationService } from "./CdNode/sys/run-time/services/runtime-initialization-service.js";
import { BootFactory } from "./CdNode/sys/run-time/services/boot-factory.js";
import { inspect } from "./CdNode/sys/utils/cd-util.js";
import { initDotenv } from "./CdNode/sys/utils/cd-dotenv.js";

export class Main {
  static svCdApp = new CdAppService();

  constructor(private execCtx: ICdExecutionContext) {
    console.log("[Main][constructor()] start");
    console.log(
      `[Main][constructor()] role: ${inspect(this.execCtx.identity.role, { depth: 2 })}`,
    );
  }


  async run(execCtx: ICdExecutionContext): Promise<void> {
    //
    // Discover previously published application descriptor.
    //
    const descriptor = await Main.svCdApp.getDescriptor(execCtx);

    //
    // Initialize platform facilities.
    //
    await RuntimeInitializationService.initialize(execCtx, descriptor);

    //
    // Boot the runtime.
    //
    await BootFactory.create(execCtx, descriptor).run();
  }
}

```

```ts
// console.log("[TRACE] runtime-initialization-service.ts ENTER");
// console.trace("[TRACE] runtime-initialization-service.ts STACK");

// src/CdNode/sys/run-time/services/runtime-initialization-service.ts

import { ICdExecutionContext } from "../../dev-descriptor/models/runtime-descriptor.model.js";
import { CONFIG_FILE_PATH } from "../../../app/app-craft/index.js";
import { CdNodeRole } from "../models/runtime-bootstrap.model.js";
import { JsonFileSnpDataSource } from "../../base/services/json-snp-file-data-source.service.js";
import { ProfileBootstrapService } from "./profile-bootstrap.service.js";
import { ConfigService } from "../../moduleman/services/config.service.js";
import { SysCacheService } from "../../moduleman/services/sys-cache.service.js";
import { ExecutionScopeContext } from "./scope-context.js";
import { AiServiceRegistry, CdAiController } from "../../../app/cd-ai/index.js";
import { ProfileContainer } from "../../cd-cli/models/cd-cli-profile.model.js";
import { RuntimeCacheKeysService } from "./runtime-cache-keys.service.js";
import { CdCliProfileService } from "../../cd-cli/services/cd-cli-profile.service.js";
import { ProfileStoreService } from "../../cd-cli/services/profile-store.service.js";
import { CdAppDescriptor } from "../../dev-descriptor/index.js";
import { Mod } from "../../moduleman/models/module-registry.model.js";
import { CdLoggerFactory } from "../../base/services/cd-logger-factory.js";
import { ICdLogger } from "../../base/models/cd-logger.model.js";
import { CdRedisClientFactory } from "../../base/services/cd-redis-client-factory.js";
import { CdRedisService } from "../../base/services/cd-redis.service.js";
import {
  ICdRedisClient,
  ICdRedisOptions,
} from "../../base/models/cd-redis.model.js";
import { CdRedisAdapter } from "../../base/services/cd-redis-adapter.js";
import { CdIoRedisClientFactory } from "../../base/services/cd-redis-io-client-factory.js";
import { CdSocketServiceFactory } from "../../cd-push/services/cd-socket-service-factory.js";
import { CdSocketAdapterFactory } from "../../cd-push/services/cd-socket-adapter-factory.js";
import { CdUuidFactory } from "../../base/services/cd-uuid-factory.js";
import { CdRuntime } from "./cd-runtime.js";
import { NodeCdCrypto } from "../../base/services/cd-node-crypto.js";
import { NodeCdBinary } from "../../base/services/cd-node-binary.js";
import { logger } from "../../utils/cd-logger.js";
import { inspect } from "../../utils/cd-util.js";
import { existsSync } from "../../utils/cd-fs.js";

const isBrowser =
  typeof window !== "undefined" && typeof document !== "undefined";

export class RuntimeInitializationService {
  static svCdCliProfile = new CdCliProfileService();
  static logger: ICdLogger;
  static svConfig = new ConfigService();
  static svSysCache = SysCacheService.getInstance(
    RuntimeInitializationService.svConfig,
  );

  static redisOptions: ICdRedisOptions = {
    url: "redis://localhost:6379",
  };

  static async initialize(
    execCtx: ICdExecutionContext,
    descriptor: CdAppDescriptor,
  ) {
    console.log("[RuntimeInitializationService][initialize()] start...");

    console.log(
      `[RuntimeInitializationService][initialize()] Role: ${execCtx.identity.role.name}`,
    );

    console.log(
      `[RuntimeInitializationService][initialize()] browser=${isBrowser}`,
    );

    // const logger = CdLoggerFactory.create(execCtx.identity.role.name);

    if (execCtx.runtime) {
      execCtx.runtime.logger = logger;
    }

    console.log(
      `[RuntimeInitializationService][initialize()] execCtx: ${inspect(execCtx, { depth: 3 })}`,
    );

    // const svCdCliProfile = new CdCliProfileService();
    const result =
      await RuntimeInitializationService.svCdCliProfile.getProfiles();
    logger.debug(
      `[RuntimeInitializationService][initialize()] getProfiles() result: ${inspect(result, { depth: 3 })}`,
    );
    console.log(
      `[RuntimeInitializationService][initialize()] getProfiles() result: ${inspect(result, { depth: 3 })}`,
    );
    if (!result.state || !result.data) {
      logger.warn(
        `[RuntimeInitializationService][initialize()] Failed to load profiles: ${result.message}`,
      );
      execCtx.execution.errors?.push(
        `Failed to load profiles: ${result.message}`,
      );
      return {
        state: false,
        message: `Failed to load profiles: ${result.message}`,
        data: execCtx,
      };
    }
    const profiles = result.data;
    execCtx.organism.profiles = profiles;

    console.log(
      `[RuntimeInitializationService][initialize()] profiles: ${inspect(profiles, { depth: 3 })}`,
    );

    AiServiceRegistry.execCtx = execCtx;

    // register assets for runtime bootstrap
    await SysCacheService.init(execCtx);
    await ProfileStoreService.init(execCtx);

    
    await this.initializeCache(execCtx);

    await this.initializeSnp(execCtx);
 
    if(!isBrowser) {
      await this.initializeProfiles(execCtx);
      await this.initializeAi(execCtx);
      await this.initializeWorkflow(execCtx);
      await this.initializeSocket(execCtx);
    }

    
  }

  private static async initializeProfiles(
    execCtx: ICdExecutionContext,
  ): Promise<void> {
    logger.debug(
      `[RuntimeInitializationService][initializeProfiles()] start...`,
    );
    const role = execCtx.identity.role;
    logger.debug(
      `[RuntimeInitializationService][initializeProfiles()] role: ${inspect(role, { depth: 2 })}`,
    );

    if (!role.profileRequired) {
      logger.debug(
        `[RuntimeInitializationService][initializeProfiles] skipped`,
      );

      return;
    }

    const message = `
    Profile file not found2:
    
    ${CONFIG_FILE_PATH}
    
    This runtime requires local profiles.
    
    Use:
    
    cd-cli login
    
    or
    
    cd-cli profile setup
    
    to generate the profile file.
    `;
    if (!isBrowser) {
      if (!existsSync(CONFIG_FILE_PATH)) {
        if (role.name === CdNodeRole.CD_CLI) {
          execCtx.execution.warnings.push(
            "Profile file missing. CLI setup required.",
          );

          logger.warn(message);
        }

        execCtx.execution.errors?.push(message);

        logger.warn(message);

        return;
      }

      try {
        const ds = new JsonFileSnpDataSource(CONFIG_FILE_PATH);

        const profileContainer = await ds.load();
        logger.debug(
          `[RuntimeInitializationServiceService][initializeProfiles()] profileContainer: ${inspect(profileContainer, { depth: 6 })}`,
        );

        const validationErrors =
          ProfileBootstrapService.validateProfileContainer(profileContainer);

        if (validationErrors.length) {
          execCtx.execution.errors?.push(...validationErrors);

          validationErrors.forEach((e) => logger.error(e));

          return;
        }

        await this.cacheProfiles(this.svSysCache, profileContainer);

        execCtx.organism.profileLoaded = true;

        logger.info(
          `[RuntimeInitializationServiceService] Profiles loaded: ${
            profileContainer.items?.length ?? 0
          }`,
        );
      } catch (e: any) {
        execCtx.execution.errors?.push(e.message);

        logger.error(
          `[RuntimeInitializationServiceService][initializeProfiles] ${e.message}`,
        );
      }
    }
  }

  private static async initializeCache(
    execCtx: ICdExecutionContext,
  ): Promise<void> {
    logger.debug(`[RuntimeInitializationService][initializeCache()] start...`);
    const role = execCtx.identity.role;
    logger.debug(
      `[RuntimeInitializationServiceService][initializeCache()] role: ${inspect(role, { depth: 2 })}`,
    );
    if (!role.cacheEnabled) {
      return;
    }

    await ExecutionScopeContext.set(execCtx);
    await this.svSysCache.set("runtime.role", role);
    await this.svSysCache.set("runtime.startedAt", new Date().toISOString());

    if (execCtx.runtime) {
      await this.svSysCache.set("runtime.logger", execCtx.runtime.logger);
    }

    

    const redisClient = await CdRedisClientFactory.create(
      execCtx.identity.role.name,
      this.redisOptions,
    );

    await this.svSysCache.set("runtime.redisClient", redisClient);

    const ioRedisClient = await CdIoRedisClientFactory.create(
      execCtx.identity.role.name,
      this.redisOptions,
    );

    await this.svSysCache.set("runtime.ioRedisClient", ioRedisClient);

    const redisServer = new CdRedisService(redisClient);

    await this.svSysCache.set("runtime.redisServer", redisServer);

    //////////////////////////////

    const socketService = await CdSocketServiceFactory.create(
      execCtx.identity.role.name,
    );

    await this.svSysCache.set("runtime.socketService", socketService);

    const socketAdapter = await CdSocketAdapterFactory.create(
      execCtx.identity.role.name,
      this.redisOptions.url ?? "redis://localhost:6379",
    );

    await this.svSysCache.set("runtime.socketAdapter", socketAdapter);

    execCtx.organism.cacheReady = true;
  }

  private static async initializeAi(
    execCtx: ICdExecutionContext,
  ): Promise<void> {
    logger.debug(`[RuntimeInitializationService][initializeAi()] start...`);
    const role = execCtx.identity.role;
    logger.debug(
      `[RuntimeInitializationServiceService][initializeAi()] role: ${inspect(role, { depth: 2 })}`,
    );
    if (!role.aiEnabled) {
      return;
    }

    try {
      await CdAiController.initAiRuntime(execCtx);

      execCtx.organism.aiReady = true;

      logger.info(`[RuntimeInitializationService] AI initialized`);
    } catch (e: any) {
      logger.warn(
        `[RuntimeInitializationService] AI initialization failed: ${e.message}`,
      );
    }
  }

  private static async initializeWorkflow(
    execCtx: ICdExecutionContext,
  ): Promise<void> {
    logger.debug(
      `[RuntimeInitializationService][initializeWorkflow()] start...`,
    );
    const role = execCtx.identity.role;
    logger.debug(
      `[RuntimeInitializationServiceService][initializeWorkflow()] role: ${inspect(role, { depth: 2 })}`,
    );
    if (!role.workflowEnabled) {
      return;
    }

    execCtx.organism.workflowReady = true;
  }

  private static async initializeSnp(
    execCtx: ICdExecutionContext,
  ): Promise<void> {
    logger.debug(`[RuntimeInitializationService][initializeSnp()] start...`);
    const role = execCtx.identity.role;
    logger.debug(
      `[RuntimeInitializationServiceService][initializeSnp()] role: ${inspect(role, { depth: 2 })}`,
    );
    if (!role.snpEnabled) {
      return;
    }

    try {
      const adapters = ["json", "yaml", "xml"];

      const datasources = ["file", "mysql"];

      if (execCtx.snp) {
        execCtx.snp.adapters = adapters;
        execCtx.snp.resources = datasources;
      }

      execCtx.organism.snpReady = true;

      logger.info(`[RuntimeInitializationService] SNP initialized`);
    } catch (e: any) {
      execCtx.execution.errors?.push(`SNP initialization failed: ${e.message}`);

      logger.error(
        `[RuntimeInitializationService] SNP initialization failed: ${e.message}`,
      );
    }
  }

  private static async initializeSocket(
    execCtx: ICdExecutionContext,
  ): Promise<void> {
    const role = execCtx.identity.role;

    const socketServer = CdSocketServiceFactory.create(role.name);

    await this.svSysCache.set("runtime.socketServer", socketServer);

    /*
     * Adapter creation only where appropriate.
     */

    const redisClient = (await this.svSysCache.get<any>(
      "runtime.redisClient",
    )) as ICdRedisClient;

    if (redisClient) {
      const subClient = await redisClient.duplicate();

      await this.svSysCache.set("runtime.redisSubClient", subClient);

      const adapter = CdSocketAdapterFactory.create(
        role.name,
        // redisClient,
        // subClient,
        this.redisOptions.url ?? "",
      );

      await this.svSysCache.set("runtime.socketAdapter", adapter);
    }

    execCtx.organism.socketReady = true;
  }

  private static async initializeRuntime(
    execCtx: ICdExecutionContext,
  ): Promise<void> {
    logger.debug(
      `[RuntimeInitializationService][initializeRuntime()] start...`,
    );

    const role = execCtx.identity.role;

    logger.debug(
      `[RuntimeInitializationService][initializeRuntime()] role: ${inspect(
        role,
        { depth: 2 },
      )}`,
    );

    const uuid = await CdUuidFactory.create(role.name);

    const cdRuntime = new CdRuntime(uuid);

    await this.svSysCache.set("runtime.cdRuntime", cdRuntime);

    const crypto = await Mod.core.crypto.import();

    const bufferModule: any = await Mod.core.buffer.import();

    const binary = new NodeCdBinary(bufferModule.Buffer);

    await this.svSysCache.set("runtime.binary", binary);

    const cdCrypto = new NodeCdCrypto(crypto);

    await this.svSysCache.set("runtime.crypto", cdCrypto);

    execCtx.organism.runtimeReady = true;
  }

  static async cacheProfiles(
    cache: SysCacheService,
    container: ProfileContainer,
  ): Promise<void> {
    logger.debug(
      `[RuntimeInitializationServiceService][cacheProfiles()] start...`,
    );

    await cache.set(RuntimeCacheKeysService.PROFILE_CONTAINER, container);

    for (const profile of container.items ?? []) {
      if (profile.cdCliProfileName) {
        await cache.set(
          RuntimeCacheKeysService.profileByName(profile.cdCliProfileName),
          profile,
        );
      }

      if (profile.cdCliProfileGuid) {
        await cache.set(
          RuntimeCacheKeysService.profileByGuid(profile.cdCliProfileGuid),
          profile,
        );
      }

      if (profile.cdCliProfileTypeId) {
        await cache.set(
          RuntimeCacheKeysService.profileByType(profile.cdCliProfileTypeId),
          profile,
        );
      }
    }
  }

  // ProfileBootstrapService

  static async getProfileByName(
    cache: SysCacheService,
    name: string,
  ): Promise<any | null> {
    return await cache.get(RuntimeCacheKeysService.profileByName(name));
  }
}

```

```ts
export class BootFactory {
  static create(
    execCtx: ICdExecutionContext,
    descriptor: CdAppDescriptor,
  ): ICdBoot {
    switch (execCtx.identity.role.name) {
      case CdNodeRole.CD_API:
        return new HttpBoot(execCtx, descriptor);

      case CdNodeRole.CD_RPC:
        return new RpcBoot(execCtx, descriptor);

      case CdNodeRole.CD_CLI:
        return new CliBoot(execCtx, descriptor);

      case CdNodeRole.CD_SHELL:
        return new PwaBoot(execCtx, descriptor);

      default:
        throw new Error(
          `Unsupported runtime role '${execCtx.identity.role.name}'.`,
        );
    }
  }
}
```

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