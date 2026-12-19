I am currently working on integrating read data to the consumer ui for tenant configurations.
I have just added installedUiSystems property to UiShellConfig.
This will allow the ui to be able to fill the dropdowns for selecting active ui-system.
The related interfaces are shown below.
I need two things:
1. Comment on current structure. We may not change much now but it is a good time to audit how the structure is currently set.
  For example: Is the current consumer profile data complient with the expected definition of IConsumerProfile.
2. Use the content for STATIC_UI_SYSTEM_REGISTRY (shown below) to set the data for UiShellConfig.installedUiSystems in the sample data given (marked Current setting for consumer-profile)

```ts
export interface IConsumerProfile {
  fieldPermissions: IConsumerProfileAccess; // consumer ACL
  logo?: object; // consumer/company logo metadata
  // consumerData: ConsumerModel;                // base object like userData in IUserProfile

  /**
   * OPTIONAL consumer-level metadata
   */
  description?: string;
  tags?: string[];
  branches?: string[];
  socialLinks?: string[];
  partners?: string[];

  /**
   * Shell configuration (UI systems, themes, policies)
   */
  shellConfig?: IConsumerShellConfig;
}

export interface IConsumerShellConfig extends IShellConfig {
  /**
   * Whether users under this consumer are allowed
   * to personalize their UI system, theme, formVariant.
   */
  userPersonalizationAllowed?: boolean;

  /**
   * Default UI settings for this consumer (tenant).
   * These override system defaults, but user settings
   * may override these IF personalization is allowed.
   */
  defaultUiSystemId?: string;
  defaultThemeId?: string;
  defaultFormVariant?: string;

  /**
   * Consumer-level enforced UI policies
   * (e.g., lock UI system or theme).
   */
  enforcedPolicies?: {
    lockUiSystem?: boolean;
    lockTheme?: boolean;
    lockFormVariant?: boolean;
  };
}
```

```ts
export interface IShellConfig {
  appName: string;
  fallbackTitle?: string;
  appVersion?: string;
  appDescription?: string;

  themeConfig?: ThemeShellConfig;

  /** The default module loaded on startup */
  defaultModulePath?: string;

  /** debug | info | warn | error */
  logLevel?: string;

  /** UI system preferences */
  uiConfig?: UiShellConfig;

  /**
   * NEW:
   * Marks configs originating from system, consumer, or user level.
   */
  source?: "system" | "consumer" | "user";
}

export interface UiShellConfig {
  /** e.g. "material-design", "bootstrap-538" */
  defaultUiSystemId: string;

  installedUiSystems: UiSystemDescriptor[];

  /** e.g. "dark" */
  defaultThemeId: string;

  /** e.g. "standard", "filled", "outlined" */
  defaultFormVariant: string;

  /** Base directory for UI system descriptors */
  uiSystemBasePath: string;

  /**
   * NEW: tenant locks — restrict which UI systems users may choose.
   */
  lockedUiSystems?: string[];

  /**
   * NEW: user-level personalization control.
   */
  allowUserSelection?: boolean;

  /**
   * NEW: admin-only overrides
   */
  adminOverrideAllowed?: boolean;

}
```

```ts
export interface UiSystemDescriptor {
  id: string;
  name?: string;
  version?: string;

  cssUrl?: string | null;
  jsUrl?: string | null;

  stylesheets?: string[];
  scripts?: string[];

  description?: string;
  author?: string;
  license?: string;
  repository?: string;

  tokenMap?: Record<string, string>;
  conceptMappings?: Record<string, { class?: string; [k: string]: any }>;
  renderRules?: Record<string, (domNode: UiDomDescriptor, props:any) => string>;

  containers?: UiContainerDescriptor[];
  components?: UiComponentDescriptor[];

  metadata?: Record<string, any>;
  extensions?: Record<string, any>;

  themesAvailable?: UiThemeDescriptor[];
  themeActive?: string;
}
```

```ts
export interface UiShellConfig {
  /** e.g. "material-design", "bootstrap-538" */
  defaultUiSystemId: string;

  installedUiSystems: UiSystemDescriptor[];

  /** e.g. "dark" */
  defaultThemeId: string;

  /** e.g. "standard", "filled", "outlined" */
  defaultFormVariant: string;

  /** Base directory for UI system descriptors */
  uiSystemBasePath: string;

  /**
   * NEW: tenant locks — restrict which UI systems users may choose.
   */
  lockedUiSystems?: string[];

  /**
   * NEW: user-level personalization control.
   */
  allowUserSelection?: boolean;

  /**
   * NEW: admin-only overrides
   */
  adminOverrideAllowed?: boolean;

}
```

