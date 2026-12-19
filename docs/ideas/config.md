
```ts
// New version based on merging os cd-shell into cd-node which raised the issue so ssh.
// src/vite.config.ts
import { nodePolyfills } from "vite-plugin-node-polyfills";
import { defineConfig, type ConfigEnv, type UserConfig } from "vite";
import { Mod } from "./CdNode/sys/moduleman/models/module-registry.model.js";
import { cdBuildObserver } from "./CdNode/sys/utils/cd-build-observer.plugin.js";
import Inspect from "vite-plugin-inspect";
import { preferTypeScriptSourceForJsImports } from "./CdNode/sys/utils/prefer-type-script-source-for-jsImports.js";

const path: any = await Mod.core.path.import();
const fs: any = await Mod.core.fs.import();

console.log("================================");
console.log("CORPDESK VITE CONFIG LOADED");
console.log("================================");

/**
 * ---------------------------------------------------------
 * DEV HTTPS RESOLUTION
 * ---------------------------------------------------------
 * HTTPS is DEVELOPMENT-ONLY and OPTIONAL.
 *
 * Enable via:
 *    vite --mode secure
 *
 * This avoids polluting shell.config with build-tool concerns.
 * shell.config governs runtime UI behavior, not dev servers.
 * ---------------------------------------------------------
 */

function resolveHttps(mode: string) {
  if (mode !== "secure") return undefined;

  try {
    const keyPath = "/home/emp-12/.ssl/key.pem";
    const certPath = "/home/emp-12/.ssl/cert.pem";

    if (!fs.existsSync(keyPath) || !fs.existsSync(certPath)) {
      console.warn(
        "[Vite] HTTPS requested but cert files not found → falling back to HTTP",
      );
      return undefined;
    }

    console.info("[Vite] HTTPS enabled (secure mode)");

    return {
      key: fs.readFileSync(path.resolve(keyPath)),
      cert: fs.readFileSync(path.resolve(path.resolve(keyPath))),
    };
  } catch (err) {
    console.warn("[Vite] Failed to load HTTPS certs → HTTP fallback", err);
    return undefined;
  }
}

/**
 * ---------------------------------------------------------
 * MAIN VITE CONFIG
 * ---------------------------------------------------------
 */

export default defineConfig(({ mode }: ConfigEnv): UserConfig => {
  const httpsConfig = resolveHttps(mode);

  /**
   * Shared dev/preview server configuration
   * HTTPS is conditionally injected ONLY if enabled
   */
  const devServerConfig = {
    port: 5173,
    host: "localhost",
    open: true,

    headers: {
      "Cross-Origin-Opener-Policy": "same-origin",
      "Cross-Origin-Embedder-Policy": "require-corp",
    },

    ...(httpsConfig ? { https: httpsConfig } : {}),
  };

  return {
    // ------------------------------------------------------
    // DEV SERVER
    // ------------------------------------------------------
    server: devServerConfig,

    // ------------------------------------------------------
    // PREVIEW SERVER (vite preview)
    // ------------------------------------------------------
    preview: devServerConfig,

    // ------------------------------------------------------
    // PROJECT STRUCTURE
    // ------------------------------------------------------
    root: ".",
    publicDir: "public",

    // ------------------------------------------------------
    // BUILD CONFIG
    // ------------------------------------------------------
    build: {
      outDir: "dist",
      emptyOutDir: true,
      target: "esnext",
      modulePreload: true,
      sourcemap: true,

      rollupOptions: {
        // input: path.resolve(__dirname, "public/index.html"),
        input: path.resolve(process.cwd(), "index.html"),
        output: {
          format: "es",
        },

        /**
         * Node modules explicitly excluded from browser bundle
         */
        external: [
          "node-ssh",
          "ssh2",
          /^node:/,
          "redis",
          "chalk",
          "util",
          "fs",
          "path",
          "crypto",
          "stream",
          "http",
          "https",
          "net",
          "tls",
          "zlib",
          "os",
          "child_process",
          "cluster",
          "dgram",
          "dns",
          "domain",
          "module",
          "readline",
          "repl",
          "tty",
          "url",
          "vm",
          "worker_threads",
          "perf_hooks",
          "querystring",
          "buffer",
          "assert",
          "constants",
          "events",
          "punycode",
          "string_decoder",
          "timers",
          "uglify-js",
        ],
      },
    },

    // ------------------------------------------------------
    // ESBUILD / TS SUPPORT
    // ------------------------------------------------------
    esbuild: {
      target: "esnext",
      supported: {
        "top-level-await": true,
      },

      tsconfigRaw: {
        compilerOptions: {
          experimentalDecorators: true,
          useDefineForClassFields: false,
        },
      },
    },

    // ------------------------------------------------------
    // MODULE RESOLUTION & SHIMS
    // ------------------------------------------------------
    resolve: {
      alias: {
        "@": path.resolve(__dirname, "src"),
        "@node": path.resolve(__dirname, "dist-ts/CdNode"),

        // Node → browser shims
        redis: path.resolve(__dirname, "src/CdNode/sys/utils/redis-shim.ts"),
        chalk: path.resolve(__dirname, "src/CdNode/sys/utils/chalk-shim.ts"),
        util: path.resolve(__dirname, "src/CdNode/sys/utils/util-shim.ts"),
        path: path.resolve(__dirname, "src/CdNode/sys/utils/path-shim.ts"),
        fs: path.resolve(__dirname, "src/CdNode/sys/utils/fs-shim.ts"),
        os: path.resolve(__dirname, "src/CdNode/sys/utils/os-shim.ts"),
        crypto: path.resolve(__dirname, "src/CdNode/sys/utils/crypto-shim.ts"),
        stream: path.resolve(__dirname, "src/CdNode/sys/utils/stream-shim.ts"),
        buffer: path.resolve(__dirname, "src/CdNode/sys/utils/buffer-shim.ts"),
        process: path.resolve(
          __dirname,
          "src/CdNode/sys/utils/process-shim.ts",
        ),
        // Node.js module aliases
        "node:path": path.resolve(
          __dirname,
          "src/CdNode/sys/utils/path-shim.ts",
        ),
        "node:fs": path.resolve(__dirname, "src/CdNode/sys/utils/fs-shim.ts"),
        "node:util": path.resolve(
          __dirname,
          "src/CdNode/sys/utils/util-shim.ts",
        ),
        "node:os": path.resolve(__dirname, "src/CdNode/sys/utils/os-shim.ts"),
        "node:crypto": path.resolve(
          __dirname,
          "src/CdNode/sys/utils/crypto-shim.ts",
        ),
        "node:stream": path.resolve(
          __dirname,
          "src/CdNode/sys/utils/stream-shim.ts",
        ),
        "node:buffer": path.resolve(
          __dirname,
          "src/CdNode/sys/utils/buffer-shim.ts",
        ),
      },

      extensions: [".js", ".ts", ".wasm"],
    },

    // ------------------------------------------------------
    // DEPENDENCY OPTIMIZATION
    // ------------------------------------------------------
    optimizeDeps: {
      esbuildOptions: {
        target: "esnext",
        supported: {
          "top-level-await": true,
        },
        define: {
          global: "globalThis",
        },
      },

      exclude: [
        "ssh2", // <-- Added to prevent dev dependency crawling
        "redis",
        "chalk",
        "util",
        "fs",
        "path",
        "crypto",
        "stream",
        "os",
        "sql.js",
        "@sqlite.org/sqlite-wasm",
        "dexie",
        "http",
        "https",
        "net",
        "tls",
        "zlib",
        "child_process",
        "cluster",
        "dgram",
        "dns",
      ],

      include: ["reflect-metadata", "lodash", "moment", "uuid"],
    },

    // ------------------------------------------------------
    // GLOBAL DEFINES (Browser Runtime)
    // ------------------------------------------------------
    define: {
      __IS_NODE__: JSON.stringify(false),
      __IS_BROWSER__: JSON.stringify(true),
      __IS_PWA__: JSON.stringify(true),

      "process.env.NODE_ENV": JSON.stringify(
        process.env.NODE_ENV || "production",
      ),
      "process.version": JSON.stringify("v18.0.0"),
      "process.versions": JSON.stringify({ node: "18.0.0" }),
      "process.platform": JSON.stringify("browser"),
      "process.arch": JSON.stringify("x64"),
      "process.cwd": JSON.stringify(() => "/"),

      global: "globalThis",
    },

    // ------------------------------------------------------
    // PLUGINS (reserved)
    // ------------------------------------------------------
    plugins: [
      // preferTypeScriptSourceForJsImports(),
      // cdBuildObserver({
      //   targets: ["cd-cli-vault.controller"],

      //   observeNodeModules: true,

      //   verboseResolve: true,

      //   traceImporters: true,

      //   traceToSource: true,

      //   maxPaths: 50,

      //   maxDepth: 50,
      // }),
      // Inspect({
      //   build: true,
      //   outputDir: ".vite-inspect", // The directory where the report will be saved
      // }),
      // nodePolyfills({
      //   // Enable polyfills for Buffer, process, etc. in the browser
      //   include: ["buffer", "util", "stream", "process"],
      //   globals: {
      //     Buffer: true,
      //     process: true,
      //   },
      // }),
    ],
  };
});
```

