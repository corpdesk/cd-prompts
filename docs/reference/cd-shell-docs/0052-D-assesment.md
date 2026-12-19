Based on the data and logs provided, I have identified a critical structural change in the backend response that is preventing the menu from rendering.

### The Root Cause: Configuration Source Mismatch

In **Case 1 (Working)**, the shell was using its internal **static** configuration because the login response did not provide a `shellConfig` object. This allowed the system to fall back to the default `uiConfig` which points to `/assets/ui-systems/`.

In **Case 2 (Broken)**, you provided a full `shellConfig` object. While this is "compliant" with the interface, it has triggered a change in how the shell resolves its configuration:

1. **Resolution Mode Change:** The shell detected the configuration source as `consumer`.
2. **Missing `uiConfig` Level:** In the **Case 2** JSON, the properties like `defaultUiSystemId` and `uiSystemBasePath` are placed directly inside `shellConfig`. However, the reference interfaces and the working **Case 1** data expect these to be nested inside a `uiConfig` property.
3. **Path Resolution Failure:** Because `uiSystemBasePath` is missing from the expected `uiConfig` object, the `UiSystemLoaderService` cannot find the `descriptor.json` files for the UI systems.

### Log Evidence

* **Case 1 Logs:** Shows `[PHASE][Cache] shellConfig { source: "static", ... }` followed by successful loading of descriptors from `/assets/ui-systems/`.
* **Case 2 Logs:** Shows `[PHASE][Cache] shellConfig { source: "resolved", ... }` but then fails to resolve the UI system because the configuration nesting is incorrect.

### How to Resolve

To fix this, you need to wrap the UI-related settings inside a `uiConfig` object within your backend's `shellConfig` response.

**Update your Backend JSON to this structure:**

```json
{
  "description": "...",
  "shellConfig": {
    "source": "consumer",
    "appName": "Corpdesk PWA",
    "uiConfig": {
      "defaultUiSystemId": "bootstrap-538",
      "defaultThemeId": "acme-corporate-dark",
      "defaultFormVariant": "outlined",
      "uiSystemBasePath": "/assets/ui-systems/",
      "installedUiSystems": [ ... ] 
    },
    "envConfig": { ... }
  }
}

```

### Additional Observation

In **Case 2**, you defined `lockedUiSystems` as `["acme-internal"]`. Ensure that "acme-internal" is actually present in the `installedUiSystems` list; otherwise, the shell may fail to initialize the menu because the requested UI system is "locked" but unavailable.

## Suggested Solution
Replace the json below for consumer-profile

```json
{
  "logo": {
    "alt": "ACME Corporation Logo",
    "url": "https://assets.acmecorp.com/logo.png",
    "width": 200,
    "format": "png",
    "height": 60
  },
  "tags": ["enterprise", "manufacturing", "global"],
  "description": "ACME Corporation - Global manufacturing and technology solutions provider",
  "shellConfig": {
    "source": "consumer",
    "appName": "Corpdesk PWA",
    "fallbackTitle": "Corpdesk PWA",
    "appVersion": "1.0.0",
    "appDescription": "Corpdesk PWA",
    "logLevel": "debug",
    "defaultModulePath": "sys/cd-user",
    
    "uiConfig": {
      "defaultUiSystemId": "material-design",
      "defaultThemeId": "dark",
      "defaultFormVariant": "standard",
      "uiSystemBasePath": "/assets/ui-systems/",
      "userPersonalizationAllowed": true
    },

    "splash": {
      "enabled": true,
      "path": "/splashscreens/corpdesk-default.html",
      "minDuration": 3400
    },

    "themeConfig": {
      "currentThemePath": "/themes/default/theme.json",
      "accessibleThemes": ["default", "dark", "contrast"]
    },

    "envConfig": {
      "production": true,
      "apiHost": "https://localhost",
      "sioHost": "https://localhost",
      "shellHost": "https://localhost",
      "consumer": "ACME_CORP",
      "clientAppId": 2,
      "wsMode": "sio",
      "mfManifestPath": "/assets/mf.manifest.json",
      "apiOptions": {
        "headers": { "Content-Type": "application/json" }
      }
    }
  }
}
```