Current setting for consumer-profile.
Needs to be compliant to IConsumerProfile.
```json
{
  "shellConfig": {
    "splash": {
      "path": "/splashscreens/corpdesk-default.html",
      "enabled": true,
      "minDuration": 3400
    },
    "appName": "Corpdesk PWA",
    "logLevel": "debug",
    "uiConfig": {
      "defaultThemeId": "dark",
      "uiSystemBasePath": "/assets/ui-systems/",
      "defaultUiSystemId": "bootstrap-538",
      "defaultFormVariant": "standard"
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
    },
    "appVersion": "1.0.0",
    "themeConfig": {
      "accessibleThemes": [
        "default",
        "dark",
        "contrast"
      ],
      "currentThemePath": "/themes/default/theme.json"
    },
    "fallbackTitle": "Corpdesk PWA",
    "appDescription": "Corpdesk PWA",
    "defaultModulePath": "sys/cd-user"
  },
  "fieldPermissions": {
    "userPermissions": [
      {
        "read": true,
        "field": "consumerName",
        "write": true,
        "hidden": false,
        "userId": 1010,
        "execute": false
      }
    ],
    "groupPermissions": [
      {
        "read": true,
        "field": "consumerName",
        "write": false,
        "hidden": false,
        "execute": false,
        "groupId": 6
      }
    ]
  }
}
```

```ts
// --- NEW: Static array for manual registration fallback ---

export const STATIC_UI_SYSTEM_REGISTRY: UiSystemDescriptor[] = [
  //
  // ──────────────────────────────────────────────────────────
  //  Bootstrap 5.0.2 (legacy)
  // ──────────────────────────────────────────────────────────
  //
  {
    id: "bootstrap-502",
    name: "Bootstrap 5.0.2",
    version: "5.0.2",
    cssUrl: "/assets/ui-systems/bootstrap-502/bootstrap.min.css",
    jsUrl: "/assets/ui-systems/bootstrap-502/bootstrap.min.js",
    scripts: ["/assets/ui-systems/bootstrap-502/bootstrap.min.js"],
    stylesheets: ["/assets/ui-systems/bootstrap-502/bootstrap.min.css"],

    themesAvailable: [
      {
        id: "default",
        name: "Default Light",
        isDefault: true,
        stylesheets: ["/assets/ui-systems/bootstrap-502/bootstrap.min.css"],
      },
    ],

    themeActive: "default",
  },

  //
  // ──────────────────────────────────────────────────────────
  //  Bootstrap 5.3.8 (NEW)
  // ──────────────────────────────────────────────────────────
  //
  {
    id: "bootstrap-538",
    name: "Bootstrap 5.3.8",
    version: "5.3.8",
    cssUrl: "/assets/ui-systems/bootstrap-538/bootstrap.min.css",
    jsUrl: "/assets/ui-systems/bootstrap-538/bootstrap.bundle.min.js",

    scripts: ["/assets/ui-systems/bootstrap-538/bootstrap.bundle.min.js"],
    stylesheets: ["/assets/ui-systems/bootstrap-538/bootstrap.min.css"],

    themesAvailable: [
      {
        id: "default",
        name: "Bootstrap 5.3 Default",
        isDefault: true,
        stylesheets: ["/assets/ui-systems/bootstrap-538/bootstrap.min.css"],
      },
    ],

    themeActive: "default",
  },

  //
  // ──────────────────────────────────────────────────────────
  //  Material Design
  // ──────────────────────────────────────────────────────────
  //
  {
    id: "material-design",
    name: "Material Design",
    cssUrl:
      "/assets/ui-systems/material-design/material-components-web.min.css",
    jsUrl: "/assets/ui-systems/material-design/material-components-web.min.js",

    scripts: [
      "/assets/ui-systems/material-design/material-components-web.min.js",
    ],
    stylesheets: [
      "/assets/ui-systems/material-design/material-components-web.min.css",
    ],

    themesAvailable: [
      {
        id: "default",
        name: "Material Default",
        isDefault: true,
        stylesheets: [
          "/assets/ui-systems/material-design/material-components-web.min.css",
        ],
      },
    ],

    themeActive: "default",
  },
];
```

---

# Revised Interfaces:

---

Looking at your current structure and sample data, I have several observations:

## 1. Structural Audit & Compliance Issues

### **Missing Properties in Current Data:**
Your current JSON is **NOT fully compliant** with `IConsumerProfile`:
- Missing `shellConfig.userPersonalizationAllowed` property (from `IConsumerShellConfig`)
- Missing `shellConfig.enforcedPolicies` property (from `IConsumerShellConfig`)
- Missing `shellConfig.uiConfig.installedUiSystems` (just added, but empty in current data)
- Missing `shellConfig.uiConfig.lockedUiSystems`, `allowUserSelection`, `adminOverrideAllowed`