```ts
// src/vite.config.ts
import { defineConfig } from 'vite';
import { resolve } from 'path';

export default defineConfig(({ mode }) => {
  const htmlFile = process.env.HTML_FILE || 'index-default.html';
  const isTemplateMode = htmlFile === 'index-for-templates.html';

  return {
    // Inject build-time context for browser runtimes
    define: {
      __APP_CONTEXT__: JSON.stringify(isTemplateMode ? 'template' : 'default'),
    },
    build: {
      rollupOptions: {
        input: {
          main: resolve(__dirname, `../${htmlFile}`), // Adjust relative path to root HTML files if needed
        },
      },
    },
    // ... Existing config properties (plugins, server options, etc.)
    // ------------------------------------------------------
    // DEV SERVER
    // ------------------------------------------------------
    server: devServerConfig,

    // ------------------------------------------------------
    // PREVIEW SERVER (vite preview)
    // ------------------------------------------------------
    preview: devServerConfig,

    // ------------------------------------------------------
    // PROJECT STRUCTURE
    // ------------------------------------------------------
    root: ".",
    publicDir: "public",

    // ------------------------------------------------------
    // BUILD CONFIG
    // ------------------------------------------------------
    build: {
      outDir: "dist",
      emptyOutDir: true,
      target: "esnext",
      modulePreload: true,
      sourcemap: true,

      rollupOptions: {
        // input: path.resolve(__dirname, "public/index.html"),
        input: path.resolve(process.cwd(), "index.html"),
        output: {
          format: "es",
        },

        /**
         * Node modules explicitly excluded from browser bundle
         */
        external: [
          "node-ssh",
          "ssh2",
          /^node:/,
          "redis",
          "chalk",
          "util",
          "fs",
          "path",
          "crypto",
          "stream",
          "http",
          "https",
          "net",
          "tls",
          "zlib",
          "os",
          "child_process",
          "cluster",
          "dgram",
          "dns",
          "domain",
          "module",
          "readline",
          "repl",
          "tty",
          "url",
          "vm",
          "worker_threads",
          "perf_hooks",
          "querystring",
          "buffer",
          "assert",
          "constants",
          "events",
          "punycode",
          "string_decoder",
          "timers",
          "uglify-js",
        ],
      },
    },

    // ------------------------------------------------------
    // ESBUILD / TS SUPPORT
    // ------------------------------------------------------
    esbuild: {
      target: "esnext",
      supported: {
        "top-level-await": true,
      },

      tsconfigRaw: {
        compilerOptions: {
          experimentalDecorators: true,
          useDefineForClassFields: false,
        },
      },
    },

    // ------------------------------------------------------
    // MODULE RESOLUTION & SHIMS
    // ------------------------------------------------------
    resolve: {
      alias: {
        "@": path.resolve(__dirname, "src"),
        "@node": path.resolve(__dirname, "dist-ts/CdNode"),

        // Node → browser shims
        redis: path.resolve(__dirname, "src/CdNode/sys/utils/redis-shim.ts"),
        chalk: path.resolve(__dirname, "src/CdNode/sys/utils/chalk-shim.ts"),
        util: path.resolve(__dirname, "src/CdNode/sys/utils/util-shim.ts"),
        path: path.resolve(__dirname, "src/CdNode/sys/utils/path-shim.ts"),
        fs: path.resolve(__dirname, "src/CdNode/sys/utils/fs-shim.ts"),
        os: path.resolve(__dirname, "src/CdNode/sys/utils/os-shim.ts"),
        crypto: path.resolve(__dirname, "src/CdNode/sys/utils/crypto-shim.ts"),
        stream: path.resolve(__dirname, "src/CdNode/sys/utils/stream-shim.ts"),
        buffer: path.resolve(__dirname, "src/CdNode/sys/utils/buffer-shim.ts"),
        process: path.resolve(
          __dirname,
          "src/CdNode/sys/utils/process-shim.ts",
        ),
        // Node.js module aliases
        "node:path": path.resolve(
          __dirname,
          "src/CdNode/sys/utils/path-shim.ts",
        ),
        "node:fs": path.resolve(__dirname, "src/CdNode/sys/utils/fs-shim.ts"),
        "node:util": path.resolve(
          __dirname,
          "src/CdNode/sys/utils/util-shim.ts",
        ),
        "node:os": path.resolve(__dirname, "src/CdNode/sys/utils/os-shim.ts"),
        "node:crypto": path.resolve(
          __dirname,
          "src/CdNode/sys/utils/crypto-shim.ts",
        ),
        "node:stream": path.resolve(
          __dirname,
          "src/CdNode/sys/utils/stream-shim.ts",
        ),
        "node:buffer": path.resolve(
          __dirname,
          "src/CdNode/sys/utils/buffer-shim.ts",
        ),
      },

      extensions: [".js", ".ts", ".wasm"],
    },

    // ------------------------------------------------------
    // DEPENDENCY OPTIMIZATION
    // ------------------------------------------------------
    optimizeDeps: {
      esbuildOptions: {
        target: "esnext",
        supported: {
          "top-level-await": true,
        },
        define: {
          global: "globalThis",
        },
      },

      exclude: [
        "ssh2", // <-- Added to prevent dev dependency crawling
        "redis",
        "chalk",
        "util",
        "fs",
        "path",
        "crypto",
        "stream",
        "os",
        "sql.js",
        "@sqlite.org/sqlite-wasm",
        "dexie",
        "http",
        "https",
        "net",
        "tls",
        "zlib",
        "child_process",
        "cluster",
        "dgram",
        "dns",
      ],

      include: ["reflect-metadata", "lodash", "moment", "uuid"],
    },

    // ------------------------------------------------------
    // GLOBAL DEFINES (Browser Runtime)
    // ------------------------------------------------------
    define: {
      __IS_NODE__: JSON.stringify(false),
      __IS_BROWSER__: JSON.stringify(true),
      __IS_PWA__: JSON.stringify(true),

      "process.env.NODE_ENV": JSON.stringify(
        process.env.NODE_ENV || "production",
      ),
      "process.version": JSON.stringify("v18.0.0"),
      "process.versions": JSON.stringify({ node: "18.0.0" }),
      "process.platform": JSON.stringify("browser"),
      "process.arch": JSON.stringify("x64"),
      "process.cwd": JSON.stringify(() => "/"),

      global: "globalThis",
    },

    // ------------------------------------------------------
    // PLUGINS (reserved)
    // ------------------------------------------------------
    plugins: [
      // preferTypeScriptSourceForJsImports(),
      // cdBuildObserver({
      //   targets: ["cd-cli-vault.controller"],

      //   observeNodeModules: true,

      //   verboseResolve: true,

      //   traceImporters: true,

      //   traceToSource: true,

      //   maxPaths: 50,

      //   maxDepth: 50,
      // }),
      // Inspect({
      //   build: true,
      //   outputDir: ".vite-inspect", // The directory where the report will be saved
      // }),
      // nodePolyfills({
      //   // Enable polyfills for Buffer, process, etc. in the browser
      //   include: ["buffer", "util", "stream", "process"],
      //   globals: {
      //     Buffer: true,
      //     process: true,
      //   },
      // }),
    ],
  };
});
```