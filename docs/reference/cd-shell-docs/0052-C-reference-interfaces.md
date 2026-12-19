Reference interfaces:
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