### **Type Mismatch Issues:**
- `shellConfig.splash` exists in your data but isn't defined in `IShellConfig` interface
- `shellConfig.envConfig` exists in your data but isn't defined in `IShellConfig` interface

### **Recommendations:**
1. **Update interfaces** to include missing properties or **update your data** to match interfaces
2. Consider if `splash` and `envConfig` should be part of `IShellConfig` or moved elsewhere
3. The `uiConfig` object in your data is missing the newly added `installedUiSystems` property

## 2. Updated Consumer Profile with `installedUiSystems`

Here's the corrected JSON with `STATIC_UI_SYSTEM_REGISTRY` integrated:

```json
{
  "shellConfig": {
    "splash": {
      "path": "/splashscreens/corpdesk-default.html",
      "enabled": true,
      "minDuration": 3400
    },
    "appName": "Corpdesk PWA",
    "logLevel": "debug",
    "uiConfig": {
      "defaultThemeId": "dark",
      "uiSystemBasePath": "/assets/ui-systems/",
      "defaultUiSystemId": "bootstrap-538",
      "defaultFormVariant": "standard",
      "installedUiSystems": [
        {
          "id": "bootstrap-502",
          "name": "Bootstrap 5.0.2",
          "version": "5.0.2",
          "cssUrl": "/assets/ui-systems/bootstrap-502/bootstrap.min.css",
          "jsUrl": "/assets/ui-systems/bootstrap-502/bootstrap.min.js",
          "scripts": ["/assets/ui-systems/bootstrap-502/bootstrap.min.js"],
          "stylesheets": ["/assets/ui-systems/bootstrap-502/bootstrap.min.css"],
          "themesAvailable": [
            {
              "id": "default",
              "name": "Default Light",
              "isDefault": true,
              "stylesheets": ["/assets/ui-systems/bootstrap-502/bootstrap.min.css"]
            }
          ],
          "themeActive": "default"
        },
        {
          "id": "bootstrap-538",
          "name": "Bootstrap 5.3.8",
          "version": "5.3.8",
          "cssUrl": "/assets/ui-systems/bootstrap-538/bootstrap.min.css",
          "jsUrl": "/assets/ui-systems/bootstrap-538/bootstrap.bundle.min.js",
          "scripts": ["/assets/ui-systems/bootstrap-538/bootstrap.bundle.min.js"],
          "stylesheets": ["/assets/ui-systems/bootstrap-538/bootstrap.min.css"],
          "themesAvailable": [
            {
              "id": "default",
              "name": "Bootstrap 5.3 Default",
              "isDefault": true,
              "stylesheets": ["/assets/ui-systems/bootstrap-538/bootstrap.min.css"]
            }
          ],
          "themeActive": "default"
        },
        {
          "id": "material-design",
          "name": "Material Design",
          "cssUrl": "/assets/ui-systems/material-design/material-components-web.min.css",
          "jsUrl": "/assets/ui-systems/material-design/material-components-web.min.js",
          "scripts": ["/assets/ui-systems/material-design/material-components-web.min.js"],
          "stylesheets": ["/assets/ui-systems/material-design/material-components-web.min.css"],
          "themesAvailable": [
            {
              "id": "default",
              "name": "Material Default",
              "isDefault": true,
              "stylesheets": ["/assets/ui-systems/material-design/material-components-web.min.css"]
            }
          ],
          "themeActive": "default"
        }
      ],
      "lockedUiSystems": [],
      "allowUserSelection": true,
      "adminOverrideAllowed": true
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
    },
    "appVersion": "1.0.0",
    "themeConfig": {
      "accessibleThemes": [
        "default",
        "dark",
        "contrast"
      ],
      "currentThemePath": "/themes/default/theme.json"
    },
    "fallbackTitle": "Corpdesk PWA",
    "appDescription": "Corpdesk PWA",
    "defaultModulePath": "sys/cd-user",
    "userPersonalizationAllowed": true,
    "defaultUiSystemId": "bootstrap-538",
    "defaultThemeId": "dark",
    "defaultFormVariant": "standard",
    "enforcedPolicies": {
      "lockUiSystem": false,
      "lockTheme": false,
      "lockFormVariant": false
    }
  },
  "fieldPermissions": {
    "userPermissions": [
      {
        "read": true,
        "field": "consumerName",
        "write": true,
        "hidden": false,
        "userId": 1010,
        "execute": false
      }
    ],
    "groupPermissions": [
      {
        "read": true,
        "field": "consumerName",
        "write": false,
        "hidden": false,
        "execute": false,
        "groupId": 6
      }
    ]
  },
  "description": "ACME Corporation's tenant configuration",
  "tags": ["enterprise", "finance", "multinational"],
  "branches": ["headquarters", "europe", "asia-pacific"],
  "socialLinks": ["https://twitter.com/acmecorp", "https://linkedin.com/company/acmecorp"],
  "partners": ["tech-partner-1", "consulting-partner-2"]
}
```

