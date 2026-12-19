CASE 1:
Tentative Data:
```json
{
  "appName": "Corpdesk PWA",
  "fallbackTitle": "Corpdesk PWA",
  "appVersion": "1.0.0",
  "appDescription": "Corpdesk PWA",
  "themeConfig": {
    "currentThemePath": "/themes/default/theme.json",
    "accessibleThemes": [
      "default",
      "dark",
      "contrast"
    ]
  },
  "defaultModulePath": "sys/cd-user",
  "logLevel": "debug",
  "uiConfig": {
    "defaultUiSystemId": "bootstrap-538",
    "defaultThemeId": "dark",
    "defaultFormVariant": "standard",
    "uiSystemBasePath": "/assets/ui-systems/"
  },
  "splash": {
    "path": "/splashscreens/corpdesk-default.html",
    "enabled": true,
    "minDuration": 3400
  },
  "envConfig": {
    "appId": "",
    "wsMode": "sio",
    "apiHost": "https://localhost",
    "sioHost": "https://localhost",
    "consumer": "ACME_CORP",
    "logLevel": "debug",
    "shellHost": "https://localhost",
    "apiOptions": {
      "headers": {
        "Content-Type": "application/json"
      }
    },
    "production": true,
    "pushConfig": {
      "sio": {
        "enabled": true
      },
      "wss": {
        "enabled": false
      },
      "pusher": {
        "apiKey": "",
        "enabled": false,
        "options": {
          "cluster": "",
          "forceTLS": true
        }
      }
    },
    "sioOptions": {
      "path": "/socket.io",
      "secure": true,
      "transports": [
        "websocket",
        "polling"
      ]
    },
    "wsEndpoint": "wss://localhost:3000",
    "apiEndpoint": "https://localhost:3001/api",
    "clientAppId": 2,
    "defaultauth": "cd-auth",
    "initialPage": "dashboard",
    "sioEndpoint": "https://localhost:3002",
    "clientAppGuid": "ca0fe39f-92b2-484d-91ef-487d4fc462a2",
    "clientContext": {
      "entity": "ASDAP",
      "clientAppId": 2,
      "consumerToken": "B0B3DA99-1859-A499-90F6-1E3F69575DCD"
    },
    "SOCKET_IO_PORT": 3002,
    "USER_RESOURCES": "https://assets.corpdesk.com/user-resources",
    "mfManifestPath": "/assets/mf.manifest.json"
  }
}
```
Logs with tentative data.
Menu is loading ok.
```log
Layout was forced before the page was fully loaded. If stylesheets are not yet loaded this may cause a flash of unstyled content. node.js:409:1
[UiSystemAdapterRegistry] register: bootstrap-538 
Object { logger: {…}, descriptor: null, lifecycle: "created", shellPhase: "init", observer: null, appliedSet: WeakSet [], adapterId: "bootstrap-538", capabilities: {…}, meta: {…} }
index-D0XT-TRy.js:48:13790
[BulmaAdapterService] constructor() index-D0XT-TRy.js:53:18915
[UiSystemAdapterRegistry] register: bulma 
Object { descriptor: null, observer: null, appliedSet: WeakSet [] }
index-D0XT-TRy.js:48:13790
[UiSystemAdapterRegistry] register: material-design 
Object { logger: {…}, descriptor: null, lifecycle: "created", shellPhase: "init", observer: null, appliedSet: WeakSet [], mdcInitQueued: false, mdcInstances: Set [], adapterId: "material-design", capabilities: {…}, … }
index-D0XT-TRy.js:48:13790
start 1 index-D0XT-TRy.js:65:9936
[SHELL] [DEBUG] [Main] init(): starting index-D0XT-TRy.js:48:1853
[ModuleService][constructor]: starting index-D0XT-TRy.js:31:5042
[ModuleService] Running under Vite (browser). index-D0XT-TRy.js:31:5115
[ModuleService][constructor]: starting index-D0XT-TRy.js:31:5042
[ModuleService] Running under Vite (browser). index-D0XT-TRy.js:31:5115
[SHELL] [DEBUG] [Main] Running in browser → skipping ensureInitialized() index-D0XT-TRy.js:48:1853
[ModuleService][constructor]: starting index-D0XT-TRy.js:31:5042
[ModuleService] Running under Vite (browser). index-D0XT-TRy.js:31:5115
[ModuleService][constructor]: starting index-D0XT-TRy.js:31:5042
[ModuleService] Running under Vite (browser). index-D0XT-TRy.js:31:5115
GET
http://localhost:5173/favicon.ico
[HTTP/1.1 404 Not Found 1ms]

[ConfigService] loaded config: 
Object { appName: "Corpdesk PWA", fallbackTitle: "Corpdesk PWA", appVersion: "1.0.0", appDescription: "Corpdesk PWA", themeConfig: {…}, defaultModulePath: "sys/cd-user", logLevel: "debug", uiConfig: {…}, splash: {…}, envConfig: {…} }
index-D0XT-TRy.js:48:14494
[SHELL] [DEBUG] [Main] init(): completed index-D0XT-TRy.js:48:1853
[ConfigService] loaded config: 
Object { appName: "Corpdesk PWA", fallbackTitle: "Corpdesk PWA", appVersion: "1.0.0", appDescription: "Corpdesk PWA", themeConfig: {…}, defaultModulePath: "sys/cd-user", logLevel: "debug", uiConfig: {…}, splash: {…}, envConfig: {…} }
index-D0XT-TRy.js:48:14494
[SHELL] [DEBUG] [Splash] loading 
Object { path: "/splashscreens/corpdesk-default.html", minDuration: 3400 }
index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] starting bootstrapShell() index-D0XT-TRy.js:48:1853
[CSS-DIAG] Main.run() started 
Object {  }
index-D0XT-TRy.js:31:3156
[SHELL] [DEBUG] [ConfigService.applyUserShellConfigWithPolicy()] start index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [ConfigService.applyUserShellConfigWithPolicy()] base: 
Object { appName: "Corpdesk PWA", fallbackTitle: "Corpdesk PWA", appVersion: "1.0.0", appDescription: "Corpdesk PWA", themeConfig: {…}, defaultModulePath: "sys/cd-user", logLevel: "debug", uiConfig: {…}, splash: {…}, envConfig: {…} }
index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [ConfigService.applyUserShellConfigWithPolicy()] userShell: undefined index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [ConfigService.applyUserShellConfigWithPolicy()] consumerShell: undefined index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [ConfigService] No user shell config → base config retained index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [UserService.loginAnonUser] Performing anon login index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [UserService.loginAnonUser] consumerGuid B0B3DA99-1859-A499-90F6-1E3F69575DCD index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [UserService.login] attempting login 
Object { user: "anon", consumerGuid: "B0B3DA99-1859-A499-90F6-1E3F69575DCD" }
index-D0XT-TRy.js:48:1853
[HttpService] proc() → profile: cdApiLocal, endpoint: http://localhost:3001/api index-D0XT-TRy.js:53:8531
[HttpService] Initialized Axios instance [cdApiLocal] → http://localhost:3001/api index-D0XT-TRy.js:53:7301
[HttpService] Request Config: 
Object { method: "POST", url: "http://localhost:3001/api", data: {…} }
index-D0XT-TRy.js:53:7301
[SHELL] [DEBUG] [UserService.login] fx: 
Object { state: true, data: {…}, message: "Request succeeded" }
index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [UserService.loginAnonUser] fx: 
Object { state: true, data: {…}, message: "Request succeeded" }
index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [UserService.loginAnonUser] anon login success index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [Main.run] fx: 
Object { state: true, data: {…}, message: "Request succeeded" }
index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [Main] Discovering UI system adapters index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [UiAdapterDiscovery] Raw Modules found: 
Object { "../../../app/ui-adaptor-port/services/bootstrap-538-adapter.service.ts": {…}, "../../../app/ui-adaptor-port/services/bulma-adapter.service.ts": {…}, "../../../app/ui-adaptor-port/services/material-design-adapter.service.ts": {…}, "../../../app/ui-adaptor-port/services/plain-adapter.service.ts": {…} }
index-D0XT-TRy.js:48:1853
[SHELL] [ERROR] Failed to instantiate adapter 
Object { path: "../../../app/ui-adaptor-port/services/bootstrap-538-adapter.service.ts", error: Error }
index-D0XT-TRy.js:48:1975
[BulmaAdapterService] constructor() index-D0XT-TRy.js:53:18915
[SHELL] [WARN] Adapter instance missing getMeta() 
Object { path: "../../../app/ui-adaptor-port/services/bulma-adapter.service.ts" }
index-D0XT-TRy.js:48:1934
[SHELL] [ERROR] Failed to instantiate adapter 
Object { path: "../../../app/ui-adaptor-port/services/material-design-adapter.service.ts", error: Error }
index-D0XT-TRy.js:48:1975
[SHELL] [WARN] Adapter instance missing getMeta() 
Object { path: "../../../app/ui-adaptor-port/services/plain-adapter.service.ts" }
index-D0XT-TRy.js:48:1934
[SHELL] [DEBUG] [Main] UI adapters registered 
Array(3) [ "bootstrap-538", "bulma", "material-design" ]
index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [SysCacheService.loadAndCacheAll()] start index-D0XT-TRy.js:48:1853
[SysCacheService] Eager load starting index-D0XT-TRy.js:48:4080
[ConfigService] loaded config: 
Object { appName: "Corpdesk PWA", fallbackTitle: "Corpdesk PWA", appVersion: "1.0.0", appDescription: "Corpdesk PWA", themeConfig: {…}, defaultModulePath: "sys/cd-user", logLevel: "debug", uiConfig: {…}, splash: {…}, envConfig: {…} }
index-D0XT-TRy.js:48:14494
[PHASE][Cache] shellConfig 
Object { source: "static", version: 1 }
index-D0XT-TRy.js:65:8044
[UiSystemLoaderService] Registered UI Systems: 
Array(3) [ "bootstrap-538", "bulma", "material-design" ]
index-D0XT-TRy.js:48:23617
[UiSystemLoaderService] Loading descriptor: /assets/ui-systems/bootstrap-538/descriptor.json index-D0XT-TRy.js:48:23749
[UiSystemLoaderService] Loading descriptor: /assets/ui-systems/bulma/descriptor.json index-D0XT-TRy.js:48:23749
[UiSystemLoaderService] Loading descriptor: /assets/ui-systems/material-design/descriptor.json index-D0XT-TRy.js:48:23749
[SHELL] [DEBUG] [SysCacheService.cacheUiSystems()] start index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [SysCacheService.normalizeUiSystemDescriptors()] start index-D0XT-TRy.js:48:1853
[SysCacheService] UI systems cached 
Object { simpleCount: 3, fullCount: 3, source: "static" }
index-D0XT-TRy.js:48:6623
[UiThemeLoaderService][fetchAvailableThemes] start 
Object { defaultUiSystemId: "material-design", defaultThemeId: "dark", defaultFormVariant: "standard", uiSystemBasePath: "/assets/ui-systems/" }
index-D0XT-TRy.js:48:20142
[SysCacheService] Load complete index-D0XT-TRy.js:48:4685
[CSS-DIAG] Cache loaded (static) 
Object {  }
index-D0XT-TRy.js:31:3156
[SHELL] [DEBUG] [ConfigService.promoteResolvedShellConfig] start index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [ConfigService.promoteResolvedShellConfig] resolutionMode: FULL_CONTEXT index-D0XT-TRy.js:48:1853
[PHASE 2][ConfigService] Promote resolved shell config index-D0XT-TRy.js:48:19010
[SHELL] [DEBUG] [Main] Shell config promoted 
Object { appName: "Corpdesk PWA", fallbackTitle: "Corpdesk PWA", appVersion: "1.0.0", appDescription: "Corpdesk PWA", themeConfig: {…}, defaultModulePath: "sys/cd-user", logLevel: "debug", uiConfig: {…}, splash: {…}, envConfig: {…} }
index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [SysCacheService.applyResolvedShellConfig()] start index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [SysCacheService.applyResolvedShellConfig()] resolvedShellConfig: 
Object { appName: "Corpdesk PWA", fallbackTitle: "Corpdesk PWA", appVersion: "1.0.0", appDescription: "Corpdesk PWA", themeConfig: {…}, defaultModulePath: "sys/cd-user", logLevel: "debug", uiConfig: {…}, splash: {…}, envConfig: {…} }
index-D0XT-TRy.js:48:1853
[PHASE][Cache] shellConfig 
Object { source: "resolved", version: 14 }
index-D0XT-TRy.js:65:8044
[SysCacheService] Resolved shell config applied 
Object { defaultUiSystemId: "bootstrap-538", defaultThemeId: "dark", source: "resolved" }
index-D0XT-TRy.js:48:7269
[SHELL] [DEBUG] [UiSystemLoaderService.bootstrapUiSystemAndTheme()] start index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [UiSystemLoaderService.applyStartupUiSettings()] start index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] SysCache: Already ready (shellConfig present) index-D0XT-TRy.js:48:1853
[CSS-DIAG] [MAIN.applyStartupUiSettings] start 
Object { systemId: "bootstrap-538", themeId: "dark" }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [UiSystemLoaderService.activate] START 
Object { id: "bootstrap-538" }
index-D0XT-TRy.js:31:3156
[SHELL] [DEBUG] SysCache: Already ready (shellConfig present) index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [UiSystemLoaderService.getFullDescriptor()] start index-D0XT-TRy.js:48:1853
[UiSystemLoaderService.activate] descriptorFromCache: 
Object { id: "bootstrap-538", name: "Bootstrap 5", version: "5.3.8", description: "Bootstrap 5.3.8 UI System with full support for data-bs-theme light/dark switching.", cssUrl: "/assets/ui-systems/bootstrap-538/bootstrap.min.css", jsUrl: "/assets/ui-systems/bootstrap-538/bootstrap.bundle.min.js", assetPath: "/assets/ui-systems/bootstrap-538", stylesheets: (1) […], scripts: (1) […], themesAvailable: (2) […], … }
index-D0XT-TRy.js:48:24854
[CSS-DIAG] [UiSystemLoaderService.activate] REMOVED OLD SYSTEM ASSETS 
Object {  }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [UiSystemLoaderService.activate] RESOLVED PATHS 
Object { cssPath: "/assets/ui-systems/bootstrap-538/bootstrap.min.css", jsPath: "/assets/ui-systems/bootstrap-538/bootstrap.bundle.min.js", bridgeCssPath: "/assets/ui-systems/bootstrap-538/bridge.css" }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [UiSystemLoaderService.loadCSS] REQUEST 
Object { path: "/assets/ui-systems/bootstrap-538/bootstrap.min.css", id: "bootstrap-538" }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [UiSystemLoaderService.loadCSS] LOADED 
Object { path: "/assets/ui-systems/bootstrap-538/bootstrap.min.css", id: "bootstrap-538", resolved: "http://localhost:5173/assets/ui-systems/bootstrap-538/bootstrap.min.css", order: (2) […] }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [UiSystemLoaderService.activate] CSS LOADED 
Object { cssPath: "/assets/ui-systems/bootstrap-538/bootstrap.min.css" }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [UiSystemLoaderService.loadCSS] REQUEST 
Object { path: "/assets/ui-systems/bootstrap-538/bridge.css", id: "bootstrap-538-bridge" }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [UiSystemLoaderService.loadCSS] LOADED 
Object { path: "/assets/ui-systems/bootstrap-538/bridge.css", id: "bootstrap-538-bridge", resolved: "http://localhost:5173/assets/ui-systems/bootstrap-538/bridge.css", order: (3) […] }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [UiSystemLoaderService.activate] BRIDGE CSS LOADED 
Object { bridgeCssPath: "/assets/ui-systems/bootstrap-538/bridge.css" }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [UiSystemLoaderService.activate] SCRIPT LOADED 
Object { jsPath: "/assets/ui-systems/bootstrap-538/bootstrap.bundle.min.js" }
index-D0XT-TRy.js:31:3156
[OI] [INFO] [UI-ADAPTER:bootstrap-538] activate:start Adapter activation started undefined index-D0XT-TRy.js:48:1894
[OI] [DEBUG] [UI-ADAPTER:bootstrap-538] lifecycle:transition Lifecycle transition: created → initialized undefined index-D0XT-TRy.js:48:1853
[OI] [INFO] [UI-ADAPTER:bootstrap-538] lifecycle:activate:start Adapter activation started 
Object { lifecycle: "initialized" }
index-D0XT-TRy.js:48:1894
[OI] [DEBUG] [UI-ADAPTER:bootstrap-538] lifecycle:transition Lifecycle transition: initialized → activated undefined index-D0XT-TRy.js:48:1853
[OI] [INFO] [UI-ADAPTER:bootstrap-538] map:concept [Bootstrap538Adapter] mapTabs() undefined index-D0XT-TRy.js:48:1894
[OI] [DEBUG] [UI-ADAPTER:bootstrap-538] lifecycle:transition Lifecycle transition: activated → mapped undefined index-D0XT-TRy.js:48:1853
[OI] [DEBUG] [UI-ADAPTER:bootstrap-538] lifecycle:transition Lifecycle transition: mapped → observing undefined index-D0XT-TRy.js:48:1853
[OI] [INFO] [UI-ADAPTER:bootstrap-538] phase:change Phase changed init → controller_ready 
Object { reason: "Bootstrap adapter controller ready" }
index-D0XT-TRy.js:48:1894
[OI] [INFO] [UI-ADAPTER:bootstrap-538] phase:change Phase changed controller_ready → dom_stable 
Object { reason: "Initial Bootstrap mapping completed" }
index-D0XT-TRy.js:48:1894
[OI] [INFO] [UI-ADAPTER:bootstrap-538] lifecycle:activate:end Adapter activation completed 
Object { lifecycle: "observing" }
index-D0XT-TRy.js:48:1894
[OI] [DEBUG] [UI-ADAPTER:bootstrap-538] lifecycle:transition:skip Lifecycle unchanged (observing → activated) undefined index-D0XT-TRy.js:48:1853
[OI] [INFO] [UI-ADAPTER:bootstrap-538] activate:end Adapter activation completed undefined index-D0XT-TRy.js:48:1894
[CSS-DIAG] [UiSystemLoaderService.activate] ADAPTER ACTIVATED 
Object { id: "bootstrap-538" }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [UiSystemLoaderService.activate] COMPLETE 
Object { activeSystem: "bootstrap-538" }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [MAIN.applyStartupUiSettings] ui-system activated 
Object { systemId: "bootstrap-538" }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [UiSystemLoaderService.loadCSS] REQUEST 
Object { path: "/themes/common/base.css", id: "shell-base" }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [UiSystemLoaderService.loadCSS] LOADED 
Object { path: "/themes/common/base.css", id: "shell-base", resolved: "http://localhost:5173/themes/common/base.css", order: (4) […] }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [UiSystemLoaderService.loadCSS] REQUEST 
Object { path: "/assets/css/index.css", id: "shell-index" }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [UiSystemLoaderService.loadCSS] LOADED 
Object { path: "/assets/css/index.css", id: "shell-index", resolved: "http://localhost:5173/assets/css/index.css", order: (5) […] }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [MAIN.applyStartupUiSettings] shell CSS loaded 
Object {  }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [UiThemeLoaderService.loadThemeById] start 
Object { themeId: "dark" }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [UiThemeLoaderService.loadThemeById] loaded 
Object { themeId: "dark", cssPath: "/themes/dark/theme.css" }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [MAIN.applyStartupUiSettings] theme assets loaded 
Object { themeId: "dark" }
index-D0XT-TRy.js:31:3156
[UITHEMENORMALIZER] [DEBUG] Theme normalized 
Object { id: "dark", source: "static", uiSystem: "bootstrap-538" }
index-D0XT-TRy.js:48:1853
[CSS-DIAG] [UiSystemLoaderService.applyTheme] start 
Object { systemId: "bootstrap-538", themeId: "dark" }
index-D0XT-TRy.js:31:3156
[UiSystemLoaderService.applyTheme] adapter received: 
Object { logger: {…}, descriptor: {…}, lifecycle: "observing", shellPhase: "dom_stable", observer: MutationObserver, appliedSet: WeakSet [], adapterId: "bootstrap-538", capabilities: {…}, meta: {…} }
index-D0XT-TRy.js:48:27306
[UiSystemLoaderService][applyTheme] descriptors: 
Array [ {…}, {…} ]
index-D0XT-TRy.js:48:27505
[UiSystemLoaderService][applyTheme] descriptors: 
Object { name: "Dark Theme", id: "dark", logo: "/themes/default/logo.png", css: "/themes/dark/theme.css", mode: "dark", font: "Arial, sans-serif", colors: {…}, layout: {…} }
index-D0XT-TRy.js:48:27599
[OI] [INFO] [UI-ADAPTER:bootstrap-538] theme:apply:start Applying theme 'dark' undefined index-D0XT-TRy.js:48:1894
[OI] [DEBUG] [UI-ADAPTER:bootstrap-538] lifecycle:transition Lifecycle transition: observing → themed undefined index-D0XT-TRy.js:48:1853
[OI] [DEBUG] [UI-ADAPTER:bootstrap-538] applyTheme:done 
Object { name: "Dark Theme", id: "dark", logo: "/themes/default/logo.png", css: "/themes/dark/theme.css", mode: "dark", font: "Arial, sans-serif", colors: {…}, layout: {…} }
index-D0XT-TRy.js:48:1853
[OI] [INFO] [UI-ADAPTER:bootstrap-538] theme:apply:end Theme 'dark' applied undefined index-D0XT-TRy.js:48:1894
[CSS-DIAG] [UiSystemLoaderService.applyTheme] done 
Object { systemId: "bootstrap-538", themeId: "dark" }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [MAIN.applyStartupUiSettings] system applyTheme complete 
Object {  }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] [MAIN.applyStartupUiSettings] done 
Object {  }
index-D0XT-TRy.js:31:3156
[CSS-DIAG] UI-System + Theme applied 
Object {  }
index-D0XT-TRy.js:31:3156
ThemeService::loadThemeConfig(default) index-D0XT-TRy.js:48:2318
[CSS-DIAG] ThemeConfig loaded 
Object { name: "Default Theme", id: "default", logo: "/themes/default/logo.png", css: "/themes/default/theme.css", mode: "light", font: "Arial, sans-serif", colors: {…}, layout: {…} }
index-D0XT-TRy.js:31:3156
[ModuleService][constructor]: starting index-D0XT-TRy.js:31:5042
[ModuleService] Running under Vite (browser). index-D0XT-TRy.js:31:5115
[Preload] Loading dev-sync index-D0XT-TRy.js:31:7400
ModuleService::loadModule()/01: index-D0XT-TRy.js:31:8038
[ModuleService] expectedPathFragment: src/CdShell/sys/dev-sync/view/index.js index-D0XT-TRy.js:31:8202
[ModuleService] 1 index-D0XT-TRy.js:31:8262
[ModuleService][loadModule] pathKey: /src/CdShell/sys/dev-sync/view/index.js index-D0XT-TRy.js:31:8539
[ModuleService][loadModule] moduleInfo: 
Object { ctx: "sys", moduleId: "cd-push", moduleName: "Auto-Generated Module", moduleGuid: "auto-guid", controllers: (1) […], menu: [] }
index-D0XT-TRy.js:31:8698
[ModuleService][loadModule] moduleInfo.controllers: 
Array [ {…} ]
index-D0XT-TRy.js:31:8757
[ModuleService] Loaded module metadata passively: dev-sync. Setup skipped. index-D0XT-TRy.js:31:8909
[ModuleService] Loaded 'dev-sync' (Vite mode) at 13/01/2026, 18:47:57 index-D0XT-TRy.js:31:8997
[Preload] Controller component 'IdeAgentService' not found in module dev-sync. index-D0XT-TRy.js:31:7696
[Preload] Completed IdeAgentService index-D0XT-TRy.js:31:7795
[Preload] Loading dev-sync index-D0XT-TRy.js:31:7400
ModuleService::loadModule()/01: index-D0XT-TRy.js:31:8038
[ModuleService] expectedPathFragment: src/CdShell/sys/dev-sync/view/index.js index-D0XT-TRy.js:31:8202
[ModuleService] 1 index-D0XT-TRy.js:31:8262
[ModuleService][loadModule] pathKey: /src/CdShell/sys/dev-sync/view/index.js index-D0XT-TRy.js:31:8539
[ModuleService][loadModule] moduleInfo: 
Object { ctx: "sys", moduleId: "cd-push", moduleName: "Auto-Generated Module", moduleGuid: "auto-guid", controllers: (1) […], menu: [] }
index-D0XT-TRy.js:31:8698
[ModuleService][loadModule] moduleInfo.controllers: 
Array [ {…} ]
index-D0XT-TRy.js:31:8757
[ModuleService] Loaded module metadata passively: dev-sync. Setup skipped. index-D0XT-TRy.js:31:8909
[ModuleService] Loaded 'dev-sync' (Vite mode) at 13/01/2026, 18:47:57 index-D0XT-TRy.js:31:8997
[Preload] Controller component 'IdeAgentClientService' not found in module dev-sync. index-D0XT-TRy.js:31:7696
[Preload] Completed IdeAgentClientService index-D0XT-TRy.js:31:7795
ModuleService::loadModule()/01: index-D0XT-TRy.js:31:8038
[ModuleService] expectedPathFragment: src/CdShell/sys/cd-user/view/index.js index-D0XT-TRy.js:31:8202
[ModuleService] 1 index-D0XT-TRy.js:31:8262
[ModuleService][loadModule] pathKey: /src/CdShell/sys/cd-user/view/index.js index-D0XT-TRy.js:31:8539
[ModuleService][loadModule] moduleInfo: 
Object { ctx: "sys", isDefault: true, moduleId: "cd-user", moduleName: "Auto-Generated Module", moduleGuid: "auto-guid", controllers: (2) […], menu: (1) […] }
index-D0XT-TRy.js:31:8698
[ModuleService][loadModule] moduleInfo.controllers: 
Array [ {…}, {…} ]
index-D0XT-TRy.js:31:8757
[ModuleService] Loaded 'cd-user' (Vite mode) at 13/01/2026, 18:47:57 index-D0XT-TRy.js:31:8997
ModuleService::loadModule()/01: index-D0XT-TRy.js:31:8038
[ModuleService] expectedPathFragment: src/CdShell/sys/cd-admin/view/index.js index-D0XT-TRy.js:31:8202
[ModuleService] 1 index-D0XT-TRy.js:31:8262
[ModuleService][loadModule] pathKey: /src/CdShell/sys/cd-admin/view/index.js index-D0XT-TRy.js:31:8539
[ModuleService][loadModule] moduleInfo: 
Object { ctx: "sys", moduleId: "cd-admin", moduleName: "cd-admin", moduleGuid: "aaaa-bbbb-cccc-dddd", controllers: (1) […], menu: (1) […] }
index-D0XT-TRy.js:31:8698
[ModuleService][loadModule] moduleInfo.controllers: 
Array [ {…} ]
index-D0XT-TRy.js:31:8757
[ModuleService] Loaded module metadata passively: cd-admin. Setup skipped. index-D0XT-TRy.js:31:8909
[ModuleService] Loaded 'cd-admin' (Vite mode) at 13/01/2026, 18:47:57 index-D0XT-TRy.js:31:8997
ModuleService::loadModule()/01: index-D0XT-TRy.js:31:8038
[ModuleService] expectedPathFragment: src/CdShell/sys/moduleman/view/index.js index-D0XT-TRy.js:31:8202
[ModuleService] 1 index-D0XT-TRy.js:31:8262
[ModuleService][loadModule] pathKey: /src/CdShell/sys/moduleman/view/index.js index-D0XT-TRy.js:31:8539
[ModuleService][loadModule] moduleInfo: 
Object { ctx: "sys", moduleId: "moduleman-consumer-resource", moduleName: "consumer-resource", moduleGuid: "consr-0001-0000-0000", controllers: (2) […], menu: (1) […] }
index-D0XT-TRy.js:31:8698
[ModuleService][loadModule] moduleInfo.controllers: 
Array [ {…}, {…} ]
index-D0XT-TRy.js:31:8757
[ModuleService] Loaded module metadata passively: moduleman. Setup skipped. index-D0XT-TRy.js:31:8909
[ModuleService] Loaded 'moduleman' (Vite mode) at 13/01/2026, 18:47:57 index-D0XT-TRy.js:31:8997
[CSS-DIAG] Modules Loaded 
Object { allowedModules: (3) […] }
index-D0XT-TRy.js:31:3156
[ControllerService][findControllerInfoByRoute] controllerName: sign-in index-D0XT-TRy.js:31:10082
[ControllerService][findControllerInfoByRoute] mod: { ctx: 'sys',
  isDefault: true,
  moduleId: 'cd-user',
  moduleName: 'Auto-Generated Module',
  moduleGuid: 'auto-guid',
  controllers: 
   [ { name: 'sign-in',
       instance: [Object],
       template: '\n      <form id="signInForm" class="cd-form">\n        <div class="cd-form-field">\n          <label for="userName">Username</label>\n          <input\n            id="userName"\n            name="userName"\n            cdFormControl\n            placeholder="Enter username"\n          />\n          <div class="error-message" data-error-for="userName"></div>\n        </div>\n\n        <div class="cd-form-field">\n          <label for="password">Password</label>\n          <input\n            id="password"\n            name="password"\n            type="password"\n            cdFormControl\n            placeholder="Enter password"\n          />\n          <div class="error-message" data-error-for="password"></div>\n        </div>\n\n        <button cdButton>Sign In</button>\n      </form>\n    ',
       default: true },
     { name: 'sign-up',
       instance: [Object],
       template: '\n      <form id="signUpForm" class="cd-sign-up">\n        <h1 class="cd-heading">Signup</h1>\n\n        <label>Username</label>\n        <input cd-model="username" placeholder="Username" />\n\n        <label>Password</label>\n        <input cd-model="password" type="password" placeholder="Password" />\n\n        <button type="button" cd-click="auth">Signup</button>\n      </form>\n    ',
       default: false } ],
  menu: [ { label: 'cd-user', route: 'sys/cd-user', children: [Object] } ] } index-D0XT-TRy.js:31:10162
[ControllerService][findControllerInfoByRoute] controllerName: sign-up index-D0XT-TRy.js:31:10082
[ControllerService][findControllerInfoByRoute] mod: { ctx: 'sys',
  isDefault: true,
  moduleId: 'cd-user',
  moduleName: 'Auto-Generated Module',
  moduleGuid: 'auto-guid',
  controllers: 
   [ { name: 'sign-in',
       instance: [Object],
       template: '\n      <form id="signInForm" class="cd-form">\n        <div class="cd-form-field">\n          <label for="userName">Username</label>\n          <input\n            id="userName"\n            name="userName"\n            cdFormControl\n            placeholder="Enter username"\n          />\n          <div class="error-message" data-error-for="userName"></div>\n        </div>\n\n        <div class="cd-form-field">\n          <label for="password">Password</label>\n          <input\n            id="password"\n            name="password"\n            type="password"\n            cdFormControl\n            placeholder="Enter password"\n          />\n          <div class="error-message" data-error-for="password"></div>\n        </div>\n\n        <button cdButton>Sign In</button>\n      </form>\n    ',
       default: true },
     { name: 'sign-up',
       instance: [Object],
       template: '\n      <form id="signUpForm" class="cd-sign-up">\n        <h1 class="cd-heading">Signup</h1>\n\n        <label>Username</label>\n        <input cd-model="username" placeholder="Username" />\n\n        <label>Password</label>\n        <input cd-model="password" type="password" placeholder="Password" />\n\n        <button type="button" cd-click="auth">Signup</button>\n      </form>\n    ',
       default: false } ],
  menu: [ { label: 'cd-user', route: 'sys/cd-user', children: [Object] } ] } index-D0XT-TRy.js:31:10162
[ControllerService][findControllerInfoByRoute] controllerName: settings index-D0XT-TRy.js:31:10082
[ControllerService][findControllerInfoByRoute] mod: { ctx: 'sys',
  moduleId: 'cd-admin',
  moduleName: 'cd-admin',
  moduleGuid: 'aaaa-bbbb-cccc-dddd',
  controllers: 
   [ { name: 'settings',
       instance: [Object],
       template: [Function: template],
       default: false } ],
  menu: [ { label: 'cd-admin', route: 'sys/cd-admin', children: [Object] } ],
  isDefault: false } index-D0XT-TRy.js:31:10162
[ControllerService][findControllerInfoByRoute] controllerName: consumer-resource index-D0XT-TRy.js:31:10082
[ControllerService][findControllerInfoByRoute] mod: { ctx: 'sys',
  moduleId: 'moduleman-consumer-resource',
  moduleName: 'consumer-resource',
  moduleGuid: 'consr-0001-0000-0000',
  controllers: 
   [ { name: 'consumer-resource',
       instance: [Object],
       template: '\n      <div class="cd-panel">\n        <h2>Consumer Shell Configuration</h2>\n\n        <form id="consumerShellConfigForm" class="cd-form">\n          <fieldset>\n            <legend>Identity</legend>\n\n            <div class="cd-form-field">\n              <label>Application Name</label>\n              <input type="text" name="appName" cdFormControl />\n            </div>\n\n            <div class="cd-form-field">\n              <label>Log Level</label>\n              <select name="logLevel" cdFormControl>\n                <option value="debug">debug</option>\n                <option value="info">info</option>\n                <option value="warn">warn</option>\n                <option value="error">error</option>\n              </select>\n            </div>\n          </fieldset>\n\n          <fieldset>\n            <legend>Startup (Splash)</legend>\n\n            <div class="cd-form-field">\n              <label>\n                <input type="checkbox" name="splashEnabled" cdFormControl />\n                Enable Splash Screen\n              </label>\n            </div>\n\n            <div class="cd-form-field">\n              <label>Splash Asset Path</label>\n              <input type="text" name="splashPath" cdFormControl />\n            </div>\n\n            <div class="cd-form-field">\n              <label>Minimum Duration (ms)</label>\n              <input type="number" name="splashMinDuration" cdFormControl />\n            </div>\n          </fieldset>\n\n          <button cdButton (click)="onSave()">Save Configuration</button>\n        </form>\n      </div>\n    ',
       default: false },
     { name: 'consumer-resource2',
       instance: [Object],
       template: '\n    <div class="cd-panel">\n      <div class="cd-panel-header">\n        <h2><i class="bi bi-gear-wide-connected"></i> Tenant Shell Administration</h2>\n        <p class="text-muted">Manage corporate branding, UI enforcement policies, and user permissions.</p>\n      </div>\n\n      <form id="consumerShellConfigForm" class="cd-form">\n        \n        <cd-tabs id="shellConfigTabs" active-tab="tab-identity">\n          \n          <cd-tab id="tab-identity" icon="fingerprint" label="Identity">\n            <div class="cd-section-box mt-3">\n              <div class="cd-form-field">\n                <label>Application Display Name</label>\n                <input type="text" name="appName" cdFormControl placeholder="e.g. CorpDesk Enterprise" />\n              </div>\n              <div class="cd-form-field">\n                <label>Application Description</label>\n                <textarea name="appDescription" cdFormControl rows="2"></textarea>\n              </div>\n              <div class="cd-form-field mt-4">\n                  <label class="fw-bold">Corporate Logo</label>\n                  <p class="text-muted small">Update your organization\'s visual identity. Supported: PNG, JPG (Max 2MB).</p>\n                  \n                  <gvp-uploader \n                    name="tenantLogo" \n                    cdFormControl \n                    accept=".png,.jpg,.jpeg"\n                    max-size="2048"\n                    data-current-preview="http://localhost:5173/themes/default/logo.png">\n                  </gvp-uploader>\n                </div>\n            </div>\n          </cd-tab>\n\n          <cd-tab id="tab-environment" icon="cpu" label="Environment">\n            <div class="cd-section-box mt-3">\n              <div class="cd-form-field">\n                <label>Default Startup Module</label>\n                <input type="text" name="defaultModulePath" cdFormControl placeholder="sys/dashboard" />\n              </div>\n              \n              <div class="cd-grid col-2">\n                <div class="cd-form-field">\n                  <label>Log Verbosity</label>\n                  <select name="logLevel" cdFormControl>\n                    <option value="debug">Debug (Development)</option>\n                    <option value="info">Info (Standard)</option>\n                    <option value="warn">Warn (Production)</option>\n                    <option value="error">Error (Critical Only)</option>\n                  </select>\n                </div>\n                <div class="cd-form-field">\n                  <label>Splash Duration (ms)</label>\n                  <input type="number" name="splashMinDuration" cdFormControl />\n                </div>\n              </div>\n\n              <div class="cd-form-field checkbox-group">\n                <label>\n                  <input type="checkbox" name="splashEnabled" cdFormControl />\n                  Enable Animated Boot Sequence (Splash)\n                </label>\n              </div>\n            </div>\n          </cd-tab>\n\n          <cd-tab id="tab-governance" icon="shield-lock" label="UI Governance">\n            <div class="cd-section-box mt-3">\n              <h5>Default Visual Experience</h5>\n              <div class="cd-grid col-3">\n                <div class="cd-form-field">\n                  <label>System Adaptor</label>\n                  <select name="defaultUiSystemId" cdFormControl>\n                    <option value="bootstrap-538">Bootstrap 5</option>\n                    <option value="material">Material Design</option>\n                  </select>\n                </div>\n                <div class="cd-form-field">\n                  <label>Corporate Theme</label>\n                  <select name="defaultThemeId" cdFormControl>\n                    <option value="default">Light (Default)</option>\n                    <option value="dark">Dark Mode</option>\n                  </select>\n                </div>\n                <div class="cd-form-field">\n                  <label>Form Style</label>\n                  <select name="defaultFormVariant" cdFormControl>\n                    <option value="standard">Standard</option>\n                    <option value="outlined">Outlined</option>\n                    <option value="filled">Filled</option>\n                  </select>\n                </div>\n              </div>\n\n              <h5 class="mt-4 text-danger">Enforced Policies (Locks)</h5>\n              <div class="cd-policy-grid">\n                <div class="cd-form-field">\n                  <label><input type="checkbox" name="lockUiSystem" cdFormControl /> Lock UI Framework</label>\n                </div>\n                <div class="cd-form-field">\n                  <label><input type="checkbox" name="lockTheme" cdFormControl /> Lock Corporate Theme</label>\n                </div>\n              </div>\n            </div>\n          </cd-tab>\n\n          <cd-tab id="tab-personalization" icon="person-gear" label="Personalization">\n            <div class="cd-section-box mt-3">\n              <div class="cd-form-field">\n                <label class="cd-switch">\n                  <input type="checkbox" name="userPersonalizationAllowed" cdFormControl />\n                  <span class="cd-slider"></span>\n                  Allow Users to customize their own Theme/UI\n                </label>\n                <p class="text-small text-muted">If disabled, the "User Preferences" menu will be hidden for all non-admin users.</p>\n              </div>\n            </div>\n          </cd-tab>\n\n        </cd-tabs>\n\n        <div class="cd-action-bar mt-4">\n          <button cdButton class="btn-save" (click)="onSave()">\n            <i class="bi bi-cloud-check"></i> Commit Tenant Configuration\n          </button>\n        </div>\n        \n      </form>\n    </div>\n  ',
       default: false } ],
  menu: [ { label: 'consumer', route: 'sys/consumer', children: [Object] } ],
  isDefault: false } index-D0XT-TRy.js:31:10162
[ControllerService][findControllerInfoByRoute] controllerName: consumer-resource2 index-D0XT-TRy.js:31:10082
[ControllerService][findControllerInfoByRoute] mod: { ctx: 'sys',
  moduleId: 'moduleman-consumer-resource',
  moduleName: 'consumer-resource',
  moduleGuid: 'consr-0001-0000-0000',
  controllers: 
   [ { name: 'consumer-resource',
       instance: [Object],
       template: '\n      <div class="cd-panel">\n        <h2>Consumer Shell Configuration</h2>\n\n        <form id="consumerShellConfigForm" class="cd-form">\n          <fieldset>\n            <legend>Identity</legend>\n\n            <div class="cd-form-field">\n              <label>Application Name</label>\n              <input type="text" name="appName" cdFormControl />\n            </div>\n\n            <div class="cd-form-field">\n              <label>Log Level</label>\n              <select name="logLevel" cdFormControl>\n                <option value="debug">debug</option>\n                <option value="info">info</option>\n                <option value="warn">warn</option>\n                <option value="error">error</option>\n              </select>\n            </div>\n          </fieldset>\n\n          <fieldset>\n            <legend>Startup (Splash)</legend>\n\n            <div class="cd-form-field">\n              <label>\n                <input type="checkbox" name="splashEnabled" cdFormControl />\n                Enable Splash Screen\n              </label>\n            </div>\n\n            <div class="cd-form-field">\n              <label>Splash Asset Path</label>\n              <input type="text" name="splashPath" cdFormControl />\n            </div>\n\n            <div class="cd-form-field">\n              <label>Minimum Duration (ms)</label>\n              <input type="number" name="splashMinDuration" cdFormControl />\n            </div>\n          </fieldset>\n\n          <button cdButton (click)="onSave()">Save Configuration</button>\n        </form>\n      </div>\n    ',
       default: false },
     { name: 'consumer-resource2',
       instance: [Object],
       template: '\n    <div class="cd-panel">\n      <div class="cd-panel-header">\n        <h2><i class="bi bi-gear-wide-connected"></i> Tenant Shell Administration</h2>\n        <p class="text-muted">Manage corporate branding, UI enforcement policies, and user permissions.</p>\n      </div>\n\n      <form id="consumerShellConfigForm" class="cd-form">\n        \n        <cd-tabs id="shellConfigTabs" active-tab="tab-identity">\n          \n          <cd-tab id="tab-identity" icon="fingerprint" label="Identity">\n            <div class="cd-section-box mt-3">\n              <div class="cd-form-field">\n                <label>Application Display Name</label>\n                <input type="text" name="appName" cdFormControl placeholder="e.g. CorpDesk Enterprise" />\n              </div>\n              <div class="cd-form-field">\n                <label>Application Description</label>\n                <textarea name="appDescription" cdFormControl rows="2"></textarea>\n              </div>\n              <div class="cd-form-field mt-4">\n                  <label class="fw-bold">Corporate Logo</label>\n                  <p class="text-muted small">Update your organization\'s visual identity. Supported: PNG, JPG (Max 2MB).</p>\n                  \n                  <gvp-uploader \n                    name="tenantLogo" \n                    cdFormControl \n                    accept=".png,.jpg,.jpeg"\n                    max-size="2048"\n                    data-current-preview="http://localhost:5173/themes/default/logo.png">\n                  </gvp-uploader>\n                </div>\n            </div>\n          </cd-tab>\n\n          <cd-tab id="tab-environment" icon="cpu" label="Environment">\n            <div class="cd-section-box mt-3">\n              <div class="cd-form-field">\n                <label>Default Startup Module</label>\n                <input type="text" name="defaultModulePath" cdFormControl placeholder="sys/dashboard" />\n              </div>\n              \n              <div class="cd-grid col-2">\n                <div class="cd-form-field">\n                  <label>Log Verbosity</label>\n                  <select name="logLevel" cdFormControl>\n                    <option value="debug">Debug (Development)</option>\n                    <option value="info">Info (Standard)</option>\n                    <option value="warn">Warn (Production)</option>\n                    <option value="error">Error (Critical Only)</option>\n                  </select>\n                </div>\n                <div class="cd-form-field">\n                  <label>Splash Duration (ms)</label>\n                  <input type="number" name="splashMinDuration" cdFormControl />\n                </div>\n              </div>\n\n              <div class="cd-form-field checkbox-group">\n                <label>\n                  <input type="checkbox" name="splashEnabled" cdFormControl />\n                  Enable Animated Boot Sequence (Splash)\n                </label>\n              </div>\n            </div>\n          </cd-tab>\n\n          <cd-tab id="tab-governance" icon="shield-lock" label="UI Governance">\n            <div class="cd-section-box mt-3">\n              <h5>Default Visual Experience</h5>\n              <div class="cd-grid col-3">\n                <div class="cd-form-field">\n                  <label>System Adaptor</label>\n                  <select name="defaultUiSystemId" cdFormControl>\n                    <option value="bootstrap-538">Bootstrap 5</option>\n                    <option value="material">Material Design</option>\n                  </select>\n                </div>\n                <div class="cd-form-field">\n                  <label>Corporate Theme</label>\n                  <select name="defaultThemeId" cdFormControl>\n                    <option value="default">Light (Default)</option>\n                    <option value="dark">Dark Mode</option>\n                  </select>\n                </div>\n                <div class="cd-form-field">\n                  <label>Form Style</label>\n                  <select name="defaultFormVariant" cdFormControl>\n                    <option value="standard">Standard</option>\n                    <option value="outlined">Outlined</option>\n                    <option value="filled">Filled</option>\n                  </select>\n                </div>\n              </div>\n\n              <h5 class="mt-4 text-danger">Enforced Policies (Locks)</h5>\n              <div class="cd-policy-grid">\n                <div class="cd-form-field">\n                  <label><input type="checkbox" name="lockUiSystem" cdFormControl /> Lock UI Framework</label>\n                </div>\n                <div class="cd-form-field">\n                  <label><input type="checkbox" name="lockTheme" cdFormControl /> Lock Corporate Theme</label>\n                </div>\n              </div>\n            </div>\n          </cd-tab>\n\n          <cd-tab id="tab-personalization" icon="person-gear" label="Personalization">\n            <div class="cd-section-box mt-3">\n              <div class="cd-form-field">\n                <label class="cd-switch">\n                  <input type="checkbox" name="userPersonalizationAllowed" cdFormControl />\n                  <span class="cd-slider"></span>\n                  Allow Users to customize their own Theme/UI\n                </label>\n                <p class="text-small text-muted">If disabled, the "User Preferences" menu will be hidden for all non-admin users.</p>\n              </div>\n            </div>\n          </cd-tab>\n\n        </cd-tabs>\n\n        <div class="cd-action-bar mt-4">\n          <button cdButton class="btn-save" (click)="onSave()">\n            <i class="bi bi-cloud-check"></i> Commit Tenant Configuration\n          </button>\n        </div>\n        \n      </form>\n    </div>\n  ',
       default: false } ],
  menu: [ { label: 'consumer', route: 'sys/consumer', children: [Object] } ],
  isDefault: false } index-D0XT-TRy.js:31:10162
[CSS-DIAG] Menu prepared 
Array(3) [ {…}, {…}, {…} ]
index-D0XT-TRy.js:31:3156
Starting renderMenuWithSystem() index-D0XT-TRy.js:31:10794
renderMenuWithSystem()/01 index-D0XT-TRy.js:31:10843
MenuService::renderPlainMenu()/menu: 
        <li
          id="menu-item-menu-item-cd-user"
          class="cd-menu-item"
          data-id="menu-item-cd-user"
          data-type="route"
          data-route="sys/cd-user"
          
          tabindex="0"
          role="button"
        >
          <a href="#" class="cd-menu-link" data-id="menu-item-cd-user">
            <span class="cd-menu-label">cd-user</span>
            <span class="cd-menu-toggle-icon fa fa-chevron-right"></span>
          </a>
          <ul class="cd-submenu">
        <li
          id="menu-item-menu-item-cd-user-sign-in"
          class="cd-menu-item"
          data-id="menu-item-cd-user-sign-in"
          data-type="route"
          data-route="sys/cd-user/sign-in"
          
          tabindex="0"
          role="button"
        >
          <a href="#" class="cd-menu-link" data-id="menu-item-cd-user-sign-in">
            <span class="cd-menu-label">sign-in</span>
            
          </a>
          
        </li>
      
        <li
          id="menu-item-menu-item-cd-user-sign-up"
          class="cd-menu-item"
          data-id="menu-item-cd-user-sign-up"
          data-type="route"
          data-route="sys/cd-user/sign-up"
          
          tabindex="0"
          role="button"
        >
          <a href="#" class="cd-menu-link" data-id="menu-item-cd-user-sign-up">
            <span class="cd-menu-label">sign-up</span>
            
          </a>
          
        </li>
      </ul>
        </li>
      
        <li
          id="menu-item-menu-item-cd-admin"
          class="cd-menu-item"
          data-id="menu-item-cd-admin"
          data-type="route"
          data-route="sys/cd-admin"
          
          tabindex="0"
          role="button"
        >
          <a href="#" class="cd-menu-link" data-id="menu-item-cd-admin">
            <span class="cd-menu-label">cd-admin</span>
            <span class="cd-menu-toggle-icon fa fa-chevron-right"></span>
          </a>
          <ul class="cd-submenu">
        <li
          id="menu-item-menu-item-cd-admin-settings"
          class="cd-menu-item"
          data-id="menu-item-cd-admin-settings"
          data-type="route"
          data-route="sys/cd-admin/settings"
          
          tabindex="0"
          role="button"
        >
          <a href="#" class="cd-menu-link" data-id="menu-item-cd-admin-settings">
            <span class="cd-menu-label">settings</span>
            
          </a>
          
        </li>
      </ul>
        </li>
      
        <li
          id="menu-item-menu-item-consumer"
          class="cd-menu-item"
          data-id="menu-item-consumer"
          data-type="route"
          data-route="sys/consumer"
          
          tabindex="0"
          role="button"
        >
          <a href="#" class="cd-menu-link" data-id="menu-item-consumer">
            <span class="cd-menu-label">consumer</span>
            <span class="cd-menu-toggle-icon fa fa-chevron-right"></span>
          </a>
          <ul class="cd-submenu">
        <li
          id="menu-item-menu-item-consumer-consumer-resource"
          class="cd-menu-item"
          data-id="menu-item-consumer-consumer-resource"
          data-type="route"
          data-route="sys/moduleman/consumer-resource"
          
          tabindex="0"
          role="button"
        >
          <a href="#" class="cd-menu-link" data-id="menu-item-consumer-consumer-resource">
            <span class="cd-menu-label">consumer-resource</span>
            
          </a>
          
        </li>
      
        <li
          id="menu-item-menu-item-consumer-consumer-resource2"
          class="cd-menu-item"
          data-id="menu-item-consumer-consumer-resource2"
          data-type="route"
          data-route="sys/moduleman/consumer-resource2"
          
          tabindex="0"
          role="button"
        >
          <a href="#" class="cd-menu-link" data-id="menu-item-consumer-consumer-resource2">
            <span class="cd-menu-label">consumer-resource2</span>
            
          </a>
          
        </li>
      </ul>
        </li>
      index-D0XT-TRy.js:31:11455
renderMenuWithSystem()/adapter: {"instance":null} index-D0XT-TRy.js:31:11065
renderMenuWithSystem()/03 index-D0XT-TRy.js:31:11253
renderMenuWithSystem()/04 index-D0XT-TRy.js:31:11340
[CSS-DIAG] Sidebar rendered 
Object {  }
index-D0XT-TRy.js:31:3156
[SIDEBAR-DIAG] Sidebar State: index-D0XT-TRy.js:31:3362
display: flex index-D0XT-TRy.js:31:3451
position: relative index-D0XT-TRy.js:31:3485
width: 260px index-D0XT-TRy.js:31:3521
flex-direction: column index-D0XT-TRy.js:31:3551
css file winning: 
<aside id="cd-sidebar">
index-D0XT-TRy.js:31:3598
MenuService::loadResource()/start... index-D0XT-TRy.js:31:13302
[MenuService][loadResource] options: 
Object { item: {…} }
index-D0XT-TRy.js:31:13354
[ControllerCacheService][getInstance] start... index-D0XT-TRy.js:22:6771
MenuService::loadResource()/02: Retrieving controller via cache service index-D0XT-TRy.js:31:13820
[ControllerCacheService][getOrInitializeController] start... index-D0XT-TRy.js:22:6919
[ControllerCacheService] Creating new instance for: sys/cd-user/sign-in index-D0XT-TRy.js:22:7103
CdFormGroup::_constructor()/01 cd-directive-binder.service-DGbLY5eG.js:1:46
CdDirectiveBinderService::constructor()/start cd-directive-binder.service-DGbLY5eG.js:1:1416
[Binder] UI-System set to: bootstrap-538 (via window.CD_ACTIVE_UISYSTEM) cd-directive-binder.service-DGbLY5eG.js:1:1622
[ControllerCacheService] Cached instance for sys/cd-user/sign-in index-D0XT-TRy.js:22:7762
[MenuService] Waiting for controller services to initialize... attempt 1 index-D0XT-TRy.js:31:14143
[MenuService] Waiting for controller services to initialize... attempt 2 index-D0XT-TRy.js:31:14143
[MenuService] Waiting for controller services to initialize... attempt 3 index-D0XT-TRy.js:31:14143
[OI] [INFO] [UI-ADAPTER:bootstrap-538] map:concept [Bootstrap538Adapter] mapTabs() undefined index-D0XT-TRy.js:48:1894
[MenuService] Waiting for controller services to initialize... attempt 4 index-D0XT-TRy.js:31:14143
[MenuService] Waiting for controller services to initialize... attempt 5 index-D0XT-TRy.js:31:14143
[MenuService] Waiting for controller services to initialize... attempt 6 index-D0XT-TRy.js:31:14143
[MenuService] Waiting for controller services to initialize... attempt 7 index-D0XT-TRy.js:31:14143
[MenuService] Waiting for controller services to initialize... attempt 8 index-D0XT-TRy.js:31:14143
[MenuService] Waiting for controller services to initialize... attempt 9 index-D0XT-TRy.js:31:14143
[MenuService] Waiting for controller services to initialize... attempt 10 index-D0XT-TRy.js:31:14143
MenuService::loadResource()/03: Injecting template into DOM index-D0XT-TRy.js:31:14286
MenuService::loadResource()/04: Executing __activate() index-D0XT-TRy.js:31:14541
[ctlSignIn][__activate] 01 index-BEx0eJtE.js:28:584
[CdDirectiveBinderService][bindToDom] start cd-directive-binder.service-DGbLY5eG.js:1:1735
[Binder] Fired event: cd:form:bound cd-directive-binder.service-DGbLY5eG.js:1:3255
MenuService::loadResource()/end index-D0XT-TRy.js:31:14786
[CSS-DIAG] Default controller loaded 
Object {  }
index-D0XT-TRy.js:31:3156
[SHELL] [DEBUG] [Main] app fully bootstrapped index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [Splash] waiting 
Object { splashAnimDone: false, appReady: true }
index-D0XT-TRy.js:48:1853
[CSS-DIAG] Main.run() complete 
Object {  }
index-D0XT-TRy.js:31:3156
[OI] [INFO] [UI-ADAPTER:bootstrap-538] map:concept [Bootstrap538Adapter] mapTabs() undefined index-D0XT-TRy.js:48:1894
[OI] [INFO] [UI-ADAPTER:bootstrap-538] map:concept [Bootstrap538Adapter] mapTabs() undefined index-D0XT-TRy.js:48:1894
[SHELL] [DEBUG] [Splash] animation completed index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [Splash] conditions met → hiding splash index-D0XT-TRy.js:48:1853
[SHELL] [DEBUG] [Splash] removed, app revealed index-D0XT-TRy.js:48:1853
[OI] [INFO] [UI-ADAPTER:bootstrap-538] map:concept [Bootstrap538Adapter] mapTabs() undefined index-D0XT-TRy.js:48:1894
Error: Promised response from onMessage listener went out of scope index.js:4716:38
```