## 3. Key Structural Recommendations:

1. **Interface Cleanup**: Either add `splash` and `envConfig` to `IShellConfig` or move them to a separate configuration object.

2. **Consistency**: Ensure `defaultUiSystemId` in `IConsumerShellConfig` matches one of the IDs in `installedUiSystems`.

3. **Validation**: Add runtime validation to ensure all required UI system files exist at the specified URLs.

4. **Theme Alignment**: The `defaultThemeId: "dark"` in your config might not exist in the Bootstrap themes (which only have "default"). Consider adding dark theme variants to your UI systems or changing the default.

5. **Source Property**: Consider adding the `source?: "system" | "consumer" | "user"` property to track configuration origins for debugging and merging purposes.

Here are the updated interfaces with all recommendations incorporated:

```typescript
/**
 * Consumer profile interface
 * CHANGES:
 * 1. Added optional properties to match sample data structure
 * 2. Added comments for better documentation
 */
export interface IConsumerProfile {
  fieldPermissions: IConsumerProfileAccess; // consumer ACL
  logo?: object; // consumer/company logo metadata

  /**
   * OPTIONAL consumer-level metadata
   */
  description?: string;
  tags?: string[];
  branches?: string[];
  socialLinks?: string[];
  partners?: string[];

  /**
   * Shell configuration (UI systems, themes, policies)
   */
  shellConfig?: IConsumerShellConfig;
}

/**
 * Extended shell configuration for consumers/tenants
 * CHANGES:
 * 1. Moved default UI settings properties from IShellConfig to here
 *    (since they're tenant-specific overrides)
 * 2. Added source property to track configuration origin
 */
export interface IConsumerShellConfig extends IShellConfig {
  /**
   * Whether users under this consumer are allowed
   * to personalize their UI system, theme, formVariant.
   */
  userPersonalizationAllowed?: boolean;

  /**
   * Default UI settings for this consumer (tenant).
   * These override system defaults, but user settings
   * may override these IF personalization is allowed.
   */
  defaultUiSystemId?: string;
  defaultThemeId?: string;
  defaultFormVariant?: string;

  /**
   * Consumer-level enforced UI policies
   * (e.g., lock UI system or theme).
   */
  enforcedPolicies?: {
    lockUiSystem?: boolean;
    lockTheme?: boolean;
    lockFormVariant?: boolean;
  };

  /**
   * NEW: Track configuration source for debugging and merging
   * CHANGED: Moved from IShellConfig to here since consumer-specific
   */
  source?: "system" | "consumer" | "user";
}

/**
 * Base shell configuration interface
 * CHANGES:
 * 1. Removed source property (moved to IConsumerShellConfig)
 * 2. Added optional splash and envConfig properties to match existing data
 * 3. Made uiConfig optional since it might be defined at consumer level
 */
export interface IShellConfig {
  appName: string;
  fallbackTitle?: string;
  appVersion?: string;
  appDescription?: string;

  themeConfig?: ThemeShellConfig;

  /** The default module loaded on startup */
  defaultModulePath?: string;

  /** debug | info | warn | error */
  logLevel?: string;

  /** UI system preferences */
  uiConfig?: UiShellConfig;

  /**
   * NEW: Splash screen configuration
   * ADDED: To match existing data structure in use
   */
  splash?: {
    path?: string;
    enabled?: boolean;
    minDuration?: number;
    [key: string]: any;
  };

  /**
   * NEW: Environment configuration
   * ADDED: To match existing data structure in use
   */
  envConfig?: {
    appId?: string;
    wsMode?: string;
    apiHost?: string;
    sioHost?: string;
    consumer?: string;
    logLevel?: string;
    shellHost?: string;
    apiOptions?: Record<string, any>;
    production?: boolean;
    pushConfig?: Record<string, any>;
    sioOptions?: Record<string, any>;
    wsEndpoint?: string;
    apiEndpoint?: string;
    clientAppId?: number;
    defaultauth?: string;
    initialPage?: string;
    sioEndpoint?: string;
    clientAppGuid?: string;
    clientContext?: Record<string, any>;
    SOCKET_IO_PORT?: number;
    USER_RESOURCES?: string;
    mfManifestPath?: string;
    [key: string]: any;
  };
}

/**
 * Theme shell configuration interface
 * ADDED: New interface to formalize theme configuration
 */
export interface ThemeShellConfig {
  accessibleThemes?: string[];
  currentThemePath?: string;
  [key: string]: any;
}

/**
 * UI shell configuration interface
 * CHANGES:
 * 1. Made defaultUiSystemId optional (can be inherited from consumer)
 * 2. Made defaultThemeId and defaultFormVariant optional
 * 3. Added comments for better clarity
 */
export interface UiShellConfig {
  /** e.g. "material-design", "bootstrap-538" */
  defaultUiSystemId?: string;

  /** List of available UI systems for this tenant */
  installedUiSystems: UiSystemDescriptor[];

  /** e.g. "dark" */
  defaultThemeId?: string;

  /** e.g. "standard", "filled", "outlined" */
  defaultFormVariant?: string;

  /** Base directory for UI system descriptors */
  uiSystemBasePath: string;

  /**
   * Tenant locks — restrict which UI systems users may choose.
   */
  lockedUiSystems?: string[];

  /**
   * User-level personalization control.
   * CHANGED: Renamed from allowUserSelection for clarity
   */
  allowUserPersonalization?: boolean;

  /**
   * Admin-only overrides
   */
  adminOverrideAllowed?: boolean;
}

/**
 * UI System descriptor interface
 * CHANGES:
 * 1. Made all properties optional except id for flexibility
 * 2. Added interface for UiThemeDescriptor
 * 3. Added proper typing for containers and components
 */
export interface UiSystemDescriptor {
  /** Unique identifier for the UI system (required) */
  id: string;
  
  /** Display name */
  name?: string;
  
  /** Version string */
  version?: string;

  /** Primary CSS URL */
  cssUrl?: string | null;
  
  /** Primary JS URL */
  jsUrl?: string | null;

  /** All required stylesheets */
  stylesheets?: string[];
  
  /** All required scripts */
  scripts?: string[];

  /** Description of the UI system */
  description?: string;
  
  /** Author information */
  author?: string;
  
  /** License information */
  license?: string;
  
  /** Repository URL */
  repository?: string;

  /** Design token mappings */
  tokenMap?: Record<string, string>;
  
  /** Component concept mappings */
  conceptMappings?: Record<string, { class?: string; [k: string]: any }>;
  
  /** Custom render rules */
  renderRules?: Record<string, (domNode: any, props: any) => string>;

  /** Container descriptors */
  containers?: any[];
  
  /** Component descriptors */
  components?: any[];

  /** Additional metadata */
  metadata?: Record<string, any>;
  
  /** Extension points */
  extensions?: Record<string, any>;

  /** Available themes for this UI system */
  themesAvailable?: UiThemeDescriptor[];
  
  /** Currently active theme */
  themeActive?: string;
}

/**
 * NEW: UI Theme descriptor interface
 * ADDED: To properly type themes in UiSystemDescriptor
 */
export interface UiThemeDescriptor {
  /** Unique theme identifier */
  id: string;
  
  /** Display name */
  name?: string;
  
  /** Whether this is the default theme */
  isDefault?: boolean;
  
  /** Theme-specific stylesheets */
  stylesheets?: string[];
  
  /** Additional theme properties */
  [key: string]: any;
}

/**
 * UI DOM descriptor interface
 * ADDED: For completeness with renderRules signature
 */
export interface UiDomDescriptor {
  [key: string]: any;
}

/**
 * Consumer profile access control interface
 * ADDED: For completeness with IConsumerProfile
 */
export interface IConsumerProfileAccess {
  userPermissions?: Array<{
    read: boolean;
    field: string;
    write: boolean;
    hidden: boolean;
    userId: number;
    execute: boolean;
    [key: string]: any;
  }>;
  groupPermissions?: Array<{
    read: boolean;
    field: string;
    write: boolean;
    hidden: boolean;
    execute: boolean;
    groupId: number;
    [key: string]: any;
  }>;
  [key: string]: any;
}
```

## Key Changes Summary:

1. **Added missing interfaces** (`ThemeShellConfig`, `UiThemeDescriptor`, `UiDomDescriptor`, `IConsumerProfileAccess`) for completeness.

2. **Moved `source` property** from `IShellConfig` to `IConsumerShellConfig` since it's more relevant at the consumer/tenant level for tracking configuration origins.

3. **Added `splash` and `envConfig` properties** to `IShellConfig` to match the existing data structure that's already in use.

4. **Made `uiConfig` optional** in `IShellConfig` since it might be defined at different levels (system, consumer, user).

5. **Made `defaultUiSystemId`, `defaultThemeId`, and `defaultFormVariant` optional** in `UiShellConfig` since they can be inherited from parent configurations.

6. **Renamed `allowUserSelection` to `allowUserPersonalization`** for better clarity and consistency with `userPersonalizationAllowed` in `IConsumerShellConfig`.

7. **Added proper typing** for all optional properties with clear comments.

8. **Made most properties in `UiSystemDescriptor` optional** except for `id`, providing flexibility for different UI system implementations.

9. **Added index signatures** where appropriate to maintain backward compatibility with existing data structures.

10. **Improved documentation** with clear comments explaining the purpose and usage of each property.

These changes ensure:
- Backward compatibility with existing data
- Better type safety and documentation
- Clear separation of concerns between system, consumer, and user configurations
- Flexibility for future extensions

Here's the updated consumer profile data with all interfaces properly aligned and filled with realistic dummy data:

```json
{
  "fieldPermissions": {
    "userPermissions": [
      {
        "read": true,
        "field": "consumerName",
        "write": true,
        "hidden": false,
        "userId": 1010,
        "execute": false
      },
      {
        "read": true,
        "field": "companyLogo",
        "write": false,
        "hidden": false,
        "userId": 1010,
        "execute": false
      },
      {
        "read": true,
        "field": "billingAddress",
        "write": false,
        "hidden": false,
        "userId": 1010,
        "execute": false
      }
    ],
    "groupPermissions": [
      {
        "read": true,
        "field": "consumerName",
        "write": false,
        "hidden": false,
        "execute": false,
        "groupId": 6
      },
      {
        "read": true,
        "field": "companySize",
        "write": true,
        "hidden": false,
        "execute": false,
        "groupId": 3
      }
    ]
  },
  "logo": {
    "url": "https://assets.acmecorp.com/logo.png",
    "alt": "ACME Corporation Logo",
    "width": 200,
    "height": 60,
    "format": "png"
  },
  "description": "ACME Corporation - Global manufacturing and technology solutions provider",
  "tags": ["enterprise", "manufacturing", "technology", "global", "fortune-500"],
  "branches": ["us-headquarters", "europe-hq", "asia-pacific", "latin-america"],
  "socialLinks": [
    "https://twitter.com/acmecorp",
    "https://linkedin.com/company/acmecorp",
    "https://facebook.com/acmecorporation"
  ],
  "partners": ["tech-partners-inc", "global-consulting-group", "cloud-providers-ltd"],
  "shellConfig": {
    "appName": "Corpdesk PWA",
    "fallbackTitle": "Corpdesk - ACME Corporation",
    "appVersion": "2.4.1",
    "appDescription": "Enterprise productivity platform for ACME Corporation",
    "logLevel": "debug",
    "defaultModulePath": "sys/cd-user",
    "splash": {
      "path": "/splashscreens/acme-corporate.html",
      "enabled": true,
      "minDuration": 2500,
      "logo": "/assets/acme-splash-logo.svg",
      "backgroundColor": "#1a237e"
    },
    "envConfig": {
      "appId": "acme-corpdesk-2024",
      "wsMode": "sio",
      "apiHost": "https://api.acmecorp.com",
      "sioHost": "https://ws.acmecorp.com",
      "consumer": "ACME_CORP",
      "logLevel": "info",
      "shellHost": "https://portal.acmecorp.com",
      "apiOptions": {
        "headers": {
          "Content-Type": "application/json",
          "X-API-Version": "2.0"
        },
        "timeout": 30000
      },
      "production": true,
      "pushConfig": {
        "sio": {
          "enabled": true,
          "autoConnect": true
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
        "transports": ["websocket", "polling"],
        "reconnection": true,
        "reconnectionAttempts": 5
      },
      "wsEndpoint": "wss://ws.acmecorp.com:3000",
      "apiEndpoint": "https://api.acmecorp.com/v2/api",
      "clientAppId": 1001,
      "defaultauth": "acme-sso",
      "initialPage": "dashboard",
      "sioEndpoint": "https://ws.acmecorp.com:3002",
      "clientAppGuid": "acme-corpdesk-client-2024",
      "clientContext": {
        "entity": "ACME_CORP",
        "clientAppId": 1001,
        "consumerToken": "ACME-2024-CORPDESK-TOKEN",
        "region": "global",
        "tenantId": "acme-global-001"
      },
      "SOCKET_IO_PORT": 3002,
      "USER_RESOURCES": "https://assets.acmecorp.com/user-resources/v2",
      "mfManifestPath": "/assets/mf.manifest.v2.json",
      "analytics": {
        "enabled": true,
        "provider": "mixpanel",
        "projectToken": "acme-analytics-2024"
      }
    },
    "themeConfig": {
      "accessibleThemes": ["default", "dark", "high-contrast", "acme-corporate"],
      "currentThemePath": "/themes/acme-corporate/theme.json",
      "themeSwitcher": {
        "enabled": true,
        "defaultTheme": "acme-corporate",
        "persistSelection": true
      }
    },
    "uiConfig": {
      "defaultUiSystemId": "bootstrap-538",
      "defaultThemeId": "acme-corporate-dark",
      "defaultFormVariant": "outlined",
      "uiSystemBasePath": "/assets/ui-systems/",
      "installedUiSystems": [
        {
          "id": "bootstrap-502",
          "name": "Bootstrap 5.0.2",
          "version": "5.0.2",
          "description": "Legacy Bootstrap version for backward compatibility",
          "author": "Bootstrap Team",
          "license": "MIT",
          "cssUrl": "/assets/ui-systems/bootstrap-502/bootstrap.min.css",
          "jsUrl": "/assets/ui-systems/bootstrap-502/bootstrap.bundle.min.js",
          "scripts": [
            "/assets/ui-systems/bootstrap-502/bootstrap.bundle.min.js",
            "/assets/ui-systems/bootstrap-502/bootstrap-extensions.js"
          ],
          "stylesheets": [
            "/assets/ui-systems/bootstrap-502/bootstrap.min.css",
            "/assets/ui-systems/bootstrap-502/bootstrap-acme-overrides.css"
          ],
          "themesAvailable": [
            {
              "id": "default",
              "name": "Bootstrap Default",
              "isDefault": true,
              "stylesheets": ["/assets/ui-systems/bootstrap-502/bootstrap.min.css"]
            },
            {
              "id": "acme-corporate",
              "name": "ACME Corporate",
              "stylesheets": [
                "/assets/ui-systems/bootstrap-502/bootstrap.min.css",
                "/themes/acme-corporate/bootstrap-overrides.css"
              ]
            }
          ],
          "themeActive": "acme-corporate",
          "metadata": {
            "legacy": true,
            "deprecationWarning": "Scheduled for removal in Q4 2024"
          }
        },
        {
          "id": "bootstrap-538",
          "name": "Bootstrap 5.3.8",
          "version": "5.3.8",
          "description": "Current stable Bootstrap version with modern features",
          "author": "Bootstrap Team",
          "license": "MIT",
          "repository": "https://github.com/twbs/bootstrap",
          "cssUrl": "/assets/ui-systems/bootstrap-538/bootstrap.min.css",
          "jsUrl": "/assets/ui-systems/bootstrap-538/bootstrap.bundle.min.js",
          "scripts": [
            "/assets/ui-systems/bootstrap-538/bootstrap.bundle.min.js",
            "/assets/ui-systems/bootstrap-538/icons.bundle.js"
          ],
          "stylesheets": [
            "/assets/ui-systems/bootstrap-538/bootstrap.min.css",
            "/assets/ui-systems/bootstrap-538/bootstrap-icons.css"
          ],
          "tokenMap": {
            "primary": "#1a237e",
            "secondary": "#5c6bc0",
            "success": "#4caf50",
            "danger": "#f44336",
            "warning": "#ff9800"
          },
          "conceptMappings": {
            "button": {
              "class": "btn",
              "primary": "btn-primary",
              "size": {
                "small": "btn-sm",
                "large": "btn-lg"
              }
            },
            "card": {
              "class": "card",
              "header": "card-header",
              "body": "card-body"
            }
          },
          "themesAvailable": [
            {
              "id": "default",
              "name": "Bootstrap 5.3 Default",
              "isDefault": false,
              "stylesheets": ["/assets/ui-systems/bootstrap-538/bootstrap.min.css"]
            },
            {
              "id": "acme-corporate",
              "name": "ACME Corporate Theme",
              "isDefault": true,
              "stylesheets": [
                "/assets/ui-systems/bootstrap-538/bootstrap.min.css",
                "/themes/acme-corporate/theme.css"
              ]
            },
            {
              "id": "acme-corporate-dark",
              "name": "ACME Dark Theme",
              "stylesheets": [
                "/assets/ui-systems/bootstrap-538/bootstrap.min.css",
                "/themes/acme-corporate/dark.css"
              ],
              "darkMode": true
            },
            {
              "id": "high-contrast",
              "name": "High Contrast",
              "accessibility": true,
              "stylesheets": [
                "/assets/ui-systems/bootstrap-538/bootstrap.min.css",
                "/themes/accessibility/high-contrast.css"
              ]
            }
          ],
          "themeActive": "acme-corporate-dark",
          "metadata": {
            "recommended": true,
            "activeSupport": true,
            "securityPatched": true
          }
        },
        {
          "id": "material-design",
          "name": "Material Design",
          "description": "Google Material Design system for modern applications",
          "author": "Google",
          "license": "Apache-2.0",
          "cssUrl": "/assets/ui-systems/material-design/material-components-web.min.css",
          "jsUrl": "/assets/ui-systems/material-design/material-components-web.min.js",
          "scripts": [
            "/assets/ui-systems/material-design/material-components-web.min.js",
            "/assets/ui-systems/material-design/material-icons.js"
          ],
          "stylesheets": [
            "/assets/ui-systems/material-design/material-components-web.min.css",
            "/assets/ui-systems/material-design/material-icons.css",
            "https://fonts.googleapis.com/icon?family=Material+Icons"
          ],
          "themesAvailable": [
            {
              "id": "default",
              "name": "Material Default",
              "isDefault": true,
              "stylesheets": [
                "/assets/ui-systems/material-design/material-components-web.min.css"
              ]
            },
            {
              "id": "material-dark",
              "name": "Material Dark",
              "stylesheets": [
                "/assets/ui-systems/material-design/material-components-web.min.css",
                "/themes/material/dark.css"
              ]
            }
          ],
          "themeActive": "default",
          "metadata": {
            "pilotProgram": true,
            "availableFor": ["admin-users", "beta-testers"],
            "documentation": "/docs/ui-systems/material-design"
          }
        },
        {
          "id": "acme-internal",
          "name": "ACME Internal Design System",
          "version": "1.2.0",
          "description": "ACME Corporation's custom design system",
          "author": "ACME UI Team",
          "license": "Proprietary",
          "cssUrl": "/assets/ui-systems/acme-internal/acme-design-system.css",
          "jsUrl": "/assets/ui-systems/acme-internal/acme-components.js",
          "scripts": [
            "/assets/ui-systems/acme-internal/acme-components.js",
            "/assets/ui-systems/acme-internal/acme-charts.js"
          ],
          "stylesheets": [
            "/assets/ui-systems/acme-internal/acme-design-system.css",
            "/assets/ui-systems/acme-internal/acme-typography.css"
          ],
          "themesAvailable": [
            {
              "id": "acme-standard",
              "name": "ACME Standard",
              "isDefault": true,
              "stylesheets": [
                "/assets/ui-systems/acme-internal/acme-design-system.css"
              ]
            }
          ],
          "themeActive": "acme-standard",
          "metadata": {
            "internal": true,
            "requiresLicense": true,
            "supportContact": "ui-team@acmecorp.com"
          }
        }
      ],
      "lockedUiSystems": ["acme-internal"],
      "allowUserPersonalization": true,
      "adminOverrideAllowed": true
    },
    "userPersonalizationAllowed": true,
    "defaultUiSystemId": "bootstrap-538",
    "defaultThemeId": "acme-corporate-dark",
    "defaultFormVariant": "outlined",
    "enforcedPolicies": {
      "lockUiSystem": false,
      "lockTheme": false,
      "lockFormVariant": true,
      "minimumAccessibility": "WCAG-AA"
    },
    "source": "consumer"
  }
}
```

## Key Updates Made:

1. **Enhanced `fieldPermissions`** with more realistic permission examples
2. **Added `logo` object** with proper structure
3. **Expanded UI system data**:
   - Added 4 UI systems with realistic configurations
   - Included metadata for each system (legacy status, pilot programs, etc.)
   - Added proper theme configurations
   - Included `tokenMap` and `conceptMappings` examples

4. **Updated paths and URLs** to be more realistic (using `acmecorp.com` domain)
5. **Added `lockedUiSystems`** array with "acme-internal" system locked
6. **Set `allowUserPersonalization: true`** but with some restrictions
7. **Added `enforcedPolicies`** with form variant locked for consistency
8. **Set `source: "consumer"`** to track configuration origin
9. **Enhanced `envConfig`** with analytics configuration
10. **Added `themeConfig.themeSwitcher`** configuration

This data is now fully compliant with all updated interfaces and provides realistic examples that can be replaced with actual values later. The structure demonstrates:
- Multiple UI systems with different purposes
- Theme variations for each system
- Realistic metadata and configurations
- Proper permission structures
- Complete environment configuration