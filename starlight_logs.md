
> project@0.0.1 dev /home/user/astro-starlight
> astro dev "--verbose" "2"

2025-09-10T14:27:11.239Z astro:cli --verbose flag enabled! Enabling: DEBUG="astro:*,vite:*"
2025-09-10T14:27:11.242Z astro:cli Tip: Set the DEBUG env variable directly for more control. Example: "DEBUG=astro:*,vite:* astro build".
▶ Astro collects anonymous usage data.
  This information helps us improve Astro.
  Run "astro telemetry disable" to opt-out.
  https://astro.build/telemetry

2025-09-10T14:27:12.254Z astro:telemetry [notify] telemetry has been enabled
2025-09-10T14:27:13.271Z astro:Failed to load config with Node Error [ERR_UNSUPPORTED_NODE_MODULES_TYPE_STRIPPING]: Stripping types is currently unsupported for files under node_modules, for "file:///home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/index.ts"
    at stripTypeScriptModuleTypes (node:internal/modules/typescript:183:11)
    at ModuleLoader.<anonymous> (node:internal/modules/esm/translators:616:16)
    at #translate (node:internal/modules/esm/loader:556:20)
    at afterLoad (node:internal/modules/esm/loader:606:29)
    at ModuleLoader.loadAndTranslate (node:internal/modules/esm/loader:611:12)
    at #createModuleJob (node:internal/modules/esm/loader:635:36)
    at #getJobFromResolveResult (node:internal/modules/esm/loader:348:34)
    at ModuleLoader.getModuleJobForImport (node:internal/modules/esm/loader:313:41)
2025-09-10T14:27:13.286Z vite:env loading env files: [
  '/home/user/astro-starlight/.env',
  '/home/user/astro-starlight/.env.local',
  '/home/user/astro-starlight/.env.development',
  '/home/user/astro-starlight/.env.development.local'
]
2025-09-10T14:27:13.286Z vite:env env files loaded in 1.23ms
2025-09-10T14:27:13.287Z vite:env using resolved env: {}
2025-09-10T14:27:13.314Z vite:config using resolved config: {
  configFile: undefined,
  server: {
    port: 5173,
    strictPort: false,
    host: undefined,
    allowedHosts: [],
    https: undefined,
    open: false,
    proxy: undefined,
    cors: {
      origin: /^https?:\/\/(?:(?:[^:]+\.)?localhost|127\.0\.0\.1|\[::1\])(?::\d+)?$/
    },
    headers: {},
    warmup: { clientFiles: [], ssrFiles: [] },
    middlewareMode: true,
    fs: {
      strict: true,
      deny: [ '.env', '.env.*', '*.{crt,pem}', '**/.git/**' ],
      allow: [ '/home/user/astro-starlight' ]
    },
    preTransformRequests: true,
    perEnvironmentStartEndDuringDev: false,
    sourcemapIgnoreList: [Function: isInNodeModules$1],
    hmr: false,
    watch: null,
    ws: false
  },
  optimizeDeps: {
    include: [],
    exclude: [],
    needsInterop: [],
    extensions: [],
    disabled: undefined,
    holdUntilCrawlEnd: true,
    force: false,
    noDiscovery: true,
    esbuildOptions: { preserveSymlinks: false }
  },
  clearScreen: false,
  appType: 'custom',
  ssr: {
    target: 'node',
    optimizeDeps: {
      esbuildOptions: { preserveSymlinks: false },
      include: [],
      exclude: [],
      needsInterop: [],
      extensions: [],
      holdUntilCrawlEnd: true,
      force: false,
      noDiscovery: true
    },
    external: true,
    noExternal: [],
    resolve: {
      conditions: [ 'module', 'node', 'development|production' ],
      externalConditions: [ 'node' ]
    }
  },
  plugins: [
    'vite:optimized-deps',
    'vite:watch-package-data',
    'vite:pre-alias',
    'alias',
    'vite:modulepreload-polyfill',
    'vite:resolve',
    'vite:html-inline-proxy',
    'vite:css',
    'vite:esbuild',
    'vite:json',
    'vite:wasm-helper',
    'vite:worker',
    'vite:asset',
    'vite:wasm-fallback',
    'vite:define',
    'vite:css-post',
    'vite:worker-import-meta-url',
    'vite:asset-import-meta-url',
    'vite:dynamic-import-vars',
    'vite:import-glob',
    'vite:client-inject',
    'vite:css-analysis',
    'vite:import-analysis'
  ],
  environments: {
    client: {
      define: undefined,
      resolve: {
        externalConditions: [ 'node' ],
        extensions: [
          '.mjs',  '.js',
          '.mts',  '.ts',
          '.jsx',  '.tsx',
          '.json'
        ],
        dedupe: [],
        noExternal: [],
        external: [],
        preserveSymlinks: false,
        alias: [
          {
            find: /^\/?@vite\/env/,
            replacement: '/@fs/home/user/astro-starlight/node_modules/.pnpm/vite@6.3.6/node_modules/vite/dist/client/env.mjs'
          },
          {
            find: /^\/?@vite\/client/,
            replacement: '/@fs/home/user/astro-starlight/node_modules/.pnpm/vite@6.3.6/node_modules/vite/dist/client/client.mjs'
          }
        ],
        mainFields: [ 'browser', 'module', 'jsnext:main', 'jsnext' ],
        conditions: [ 'module', 'browser', 'development|production' ],
        builtins: []
      },
      keepProcessEnv: false,
      consumer: 'client',
      optimizeDeps: {
        include: [],
        exclude: [],
        needsInterop: [],
        extensions: [],
        disabled: undefined,
        holdUntilCrawlEnd: true,
        force: false,
        noDiscovery: true,
        esbuildOptions: { preserveSymlinks: false }
      },
      dev: {
        warmup: [],
        sourcemap: { js: true },
        sourcemapIgnoreList: [Function: isInNodeModules$1],
        preTransformRequests: true,
        createEnvironment: [Function: defaultCreateClientDevEnvironment],
        recoverable: true,
        moduleRunnerTransform: false
      },
      build: {
        target: [ 'es2020', 'edge88', 'firefox78', 'chrome87', 'safari14' ],
        polyfillModulePreload: true,
        modulePreload: { polyfill: true },
        outDir: 'dist',
        assetsDir: 'assets',
        assetsInlineLimit: 4096,
        sourcemap: false,
        terserOptions: {},
        rollupOptions: {},
        commonjsOptions: { include: [ /node_modules/ ], extensions: [ '.js', '.cjs' ] },
        dynamicImportVarsOptions: { warnOnError: true, exclude: [ /node_modules/ ] },
        write: true,
        emptyOutDir: null,
        copyPublicDir: true,
        manifest: false,
        lib: false,
        ssrManifest: false,
        ssrEmitAssets: false,
        reportCompressedSize: true,
        chunkSizeWarningLimit: 500,
        watch: null,
        cssCodeSplit: true,
        minify: 'esbuild',
        ssr: false,
        emitAssets: true,
        createEnvironment: [Function: createEnvironment],
        cssTarget: [ 'es2020', 'edge88', 'firefox78', 'chrome87', 'safari14' ],
        cssMinify: true
      }
    },
    ssr: {
      define: undefined,
      resolve: {
        externalConditions: [ 'node' ],
        extensions: [
          '.mjs',  '.js',
          '.mts',  '.ts',
          '.jsx',  '.tsx',
          '.json'
        ],
        dedupe: [],
        noExternal: [],
        external: true,
        preserveSymlinks: false,
        alias: [
          {
            find: /^\/?@vite\/env/,
            replacement: '/@fs/home/user/astro-starlight/node_modules/.pnpm/vite@6.3.6/node_modules/vite/dist/client/env.mjs'
          },
          {
            find: /^\/?@vite\/client/,
            replacement: '/@fs/home/user/astro-starlight/node_modules/.pnpm/vite@6.3.6/node_modules/vite/dist/client/client.mjs'
          }
        ],
        mainFields: [ 'module', 'jsnext:main', 'jsnext' ],
        conditions: [ 'module', 'node', 'development|production' ],
        builtins: [
          '_http_agent',         '_http_client',        '_http_common',
          '_http_incoming',      '_http_outgoing',      '_http_server',
          '_stream_duplex',      '_stream_passthrough', '_stream_readable',
          '_stream_transform',   '_stream_wrap',        '_stream_writable',
          '_tls_common',         '_tls_wrap',           'assert',
          'assert/strict',       'async_hooks',         'buffer',
          'child_process',       'cluster',             'console',
          'constants',           'crypto',              'dgram',
          'diagnostics_channel', 'dns',                 'dns/promises',
          'domain',              'events',              'fs',
          'fs/promises',         'http',                'http2',
          'https',               'inspector',           'inspector/promises',
          'module',              'net',                 'os',
          'path',                'path/posix',          'path/win32',
          'perf_hooks',          'process',             'punycode',
          'querystring',         'readline',            'readline/promises',
          'repl',                'stream',              'stream/consumers',
          'stream/promises',     'stream/web',          'string_decoder',
          'sys',                 'timers',              'timers/promises',
          'tls',                 'trace_events',        'tty',
          'url',                 'util',                'util/types',
          'v8',                  'vm',                  'wasi',
          'worker_threads',      'zlib',                /^node:/,
          /^npm:/,               /^bun:/
        ]
      },
      keepProcessEnv: true,
      consumer: 'server',
      optimizeDeps: {
        include: [],
        exclude: [],
        needsInterop: [],
        extensions: [],
        disabled: undefined,
        holdUntilCrawlEnd: true,
        force: false,
        noDiscovery: true,
        esbuildOptions: { preserveSymlinks: false }
      },
      dev: {
        warmup: [],
        sourcemap: { js: true },
        sourcemapIgnoreList: [Function: isInNodeModules$1],
        preTransformRequests: false,
        createEnvironment: [Function: defaultCreateDevEnvironment],
        recoverable: false,
        moduleRunnerTransform: true
      },
      build: {
        target: [ 'es2020', 'edge88', 'firefox78', 'chrome87', 'safari14' ],
        polyfillModulePreload: true,
        modulePreload: { polyfill: true },
        outDir: 'dist',
        assetsDir: 'assets',
        assetsInlineLimit: 4096,
        sourcemap: false,
        terserOptions: {},
        rollupOptions: {},
        commonjsOptions: { include: [ /node_modules/ ], extensions: [ '.js', '.cjs' ] },
        dynamicImportVarsOptions: { warnOnError: true, exclude: [ /node_modules/ ] },
        write: true,
        emptyOutDir: null,
        copyPublicDir: true,
        manifest: false,
        lib: false,
        ssrManifest: false,
        ssrEmitAssets: false,
        reportCompressedSize: true,
        chunkSizeWarningLimit: 500,
        watch: null,
        cssCodeSplit: true,
        minify: false,
        ssr: true,
        emitAssets: false,
        createEnvironment: [Function: createEnvironment],
        cssTarget: [ 'es2020', 'edge88', 'firefox78', 'chrome87', 'safari14' ],
        cssMinify: 'esbuild'
      }
    }
  },
  resolve: {
    externalConditions: [ 'node' ],
    extensions: [
      '.mjs',  '.js',
      '.mts',  '.ts',
      '.jsx',  '.tsx',
      '.json'
    ],
    dedupe: [],
    noExternal: [],
    external: [],
    preserveSymlinks: false,
    alias: [
      {
        find: /^\/?@vite\/env/,
        replacement: '/@fs/home/user/astro-starlight/node_modules/.pnpm/vite@6.3.6/node_modules/vite/dist/client/env.mjs'
      },
      {
        find: /^\/?@vite\/client/,
        replacement: '/@fs/home/user/astro-starlight/node_modules/.pnpm/vite@6.3.6/node_modules/vite/dist/client/client.mjs'
      }
    ],
    mainFields: [ 'browser', 'module', 'jsnext:main', 'jsnext' ],
    conditions: [ 'module', 'browser', 'development|production' ],
    builtins: []
  },
  configFileDependencies: [],
  inlineConfig: {
    configFile: false,
    server: { middlewareMode: true, hmr: false, watch: null, ws: false },
    optimizeDeps: { noDiscovery: true },
    clearScreen: false,
    appType: 'custom',
    ssr: { external: true },
    plugins: [ false ],
    environments: {
      client: {
        define: undefined,
        resolve: undefined,
        dev: {},
        build: undefined,
        optimizeDeps: { noDiscovery: true }
      },
      ssr: {
        define: undefined,
        resolve: {
          mainFields: undefined,
          conditions: undefined,
          external: true
        },
        dev: { createEnvironment: undefined, warmup: undefined },
        build: { createEnvironment: undefined },
        optimizeDeps: {}
      }
    },
    resolve: { conditions: undefined, mainFields: undefined }
  },
  root: '/home/user/astro-starlight',
  base: '/',
  decodedBase: '/',
  rawBase: '/',
  publicDir: '/home/user/astro-starlight/public',
  cacheDir: '/home/user/astro-starlight/node_modules/.vite',
  command: 'serve',
  mode: 'development',
  isWorker: false,
  mainConfig: null,
  bundleChain: [],
  isProduction: false,
  css: {
    transformer: 'postcss',
    preprocessorMaxWorkers: 0,
    devSourcemap: false
  },
  json: { namedExports: true, stringify: 'auto' },
  esbuild: { jsxDev: true },
  builder: undefined,
  preview: {
    port: 4173,
    strictPort: false,
    host: undefined,
    allowedHosts: [],
    https: undefined,
    open: false,
    proxy: undefined,
    cors: {
      origin: /^https?:\/\/(?:(?:[^:]+\.)?localhost|127\.0\.0\.1|\[::1\])(?::\d+)?$/
    },
    headers: {}
  },
  envDir: '/home/user/astro-starlight',
  env: { BASE_URL: '/', MODE: 'development', DEV: true, PROD: false },
  assetsInclude: [Function: assetsInclude],
  logger: {
    hasWarned: false,
    info: [Function: info],
    warn: [Function: warn],
    warnOnce: [Function: warnOnce],
    error: [Function: error],
    clearScreen: [Function: clearScreen],
    hasErrorLogged: [Function: hasErrorLogged]
  },
  packageCache: Map(1) {
    'fnpd_/home/user/astro-starlight' => {
      dir: '/home/user/astro-starlight',
      data: {
        name: 'project',
        type: 'module',
        version: '0.0.1',
        scripts: {
          dev: 'astro dev',
          start: 'astro dev',
          build: 'astro build',
          preview: 'astro preview',
          astro: 'astro'
        },
        dependencies: {
          '@astrojs/starlight': '^0.35.2',
          astro: '^5.6.1',
          sharp: '^0.34.2'
        }
      },
      hasSideEffects: [Function: hasSideEffects],
      setResolvedCache: [Function: setResolvedCache],
      getResolvedCache: [Function: getResolvedCache]
    },
    set: [Function (anonymous)]
  },
  worker: { format: 'iife', plugins: '() => plugins', rollupOptions: {} },
  experimental: { importGlobRestoreExtension: false, hmrPartialAccept: false },
  future: undefined,
  dev: {
    warmup: [],
    sourcemap: { js: true },
    sourcemapIgnoreList: [Function: isInNodeModules$1],
    preTransformRequests: false,
    createEnvironment: [Function: defaultCreateDevEnvironment],
    recoverable: false,
    moduleRunnerTransform: false
  },
  build: {
    target: [ 'es2020', 'edge88', 'firefox78', 'chrome87', 'safari14' ],
    polyfillModulePreload: true,
    modulePreload: { polyfill: true },
    outDir: 'dist',
    assetsDir: 'assets',
    assetsInlineLimit: 4096,
    sourcemap: false,
    terserOptions: {},
    rollupOptions: {},
    commonjsOptions: { include: [ /node_modules/ ], extensions: [ '.js', '.cjs' ] },
    dynamicImportVarsOptions: { warnOnError: true, exclude: [ /node_modules/ ] },
    write: true,
    emptyOutDir: null,
    copyPublicDir: true,
    manifest: false,
    lib: false,
    ssrManifest: false,
    ssrEmitAssets: false,
    reportCompressedSize: true,
    chunkSizeWarningLimit: 500,
    watch: null,
    cssCodeSplit: true,
    minify: 'esbuild',
    ssr: false,
    emitAssets: false,
    createEnvironment: [Function: createEnvironment],
    cssTarget: [ 'es2020', 'edge88', 'firefox78', 'chrome87', 'safari14' ],
    cssMinify: true
  },
  webSocketToken: 'RgyNsDfvGHMt',
  getSortedPlugins: [Function: getSortedPlugins],
  getSortedPluginHooks: [Function: getSortedPluginHooks],
  createResolver: [Function: createResolver],
  fsDenyGlob: [Function: arrayMatcher],
  safeModulePaths: Set(0) {},
  additionalAllowedHosts: []
}
2025-09-10T14:27:13.349Z vite:load 4.97ms [fs] astro.config.mjs
2025-09-10T14:27:13.372Z vite:resolve 0.66ms @astrojs/starlight -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/index.ts
2025-09-10T14:27:13.376Z vite:import-analysis 15.83ms [1 imports rewritten] astro.config.mjs
2025-09-10T14:27:13.376Z vite:transform 26.56ms astro.config.mjs
2025-09-10T14:27:13.394Z vite:load 1.36ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/index.ts
2025-09-10T14:27:13.426Z vite:resolve 1.86ms ./integrations/asides -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/asides.ts
2025-09-10T14:27:13.426Z vite:resolve 2.20ms ./integrations/expressive-code/index -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/index.ts
2025-09-10T14:27:13.426Z vite:resolve 2.31ms ./integrations/sitemap -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/sitemap.ts
2025-09-10T14:27:13.427Z vite:resolve 2.53ms ./integrations/virtual-user-config -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/virtual-user-config.ts
2025-09-10T14:27:13.427Z vite:resolve 2.65ms ./integrations/code-rtl-support -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/code-rtl-support.ts
2025-09-10T14:27:13.427Z vite:resolve 2.74ms ./utils/plugins -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/plugins.ts
2025-09-10T14:27:13.427Z vite:resolve 2.82ms ./utils/i18n -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/i18n.ts
2025-09-10T14:27:13.427Z vite:resolve 2.86ms ./integrations/heading-links -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/heading-links.ts
2025-09-10T14:27:13.429Z vite:import-analysis 7.54ms [8 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/index.ts
2025-09-10T14:27:13.429Z vite:transform 34.06ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/index.ts
2025-09-10T14:27:13.600Z vite:load 0.69ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/asides.ts
2025-09-10T14:27:13.620Z vite:resolve 1.09ms ./remark-rehype-utils -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/remark-rehype-utils.ts
2025-09-10T14:27:13.620Z vite:resolve 1.24ms ../components/Icons -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/components/Icons.ts
2025-09-10T14:27:13.620Z vite:resolve 0.72ms ./asides-error -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/asides-error.ts
2025-09-10T14:27:13.623Z vite:import-analysis 9.49ms [3 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/asides.ts
2025-09-10T14:27:13.623Z vite:transform 22.68ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/asides.ts
2025-09-10T14:27:13.712Z vite:load 0.45ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/remark-rehype-utils.ts
2025-09-10T14:27:13.722Z vite:resolve 0.38ms ../utils/collection-fs -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/collection-fs.ts
2025-09-10T14:27:13.723Z vite:import-analysis 3.34ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/remark-rehype-utils.ts
2025-09-10T14:27:13.723Z vite:transform 9.55ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/remark-rehype-utils.ts
2025-09-10T14:27:13.735Z vite:load 1.38ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/collection-fs.ts
2025-09-10T14:27:13.743Z vite:resolve 0.29ms ./collection -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/collection.ts
2025-09-10T14:27:13.747Z vite:import-analysis 4.68ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/collection-fs.ts
2025-09-10T14:27:13.747Z vite:transform 11.75ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/collection-fs.ts
2025-09-10T14:27:13.761Z vite:load 4.01ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/collection.ts
2025-09-10T14:27:13.772Z vite:import-analysis 0.06ms [no imports] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/collection.ts
2025-09-10T14:27:13.772Z vite:transform 11.45ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/collection.ts
2025-09-10T14:27:13.785Z vite:load 1.49ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/components/Icons.ts
2025-09-10T14:27:13.796Z vite:resolve 0.28ms ../user-components/file-tree-icons -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/user-components/file-tree-icons.ts
2025-09-10T14:27:13.797Z vite:import-analysis 2.12ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/components/Icons.ts
2025-09-10T14:27:13.797Z vite:transform 12.08ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/components/Icons.ts
2025-09-10T14:27:13.941Z vite:load 13.64ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/user-components/file-tree-icons.ts
2025-09-10T14:27:14.014Z vite:import-analysis 6.73ms [no imports] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/user-components/file-tree-icons.ts
2025-09-10T14:27:14.015Z vite:transform 72.76ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/user-components/file-tree-icons.ts
2025-09-10T14:27:14.204Z vite:load 23.48ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/asides-error.ts
2025-09-10T14:27:14.216Z vite:import-analysis 1.02ms [0 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/asides-error.ts
2025-09-10T14:27:14.221Z vite:transform 14.91ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/asides-error.ts
2025-09-10T14:27:14.245Z vite:load 13.38ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/index.ts
2025-09-10T14:27:14.264Z vite:resolve 0.89ms ./preprocessor -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/preprocessor.ts
2025-09-10T14:27:14.265Z vite:resolve 1.26ms ../../utils/collection-fs -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/collection-fs.ts
2025-09-10T14:27:14.265Z vite:import-analysis 3.75ms [2 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/index.ts
2025-09-10T14:27:14.266Z vite:transform 20.88ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/index.ts
2025-09-10T14:27:14.480Z vite:load 4.88ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/preprocessor.ts
2025-09-10T14:27:14.489Z vite:resolve 1.55ms ./theming -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/theming.ts
2025-09-10T14:27:14.489Z vite:resolve 2.95ms ./translations -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/translations.ts
2025-09-10T14:27:14.489Z vite:resolve 3.01ms ../shared/slugToLocale -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/shared/slugToLocale.ts
2025-09-10T14:27:14.489Z vite:resolve 3.04ms ../shared/localeToLang -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/shared/localeToLang.ts
2025-09-10T14:27:14.490Z vite:resolve 3.29ms ../shared/absolutePathToLang -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/shared/absolutePathToLang.ts
2025-09-10T14:27:14.490Z vite:import-analysis 6.55ms [5 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/preprocessor.ts
2025-09-10T14:27:14.490Z vite:transform 9.67ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/preprocessor.ts
2025-09-10T14:27:14.504Z vite:load 1.45ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/theming.ts
2025-09-10T14:27:14.510Z vite:resolve 0.29ms ./themes/night-owl-dark.jsonc?raw -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/themes/night-owl-dark.jsonc?raw
2025-09-10T14:27:14.513Z vite:resolve 2.50ms ./themes/night-owl-light.jsonc?raw -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/themes/night-owl-light.jsonc?raw
2025-09-10T14:27:14.513Z vite:import-analysis 3.26ms [2 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/theming.ts
2025-09-10T14:27:14.513Z vite:transform 8.75ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/theming.ts
2025-09-10T14:27:14.541Z vite:load 11.39ms [plugin] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/themes/night-owl-dark.jsonc?raw
2025-09-10T14:27:14.545Z vite:import-analysis 3.46ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/themes/night-owl-dark.jsonc?raw
2025-09-10T14:27:14.545Z vite:transform 3.91ms [skipped] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/themes/night-owl-dark.jsonc?raw
2025-09-10T14:27:14.566Z vite:load 0.75ms [plugin] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/themes/night-owl-light.jsonc?raw
2025-09-10T14:27:14.574Z vite:import-analysis 2.70ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/themes/night-owl-light.jsonc?raw
2025-09-10T14:27:14.574Z vite:transform 3.19ms [skipped] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/themes/night-owl-light.jsonc?raw
2025-09-10T14:27:14.596Z vite:load 0.53ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/translations.ts
2025-09-10T14:27:14.601Z vite:import-analysis 0.57ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/translations.ts
2025-09-10T14:27:14.601Z vite:transform 4.69ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/expressive-code/translations.ts
2025-09-10T14:27:14.613Z vite:load 3.31ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/shared/localeToLang.ts
2025-09-10T14:27:14.618Z vite:resolve 1.28ms ../../utils/i18n -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/i18n.ts
2025-09-10T14:27:14.619Z vite:import-analysis 3.21ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/shared/localeToLang.ts
2025-09-10T14:27:14.620Z vite:transform 7.34ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/shared/localeToLang.ts
2025-09-10T14:27:14.626Z vite:load 2.08ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/i18n.ts
2025-09-10T14:27:14.647Z vite:import-analysis 0.22ms [0 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/i18n.ts
2025-09-10T14:27:14.647Z vite:transform 20.91ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/i18n.ts
2025-09-10T14:27:14.672Z vite:load 0.48ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/shared/slugToLocale.ts
2025-09-10T14:27:14.676Z vite:import-analysis 0.06ms [no imports] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/shared/slugToLocale.ts
2025-09-10T14:27:14.677Z vite:transform 3.84ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/shared/slugToLocale.ts
2025-09-10T14:27:14.687Z vite:load 1.48ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/shared/absolutePathToLang.ts
2025-09-10T14:27:14.690Z vite:resolve 0.35ms ./localeToLang -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/shared/localeToLang.ts
2025-09-10T14:27:14.692Z vite:resolve 2.84ms ./slugToLocale -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/shared/slugToLocale.ts
2025-09-10T14:27:14.693Z vite:import-analysis 3.42ms [2 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/shared/absolutePathToLang.ts
2025-09-10T14:27:14.693Z vite:transform 5.96ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/shared/absolutePathToLang.ts
2025-09-10T14:27:14.702Z vite:load 3.53ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/sitemap.ts
2025-09-10T14:27:14.708Z vite:import-analysis 1.17ms [0 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/sitemap.ts
2025-09-10T14:27:14.712Z vite:transform 9.47ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/sitemap.ts
2025-09-10T14:27:14.759Z vite:load 1.28ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/virtual-user-config.ts
2025-09-10T14:27:14.766Z vite:resolve 0.36ms ../utils/git -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/git.ts
2025-09-10T14:27:14.769Z vite:import-analysis 4.21ms [2 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/virtual-user-config.ts
2025-09-10T14:27:14.769Z vite:transform 10.36ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/virtual-user-config.ts
2025-09-10T14:27:14.784Z vite:load 2.69ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/git.ts
2025-09-10T14:27:14.788Z vite:import-analysis 0.29ms [0 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/git.ts
2025-09-10T14:27:14.788Z vite:transform 3.88ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/git.ts
2025-09-10T14:27:14.800Z vite:load 2.71ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/code-rtl-support.ts
2025-09-10T14:27:14.807Z vite:import-analysis 1.82ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/code-rtl-support.ts
2025-09-10T14:27:14.807Z vite:transform 6.48ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/code-rtl-support.ts
2025-09-10T14:27:14.816Z vite:load 1.73ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/plugins.ts
2025-09-10T14:27:14.829Z vite:resolve 0.59ms ../utils/error-map -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/error-map.ts
2025-09-10T14:27:14.832Z vite:resolve 3.23ms ../utils/user-config -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/user-config.ts
2025-09-10T14:27:14.838Z vite:resolve 9.58ms ./translations-fs -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/translations-fs.ts
2025-09-10T14:27:14.838Z vite:resolve 9.80ms ../integrations/shared/absolutePathToLang -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/shared/absolutePathToLang.ts
2025-09-10T14:27:14.838Z vite:resolve 9.86ms ./collection-fs -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/collection-fs.ts
2025-09-10T14:27:14.839Z vite:import-analysis 12.14ms [5 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/plugins.ts
2025-09-10T14:27:14.839Z vite:transform 23.14ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/plugins.ts
2025-09-10T14:27:14.870Z vite:load 0.47ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/error-map.ts
2025-09-10T14:27:14.882Z vite:import-analysis 0.19ms [0 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/error-map.ts
2025-09-10T14:27:14.882Z vite:transform 4.89ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/error-map.ts
2025-09-10T14:27:14.898Z vite:load 0.56ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/user-config.ts
2025-09-10T14:27:14.913Z vite:resolve 1.35ms ../schemas/components -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/components.ts
2025-09-10T14:27:14.917Z vite:resolve 4.81ms ../schemas/expressiveCode -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/expressiveCode.ts
2025-09-10T14:27:14.917Z vite:resolve 5.14ms ../schemas/favicon -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/favicon.ts
2025-09-10T14:27:14.918Z vite:resolve 5.40ms ../schemas/head -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/head.ts
2025-09-10T14:27:14.918Z vite:resolve 5.59ms ../schemas/logo -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/logo.ts
2025-09-10T14:27:14.918Z vite:resolve 5.75ms ../schemas/pagefind -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/pagefind.ts
2025-09-10T14:27:14.922Z vite:resolve 9.50ms ../schemas/sidebar -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/sidebar.ts
2025-09-10T14:27:14.922Z vite:resolve 9.70ms ../schemas/site-title -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/site-title.ts
2025-09-10T14:27:14.922Z vite:resolve 9.77ms ../schemas/social -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/social.ts
2025-09-10T14:27:14.922Z vite:resolve 9.81ms ../schemas/tableOfContents -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/tableOfContents.ts
2025-09-10T14:27:14.922Z vite:resolve 9.85ms ./i18n -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/i18n.ts
2025-09-10T14:27:14.924Z vite:import-analysis 14.74ms [11 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/user-config.ts
2025-09-10T14:27:14.924Z vite:transform 21.73ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/user-config.ts
2025-09-10T14:27:14.952Z vite:load 4.16ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/components.ts
2025-09-10T14:27:14.956Z vite:import-analysis 0.21ms [0 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/components.ts
2025-09-10T14:27:14.956Z vite:transform 4.70ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/components.ts
2025-09-10T14:27:14.973Z vite:load 0.64ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/expressiveCode.ts
2025-09-10T14:27:14.978Z vite:import-analysis 0.13ms [0 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/expressiveCode.ts
2025-09-10T14:27:14.978Z vite:transform 4.28ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/expressiveCode.ts
2025-09-10T14:27:14.993Z vite:load 3.51ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/favicon.ts
2025-09-10T14:27:15.004Z vite:import-analysis 0.22ms [0 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/favicon.ts
2025-09-10T14:27:15.004Z vite:transform 8.17ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/favicon.ts
2025-09-10T14:27:15.017Z vite:load 5.31ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/head.ts
2025-09-10T14:27:15.021Z vite:import-analysis 0.14ms [0 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/head.ts
2025-09-10T14:27:15.021Z vite:transform 3.98ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/head.ts
2025-09-10T14:27:15.038Z vite:load 6.56ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/logo.ts
2025-09-10T14:27:15.048Z vite:import-analysis 0.14ms [0 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/logo.ts
2025-09-10T14:27:15.048Z vite:transform 10.38ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/logo.ts
2025-09-10T14:27:15.058Z vite:load 1.14ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/pagefind.ts
2025-09-10T14:27:15.064Z vite:import-analysis 0.15ms [0 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/pagefind.ts
2025-09-10T14:27:15.068Z vite:transform 9.49ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/pagefind.ts
2025-09-10T14:27:15.084Z vite:load 2.53ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/sidebar.ts
2025-09-10T14:27:15.088Z vite:resolve 0.42ms ./badge -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/badge.ts
2025-09-10T14:27:15.088Z vite:resolve 0.52ms ../utils/path -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/path.ts
2025-09-10T14:27:15.089Z vite:import-analysis 1.17ms [2 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/sidebar.ts
2025-09-10T14:27:15.089Z vite:transform 3.92ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/sidebar.ts
2025-09-10T14:27:15.103Z vite:load 0.46ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/badge.ts
2025-09-10T14:27:15.108Z vite:import-analysis 0.14ms [0 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/badge.ts
2025-09-10T14:27:15.109Z vite:transform 5.03ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/badge.ts
2025-09-10T14:27:15.119Z vite:load 0.46ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/path.ts
2025-09-10T14:27:15.126Z vite:import-analysis 0.08ms [no imports] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/path.ts
2025-09-10T14:27:15.130Z vite:transform 9.67ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/path.ts
2025-09-10T14:27:15.151Z vite:load 0.83ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/site-title.ts
2025-09-10T14:27:15.155Z vite:import-analysis 0.13ms [0 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/site-title.ts
2025-09-10T14:27:15.155Z vite:transform 2.99ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/site-title.ts
2025-09-10T14:27:15.162Z vite:load 2.97ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/social.ts
2025-09-10T14:27:15.171Z vite:resolve 0.35ms ./icon -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/icon.ts
2025-09-10T14:27:15.171Z vite:import-analysis 1.12ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/social.ts
2025-09-10T14:27:15.171Z vite:transform 8.68ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/social.ts
2025-09-10T14:27:15.187Z vite:load 4.58ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/icon.ts
2025-09-10T14:27:15.194Z vite:import-analysis 0.83ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/icon.ts
2025-09-10T14:27:15.195Z vite:transform 8.64ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/icon.ts
2025-09-10T14:27:15.204Z vite:load 3.76ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/tableOfContents.ts
2025-09-10T14:27:15.212Z vite:import-analysis 0.12ms [0 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/tableOfContents.ts
2025-09-10T14:27:15.212Z vite:transform 7.76ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/tableOfContents.ts
2025-09-10T14:27:15.226Z vite:load 1.20ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/translations-fs.ts
2025-09-10T14:27:15.240Z vite:resolve 0.24ms ./createTranslationSystem -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/createTranslationSystem.ts
2025-09-10T14:27:15.241Z vite:import-analysis 3.02ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/translations-fs.ts
2025-09-10T14:27:15.241Z vite:transform 15.05ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/translations-fs.ts
2025-09-10T14:27:15.261Z vite:load 5.30ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/createTranslationSystem.ts
2025-09-10T14:27:15.274Z vite:resolve 0.42ms ../translations/index -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/index.ts
2025-09-10T14:27:15.278Z vite:import-analysis 8.66ms [2 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/createTranslationSystem.ts
2025-09-10T14:27:15.280Z vite:transform 18.69ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/createTranslationSystem.ts
2025-09-10T14:27:15.308Z vite:load 0.53ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/index.ts
2025-09-10T14:27:15.324Z vite:resolve 5.68ms ../schemas/i18n -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/i18n.ts
2025-09-10T14:27:15.329Z vite:resolve 9.89ms ./cs.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/cs.json
2025-09-10T14:27:15.329Z vite:resolve 10.06ms ./en.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/en.json
2025-09-10T14:27:15.329Z vite:resolve 10.12ms ./es.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/es.json
2025-09-10T14:27:15.329Z vite:resolve 10.16ms ./ca.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ca.json
2025-09-10T14:27:15.329Z vite:resolve 10.18ms ./de.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/de.json
2025-09-10T14:27:15.329Z vite:resolve 10.20ms ./ja.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ja.json
2025-09-10T14:27:15.329Z vite:resolve 10.23ms ./pt.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/pt.json
2025-09-10T14:27:15.329Z vite:resolve 10.26ms ./fa.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/fa.json
2025-09-10T14:27:15.329Z vite:resolve 10.29ms ./fi.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/fi.json
2025-09-10T14:27:15.329Z vite:resolve 10.32ms ./fr.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/fr.json
2025-09-10T14:27:15.329Z vite:resolve 10.32ms ./gl.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/gl.json
2025-09-10T14:27:15.329Z vite:resolve 10.34ms ./he.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/he.json
2025-09-10T14:27:15.329Z vite:resolve 10.37ms ./id.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/id.json
2025-09-10T14:27:15.329Z vite:resolve 10.40ms ./it.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/it.json
2025-09-10T14:27:15.329Z vite:resolve 10.47ms ./nl.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/nl.json
2025-09-10T14:27:15.329Z vite:resolve 10.49ms ./da.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/da.json
2025-09-10T14:27:15.329Z vite:resolve 10.52ms ./tr.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/tr.json
2025-09-10T14:27:15.332Z vite:resolve 12.55ms ./ar.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ar.json
2025-09-10T14:27:15.339Z vite:resolve 19.73ms ./nb.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/nb.json
2025-09-10T14:27:15.339Z vite:resolve 19.98ms ./zh-CN.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/zh-CN.json
2025-09-10T14:27:15.339Z vite:resolve 20.05ms ./ko.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ko.json
2025-09-10T14:27:15.339Z vite:resolve 20.09ms ./sv.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/sv.json
2025-09-10T14:27:15.339Z vite:resolve 20.12ms ./ro.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ro.json
2025-09-10T14:27:15.339Z vite:resolve 20.15ms ./ru.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ru.json
2025-09-10T14:27:15.339Z vite:resolve 20.18ms ./vi.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/vi.json
2025-09-10T14:27:15.339Z vite:resolve 20.21ms ./uk.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/uk.json
2025-09-10T14:27:15.339Z vite:resolve 20.24ms ./hi.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/hi.json
2025-09-10T14:27:15.339Z vite:resolve 20.28ms ./zh-TW.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/zh-TW.json
2025-09-10T14:27:15.339Z vite:resolve 20.33ms ./pl.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/pl.json
2025-09-10T14:27:15.339Z vite:resolve 20.35ms ./sk.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/sk.json
2025-09-10T14:27:15.339Z vite:resolve 20.38ms ./lv.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/lv.json
2025-09-10T14:27:15.339Z vite:resolve 20.42ms ./hu.json -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/hu.json
2025-09-10T14:27:15.341Z vite:import-analysis 23.38ms [33 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/index.ts
2025-09-10T14:27:15.348Z vite:transform 34.93ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/index.ts
2025-09-10T14:27:15.372Z vite:load 3.57ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/i18n.ts
2025-09-10T14:27:15.384Z vite:import-analysis 0.54ms [0 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/i18n.ts
2025-09-10T14:27:15.386Z vite:transform 13.70ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/i18n.ts
2025-09-10T14:27:15.404Z vite:load 0.44ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/cs.json
2025-09-10T14:27:15.410Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/cs.json
2025-09-10T14:27:15.410Z vite:transform 4.12ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/cs.json
2025-09-10T14:27:15.416Z vite:load 0.43ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/en.json
2025-09-10T14:27:15.416Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/en.json
2025-09-10T14:27:15.416Z vite:transform 0.59ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/en.json
2025-09-10T14:27:15.427Z vite:load 4.21ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/es.json
2025-09-10T14:27:15.428Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/es.json
2025-09-10T14:27:15.428Z vite:transform 0.64ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/es.json
2025-09-10T14:27:15.445Z vite:load 4.65ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ca.json
2025-09-10T14:27:15.447Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ca.json
2025-09-10T14:27:15.447Z vite:transform 1.67ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ca.json
2025-09-10T14:27:15.456Z vite:load 6.65ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/de.json
2025-09-10T14:27:15.456Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/de.json
2025-09-10T14:27:15.456Z vite:transform 0.44ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/de.json
2025-09-10T14:27:15.464Z vite:load 4.73ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ja.json
2025-09-10T14:27:15.464Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ja.json
2025-09-10T14:27:15.464Z vite:transform 0.44ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ja.json
2025-09-10T14:27:15.470Z vite:load 0.58ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/pt.json
2025-09-10T14:27:15.473Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/pt.json
2025-09-10T14:27:15.473Z vite:transform 0.79ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/pt.json
2025-09-10T14:27:15.487Z vite:load 2.03ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/fa.json
2025-09-10T14:27:15.491Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/fa.json
2025-09-10T14:27:15.492Z vite:transform 3.80ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/fa.json
2025-09-10T14:27:15.501Z vite:load 3.92ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/fi.json
2025-09-10T14:27:15.502Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/fi.json
2025-09-10T14:27:15.502Z vite:transform 0.47ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/fi.json
2025-09-10T14:27:15.507Z vite:load 2.89ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/fr.json
2025-09-10T14:27:15.508Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/fr.json
2025-09-10T14:27:15.508Z vite:transform 0.55ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/fr.json
2025-09-10T14:27:15.517Z vite:load 3.61ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/gl.json
2025-09-10T14:27:15.517Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/gl.json
2025-09-10T14:27:15.517Z vite:transform 0.44ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/gl.json
2025-09-10T14:27:15.526Z vite:load 0.68ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/he.json
2025-09-10T14:27:15.529Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/he.json
2025-09-10T14:27:15.529Z vite:transform 0.61ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/he.json
2025-09-10T14:27:15.550Z vite:load 9.69ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/id.json
2025-09-10T14:27:15.550Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/id.json
2025-09-10T14:27:15.551Z vite:transform 0.52ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/id.json
2025-09-10T14:27:15.559Z vite:load 2.76ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/it.json
2025-09-10T14:27:15.560Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/it.json
2025-09-10T14:27:15.560Z vite:transform 0.48ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/it.json
2025-09-10T14:27:15.566Z vite:load 3.03ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/nl.json
2025-09-10T14:27:15.567Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/nl.json
2025-09-10T14:27:15.567Z vite:transform 0.91ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/nl.json
2025-09-10T14:27:15.577Z vite:load 3.84ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/da.json
2025-09-10T14:27:15.577Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/da.json
2025-09-10T14:27:15.577Z vite:transform 0.49ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/da.json
2025-09-10T14:27:15.585Z vite:load 4.65ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/tr.json
2025-09-10T14:27:15.589Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/tr.json
2025-09-10T14:27:15.589Z vite:transform 4.09ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/tr.json
2025-09-10T14:27:15.596Z vite:load 3.77ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ar.json
2025-09-10T14:27:15.597Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ar.json
2025-09-10T14:27:15.597Z vite:transform 1.57ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ar.json
2025-09-10T14:27:15.603Z vite:load 1.94ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/nb.json
2025-09-10T14:27:15.603Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/nb.json
2025-09-10T14:27:15.604Z vite:transform 1.35ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/nb.json
2025-09-10T14:27:15.610Z vite:load 0.51ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/zh-CN.json
2025-09-10T14:27:15.611Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/zh-CN.json
2025-09-10T14:27:15.611Z vite:transform 0.40ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/zh-CN.json
2025-09-10T14:27:15.616Z vite:load 3.59ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ko.json
2025-09-10T14:27:15.616Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ko.json
2025-09-10T14:27:15.618Z vite:transform 1.53ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ko.json
2025-09-10T14:27:15.626Z vite:load 4.84ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/sv.json
2025-09-10T14:27:15.626Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/sv.json
2025-09-10T14:27:15.628Z vite:transform 2.38ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/sv.json
2025-09-10T14:27:15.641Z vite:load 0.46ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ro.json
2025-09-10T14:27:15.644Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ro.json
2025-09-10T14:27:15.644Z vite:transform 2.49ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ro.json
2025-09-10T14:27:15.651Z vite:load 6.08ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ru.json
2025-09-10T14:27:15.652Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ru.json
2025-09-10T14:27:15.652Z vite:transform 0.55ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/ru.json
2025-09-10T14:27:15.662Z vite:load 5.16ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/vi.json
2025-09-10T14:27:15.663Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/vi.json
2025-09-10T14:27:15.663Z vite:transform 0.52ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/vi.json
2025-09-10T14:27:15.668Z vite:load 2.11ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/uk.json
2025-09-10T14:27:15.668Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/uk.json
2025-09-10T14:27:15.671Z vite:transform 2.93ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/uk.json
2025-09-10T14:27:15.677Z vite:load 2.65ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/hi.json
2025-09-10T14:27:15.677Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/hi.json
2025-09-10T14:27:15.677Z vite:transform 0.40ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/hi.json
2025-09-10T14:27:15.688Z vite:load 7.14ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/zh-TW.json
2025-09-10T14:27:15.688Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/zh-TW.json
2025-09-10T14:27:15.688Z vite:transform 0.44ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/zh-TW.json
2025-09-10T14:27:15.697Z vite:load 5.00ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/pl.json
2025-09-10T14:27:15.697Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/pl.json
2025-09-10T14:27:15.697Z vite:transform 0.41ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/pl.json
2025-09-10T14:27:15.706Z vite:load 3.92ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/sk.json
2025-09-10T14:27:15.706Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/sk.json
2025-09-10T14:27:15.706Z vite:transform 0.46ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/sk.json
2025-09-10T14:27:15.716Z vite:load 4.80ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/lv.json
2025-09-10T14:27:15.716Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/lv.json
2025-09-10T14:27:15.716Z vite:transform 0.54ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/lv.json
2025-09-10T14:27:15.722Z vite:load 4.20ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/hu.json
2025-09-10T14:27:15.722Z vite:import-analysis [skipped] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/hu.json
2025-09-10T14:27:15.722Z vite:transform 0.58ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/translations/hu.json
2025-09-10T14:27:15.759Z vite:load 1.74ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/heading-links.ts
2025-09-10T14:27:15.767Z vite:import-analysis 1.88ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/heading-links.ts
2025-09-10T14:27:15.768Z vite:transform 5.91ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/integrations/heading-links.ts
2025-09-10T14:27:15.823Z astro:telemetry {
  context: {
    isGit: true,
    anonymousProjectId: '0f588f742f32f05f0cf39691b89dc7834890c96a6107079333055147a266027d',
    packageManager: 'pnpm',
    packageManagerVersion: '8.15.9',
    anonymousId: '167a61c970ec796884a984004a57e7d7468b23641b88441be18548b57f5ffdb5',
    anonymousSessionId: '2a5cbfee83ecb579c83ce2c8bc643b0654a76107cc12048851beb182cf694d3d'
  },
  meta: {
    nodeVersion: '24.7.0',
    viteVersion: '6.3.6',
    astroVersion: '5.13.7',
    systemPlatform: 'linux',
    systemRelease: '6.6.97+',
    systemArchitecture: 'x64',
    cpuCount: 2,
    cpuModel: 'AMD EPYC 7B12',
    cpuSpeed: 0,
    memoryInMb: 7947,
    isDocker: false,
    isTTY: undefined,
    isWSL: false,
    isCI: false,
    ciName: null
  }
}
2025-09-10T14:27:15.823Z astro:telemetry [
  {
    "eventName": "ASTRO_CLI_SESSION_STARTED",
    "payload": {
      "cliCommand": "dev",
      "config": {
        "integrations": [
          "@astrojs/starlight"
        ],
        "build": {},
        "server": true,
        "image": {},
        "markdown": {},
        "experimental": {},
        "legacy": {}
      }
    }
  }
]
2025-09-10T14:27:15.868Z astro:middleware The integration @astrojs/starlight has added middleware that runs before any application middleware you define.
2025-09-10T14:27:16.179Z vite:env loading env files: [
  '/home/user/astro-starlight/.env',
  '/home/user/astro-starlight/.env.local',
  '/home/user/astro-starlight/.env.development',
  '/home/user/astro-starlight/.env.development.local'
]
2025-09-10T14:27:16.182Z vite:env env files loaded in 3.60ms
2025-09-10T14:27:16.189Z vite:env using resolved env: {
  SHELL: '/nix/store/smkzrg2vvp3lng3hq7v9svfni5mnqjh2-bash-interactive-5.2p37/bin/bash',
  npm_command: 'run-script',
  COLORTERM: 'truecolor',
  WORKSPACE_SERVICE_ACCOUNT_EMAIL: 'msp-8450539354462305302@monospace-3.iam.gserviceaccount.com',
  NIX_BUILD_CORES: '2',
  TERM_PROGRAM_VERSION: '1.99.3-cde',
  configureFlags: '',
  mesonFlags: '',
  PKG_CONFIG_PATH: '/usr/lib/pkgconfig',
  PYTHONNOUSERSITE: 'true',
  shell: '/nix/store/cfqbabpc7xwg8akbcchqbq3cai6qq2vs-bash-5.2p37/bin/bash',
  depsHostHost: '',
  NODE: '/nix/store/vrqcpwq576gar2i430lj91v37b7k8jw2-nodejs-22.18.0/bin/node',
  UV_USE_IO_URING: '0',
  STRINGS: 'strings',
  depsTargetTarget: '',
  stdenv: '/nix/store/p2mnji2cdxgf6h27hlqzqf7g8f9bqfsi-stdenv-linux',
  builder: '/nix/store/cfqbabpc7xwg8akbcchqbq3cai6qq2vs-bash-5.2p37/bin/bash',
  MONOSPACE_ENV: 'true',
  MONOSPACE_COMMIT_SHA: '4b04b6a140f040162a8ec00d3b9135f0c765f291',
  PWD: '/home/user/astro-starlight',
  CAPRA_ENABLED_FEATURES: '',
  SOURCE_DATE_EPOCH: '315532800',
  NIX_ENFORCE_NO_NATIVE: '1',
  NIX_PATH: '/nix/store/0z4131hd0sy9fdw7fpdrqc6fbn92ldy0-channels',
  npm_package_scripts_build: 'astro build',
  enableParallelInstalling: '1',
  FIREBASE_DEPLOY_AGENT: 'project-idx',
  CXX: 'g++',
  npm_package_scripts_astro: 'astro',
  TEMPDIR: '/tmp/nix-shell-898-0',
  system: 'x86_64-linux',
  VSCODE_GIT_ASKPASS_NODE: '/nix/store/ws50yvm6vzlzf7jzz6n7xh4szddrack1-nodejs-20.19.1/bin/node',
  DART_CODE_CONFIGURATION_PATH: '/tmp/.dart_code',
  HOST_PATH: '/nix/store/avxq10l7nmk2p6n650i9aqqycy5iis52-pnpm-8.15.9/bin:/nix/store/rry6qingvsrqmc7ll7jgaqpybcbdgf5v-coreutils-9.7/bin:/nix/store/392hs9nhm6wfw4imjllbvb1wil1n39qx-findutils-4.10.0/bin:/nix/store/xw0mf3shymq3k7zlncf09rm8917sdi4h-diffutils-3.12/bin:/nix/store/4rpiqv9yr2pw5094v4wc33ijkqjpm9sa-gnused-4.9/bin:/nix/store/l2wvwyg680h0v2la18hz3yiznxy2naqw-gnugrep-3.11/bin:/nix/store/c1z5j28ndxljf1ihqzag57bwpfpzms0g-gawk-5.3.2/bin:/nix/store/w60s4xh1pjg6dwbw7j0b4xzlpp88q5qg-gnutar-1.35/bin:/nix/store/xd9m9jkvrs8pbxvmkzkwviql33rd090j-gzip-1.14/bin:/nix/store/w1pxx760yidi7n9vbi5bhpii9xxl5vdj-bzip2-1.0.8-bin/bin:/nix/store/xk0d14zpm0njxzdm182dd722aqhav2cc-gnumake-4.4.1/bin:/nix/store/cfqbabpc7xwg8akbcchqbq3cai6qq2vs-bash-5.2p37/bin:/nix/store/gj54zvf7vxll1mzzmqhqi1p4jiws3mfb-patch-2.7.6/bin:/nix/store/22rpb6790f346c55iqi6s9drr5qgmyjf-xz-5.8.1-bin/bin:/nix/store/xlmpcglsq8l09qh03rf0virz0331pjdc-file-5.45/bin',
  WEB_HOST: 'firebase-astro-starlight-1757512461350.cluster-yylgzpipxrar4v4a72liastuqy.cloudworkstations.dev',
  enableParallelBuilding: '1',
  ENABLE_CAPRA_GENKIT_TOKEN_LOGGING: 'false',
  IN_NIX_SHELL: 'impure',
  doInstallCheck: '',
  buildCommandPath: '/tmp/nix-shell-898-0/.attr-0',
  HOME: '/home/user',
  NIX_BINTOOLS: '/nix/store/87zpmcmwvn48z4lbrfba74b312h22s6c-binutils-wrapper-2.44',
  enableParallelChecking: '1',
  LANG: 'en_US.UTF-8',
  LS_COLORS: 'rs=0:di=01;34:ln=01;36:mh=00:pi=40;33:so=01;35:do=01;35:bd=40;33;01:cd=40;33;01:or=40;31;01:mi=00:su=37;41:sg=30;43:ca=00:tw=30;42:ow=34;42:st=37;44:ex=01;32:*.7z=01;31:*.ace=01;31:*.alz=01;31:*.apk=01;31:*.arc=01;31:*.arj=01;31:*.bz=01;31:*.bz2=01;31:*.cab=01;31:*.cpio=01;31:*.crate=01;31:*.deb=01;31:*.drpm=01;31:*.dwm=01;31:*.dz=01;31:*.ear=01;31:*.egg=01;31:*.esd=01;31:*.gz=01;31:*.jar=01;31:*.lha=01;31:*.lrz=01;31:*.lz=01;31:*.lz4=01;31:*.lzh=01;31:*.lzma=01;31:*.lzo=01;31:*.pyz=01;31:*.rar=01;31:*.rpm=01;31:*.rz=01;31:*.sar=01;31:*.swm=01;31:*.t7z=01;31:*.tar=01;31:*.taz=01;31:*.tbz=01;31:*.tbz2=01;31:*.tgz=01;31:*.tlz=01;31:*.txz=01;31:*.tz=01;31:*.tzo=01;31:*.tzst=01;31:*.udeb=01;31:*.war=01;31:*.whl=01;31:*.wim=01;31:*.xz=01;31:*.z=01;31:*.zip=01;31:*.zoo=01;31:*.zst=01;31:*.avif=01;35:*.jpg=01;35:*.jpeg=01;35:*.jxl=01;35:*.mjpg=01;35:*.mjpeg=01;35:*.gif=01;35:*.bmp=01;35:*.pbm=01;35:*.pgm=01;35:*.ppm=01;35:*.tga=01;35:*.xbm=01;35:*.xpm=01;35:*.tif=01;35:*.tiff=01;35:*.png=01;35:*.svg=01;35:*.svgz=01;35:*.mng=01;35:*.pcx=01;35:*.mov=01;35:*.mpg=01;35:*.mpeg=01;35:*.m2v=01;35:*.mkv=01;35:*.webm=01;35:*.webp=01;35:*.ogm=01;35:*.mp4=01;35:*.m4v=01;35:*.mp4v=01;35:*.vob=01;35:*.qt=01;35:*.nuv=01;35:*.wmv=01;35:*.asf=01;35:*.rm=01;35:*.rmvb=01;35:*.flc=01;35:*.avi=01;35:*.fli=01;35:*.flv=01;35:*.gl=01;35:*.dl=01;35:*.xcf=01;35:*.xwd=01;35:*.yuv=01;35:*.cgm=01;35:*.emf=01;35:*.ogv=01;35:*.ogx=01;35:*.aac=00;36:*.au=00;36:*.flac=00;36:*.m4a=00;36:*.mid=00;36:*.midi=00;36:*.mka=00;36:*.mp3=00;36:*.mpc=00;36:*.ogg=00;36:*.ra=00;36:*.wav=00;36:*.oga=00;36:*.opus=00;36:*.spx=00;36:*.xspf=00;36:*~=00;90:*#=00;90:*.bak=00;90:*.crdownload=00;90:*.dpkg-dist=00;90:*.dpkg-new=00;90:*.dpkg-old=00;90:*.dpkg-tmp=00;90:*.old=00;90:*.orig=00;90:*.part=00;90:*.rej=00;90:*.rpmnew=00;90:*.rpmorig=00;90:*.rpmsave=00;90:*.swp=00;90:*.tmp=00;90:*.ucf-dist=00;90:*.ucf-new=00;90:*.ucf-old=00;90:',
  depsTargetTargetPropagated: '',
  COLLAB_WS_URL: 'ws+unix:///run/idx/collab.sock',
  npm_package_version: '0.0.1',
  cmakeFlags: '',
  NIX_SSL_CERT_FILE: '/nix/store/jb2mh4asq1klvf3nzj9blr2q6dyhwkrb-nss-cacert-3.107/etc/ssl/certs/ca-bundle.crt',
  outputs: 'out',
  NIX_STORE: '/nix/store',
  TMPDIR: '/tmp/nix-shell-898-0',
  GIT_ASKPASS: '/nix/store/divcdafslqr6z13ck2wxsmb1n11l462n-code-oss/extensions/git/dist/askpass.sh',
  PROMPT_COMMAND: '__vsc_prompt_cmd_original',
  MONOSPACE_ON_START_COMMANDS: '{}',
  WORKSPACE_SLUG: 'astro-starlight-14124245',
  LD: 'ld',
  MONOSPACE_ENV_CFG_HASH: 'fd0b178bc140ddf603b314a6bf13bcc33dca1cd6ac36d2c23350907224f89312',
  TEMPLATE_REPO_URL: 'github:withastro/astro.new/main?dir=.idx-templates/latest',
  INIT_CWD: '/home/user/astro-starlight',
  READELF: 'readelf',
  npm_package_scripts_preview: 'astro preview',
  npm_lifecycle_script: 'astro dev "--verbose" "2"',
  doCheck: '',
  VSCODE_GIT_ASKPASS_EXTRA_ARGS: '',
  depsBuildBuild: '',
  COLLAB_YJS_ROOM: '/collab',
  NPM_CONFIG_PREFIX: '~/.global_modules',
  IDX_CHANNEL: 'nixpkgs_25_05',
  TERM: 'xterm-256color',
  npm_package_name: 'project',
  IDX_ENV_CONFIG_FILE_PATH: '/home/.idx/.state.json',
  SIZE: 'size',
  propagatedNativeBuildInputs: '',
  ACLOCAL_PATH: '/usr/share/aclocal',
  npm_config_prefix: '/home/user/.global_modules',
  MONOSPACE_PREVIEW_CONFIG: '{"previews":{"web":{"activity":"","command":["npm","run","dev","--","--port","$PORT","--hostname","0.0.0.0"],"cwd":"","env":{},"manager":"web"}}}',
  npm_package_type: 'module',
  strictDeps: '',
  USER: 'user',
  npm_config_frozen_lockfile: '',
  npm_package_dependencies_astro: '^5.6.1',
  VSCODE_GIT_IPC_HANDLE: '/tmp/vscode-git-71c19bacdd.sock',
  TZDIR: '/etc/zoneinfo',
  AR: 'ar',
  AS: 'as',
  MONOSPACE_RECOVERY_MODE: '',
  TEMP: '/tmp/nix-shell-898-0',
  NIX_BINTOOLS_WRAPPER_TARGET_HOST_x86_64_unknown_linux_gnu: '1',
  NIX_CFLAGS_LINK: '-L/usr/lib -L/usr/lib32',
  npm_lifecycle_event: 'dev',
  SHLVL: '1',
  NIX_BUILD_TOP: '/tmp/nix-shell-898-0',
  NM: 'nm',
  ENVIRONMENT_SERVICE_PATH: '/run/idx/env-service.sock',
  NIX_CFLAGS_COMPILE: '-idirafter /usr/include -frandom-seed=ybc2z8sdnl',
  patches: '',
  passAsFile: 'buildCommand',
  buildInputs: '/nix/store/avxq10l7nmk2p6n650i9aqqycy5iis52-pnpm-8.15.9',
  LOCALE_ARCHIVE: '/usr/lib/locale/locale-archive',
  npm_config_user_agent: 'pnpm/8.15.9 npm/? node/v22.18.0 linux x64',
  PERMANENT_TAG: 'priceless-mendel-99',
  PNPM_SCRIPT_SRC_DIR: '/home/user/astro-starlight',
  npm_execpath: '/nix/store/avxq10l7nmk2p6n650i9aqqycy5iis52-pnpm-8.15.9/libexec/pnpm/bin/pnpm.cjs',
  MONOSPACE_ON_CREATE_COMMANDS: '{"default":{"openFiles":["src/pages/index.astro"]},"install-deps":"/nix/store/9y6v72r9zkl7xfc5bmx66zrl9idql2fj-install-deps","install-extensions":"/nix/store/v57kil8r6v0758hwgdi5v3pi8lkb6qa3-install-extensions"}',
  LC_CTYPE: 'C.UTF-8',
  SSL_CERT_FILE: '/nix/store/jb2mh4asq1klvf3nzj9blr2q6dyhwkrb-nss-cacert-3.107/etc/ssl/certs/ca-bundle.crt',
  NODE_PATH: '/home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/node_modules:/home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules:/home/user/astro-starlight/node_modules/.pnpm/node_modules',
  depsBuildTarget: '',
  OBJCOPY: 'objcopy',
  out: '/nix/store/ybc2z8sdnlbmqb58zv119ia52z12mhsb-shell',
  npm_package_scripts_dev: 'astro dev "--verbose" "2"',
  GOOGLE_CLOUD_WORKSTATIONS: 'true',
  STRIP: 'strip',
  VSCODE_GIT_ASKPASS_MAIN: '/nix/store/divcdafslqr6z13ck2wxsmb1n11l462n-code-oss/extensions/git/dist/askpass-main.js',
  XDG_DATA_DIRS: '/nix/store/g7i75czfbw9sy5f8v7rjbama6lr3ya3s-patchelf-0.15.0/share:/run/opengl-driver/share:/run/opengl-driver-32/share:/usr/local/share:/usr/share',
  TMP: '/tmp/nix-shell-898-0',
  npm_package_scripts_start: 'astro dev',
  OBJDUMP: 'objdump',
  BROWSER: '/nix/store/divcdafslqr6z13ck2wxsmb1n11l462n-code-oss/bin/helpers/browser.sh',
  PATH: '/home/user/astro-starlight/node_modules/.bin:/nix/store/avxq10l7nmk2p6n650i9aqqycy5iis52-pnpm-8.15.9/libexec/pnpm/dist/node-gyp-bin:/nix/store/smkzrg2vvp3lng3hq7v9svfni5mnqjh2-bash-interactive-5.2p37/bin:/nix/store/g7i75czfbw9sy5f8v7rjbama6lr3ya3s-patchelf-0.15.0/bin:/nix/store/kaj8d1zcn149m40s9h0xi0khakibiphz-gcc-wrapper-14.3.0/bin:/nix/store/8adzgnxs3s0pbj22qhk9zjxi1fqmz3xv-gcc-14.3.0/bin:/nix/store/p2ixvjsas4qw58dcwk01d22skwq4fyka-glibc-2.40-66-bin/bin:/nix/store/rry6qingvsrqmc7ll7jgaqpybcbdgf5v-coreutils-9.7/bin:/nix/store/87zpmcmwvn48z4lbrfba74b312h22s6c-binutils-wrapper-2.44/bin:/nix/store/ap35np2bkwaba3rxs3qlxpma57n2awyb-binutils-2.44/bin:/nix/store/avxq10l7nmk2p6n650i9aqqycy5iis52-pnpm-8.15.9/bin:/nix/store/rry6qingvsrqmc7ll7jgaqpybcbdgf5v-coreutils-9.7/bin:/nix/store/392hs9nhm6wfw4imjllbvb1wil1n39qx-findutils-4.10.0/bin:/nix/store/xw0mf3shymq3k7zlncf09rm8917sdi4h-diffutils-3.12/bin:/nix/store/4rpiqv9yr2pw5094v4wc33ijkqjpm9sa-gnused-4.9/bin:/nix/store/l2wvwyg680h0v2la18hz3yiznxy2naqw-gnugrep-3.11/bin:/nix/store/c1z5j28ndxljf1ihqzag57bwpfpzms0g-gawk-5.3.2/bin:/nix/store/w60s4xh1pjg6dwbw7j0b4xzlpp88q5qg-gnutar-1.35/bin:/nix/store/xd9m9jkvrs8pbxvmkzkwviql33rd090j-gzip-1.14/bin:/nix/store/w1pxx760yidi7n9vbi5bhpii9xxl5vdj-bzip2-1.0.8-bin/bin:/nix/store/xk0d14zpm0njxzdm182dd722aqhav2cc-gnumake-4.4.1/bin:/nix/store/cfqbabpc7xwg8akbcchqbq3cai6qq2vs-bash-5.2p37/bin:/nix/store/gj54zvf7vxll1mzzmqhqi1p4jiws3mfb-patch-2.7.6/bin:/nix/store/22rpb6790f346c55iqi6s9drr5qgmyjf-xz-5.8.1-bin/bin:/nix/store/xlmpcglsq8l09qh03rf0virz0331pjdc-file-5.45/bin:/nix/store/lqkbc74a6fr7d2dc8zrlachmyl356rks-nix-index-0.1.8/bin:/nix/store/dlzcxfyhwpvbwi907qsamgsqvi09gvd2-nix-2.24.14/bin:/nix/store/2sdryc7221z85p07g7q385qvf2rn0kl0-fzy-1.0/bin:/nix/store/divcdafslqr6z13ck2wxsmb1n11l462n-code-oss/bin/remote-cli:/usr/bin:/usr/sbin:~/.global_modules/bin:/google/idx/builtins/bin:node_modules/.bin:/home/user/flutter/bin:/home/user/.pub-cache/bin:/opt/android/platform-tools',
  propagatedBuildInputs: '',
  npm_config_node_gyp: '/nix/store/avxq10l7nmk2p6n650i9aqqycy5iis52-pnpm-8.15.9/libexec/pnpm/dist/node_modules/node-gyp/bin/node-gyp.js',
  npm_package_dependencies__astrojs_starlight: '^0.35.2',
  npm_package_dependencies_sharp: '^0.34.2',
  CC: 'gcc',
  NIX_CC: '/nix/store/kaj8d1zcn149m40s9h0xi0khakibiphz-gcc-wrapper-14.3.0',
  IDX_TOKEN_SOCK: '/run/idx/token.sock',
  depsBuildTargetPropagated: '',
  depsBuildBuildPropagated: '',
  NIX_CC_WRAPPER_TARGET_HOST_x86_64_unknown_linux_gnu: '1',
  npm_config_registry: 'https://registry.npmjs.org/',
  CONFIG_SHELL: '/nix/store/cfqbabpc7xwg8akbcchqbq3cai6qq2vs-bash-5.2p37/bin/bash',
  __structuredAttrs: '',
  npm_node_execpath: '/nix/store/vrqcpwq576gar2i430lj91v37b7k8jw2-nodejs-22.18.0/bin/node',
  RANLIB: 'ranlib',
  NIX_HARDENING_ENABLE: 'bindnow format fortify fortify3 pic relro stackclashprotection stackprotector strictoverflow zerocallusedregs',
  NIX_LDFLAGS: '-rpath /nix/store/ybc2z8sdnlbmqb58zv119ia52z12mhsb-shell/lib -L/usr/lib -L/usr/lib32',
  nativeBuildInputs: '',
  name: 'shell',
  TERM_PROGRAM: 'vscode',
  depsHostHostPropagated: '',
  VSCODE_IPC_HOOK_CLI: '/tmp/vscode-ipc-02785fc3-dbc0-4b48-a572-a163fa6ddca1.sock',
  DEBUG: 'astro:*,vite:*',
  NODE_ENV: 'development'
}
2025-09-10T14:27:16.207Z vite:env loading env files: [
  '/home/user/astro-starlight/.env',
  '/home/user/astro-starlight/.env.local',
  '/home/user/astro-starlight/.env.development',
  '/home/user/astro-starlight/.env.development.local'
]
2025-09-10T14:27:16.208Z vite:env env files loaded in 1.51ms
2025-09-10T14:27:16.209Z vite:env using resolved env: {}
2025-09-10T14:27:16.239Z vite:config using resolved config: {
  configFile: undefined,
  mode: 'development',
  cacheDir: '/home/user/astro-starlight/node_modules/.vite',
  clearScreen: false,
  customLogger: {
    hasWarned: false,
    info: [Function: info],
    warn: [Function: warn],
    warnOnce: [Function: warnOnce],
    error: [Function: error],
    clearScreen: [Function: clearScreen],
    hasErrorLogged: [Function: hasErrorLogged]
  },
  appType: 'custom',
  optimizeDeps: {
    include: [
      'astro > cssesc',
      'astro > aria-query',
      'astro > axobject-query'
    ],
    exclude: [ 'astro', 'node-fetch' ],
    needsInterop: [],
    extensions: [],
    disabled: undefined,
    holdUntilCrawlEnd: true,
    force: false,
    noDiscovery: false,
    esbuildOptions: { preserveSymlinks: false },
    entries: [
      '/home/user/astro-starlight/src/**/*.{jsx,tsx,vue,svelte,html,astro}'
    ]
  },
  plugins: [
    'vite:optimized-deps',
    'vite:watch-package-data',
    'vite:pre-alias',
    'alias',
    'astro-manifest-plugin',
    'astro:build',
    'astro-env-plugin',
    'astro:markdown',
    'astro:head-metadata',
    'astro-content-virtual-mod-plugin',
    'astro:content-asset-propagation',
    'astro:assets:esm',
    'astro:vite-plugin-file-url',
    'astro:i18n',
    'astro:actions',
    'astro:container',
    '@mdx-js/rollup',
    'vite:modulepreload-polyfill',
    'vite:resolve',
    'vite:html-inline-proxy',
    'vite:css',
    'vite:esbuild',
    'vite:json',
    'vite:wasm-helper',
    'vite:worker',
    'vite:asset',
    'astro:build:normal',
    'astro:scripts',
    'astro:server',
    'astro:html',
    'astro:postprocess',
    'astro:integration-container',
    'astro:content-imports',
    '@astro/plugin-middleware',
    'astro:assets',
    'astro:fonts:fallback',
    'astro:prefetch',
    'astro:transitions',
    'astro:dev-toolbar',
    '@astro/plugin-actions',
    'vite-plugin-starlight-user-config',
    'vite-plugin-astro-expressive-code',
    '@astrojs/mdx-postprocess',
    'vite:wasm-fallback',
    'astro:vite-plugin-env',
    'vite:define',
    'vite:css-post',
    'vite:worker-import-meta-url',
    'vite:asset-import-meta-url',
    'vite:dynamic-import-vars',
    'vite:import-glob',
    'astro:scripts:page-ssr',
    'astro:scanner',
    '@astrojs/vite-plugin-astro-ssr-manifest',
    'astro:server-islands',
    'astro:hmr-reload',
    'vite:client-inject',
    'vite:css-analysis',
    'vite:import-analysis'
  ],
  publicDir: '/home/user/astro-starlight/public',
  root: '/home/user/astro-starlight',
  envPrefix: 'PUBLIC_',
  define: {
    'import.meta.env.SITE': 'undefined',
    'import.meta.env.BASE_URL': '"/"',
    'import.meta.env.ASSETS_PREFIX': 'undefined',
    __ASTRO_INTERNAL_I18N_CONFIG__: '{"base":"/","format":"directory","trailingSlash":"ignore","i18n":{"defaultLocale":"en","locales":["en"],"routing":{"prefixDefaultLocale":false,"redirectToDefaultLocale":false,"fallbackType":"redirect"}},"isBuild":false}'
  },
  server: {
    port: 5173,
    strictPort: false,
    host: false,
    allowedHosts: [],
    https: undefined,
    open: false,
    proxy: undefined,
    cors: {
      origin: /^https?:\/\/(?:(?:[^:]+\.)?localhost|127\.0\.0\.1|\[::1\])(?::\d+)?$/
    },
    headers: {},
    warmup: { clientFiles: [], ssrFiles: [] },
    middlewareMode: false,
    fs: {
      strict: true,
      deny: [ '.env', '.env.*', '*.{crt,pem}', '**/.git/**' ],
      allow: [ '/home/user/astro-starlight' ]
    },
    preTransformRequests: true,
    perEnvironmentStartEndDuringDev: false,
    sourcemapIgnoreList: [Function: isInNodeModules$1],
    watch: { ignored: undefined }
  },
  resolve: {
    externalConditions: [ 'node' ],
    extensions: [
      '.mjs',  '.js',
      '.mts',  '.ts',
      '.jsx',  '.tsx',
      '.json'
    ],
    dedupe: [ 'astro' ],
    noExternal: [],
    external: [],
    preserveSymlinks: false,
    alias: [
      { find: 'randombytes', replacement: 'randombytes/browser' },
      {
        find: /^astro$/,
        replacement: '/home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/types/public/index.js'
      },
      {
        find: 'astro:middleware',
        replacement: 'astro/virtual-modules/middleware.js'
      },
      { find: 'astro:schema', replacement: 'astro/zod' },
      { find: 'astro:components', replacement: 'astro/components' },
      {
        find: /^\/?@vite\/env/,
        replacement: '/@fs/home/user/astro-starlight/node_modules/.pnpm/vite@6.3.6/node_modules/vite/dist/client/env.mjs'
      },
      {
        find: /^\/?@vite\/client/,
        replacement: '/@fs/home/user/astro-starlight/node_modules/.pnpm/vite@6.3.6/node_modules/vite/dist/client/client.mjs'
      }
    ],
    mainFields: [ 'browser', 'module', 'jsnext:main', 'jsnext' ],
    conditions: [ 'module', 'browser', 'development|production', 'astro' ],
    builtins: []
  },
  ssr: {
    target: 'node',
    optimizeDeps: {
      esbuildOptions: { preserveSymlinks: false },
      include: [],
      exclude: [],
      needsInterop: [],
      extensions: [],
      holdUntilCrawlEnd: true,
      force: false,
      noDiscovery: true
    },
    noExternal: [
      'astro',
      'astro/components',
      '@nanostores/preact',
      '@fontsource/*',
      '@astrojs/starlight',
      '@astrojs/mdx',
      '@astrojs/sitemap',
      'astro-expressive-code'
    ],
    external: [
      'prismjs/components/index.js',
      'string-width',
      'cssesc',
      '@astrojs/markdown-remark',
      '@pagefind/default-ui',
      'bcp-47',
      'hast-util-from-html',
      'hast-util-select',
      'hast-util-to-string',
      'hastscript',
      'i18next',
      'js-yaml',
      'klona',
      'mdast-util-directive',
      'mdast-util-to-markdown',
      'mdast-util-to-string',
      'pagefind',
      'rehype',
      'ultrahtml',
      'unified',
      'unist-util-visit',
      'vfile',
      '@mdx-js/mdx',
      'acorn',
      'es-module-lexer',
      'estree-util-visit',
      'hast-util-to-html',
      'kleur',
      'source-map',
      'sitemap',
      'stream-replace-string',
      'zod'
    ],
    resolve: {
      conditions: [ 'module', 'node', 'development|production', 'astro' ],
      externalConditions: [ 'node' ]
    }
  },
  build: {
    target: [ 'es2020', 'edge88', 'firefox78', 'chrome87', 'safari14' ],
    polyfillModulePreload: true,
    modulePreload: { polyfill: true },
    outDir: 'dist',
    assetsDir: '_astro',
    assetsInlineLimit: 4096,
    sourcemap: false,
    terserOptions: {},
    rollupOptions: {},
    commonjsOptions: { include: [ /node_modules/ ], extensions: [ '.js', '.cjs' ] },
    dynamicImportVarsOptions: { warnOnError: true, exclude: [ /node_modules/ ] },
    write: true,
    emptyOutDir: null,
    copyPublicDir: true,
    manifest: false,
    lib: false,
    ssrManifest: false,
    ssrEmitAssets: false,
    reportCompressedSize: true,
    chunkSizeWarningLimit: 500,
    watch: null,
    cssCodeSplit: true,
    minify: 'esbuild',
    ssr: false,
    emitAssets: false,
    createEnvironment: [Function: createEnvironment],
    cssTarget: [ 'es2020', 'edge88', 'firefox78', 'chrome87', 'safari14' ],
    cssMinify: true
  },
  environments: {
    client: {
      define: {
        'import.meta.env.SITE': 'undefined',
        'import.meta.env.BASE_URL': '"/"',
        'import.meta.env.ASSETS_PREFIX': 'undefined',
        __ASTRO_INTERNAL_I18N_CONFIG__: '{"base":"/","format":"directory","trailingSlash":"ignore","i18n":{"defaultLocale":"en","locales":["en"],"routing":{"prefixDefaultLocale":false,"redirectToDefaultLocale":false,"fallbackType":"redirect"}},"isBuild":false}'
      },
      resolve: {
        externalConditions: [ 'node' ],
        extensions: [
          '.mjs',  '.js',
          '.mts',  '.ts',
          '.jsx',  '.tsx',
          '.json'
        ],
        dedupe: [ 'astro' ],
        noExternal: [],
        external: [],
        preserveSymlinks: false,
        alias: [
          { find: 'randombytes', replacement: 'randombytes/browser' },
          {
            find: /^astro$/,
            replacement: '/home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/types/public/index.js'
          },
          {
            find: 'astro:middleware',
            replacement: 'astro/virtual-modules/middleware.js'
          },
          { find: 'astro:schema', replacement: 'astro/zod' },
          { find: 'astro:components', replacement: 'astro/components' },
          {
            find: /^\/?@vite\/env/,
            replacement: '/@fs/home/user/astro-starlight/node_modules/.pnpm/vite@6.3.6/node_modules/vite/dist/client/env.mjs'
          },
          {
            find: /^\/?@vite\/client/,
            replacement: '/@fs/home/user/astro-starlight/node_modules/.pnpm/vite@6.3.6/node_modules/vite/dist/client/client.mjs'
          }
        ],
        mainFields: [ 'browser', 'module', 'jsnext:main', 'jsnext' ],
        conditions: [ 'module', 'browser', 'development|production', 'astro' ],
        builtins: []
      },
      keepProcessEnv: false,
      consumer: 'client',
      optimizeDeps: {
        include: [
          'astro > cssesc',
          'astro > aria-query',
          'astro > axobject-query'
        ],
        exclude: [ 'astro', 'node-fetch' ],
        needsInterop: [],
        extensions: [],
        disabled: undefined,
        holdUntilCrawlEnd: true,
        force: false,
        noDiscovery: false,
        esbuildOptions: { preserveSymlinks: false },
        entries: [
          '/home/user/astro-starlight/src/**/*.{jsx,tsx,vue,svelte,html,astro}'
        ]
      },
      dev: {
        warmup: [],
        sourcemap: { js: true },
        sourcemapIgnoreList: [Function: isInNodeModules$1],
        preTransformRequests: true,
        createEnvironment: [Function: defaultCreateClientDevEnvironment],
        recoverable: true,
        moduleRunnerTransform: false
      },
      build: {
        target: [ 'es2020', 'edge88', 'firefox78', 'chrome87', 'safari14' ],
        polyfillModulePreload: true,
        modulePreload: { polyfill: true },
        outDir: 'dist',
        assetsDir: '_astro',
        assetsInlineLimit: 4096,
        sourcemap: false,
        terserOptions: {},
        rollupOptions: {},
        commonjsOptions: { include: [ /node_modules/ ], extensions: [ '.js', '.cjs' ] },
        dynamicImportVarsOptions: { warnOnError: true, exclude: [ /node_modules/ ] },
        write: true,
        emptyOutDir: null,
        copyPublicDir: true,
        manifest: false,
        lib: false,
        ssrManifest: false,
        ssrEmitAssets: false,
        reportCompressedSize: true,
        chunkSizeWarningLimit: 500,
        watch: null,
        cssCodeSplit: true,
        minify: 'esbuild',
        ssr: false,
        emitAssets: true,
        createEnvironment: [Function: createEnvironment],
        cssTarget: [ 'es2020', 'edge88', 'firefox78', 'chrome87', 'safari14' ],
        cssMinify: true
      }
    },
    ssr: {
      define: {
        'import.meta.env.SITE': 'undefined',
        'import.meta.env.BASE_URL': '"/"',
        'import.meta.env.ASSETS_PREFIX': 'undefined',
        __ASTRO_INTERNAL_I18N_CONFIG__: '{"base":"/","format":"directory","trailingSlash":"ignore","i18n":{"defaultLocale":"en","locales":["en"],"routing":{"prefixDefaultLocale":false,"redirectToDefaultLocale":false,"fallbackType":"redirect"}},"isBuild":false}'
      },
      resolve: {
        externalConditions: [ 'node' ],
        extensions: [
          '.mjs',  '.js',
          '.mts',  '.ts',
          '.jsx',  '.tsx',
          '.json'
        ],
        dedupe: [ 'astro' ],
        noExternal: [
          'astro',
          'astro/components',
          '@nanostores/preact',
          '@fontsource/*',
          '@astrojs/starlight',
          '@astrojs/mdx',
          '@astrojs/sitemap',
          'astro-expressive-code'
        ],
        external: [
          'prismjs/components/index.js',
          'string-width',
          'cssesc',
          '@astrojs/markdown-remark',
          '@pagefind/default-ui',
          'bcp-47',
          'hast-util-from-html',
          'hast-util-select',
          'hast-util-to-string',
          'hastscript',
          'i18next',
          'js-yaml',
          'klona',
          'mdast-util-directive',
          'mdast-util-to-markdown',
          'mdast-util-to-string',
          'pagefind',
          'rehype',
          'ultrahtml',
          'unified',
          'unist-util-visit',
          'vfile',
          '@mdx-js/mdx',
          'acorn',
          'es-module-lexer',
          'estree-util-visit',
          'hast-util-to-html',
          'kleur',
          'source-map',
          'sitemap',
          'stream-replace-string',
          'zod'
        ],
        preserveSymlinks: false,
        alias: [
          { find: 'randombytes', replacement: 'randombytes/browser' },
          {
            find: /^astro$/,
            replacement: '/home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/types/public/index.js'
          },
          {
            find: 'astro:middleware',
            replacement: 'astro/virtual-modules/middleware.js'
          },
          { find: 'astro:schema', replacement: 'astro/zod' },
          { find: 'astro:components', replacement: 'astro/components' },
          {
            find: /^\/?@vite\/env/,
            replacement: '/@fs/home/user/astro-starlight/node_modules/.pnpm/vite@6.3.6/node_modules/vite/dist/client/env.mjs'
          },
          {
            find: /^\/?@vite\/client/,
            replacement: '/@fs/home/user/astro-starlight/node_modules/.pnpm/vite@6.3.6/node_modules/vite/dist/client/client.mjs'
          }
        ],
        mainFields: [ 'module', 'jsnext:main', 'jsnext' ],
        conditions: [ 'module', 'node', 'development|production', 'astro' ],
        builtins: [
          '_http_agent',         '_http_client',        '_http_common',
          '_http_incoming',      '_http_outgoing',      '_http_server',
          '_stream_duplex',      '_stream_passthrough', '_stream_readable',
          '_stream_transform',   '_stream_wrap',        '_stream_writable',
          '_tls_common',         '_tls_wrap',           'assert',
          'assert/strict',       'async_hooks',         'buffer',
          'child_process',       'cluster',             'console',
          'constants',           'crypto',              'dgram',
          'diagnostics_channel', 'dns',                 'dns/promises',
          'domain',              'events',              'fs',
          'fs/promises',         'http',                'http2',
          'https',               'inspector',           'inspector/promises',
          'module',              'net',                 'os',
          'path',                'path/posix',          'path/win32',
          'perf_hooks',          'process',             'punycode',
          'querystring',         'readline',            'readline/promises',
          'repl',                'stream',              'stream/consumers',
          'stream/promises',     'stream/web',          'string_decoder',
          'sys',                 'timers',              'timers/promises',
          'tls',                 'trace_events',        'tty',
          'url',                 'util',                'util/types',
          'v8',                  'vm',                  'wasi',
          'worker_threads',      'zlib',                /^node:/,
          /^npm:/,               /^bun:/
        ]
      },
      keepProcessEnv: true,
      consumer: 'server',
      optimizeDeps: {
        include: [],
        exclude: [],
        needsInterop: [],
        extensions: [],
        disabled: undefined,
        holdUntilCrawlEnd: true,
        force: false,
        noDiscovery: true,
        esbuildOptions: { preserveSymlinks: false }
      },
      dev: {
        warmup: [],
        sourcemap: { js: true },
        sourcemapIgnoreList: [Function: isInNodeModules$1],
        preTransformRequests: false,
        createEnvironment: [Function: defaultCreateDevEnvironment],
        recoverable: false,
        moduleRunnerTransform: true
      },
      build: {
        target: [ 'es2020', 'edge88', 'firefox78', 'chrome87', 'safari14' ],
        polyfillModulePreload: true,
        modulePreload: { polyfill: true },
        outDir: 'dist',
        assetsDir: '_astro',
        assetsInlineLimit: 4096,
        sourcemap: false,
        terserOptions: {},
        rollupOptions: {},
        commonjsOptions: { include: [ /node_modules/ ], extensions: [ '.js', '.cjs' ] },
        dynamicImportVarsOptions: { warnOnError: true, exclude: [ /node_modules/ ] },
        write: true,
        emptyOutDir: null,
        copyPublicDir: true,
        manifest: false,
        lib: false,
        ssrManifest: false,
        ssrEmitAssets: false,
        reportCompressedSize: true,
        chunkSizeWarningLimit: 500,
        watch: null,
        cssCodeSplit: true,
        minify: false,
        ssr: true,
        emitAssets: false,
        createEnvironment: [Function: createEnvironment],
        cssTarget: [ 'es2020', 'edge88', 'firefox78', 'chrome87', 'safari14' ],
        cssMinify: 'esbuild'
      }
    }
  },
  configFileDependencies: [],
  inlineConfig: {
    configFile: false,
    mode: 'development',
    cacheDir: '/home/user/astro-starlight/node_modules/.vite/',
    clearScreen: false,
    customLogger: {
      hasWarned: false,
      info: [Function: info],
      warn: [Function: warn],
      warnOnce: [Function: warnOnce],
      error: [Function: error],
      clearScreen: [Function: clearScreen],
      hasErrorLogged: [Function: hasErrorLogged]
    },
    appType: 'custom',
    optimizeDeps: {
      entries: [
        '/home/user/astro-starlight/src/**/*.{jsx,tsx,vue,svelte,html,astro}'
      ],
      exclude: [ 'astro', 'node-fetch' ],
      include: []
    },
    plugins: [
      {
        enforce: 'pre',
        name: 'astro-manifest-plugin',
        resolveId: [Function: resolveId],
        load: [Function: load]
      },
      null,
      false,
      [
        {
          name: 'astro:build',
          enforce: 'pre',
          configEnvironment: [AsyncFunction: configEnvironment],
          configResolved: [Function: configResolved],
          configureServer: [Function: configureServer],
          buildStart: [Function: buildStart],
          load: [AsyncFunction: load],
          transform: [AsyncFunction: transform],
          handleHotUpdate: [AsyncFunction: handleHotUpdate]
        },
        {
          name: 'astro:build:normal',
          resolveId: [Function: resolveId]
        }
      ],
      {
        name: 'astro:scripts',
        config: [Function: config],
        resolveId: [AsyncFunction: resolveId],
        load: [AsyncFunction: load],
        buildStart: [Function: buildStart]
      },
      {
        name: 'astro:server',
        configureServer: [AsyncFunction: configureServer],
        transform: [Function: transform]
      },
      {
        name: 'astro:vite-plugin-env',
        config: [Function: config],
        configResolved: [Function: configResolved],
        transform: [Function: transform]
      },
      {
        name: 'astro-env-plugin',
        enforce: 'pre',
        config: [Function: config],
        buildStart: [Function: buildStart],
        buildEnd: [Function: buildEnd],
        resolveId: [Function: resolveId],
        load: [Function: load]
      },
      {
        enforce: 'pre',
        name: 'astro:markdown',
        buildEnd: [Function: buildEnd],
        resolveId: [AsyncFunction: resolveId],
        load: [AsyncFunction: load]
      },
      {
        name: 'astro:html',
        options: [Function: options],
        transform: [AsyncFunction: transform]
      },
      {
        name: 'astro:postprocess',
        transform: [AsyncFunction: transform]
      },
      {
        name: 'astro:integration-container',
        configureServer: [AsyncFunction: configureServer],
        buildStart: [AsyncFunction: buildStart]
      },
      {
        name: 'astro:scripts:page-ssr',
        enforce: 'post',
        transform: [Function: transform]
      },
      {
        name: 'astro:head-metadata',
        enforce: 'pre',
        apply: 'serve',
        configureServer: [Function: configureServer],
        resolveId: [Function: resolveId],
        transform: [Function: transform]
      },
      {
        name: 'astro:scanner',
        enforce: 'post',
        transform: [AsyncFunction: transform],
        handleHotUpdate: [AsyncFunction: handleHotUpdate]
      },
      {
        name: 'astro-content-virtual-mod-plugin',
        enforce: 'pre',
        config: [Function: config],
        buildStart: [Function: buildStart],
        resolveId: [AsyncFunction: resolveId],
        load: [AsyncFunction: load],
        configureServer: [Function: configureServer]
      },
      [
        {
          name: 'astro:content-imports',
          config: [Function: config],
          buildStart: [AsyncFunction: buildStart],
          transform: [AsyncFunction: transform],
          configureServer: [Function: configureServer]
        }
      ],
      {
        name: 'astro:content-asset-propagation',
        enforce: 'pre',
        resolveId: [AsyncFunction: resolveId],
        configureServer: [Function: configureServer],
        transform: [AsyncFunction: transform]
      },
      {
        name: '@astro/plugin-middleware',
        resolveId: [AsyncFunction: resolveId],
        load: [AsyncFunction: load]
      },
      {
        name: '@astrojs/vite-plugin-astro-ssr-manifest',
        enforce: 'post',
        resolveId: [Function: resolveId],
        load: [Function: load]
      },
      [
        {
          name: 'astro:assets',
          config: [Function: config],
          resolveId: [AsyncFunction: resolveId],
          load: [Function: load],
          buildStart: [Function: buildStart],
          renderChunk: [AsyncFunction: renderChunk]
        },
        {
          name: 'astro:assets:esm',
          enforce: 'pre',
          config: [Function: config],
          configResolved: [Function: configResolved],
          load: [AsyncFunction: load]
        },
        {
          name: 'astro:fonts:fallback',
          resolveId: [Function: resolveId],
          load: [Function: load]
        }
      ],
      {
        name: 'astro:prefetch',
        resolveId: [AsyncFunction: resolveId],
        load: [Function: load],
        transform: [Function: transform]
      },
      {
        name: 'astro:transitions',
        config: [Function: config],
        resolveId: [AsyncFunction: resolveId],
        load: [Function: load],
        transform: [Function: transform]
      },
      {
        name: 'astro:dev-toolbar',
        config: [Function: config],
        resolveId: [Function: resolveId],
        configureServer: [Function: configureServer],
        load: [AsyncFunction: load]
      },
      {
        name: 'astro:vite-plugin-file-url',
        enforce: 'pre',
        resolveId: [Function: resolveId]
      },
      {
        name: 'astro:i18n',
        enforce: 'pre',
        config: [Function: config],
        resolveId: [Function: resolveId]
      },
      {
        name: 'astro:actions',
        enforce: 'pre',
        resolveId: [Function: resolveId],
        configureServer: [AsyncFunction: configureServer],
        load: [AsyncFunction: load]
      },
      {
        name: '@astro/plugin-actions',
        resolveId: [AsyncFunction: resolveId],
        load: [Function: load]
      },
      {
        name: 'astro:server-islands',
        enforce: 'post',
        config: [Function: config],
        configureServer: [Function: configureServer],
        resolveId: [Function: resolveId],
        load: [Function: load],
        transform: [Function: transform],
        renderChunk: [Function: renderChunk]
      },
      {
        name: 'astro:container',
        enforce: 'pre',
        resolveId: [Function: resolveId]
      },
      {
        name: 'astro:hmr-reload',
        enforce: 'post',
        hotUpdate: { order: 'post', handler: [Function: handler] }
      },
      {
        name: 'vite-plugin-starlight-user-config',
        resolveId: [Function: resolveId],
        load: [Function: load]
      },
      {
        name: 'vite-plugin-astro-expressive-code',
        resolveId: [AsyncFunction: resolveId],
        load: [Function: load],
        handleHotUpdate: [AsyncFunction: handleHotUpdate],
        transform: [Function: transform]
      },
      {
        name: '@mdx-js/rollup',
        enforce: 'pre',
        buildEnd: [Function: buildEnd],
        configResolved: [Function: configResolved],
        resolveId: [AsyncFunction: resolveId],
        transform: [AsyncFunction: transform]
      },
      {
        name: '@astrojs/mdx-postprocess',
        transform: [Function: transform]
      }
    ],
    publicDir: '/home/user/astro-starlight/public/',
    root: '/home/user/astro-starlight/',
    envPrefix: 'PUBLIC_',
    define: {
      'import.meta.env.SITE': 'undefined',
      'import.meta.env.BASE_URL': '"/"',
      'import.meta.env.ASSETS_PREFIX': 'undefined'
    },
    server: {
      hmr: undefined,
      watch: { ignored: undefined },
      host: false,
      open: false,
      allowedHosts: []
    },
    resolve: {
      alias: [
        { find: 'randombytes', replacement: 'randombytes/browser' },
        {
          find: /^astro$/,
          replacement: '/home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/types/public/index.js'
        },
        {
          find: 'astro:middleware',
          replacement: 'astro/virtual-modules/middleware.js'
        },
        { find: 'astro:schema', replacement: 'astro/zod' },
        { find: 'astro:components', replacement: 'astro/components' }
      ],
      dedupe: [ 'astro' ],
      conditions: [ 'module', 'browser', 'development|production', 'astro' ],
      mainFields: undefined
    },
    ssr: {
      noExternal: [
        'astro',
        'astro/components',
        '@nanostores/preact',
        '@fontsource/*',
        '@astrojs/starlight',
        '@astrojs/mdx',
        '@astrojs/sitemap',
        'astro-expressive-code'
      ],
      external: [
        'prismjs/components/index.js',
        'string-width',
        'cssesc',
        '@astrojs/markdown-remark',
        '@pagefind/default-ui',
        'bcp-47',
        'hast-util-from-html',
        'hast-util-select',
        'hast-util-to-string',
        'hastscript',
        'i18next',
        'js-yaml',
        'klona',
        'mdast-util-directive',
        'mdast-util-to-markdown',
        'mdast-util-to-string',
        'pagefind',
        'rehype',
        'ultrahtml',
        'unified',
        'unist-util-visit',
        'vfile',
        '@mdx-js/mdx',
        'acorn',
        'es-module-lexer',
        'estree-util-visit',
        'hast-util-to-html',
        'kleur',
        'source-map',
        'sitemap',
        'stream-replace-string',
        'zod'
      ]
    },
    build: { assetsDir: '_astro' }
  },
  base: '/',
  decodedBase: '/',
  rawBase: '/',
  command: 'serve',
  isWorker: false,
  mainConfig: null,
  bundleChain: [],
  isProduction: false,
  css: {
    transformer: 'postcss',
    preprocessorMaxWorkers: 0,
    devSourcemap: false
  },
  json: { namedExports: true, stringify: 'auto' },
  esbuild: { jsxDev: true },
  builder: undefined,
  preview: {
    port: 4173,
    strictPort: false,
    host: false,
    allowedHosts: [],
    https: undefined,
    open: false,
    proxy: undefined,
    cors: {
      origin: /^https?:\/\/(?:(?:[^:]+\.)?localhost|127\.0\.0\.1|\[::1\])(?::\d+)?$/
    },
    headers: {}
  },
  envDir: '/home/user/astro-starlight',
  env: { BASE_URL: '/', MODE: 'development', DEV: true, PROD: false },
  assetsInclude: [Function: assetsInclude],
  logger: {
    hasWarned: false,
    info: [Function: info],
    warn: [Function: warn],
    warnOnce: [Function: warnOnce],
    error: [Function: error],
    clearScreen: [Function: clearScreen],
    hasErrorLogged: [Function: hasErrorLogged]
  },
  packageCache: Map(1) {
    'fnpd_/home/user/astro-starlight' => {
      dir: '/home/user/astro-starlight',
      data: {
        name: 'project',
        type: 'module',
        version: '0.0.1',
        scripts: {
          dev: 'astro dev',
          start: 'astro dev',
          build: 'astro build',
          preview: 'astro preview',
          astro: 'astro'
        },
        dependencies: {
          '@astrojs/starlight': '^0.35.2',
          astro: '^5.6.1',
          sharp: '^0.34.2'
        }
      },
      hasSideEffects: [Function: hasSideEffects],
      setResolvedCache: [Function: setResolvedCache],
      getResolvedCache: [Function: getResolvedCache]
    },
    set: [Function (anonymous)]
  },
  worker: { format: 'iife', plugins: '() => plugins', rollupOptions: {} },
  experimental: { importGlobRestoreExtension: false, hmrPartialAccept: false },
  future: undefined,
  dev: {
    warmup: [],
    sourcemap: { js: true },
    sourcemapIgnoreList: [Function: isInNodeModules$1],
    preTransformRequests: false,
    createEnvironment: [Function: defaultCreateDevEnvironment],
    recoverable: false,
    moduleRunnerTransform: false
  },
  webSocketToken: '9uxKcL2HUlXY',
  getSortedPlugins: [Function: getSortedPlugins],
  getSortedPluginHooks: [Function: getSortedPluginHooks],
  createResolver: [Function: createResolver],
  fsDenyGlob: [Function: arrayMatcher],
  safeModulePaths: Set(0) {},
  additionalAllowedHosts: []
}
14:27:16 [types] Generated 2ms
2025-09-10T14:27:16.328Z vite:load 31.30ms [fs] src/content.config.ts
2025-09-10T14:27:16.366Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:16.370Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:16.370Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:16.422Z vite:resolve 0.14ms astro:content ->  astro:content
2025-09-10T14:27:16.424Z vite:resolve 2.40ms @astrojs/starlight/loaders -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/loaders.ts
2025-09-10T14:27:16.424Z vite:resolve 2.47ms @astrojs/starlight/schema -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schema.ts
2025-09-10T14:27:16.426Z vite:import-analysis 9.30ms [3 imports rewritten] src/content.config.ts
2025-09-10T14:27:16.426Z vite:transform 95.94ms src/content.config.ts
2025-09-10T14:27:16.428Z vite:load 0.86ms [plugin]  astro:content
2025-09-10T14:27:16.443Z vite:resolve 10.57ms astro/content/runtime -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/runtime.js
2025-09-10T14:27:16.443Z vite:resolve 10.83ms astro/zod -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/zod.mjs
2025-09-10T14:27:16.448Z vite:import-analysis 16.30ms [2 imports rewritten]  astro:content
2025-09-10T14:27:16.448Z vite:transform 19.90ms  astro:content
2025-09-10T14:27:16.454Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:16.454Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:16.459Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:16.488Z vite:load 22.63ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/runtime.js
2025-09-10T14:27:16.545Z vite:resolve 0.48ms astro:asset-imports ->  astro:asset-imports
2025-09-10T14:27:16.546Z vite:resolve 0.70ms astro:content-module-imports ->  astro:content-module-imports
2025-09-10T14:27:16.561Z vite:resolve 15.89ms ../assets/utils/resolveImports.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/resolveImports.js
2025-09-10T14:27:16.561Z vite:resolve 16.15ms ../core/errors/index.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/index.js
2025-09-10T14:27:16.561Z vite:resolve 16.19ms ../core/path.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/path.js
2025-09-10T14:27:16.561Z vite:resolve 16.22ms ../runtime/server/index.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/index.js
2025-09-10T14:27:16.561Z vite:resolve 16.25ms ./config.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/config.js
2025-09-10T14:27:16.561Z vite:resolve 16.30ms ./consts.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/consts.js
2025-09-10T14:27:16.561Z vite:resolve 16.33ms ./data-store.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/data-store.js
2025-09-10T14:27:16.561Z vite:resolve 16.36ms ./loaders/errors.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/errors.js
2025-09-10T14:27:16.567Z vite:resolve 17.58ms astro:assets ->  astro:assets
2025-09-10T14:27:16.568Z vite:import-analysis 44.06ms [11 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/runtime.js
2025-09-10T14:27:16.568Z vite:transform 80.01ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/runtime.js
2025-09-10T14:27:16.584Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:16.587Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:16.587Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:16.674Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:16.674Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:16.674Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:16.679Z vite:load 12.59ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/resolveImports.js
2025-09-10T14:27:16.685Z vite:resolve 1.37ms ../../content/consts.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/consts.js
2025-09-10T14:27:16.685Z vite:resolve 1.56ms ../../runtime/server/shorthash.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/shorthash.js
2025-09-10T14:27:16.685Z vite:resolve 1.63ms ../consts.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/consts.js
2025-09-10T14:27:16.685Z vite:import-analysis 5.74ms [3 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/resolveImports.js
2025-09-10T14:27:16.685Z vite:transform 6.25ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/resolveImports.js
2025-09-10T14:27:16.700Z vite:load 6.59ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/consts.js
2025-09-10T14:27:16.703Z vite:import-analysis 0.10ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/consts.js
2025-09-10T14:27:16.704Z vite:transform 3.21ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/consts.js
2025-09-10T14:27:16.721Z vite:load 11.69ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/shorthash.js
2025-09-10T14:27:16.723Z vite:import-analysis 1.86ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/shorthash.js
2025-09-10T14:27:16.723Z vite:transform 2.39ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/shorthash.js
2025-09-10T14:27:16.732Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:16.732Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:16.732Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:16.749Z vite:load 18.80ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/consts.js
2025-09-10T14:27:16.750Z vite:import-analysis 0.05ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/consts.js
2025-09-10T14:27:16.750Z vite:transform 0.54ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/consts.js
2025-09-10T14:27:16.759Z vite:load 3.14ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/index.js
2025-09-10T14:27:16.764Z vite:resolve 1.76ms ./errors.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/errors.js
2025-09-10T14:27:16.764Z vite:resolve 1.95ms ./errors-data.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/errors-data.js
2025-09-10T14:27:16.764Z vite:resolve 1.99ms ./utils.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/utils.js
2025-09-10T14:27:16.764Z vite:resolve 2.01ms ./zod-error-map.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/zod-error-map.js
2025-09-10T14:27:16.766Z vite:import-analysis 6.67ms [4 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/index.js
2025-09-10T14:27:16.766Z vite:transform 7.20ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/index.js
2025-09-10T14:27:16.778Z vite:load 5.91ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/errors.js
2025-09-10T14:27:16.782Z vite:resolve 2.24ms ./printer.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/printer.js
2025-09-10T14:27:16.784Z vite:import-analysis 2.87ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/errors.js
2025-09-10T14:27:16.784Z vite:transform 5.84ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/errors.js
2025-09-10T14:27:16.795Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:16.795Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:16.795Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:16.800Z vite:load 8.86ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/printer.js
2025-09-10T14:27:16.808Z vite:import-analysis 2.82ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/printer.js
2025-09-10T14:27:16.808Z vite:transform 3.51ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/printer.js
2025-09-10T14:27:16.820Z vite:load 5.54ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/utils.js
2025-09-10T14:27:16.823Z vite:import-analysis 0.17ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/utils.js
2025-09-10T14:27:16.823Z vite:transform 3.45ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/utils.js
2025-09-10T14:27:16.849Z vite:load 9.04ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/errors-data.js
2025-09-10T14:27:16.879Z vite:import-analysis 0.50ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/errors-data.js
2025-09-10T14:27:16.879Z vite:transform 29.73ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/errors-data.js
2025-09-10T14:27:16.925Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:16.925Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:16.925Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:16.930Z vite:load 9.30ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/zod-error-map.js
2025-09-10T14:27:16.931Z vite:import-analysis 0.08ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/zod-error-map.js
2025-09-10T14:27:16.931Z vite:transform 0.54ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/zod-error-map.js
2025-09-10T14:27:16.952Z vite:load 5.79ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/path.js
2025-09-10T14:27:16.952Z vite:import-analysis 0.19ms [0 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/path.js
2025-09-10T14:27:16.952Z vite:transform 0.66ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/path.js
2025-09-10T14:27:16.967Z vite:load 9.61ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/index.js
2025-09-10T14:27:16.972Z vite:resolve 3.73ms ./astro-component.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-component.js
2025-09-10T14:27:16.972Z vite:resolve 3.85ms ./astro-global.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-global.js
2025-09-10T14:27:16.973Z vite:resolve 4.39ms ./endpoint.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/endpoint.js
2025-09-10T14:27:16.973Z vite:resolve 4.48ms ./escape.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/escape.js
2025-09-10T14:27:16.973Z vite:resolve 4.51ms ./jsx.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/jsx.js
2025-09-10T14:27:16.973Z vite:resolve 4.54ms ./render/index.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/index.js
2025-09-10T14:27:16.973Z vite:resolve 4.56ms ./transition.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/transition.js
2025-09-10T14:27:16.975Z vite:import-analysis 7.42ms [7 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/index.js
2025-09-10T14:27:16.975Z vite:transform 8.28ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/index.js
2025-09-10T14:27:17.042Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:17.043Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.043Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.049Z vite:load 14.77ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-component.js
2025-09-10T14:27:17.050Z vite:resolve 0.23ms ../../core/errors/index.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/index.js
2025-09-10T14:27:17.053Z vite:import-analysis 0.90ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-component.js
2025-09-10T14:27:17.053Z vite:transform 3.74ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-component.js
2025-09-10T14:27:17.087Z vite:load 20.33ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-global.js
2025-09-10T14:27:17.094Z vite:resolve 4.23ms ../../core/constants.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/constants.js
2025-09-10T14:27:17.096Z vite:import-analysis 6.24ms [2 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-global.js
2025-09-10T14:27:17.096Z vite:transform 9.41ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-global.js
2025-09-10T14:27:17.107Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:17.107Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.107Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.115Z vite:load 13.25ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/constants.js
2025-09-10T14:27:17.118Z vite:import-analysis 0.07ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/constants.js
2025-09-10T14:27:17.118Z vite:transform 0.72ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/constants.js
2025-09-10T14:27:17.128Z vite:load 4.67ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/endpoint.js
2025-09-10T14:27:17.132Z vite:resolve 0.32ms ../../core/errors/errors.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/errors.js
2025-09-10T14:27:17.132Z vite:resolve 0.53ms ../../core/errors/errors-data.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/errors-data.js
2025-09-10T14:27:17.132Z vite:import-analysis 4.26ms [3 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/endpoint.js
2025-09-10T14:27:17.132Z vite:transform 4.66ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/endpoint.js
2025-09-10T14:27:17.152Z vite:load 4.38ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/escape.js
2025-09-10T14:27:17.155Z vite:resolve 0.22ms ./util.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/util.js
2025-09-10T14:27:17.158Z vite:import-analysis 2.92ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/escape.js
2025-09-10T14:27:17.158Z vite:transform 5.49ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/escape.js
2025-09-10T14:27:17.167Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:17.167Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.167Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.171Z vite:load 8.03ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/util.js
2025-09-10T14:27:17.173Z vite:import-analysis 0.05ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/util.js
2025-09-10T14:27:17.174Z vite:transform 2.32ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/util.js
2025-09-10T14:27:17.184Z vite:load 5.38ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/jsx.js
2025-09-10T14:27:17.186Z vite:resolve 0.37ms ../../jsx-runtime/index.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/jsx-runtime/index.js
2025-09-10T14:27:17.186Z vite:resolve 0.46ms ./index.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/index.js
2025-09-10T14:27:17.186Z vite:resolve 0.54ms ./render/astro/factory.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/factory.js
2025-09-10T14:27:17.187Z vite:resolve 0.57ms ./render/component.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/component.js
2025-09-10T14:27:17.189Z vite:import-analysis 3.25ms [4 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/jsx.js
2025-09-10T14:27:17.189Z vite:transform 4.55ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/jsx.js
2025-09-10T14:27:17.207Z vite:load 5.11ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/jsx-runtime/index.js
2025-09-10T14:27:17.211Z vite:import-analysis 1.75ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/jsx-runtime/index.js
2025-09-10T14:27:17.211Z vite:transform 2.31ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/jsx-runtime/index.js
2025-09-10T14:27:17.227Z vite:load 8.96ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/factory.js
2025-09-10T14:27:17.228Z vite:import-analysis 0.05ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/factory.js
2025-09-10T14:27:17.232Z vite:transform 4.07ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/factory.js
2025-09-10T14:27:17.246Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:17.246Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.246Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.253Z vite:load 10.68ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/component.js
2025-09-10T14:27:17.264Z vite:resolve 1.49ms ../../../core/errors/index.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/index.js
2025-09-10T14:27:17.267Z vite:resolve 4.24ms ../escape.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/escape.js
2025-09-10T14:27:17.267Z vite:resolve 4.35ms ../hydration.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/hydration.js
2025-09-10T14:27:17.267Z vite:resolve 4.39ms ../serialize.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/serialize.js
2025-09-10T14:27:17.267Z vite:resolve 4.42ms ../shorthash.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/shorthash.js
2025-09-10T14:27:17.267Z vite:resolve 4.45ms ../util.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/util.js
2025-09-10T14:27:17.267Z vite:resolve 4.47ms ./astro/factory.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/factory.js
2025-09-10T14:27:17.267Z vite:resolve 4.49ms ./astro/index.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/index.js
2025-09-10T14:27:17.269Z vite:resolve 6.65ms ./astro/instance.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/instance.js
2025-09-10T14:27:17.270Z vite:resolve 6.81ms ./astro/render.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/render.js
2025-09-10T14:27:17.270Z vite:resolve 6.85ms ./common.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/common.js
2025-09-10T14:27:17.270Z vite:resolve 6.88ms ./dom.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/dom.js
2025-09-10T14:27:17.270Z vite:resolve 7.49ms ./head.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/head.js
2025-09-10T14:27:17.270Z vite:resolve 7.57ms ./instruction.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/instruction.js
2025-09-10T14:27:17.271Z vite:resolve 8.25ms ./server-islands.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/server-islands.js
2025-09-10T14:27:17.271Z vite:resolve 8.36ms ./slot.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/slot.js
2025-09-10T14:27:17.271Z vite:resolve 8.43ms ./util.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/util.js
2025-09-10T14:27:17.276Z vite:import-analysis 22.03ms [17 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/component.js
2025-09-10T14:27:17.276Z vite:transform 22.66ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/component.js
2025-09-10T14:27:17.319Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:17.319Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.319Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.327Z vite:load 13.78ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/hydration.js
2025-09-10T14:27:17.328Z vite:resolve 0.31ms ./serialize.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/serialize.js
2025-09-10T14:27:17.328Z vite:import-analysis 1.02ms [3 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/hydration.js
2025-09-10T14:27:17.330Z vite:transform 2.88ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/hydration.js
2025-09-10T14:27:17.352Z vite:load 5.02ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/serialize.js
2025-09-10T14:27:17.353Z vite:import-analysis 0.09ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/serialize.js
2025-09-10T14:27:17.353Z vite:transform 0.56ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/serialize.js
2025-09-10T14:27:17.367Z vite:load 4.56ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/index.js
2025-09-10T14:27:17.371Z vite:resolve 0.43ms ./factory.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/factory.js
2025-09-10T14:27:17.371Z vite:resolve 0.56ms ./head-and-content.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/head-and-content.js
2025-09-10T14:27:17.371Z vite:resolve 0.58ms ./instance.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/instance.js
2025-09-10T14:27:17.371Z vite:resolve 0.60ms ./render.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/render.js
2025-09-10T14:27:17.371Z vite:resolve 0.63ms ./render-template.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/render-template.js
2025-09-10T14:27:17.374Z vite:import-analysis 4.73ms [5 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/index.js
2025-09-10T14:27:17.375Z vite:transform 5.54ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/index.js
2025-09-10T14:27:17.385Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:17.385Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.385Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.390Z vite:load 8.60ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/head-and-content.js
2025-09-10T14:27:17.391Z vite:import-analysis 0.07ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/head-and-content.js
2025-09-10T14:27:17.393Z vite:transform 2.14ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/head-and-content.js
2025-09-10T14:27:17.407Z vite:load 8.18ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/instance.js
2025-09-10T14:27:17.408Z vite:resolve 0.43ms ../../util.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/util.js
2025-09-10T14:27:17.408Z vite:resolve 0.55ms ../any.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/any.js
2025-09-10T14:27:17.411Z vite:import-analysis 4.09ms [4 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/instance.js
2025-09-10T14:27:17.411Z vite:transform 4.56ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/instance.js
2025-09-10T14:27:17.423Z vite:load 4.23ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/any.js
2025-09-10T14:27:17.438Z vite:import-analysis 12.58ms [6 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/any.js
2025-09-10T14:27:17.438Z vite:transform 15.04ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/any.js
2025-09-10T14:27:17.453Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:17.454Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.454Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.458Z vite:load 8.68ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/common.js
2025-09-10T14:27:17.461Z vite:resolve 1.59ms ../scripts.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/scripts.js
2025-09-10T14:27:17.461Z vite:import-analysis 2.45ms [6 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/common.js
2025-09-10T14:27:17.461Z vite:transform 2.93ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/common.js
2025-09-10T14:27:17.476Z vite:load 6.47ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/scripts.js
2025-09-10T14:27:17.477Z vite:resolve 0.28ms ./astro-island.prebuilt.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-island.prebuilt.js
2025-09-10T14:27:17.477Z vite:resolve 0.37ms ./astro-island.prebuilt-dev.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-island.prebuilt-dev.js
2025-09-10T14:27:17.477Z vite:resolve 0.40ms ./astro-island-styles.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-island-styles.js
2025-09-10T14:27:17.479Z vite:import-analysis 2.13ms [3 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/scripts.js
2025-09-10T14:27:17.479Z vite:transform 2.57ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/scripts.js
2025-09-10T14:27:17.492Z vite:load 9.35ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-island.prebuilt.js
2025-09-10T14:27:17.495Z vite:import-analysis 0.11ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-island.prebuilt.js
2025-09-10T14:27:17.495Z vite:transform 2.51ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-island.prebuilt.js
2025-09-10T14:27:17.510Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:17.511Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.511Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.521Z vite:load 16.46ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-island.prebuilt-dev.js
2025-09-10T14:27:17.523Z vite:import-analysis 0.06ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-island.prebuilt-dev.js
2025-09-10T14:27:17.523Z vite:transform 1.57ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-island.prebuilt-dev.js
2025-09-10T14:27:17.544Z vite:load 14.63ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-island-styles.js
2025-09-10T14:27:17.545Z vite:import-analysis 0.04ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-island-styles.js
2025-09-10T14:27:17.545Z vite:transform 0.98ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/astro-island-styles.js
2025-09-10T14:27:17.556Z vite:load 5.64ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/head.js
2025-09-10T14:27:17.557Z vite:resolve 0.34ms ./csp.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/csp.js
2025-09-10T14:27:17.560Z vite:import-analysis 3.30ms [4 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/head.js
2025-09-10T14:27:17.560Z vite:transform 3.78ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/head.js
2025-09-10T14:27:17.567Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:17.567Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.567Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.574Z vite:load 8.72ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/csp.js
2025-09-10T14:27:17.577Z vite:import-analysis 0.06ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/csp.js
2025-09-10T14:27:17.577Z vite:transform 2.23ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/csp.js
2025-09-10T14:27:17.590Z vite:load 4.63ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/instruction.js
2025-09-10T14:27:17.590Z vite:import-analysis 0.05ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/instruction.js
2025-09-10T14:27:17.590Z vite:transform 0.48ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/instruction.js
2025-09-10T14:27:17.612Z vite:load 11.17ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/util.js
2025-09-10T14:27:17.617Z vite:import-analysis 4.45ms [2 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/util.js
2025-09-10T14:27:17.617Z vite:transform 5.02ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/util.js
2025-09-10T14:27:17.645Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:17.645Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.645Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.648Z vite:load 6.84ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/server-islands.js
2025-09-10T14:27:17.652Z vite:resolve 0.78ms ../../../core/encryption.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/encryption.js
2025-09-10T14:27:17.652Z vite:resolve 0.87ms ./any.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/any.js
2025-09-10T14:27:17.652Z vite:resolve 0.93ms ./astro/head-and-content.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/head-and-content.js
2025-09-10T14:27:17.657Z vite:import-analysis 8.31ms [6 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/server-islands.js
2025-09-10T14:27:17.657Z vite:transform 8.77ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/server-islands.js
2025-09-10T14:27:17.671Z vite:load 5.56ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/encryption.js
2025-09-10T14:27:17.678Z vite:resolve 0.17ms ./csp/config.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/csp/config.js
2025-09-10T14:27:17.678Z vite:import-analysis 7.11ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/encryption.js
2025-09-10T14:27:17.678Z vite:transform 7.54ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/encryption.js
2025-09-10T14:27:17.700Z vite:load 6.28ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/csp/config.js
2025-09-10T14:27:17.701Z vite:import-analysis 0.26ms [0 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/csp/config.js
2025-09-10T14:27:17.701Z vite:transform 0.71ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/csp/config.js
2025-09-10T14:27:17.710Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:17.711Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.711Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.715Z vite:load 6.25ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/slot.js
2025-09-10T14:27:17.719Z vite:resolve 0.43ms ./astro/render-template.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/render-template.js
2025-09-10T14:27:17.719Z vite:import-analysis 1.17ms [4 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/slot.js
2025-09-10T14:27:17.719Z vite:transform 1.63ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/slot.js
2025-09-10T14:27:17.744Z vite:load 14.30ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/render-template.js
2025-09-10T14:27:17.750Z vite:resolve 0.38ms ../../escape.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/escape.js
2025-09-10T14:27:17.750Z vite:resolve 0.52ms ../util.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/util.js
2025-09-10T14:27:17.755Z vite:import-analysis 6.63ms [4 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/render-template.js
2025-09-10T14:27:17.755Z vite:transform 11.09ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/render-template.js
2025-09-10T14:27:17.780Z vite:load 12.29ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/render.js
2025-09-10T14:27:17.781Z vite:resolve 0.50ms ../../../../core/errors/index.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/index.js
2025-09-10T14:27:17.781Z vite:resolve 0.58ms ../common.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/common.js
2025-09-10T14:27:17.786Z vite:import-analysis 5.55ms [6 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/render.js
2025-09-10T14:27:17.786Z vite:transform 6.02ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/astro/render.js
2025-09-10T14:27:17.809Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:17.809Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.809Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.816Z vite:load 11.57ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/dom.js
2025-09-10T14:27:17.817Z vite:import-analysis 0.68ms [3 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/dom.js
2025-09-10T14:27:17.817Z vite:transform 1.16ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/dom.js
2025-09-10T14:27:17.831Z vite:load 6.87ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/index.js
2025-09-10T14:27:17.841Z vite:resolve 6.34ms ./component.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/component.js
2025-09-10T14:27:17.841Z vite:resolve 6.54ms ./page.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/page.js
2025-09-10T14:27:17.841Z vite:resolve 6.59ms ./script.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/script.js
2025-09-10T14:27:17.841Z vite:resolve 6.63ms ./tags.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/tags.js
2025-09-10T14:27:17.844Z vite:import-analysis 9.89ms [10 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/index.js
2025-09-10T14:27:17.844Z vite:transform 12.52ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/index.js
2025-09-10T14:27:17.856Z vite:load 5.80ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/page.js
2025-09-10T14:27:17.861Z vite:import-analysis 1.67ms [6 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/page.js
2025-09-10T14:27:17.863Z vite:transform 7.08ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/page.js
2025-09-10T14:27:17.876Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:17.876Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.876Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.880Z vite:load 7.39ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/script.js
2025-09-10T14:27:17.883Z vite:import-analysis 2.40ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/script.js
2025-09-10T14:27:17.883Z vite:transform 2.89ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/script.js
2025-09-10T14:27:17.893Z vite:load 5.05ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/tags.js
2025-09-10T14:27:17.896Z vite:import-analysis 2.71ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/tags.js
2025-09-10T14:27:17.896Z vite:transform 3.26ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/render/tags.js
2025-09-10T14:27:17.918Z vite:load 16.24ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/transition.js
2025-09-10T14:27:17.927Z vite:resolve 2.49ms ../../transitions/index.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/transitions/index.js
2025-09-10T14:27:17.927Z vite:import-analysis 3.54ms [2 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/transition.js
2025-09-10T14:27:17.927Z vite:transform 9.19ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/transition.js
2025-09-10T14:27:17.965Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:17.965Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.965Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:17.974Z vite:load 16.56ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/transitions/index.js
2025-09-10T14:27:17.975Z vite:resolve 0.16ms ../runtime/server/transition.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/runtime/server/transition.js
2025-09-10T14:27:17.979Z vite:import-analysis 4.42ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/transitions/index.js
2025-09-10T14:27:17.980Z vite:transform 5.03ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/transitions/index.js
2025-09-10T14:27:18.013Z vite:load 14.58ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/config.js
2025-09-10T14:27:18.014Z vite:import-analysis 0.93ms [2 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/config.js
2025-09-10T14:27:18.017Z vite:transform 4.41ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/config.js
2025-09-10T14:27:18.030Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:18.031Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.031Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.044Z vite:load 16.54ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/data-store.js
2025-09-10T14:27:18.060Z vite:resolve 0.04ms astro:data-layer-content ->  astro:data-layer-content
2025-09-10T14:27:18.062Z vite:import-analysis 15.62ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/data-store.js
2025-09-10T14:27:18.062Z vite:transform 16.20ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/data-store.js
2025-09-10T14:27:18.077Z vite:load 8.19ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/errors.js
2025-09-10T14:27:18.077Z vite:import-analysis 0.07ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/errors.js
2025-09-10T14:27:18.077Z vite:transform 0.59ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/errors.js
2025-09-10T14:27:18.085Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:18.087Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.087Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.089Z vite:load 4.86ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/zod.mjs
2025-09-10T14:27:18.092Z vite:import-analysis 2.54ms [0 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/zod.mjs
2025-09-10T14:27:18.092Z vite:transform 2.89ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/zod.mjs
2025-09-10T14:27:18.100Z vite:load 3.47ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/loaders.ts
2025-09-10T14:27:18.110Z vite:resolve 0.35ms astro/loaders -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/index.js
2025-09-10T14:27:18.110Z vite:resolve 0.48ms ./utils/collection -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/collection.ts
2025-09-10T14:27:18.110Z vite:import-analysis 1.24ms [2 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/loaders.ts
2025-09-10T14:27:18.110Z vite:transform 9.80ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/loaders.ts
2025-09-10T14:27:18.129Z vite:load 6.25ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/index.js
2025-09-10T14:27:18.130Z vite:resolve 0.37ms ./file.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/file.js
2025-09-10T14:27:18.130Z vite:resolve 0.48ms ./glob.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/glob.js
2025-09-10T14:27:18.130Z vite:resolve 0.54ms ./types.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/types.js
2025-09-10T14:27:18.130Z vite:import-analysis 1.23ms [3 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/index.js
2025-09-10T14:27:18.130Z vite:transform 1.60ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/index.js
2025-09-10T14:27:18.146Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:18.146Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.146Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.149Z vite:load 9.42ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/file.js
2025-09-10T14:27:18.155Z vite:resolve 0.49ms ../utils.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/utils.js
2025-09-10T14:27:18.158Z vite:import-analysis 8.30ms [3 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/file.js
2025-09-10T14:27:18.158Z vite:transform 8.90ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/file.js
2025-09-10T14:27:18.176Z vite:load 3.88ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/utils.js
2025-09-10T14:27:18.187Z vite:resolve 0.58ms ../core/errors/utils.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/errors/utils.js
2025-09-10T14:27:18.187Z vite:resolve 2.83ms ../core/viteUtils.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/viteUtils.js
2025-09-10T14:27:18.187Z vite:resolve 2.86ms ./loaders/glob.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/glob.js
2025-09-10T14:27:18.187Z vite:resolve 2.88ms ./runtime-assets.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/runtime-assets.js
2025-09-10T14:27:18.189Z vite:import-analysis 9.67ms [7 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/utils.js
2025-09-10T14:27:18.189Z vite:transform 10.50ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/utils.js
2025-09-10T14:27:18.262Z vite:load 15.71ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/viteUtils.js
2025-09-10T14:27:18.263Z vite:resolve 0.25ms ./util.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/util.js
2025-09-10T14:27:18.263Z vite:import-analysis 0.84ms [2 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/viteUtils.js
2025-09-10T14:27:18.263Z vite:transform 1.33ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/viteUtils.js
2025-09-10T14:27:18.279Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:18.281Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.281Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.290Z vite:load 16.29ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/util.js
2025-09-10T14:27:18.300Z vite:resolve 1.43ms ../vite-plugin-utils/index.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/vite-plugin-utils/index.js
2025-09-10T14:27:18.300Z vite:resolve 1.61ms ./constants.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/constants.js
2025-09-10T14:27:18.300Z vite:resolve 1.63ms ./path.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/path.js
2025-09-10T14:27:18.300Z vite:import-analysis 2.48ms [3 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/util.js
2025-09-10T14:27:18.300Z vite:transform 6.33ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/util.js
2025-09-10T14:27:18.330Z vite:load 14.50ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/vite-plugin-utils/index.js
2025-09-10T14:27:18.341Z vite:resolve 0.34ms ../core/util.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/util.js
2025-09-10T14:27:18.342Z vite:import-analysis 11.64ms [2 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/vite-plugin-utils/index.js
2025-09-10T14:27:18.342Z vite:transform 12.17ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/vite-plugin-utils/index.js
2025-09-10T14:27:18.366Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:18.366Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.366Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.371Z vite:load 8.97ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/glob.js
2025-09-10T14:27:18.376Z vite:import-analysis 4.60ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/glob.js
2025-09-10T14:27:18.379Z vite:transform 7.21ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/glob.js
2025-09-10T14:27:18.413Z vite:load 2.08ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/runtime-assets.js
2025-09-10T14:27:18.415Z vite:resolve 0.20ms ../assets/utils/node/emitAsset.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/node/emitAsset.js
2025-09-10T14:27:18.415Z vite:import-analysis 2.00ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/runtime-assets.js
2025-09-10T14:27:18.415Z vite:transform 2.39ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/runtime-assets.js
2025-09-10T14:27:18.421Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:18.422Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.422Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.428Z vite:load 9.74ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/node/emitAsset.js
2025-09-10T14:27:18.430Z vite:resolve 0.34ms ../../../core/path.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/core/path.js
2025-09-10T14:27:18.431Z vite:resolve 0.46ms ../metadata.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/metadata.js
2025-09-10T14:27:18.431Z vite:import-analysis 1.30ms [3 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/node/emitAsset.js
2025-09-10T14:27:18.431Z vite:transform 2.79ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/node/emitAsset.js
2025-09-10T14:27:18.449Z vite:load 10.44ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/metadata.js
2025-09-10T14:27:18.452Z vite:resolve 0.30ms ../utils/vendor/image-size/lookup.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/lookup.js
2025-09-10T14:27:18.452Z vite:import-analysis 3.06ms [2 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/metadata.js
2025-09-10T14:27:18.452Z vite:transform 3.49ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/metadata.js
2025-09-10T14:27:18.461Z vite:load 4.68ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/lookup.js
2025-09-10T14:27:18.462Z vite:resolve 0.27ms ./types/index.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/index.js
2025-09-10T14:27:18.462Z vite:resolve 0.36ms ./detector.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/detector.js
2025-09-10T14:27:18.462Z vite:import-analysis 0.88ms [2 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/lookup.js
2025-09-10T14:27:18.464Z vite:transform 1.40ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/lookup.js
2025-09-10T14:27:18.477Z vite:load 10.54ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/index.js
2025-09-10T14:27:18.485Z vite:resolve 6.72ms ./bmp.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/bmp.js
2025-09-10T14:27:18.485Z vite:resolve 6.89ms ./cur.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/cur.js
2025-09-10T14:27:18.485Z vite:resolve 6.94ms ./dds.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/dds.js
2025-09-10T14:27:18.485Z vite:resolve 6.98ms ./gif.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/gif.js
2025-09-10T14:27:18.485Z vite:resolve 7.01ms ./heif.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/heif.js
2025-09-10T14:27:18.485Z vite:resolve 7.03ms ./icns.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/icns.js
2025-09-10T14:27:18.485Z vite:resolve 7.06ms ./ico.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/ico.js
2025-09-10T14:27:18.494Z vite:resolve 15.39ms ./j2c.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/j2c.js
2025-09-10T14:27:18.494Z vite:resolve 15.61ms ./jp2.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/jp2.js
2025-09-10T14:27:18.494Z vite:resolve 15.67ms ./jpg.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/jpg.js
2025-09-10T14:27:18.494Z vite:resolve 15.70ms ./ktx.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/ktx.js
2025-09-10T14:27:18.494Z vite:resolve 15.73ms ./png.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/png.js
2025-09-10T14:27:18.494Z vite:resolve 15.79ms ./pnm.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/pnm.js
2025-09-10T14:27:18.494Z vite:resolve 15.82ms ./psd.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/psd.js
2025-09-10T14:27:18.494Z vite:resolve 15.85ms ./svg.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/svg.js
2025-09-10T14:27:18.494Z vite:resolve 15.88ms ./tga.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/tga.js
2025-09-10T14:27:18.494Z vite:resolve 15.90ms ./tiff.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/tiff.js
2025-09-10T14:27:18.494Z vite:resolve 15.93ms ./webp.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/webp.js
2025-09-10T14:27:18.495Z vite:import-analysis 17.88ms [18 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/index.js
2025-09-10T14:27:18.495Z vite:transform 18.44ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/index.js
2025-09-10T14:27:18.514Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:18.515Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.515Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.521Z vite:load 12.23ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/bmp.js
2025-09-10T14:27:18.526Z vite:resolve 4.30ms ./utils.js -> /home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/utils.js
2025-09-10T14:27:18.526Z vite:import-analysis 4.88ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/bmp.js
2025-09-10T14:27:18.526Z vite:transform 5.30ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/bmp.js
2025-09-10T14:27:18.540Z vite:load 7.54ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/utils.js
2025-09-10T14:27:18.541Z vite:import-analysis 0.07ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/utils.js
2025-09-10T14:27:18.541Z vite:transform 0.50ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/utils.js
2025-09-10T14:27:18.560Z vite:load 6.00ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/cur.js
2025-09-10T14:27:18.561Z vite:import-analysis 0.74ms [2 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/cur.js
2025-09-10T14:27:18.566Z vite:transform 5.40ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/cur.js
2025-09-10T14:27:18.571Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:18.579Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.579Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.582Z vite:load 11.98ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/ico.js
2025-09-10T14:27:18.583Z vite:import-analysis 0.46ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/ico.js
2025-09-10T14:27:18.583Z vite:transform 0.91ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/ico.js
2025-09-10T14:27:18.595Z vite:load 8.67ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/dds.js
2025-09-10T14:27:18.600Z vite:import-analysis 5.12ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/dds.js
2025-09-10T14:27:18.601Z vite:transform 6.02ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/dds.js
2025-09-10T14:27:18.609Z vite:load 3.32ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/gif.js
2025-09-10T14:27:18.610Z vite:import-analysis 0.51ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/gif.js
2025-09-10T14:27:18.613Z vite:transform 1.92ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/gif.js
2025-09-10T14:27:18.621Z vite:load 5.65ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/heif.js
2025-09-10T14:27:18.622Z vite:import-analysis 0.49ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/heif.js
2025-09-10T14:27:18.623Z vite:transform 1.52ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/heif.js
2025-09-10T14:27:18.630Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:18.631Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.631Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.641Z vite:load 15.08ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/icns.js
2025-09-10T14:27:18.644Z vite:import-analysis 1.57ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/icns.js
2025-09-10T14:27:18.644Z vite:transform 2.28ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/icns.js
2025-09-10T14:27:18.651Z vite:load 2.09ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/j2c.js
2025-09-10T14:27:18.655Z vite:import-analysis 2.54ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/j2c.js
2025-09-10T14:27:18.655Z vite:transform 3.02ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/j2c.js
2025-09-10T14:27:18.661Z vite:load 4.68ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/jp2.js
2025-09-10T14:27:18.662Z vite:import-analysis 0.48ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/jp2.js
2025-09-10T14:27:18.664Z vite:transform 2.27ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/jp2.js
2025-09-10T14:27:18.676Z vite:load 2.72ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/jpg.js
2025-09-10T14:27:18.677Z vite:import-analysis 1.03ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/jpg.js
2025-09-10T14:27:18.678Z vite:transform 2.22ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/jpg.js
2025-09-10T14:27:18.687Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:18.687Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.687Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.689Z vite:load 5.04ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/ktx.js
2025-09-10T14:27:18.693Z vite:import-analysis 2.50ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/ktx.js
2025-09-10T14:27:18.693Z vite:transform 3.02ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/ktx.js
2025-09-10T14:27:18.704Z vite:load 5.30ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/png.js
2025-09-10T14:27:18.706Z vite:import-analysis 2.36ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/png.js
2025-09-10T14:27:18.707Z vite:transform 3.65ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/png.js
2025-09-10T14:27:18.717Z vite:load 6.48ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/pnm.js
2025-09-10T14:27:18.718Z vite:import-analysis 0.57ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/pnm.js
2025-09-10T14:27:18.720Z vite:transform 2.26ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/pnm.js
2025-09-10T14:27:18.733Z vite:load 9.57ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/psd.js
2025-09-10T14:27:18.734Z vite:import-analysis 0.53ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/psd.js
2025-09-10T14:27:18.734Z vite:transform 1.11ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/psd.js
2025-09-10T14:27:18.751Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:18.755Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.756Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.766Z vite:load 17.79ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/svg.js
2025-09-10T14:27:18.770Z vite:import-analysis 0.64ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/svg.js
2025-09-10T14:27:18.778Z vite:transform 9.20ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/svg.js
2025-09-10T14:27:18.803Z vite:load 11.41ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/tga.js
2025-09-10T14:27:18.804Z vite:import-analysis 1.32ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/tga.js
2025-09-10T14:27:18.805Z vite:transform 1.86ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/tga.js
2025-09-10T14:27:18.821Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:18.824Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.827Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.840Z vite:load 25.56ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/tiff.js
2025-09-10T14:27:18.846Z vite:import-analysis 5.50ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/tiff.js
2025-09-10T14:27:18.846Z vite:transform 6.14ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/tiff.js
2025-09-10T14:27:18.868Z vite:load 7.96ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/webp.js
2025-09-10T14:27:18.876Z vite:import-analysis 3.95ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/webp.js
2025-09-10T14:27:18.879Z vite:transform 6.98ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/types/webp.js
2025-09-10T14:27:18.906Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:18.909Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.912Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:18.924Z vite:load 28.95ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/detector.js
2025-09-10T14:27:18.925Z vite:import-analysis 0.66ms [1 imports rewritten] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/detector.js
2025-09-10T14:27:18.925Z vite:transform 1.16ms /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/assets/utils/vendor/image-size/detector.js
2025-09-10T14:27:18.995Z vite:load 52.50ms [fs] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/types.js
2025-09-10T14:27:18.999Z vite:import-analysis 0.04ms [no imports] node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/types.js
2025-09-10T14:27:19.002Z vite:transform 3.24ms [skipped] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/loaders/types.js
2025-09-10T14:27:19.013Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:19.017Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.017Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.026Z vite:load 23.47ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/collection.ts
2025-09-10T14:27:19.056Z vite:import-analysis 0.05ms [no imports] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/collection.ts
2025-09-10T14:27:19.057Z vite:transform 26.17ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/collection.ts
2025-09-10T14:27:19.068Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:19.069Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.073Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.076Z vite:load 11.96ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schema.ts
2025-09-10T14:27:19.092Z vite:resolve 4.67ms ./schemas/head -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/head.ts
2025-09-10T14:27:19.092Z vite:resolve 4.83ms ./schemas/prevNextLink -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/prevNextLink.ts
2025-09-10T14:27:19.092Z vite:resolve 4.86ms ./schemas/tableOfContents -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/tableOfContents.ts
2025-09-10T14:27:19.092Z vite:resolve 4.88ms ./schemas/badge -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/badge.ts
2025-09-10T14:27:19.092Z vite:resolve 4.91ms ./schemas/hero -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/hero.ts
2025-09-10T14:27:19.092Z vite:resolve 4.95ms ./schemas/sidebar -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/sidebar.ts
2025-09-10T14:27:19.092Z vite:resolve 4.98ms ./schemas/i18n -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/i18n.ts
2025-09-10T14:27:19.093Z vite:import-analysis 5.98ms [8 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schema.ts
2025-09-10T14:27:19.093Z vite:transform 16.83ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schema.ts
2025-09-10T14:27:19.110Z vite:load 5.84ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/head.ts
2025-09-10T14:27:19.116Z vite:import-analysis 0.53ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/head.ts
2025-09-10T14:27:19.117Z vite:transform 5.47ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/head.ts
2025-09-10T14:27:19.122Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:19.123Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.124Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.138Z vite:load 12.53ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/prevNextLink.ts
2025-09-10T14:27:19.145Z vite:import-analysis 0.51ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/prevNextLink.ts
2025-09-10T14:27:19.149Z vite:transform 10.45ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/prevNextLink.ts
2025-09-10T14:27:19.160Z vite:load 5.06ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/tableOfContents.ts
2025-09-10T14:27:19.173Z vite:import-analysis 0.45ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/tableOfContents.ts
2025-09-10T14:27:19.175Z vite:transform 14.66ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/tableOfContents.ts
2025-09-10T14:27:19.187Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:19.188Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.188Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.196Z vite:load 12.34ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/badge.ts
2025-09-10T14:27:19.206Z vite:import-analysis 0.46ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/badge.ts
2025-09-10T14:27:19.206Z vite:transform 9.71ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/badge.ts
2025-09-10T14:27:19.222Z vite:load 6.06ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/hero.ts
2025-09-10T14:27:19.231Z vite:resolve 1.06ms ./icon -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/icon.ts
2025-09-10T14:27:19.235Z vite:import-analysis 4.77ms [2 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/hero.ts
2025-09-10T14:27:19.235Z vite:transform 12.69ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/hero.ts
2025-09-10T14:27:19.253Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:19.253Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.253Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.258Z vite:load 13.78ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/icon.ts
2025-09-10T14:27:19.272Z vite:resolve 0.27ms ../components/Icons -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/components/Icons.ts
2025-09-10T14:27:19.275Z vite:import-analysis 2.72ms [2 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/icon.ts
2025-09-10T14:27:19.275Z vite:transform 17.05ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/icon.ts
2025-09-10T14:27:19.285Z vite:load 7.67ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/components/Icons.ts
2025-09-10T14:27:19.298Z vite:resolve 0.23ms ../user-components/file-tree-icons -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/user-components/file-tree-icons.ts
2025-09-10T14:27:19.302Z vite:import-analysis 4.52ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/components/Icons.ts
2025-09-10T14:27:19.302Z vite:transform 17.00ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/components/Icons.ts
2025-09-10T14:27:19.334Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:19.341Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.342Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.348Z vite:load 14.28ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/user-components/file-tree-icons.ts
2025-09-10T14:27:19.419Z vite:import-analysis 2.36ms [no imports] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/user-components/file-tree-icons.ts
2025-09-10T14:27:19.425Z vite:transform 73.50ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/user-components/file-tree-icons.ts
2025-09-10T14:27:19.458Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:19.458Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.458Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.739Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:19.739Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.739Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.747Z vite:load 50.71ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/sidebar.ts
2025-09-10T14:27:19.779Z vite:resolve 4.62ms ./badge -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/badge.ts
2025-09-10T14:27:19.779Z vite:resolve 4.80ms ../utils/path -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/path.ts
2025-09-10T14:27:19.779Z vite:import-analysis 5.85ms [3 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/sidebar.ts
2025-09-10T14:27:19.779Z vite:transform 32.07ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/sidebar.ts
2025-09-10T14:27:19.789Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:19.789Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.789Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.819Z vite:hmr [file change] .astro/settings.json
2025-09-10T14:27:19.819Z vite:hmr (client) [no modules matched] .astro/settings.json
2025-09-10T14:27:19.819Z vite:hmr (ssr) [no modules matched] .astro/settings.json
2025-09-10T14:27:19.828Z vite:load 28.16ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/path.ts
2025-09-10T14:27:19.846Z vite:import-analysis 0.08ms [no imports] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/path.ts
2025-09-10T14:27:19.846Z vite:transform 17.05ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/utils/path.ts
2025-09-10T14:27:19.854Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:19.854Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.854Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.866Z vite:load 5.78ms [fs] /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/i18n.ts
2025-09-10T14:27:19.879Z vite:import-analysis 0.50ms [1 imports rewritten] node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/i18n.ts
2025-09-10T14:27:19.882Z vite:transform 14.99ms /node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/schemas/i18n.ts
2025-09-10T14:27:19.956Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:19.956Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:19.956Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:20.068Z astro:content Types generated
14:27:20 [content] Syncing content
2025-09-10T14:27:20.156Z vite:hmr [file change] .astro/content.d.ts
2025-09-10T14:27:20.156Z vite:hmr (client) [no modules matched] .astro/content.d.ts
2025-09-10T14:27:20.157Z vite:hmr (ssr) [no modules matched] .astro/content.d.ts
2025-09-10T14:27:20.181Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:20.181Z vite:cache [memory-hmr] src/content.config.ts
2025-09-10T14:27:20.181Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:20.181Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:20.186Z vite:load 0.53ms [plugin]  astro:content
2025-09-10T14:27:20.193Z vite:import-analysis 6.45ms [2 imports rewritten]  astro:content
2025-09-10T14:27:20.195Z vite:transform 8.84ms  astro:content
2025-09-10T14:27:20.221Z vite:hmr [file change] .astro/collections/docs.schema.json
2025-09-10T14:27:20.221Z vite:hmr (client) [no modules matched] .astro/collections/docs.schema.json
2025-09-10T14:27:20.221Z vite:hmr (ssr) [no modules matched] .astro/collections/docs.schema.json
2025-09-10T14:27:20.720Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:20.720Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:20.720Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:20.785Z vite:hmr [file change] .astro/content-assets.mjs
2025-09-10T14:27:20.789Z vite:hmr (client) [no modules matched] .astro/content-assets.mjs
2025-09-10T14:27:20.790Z vite:hmr (ssr) [no modules matched] .astro/content-assets.mjs
2025-09-10T14:27:20.799Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:20.799Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:20.799Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:20.807Z vite:hmr [file change] .astro/content-modules.mjs.tmp
2025-09-10T14:27:20.807Z vite:hmr (client) [no modules matched] .astro/content-modules.mjs.tmp
2025-09-10T14:27:20.808Z vite:hmr (ssr) [no modules matched] .astro/content-modules.mjs.tmp
2025-09-10T14:27:20.855Z vite:hmr [file change] .astro/content-modules.mjs
2025-09-10T14:27:20.855Z vite:hmr (client) [no modules matched] .astro/content-modules.mjs
2025-09-10T14:27:20.855Z vite:hmr (ssr) [no modules matched] .astro/content-modules.mjs
14:27:20 [content] Synced content
2025-09-10T14:27:20.870Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:20.874Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:20.874Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:20.884Z vite:env loading env files: [
  '/home/user/astro-starlight/.env',
  '/home/user/astro-starlight/.env.local',
  '/home/user/astro-starlight/.env.development',
  '/home/user/astro-starlight/.env.development.local'
]
2025-09-10T14:27:20.884Z vite:env env files loaded in 3.97ms
2025-09-10T14:27:20.890Z vite:env using resolved env: {
  SHELL: '/nix/store/smkzrg2vvp3lng3hq7v9svfni5mnqjh2-bash-interactive-5.2p37/bin/bash',
  npm_command: 'run-script',
  COLORTERM: 'truecolor',
  WORKSPACE_SERVICE_ACCOUNT_EMAIL: 'msp-8450539354462305302@monospace-3.iam.gserviceaccount.com',
  NIX_BUILD_CORES: '2',
  TERM_PROGRAM_VERSION: '1.99.3-cde',
  configureFlags: '',
  mesonFlags: '',
  PKG_CONFIG_PATH: '/usr/lib/pkgconfig',
  PYTHONNOUSERSITE: 'true',
  shell: '/nix/store/cfqbabpc7xwg8akbcchqbq3cai6qq2vs-bash-5.2p37/bin/bash',
  depsHostHost: '',
  NODE: '/nix/store/vrqcpwq576gar2i430lj91v37b7k8jw2-nodejs-22.18.0/bin/node',
  UV_USE_IO_URING: '0',
  STRINGS: 'strings',
  depsTargetTarget: '',
  stdenv: '/nix/store/p2mnji2cdxgf6h27hlqzqf7g8f9bqfsi-stdenv-linux',
  builder: '/nix/store/cfqbabpc7xwg8akbcchqbq3cai6qq2vs-bash-5.2p37/bin/bash',
  MONOSPACE_ENV: 'true',
  MONOSPACE_COMMIT_SHA: '4b04b6a140f040162a8ec00d3b9135f0c765f291',
  PWD: '/home/user/astro-starlight',
  CAPRA_ENABLED_FEATURES: '',
  SOURCE_DATE_EPOCH: '315532800',
  NIX_ENFORCE_NO_NATIVE: '1',
  NIX_PATH: '/nix/store/0z4131hd0sy9fdw7fpdrqc6fbn92ldy0-channels',
  npm_package_scripts_build: 'astro build',
  enableParallelInstalling: '1',
  FIREBASE_DEPLOY_AGENT: 'project-idx',
  CXX: 'g++',
  npm_package_scripts_astro: 'astro',
  TEMPDIR: '/tmp/nix-shell-898-0',
  system: 'x86_64-linux',
  VSCODE_GIT_ASKPASS_NODE: '/nix/store/ws50yvm6vzlzf7jzz6n7xh4szddrack1-nodejs-20.19.1/bin/node',
  DART_CODE_CONFIGURATION_PATH: '/tmp/.dart_code',
  HOST_PATH: '/nix/store/avxq10l7nmk2p6n650i9aqqycy5iis52-pnpm-8.15.9/bin:/nix/store/rry6qingvsrqmc7ll7jgaqpybcbdgf5v-coreutils-9.7/bin:/nix/store/392hs9nhm6wfw4imjllbvb1wil1n39qx-findutils-4.10.0/bin:/nix/store/xw0mf3shymq3k7zlncf09rm8917sdi4h-diffutils-3.12/bin:/nix/store/4rpiqv9yr2pw5094v4wc33ijkqjpm9sa-gnused-4.9/bin:/nix/store/l2wvwyg680h0v2la18hz3yiznxy2naqw-gnugrep-3.11/bin:/nix/store/c1z5j28ndxljf1ihqzag57bwpfpzms0g-gawk-5.3.2/bin:/nix/store/w60s4xh1pjg6dwbw7j0b4xzlpp88q5qg-gnutar-1.35/bin:/nix/store/xd9m9jkvrs8pbxvmkzkwviql33rd090j-gzip-1.14/bin:/nix/store/w1pxx760yidi7n9vbi5bhpii9xxl5vdj-bzip2-1.0.8-bin/bin:/nix/store/xk0d14zpm0njxzdm182dd722aqhav2cc-gnumake-4.4.1/bin:/nix/store/cfqbabpc7xwg8akbcchqbq3cai6qq2vs-bash-5.2p37/bin:/nix/store/gj54zvf7vxll1mzzmqhqi1p4jiws3mfb-patch-2.7.6/bin:/nix/store/22rpb6790f346c55iqi6s9drr5qgmyjf-xz-5.8.1-bin/bin:/nix/store/xlmpcglsq8l09qh03rf0virz0331pjdc-file-5.45/bin',
  WEB_HOST: 'firebase-astro-starlight-1757512461350.cluster-yylgzpipxrar4v4a72liastuqy.cloudworkstations.dev',
  enableParallelBuilding: '1',
  ENABLE_CAPRA_GENKIT_TOKEN_LOGGING: 'false',
  IN_NIX_SHELL: 'impure',
  doInstallCheck: '',
  buildCommandPath: '/tmp/nix-shell-898-0/.attr-0',
  HOME: '/home/user',
  NIX_BINTOOLS: '/nix/store/87zpmcmwvn48z4lbrfba74b312h22s6c-binutils-wrapper-2.44',
  enableParallelChecking: '1',
  LANG: 'en_US.UTF-8',
  LS_COLORS: 'rs=0:di=01;34:ln=01;36:mh=00:pi=40;33:so=01;35:do=01;35:bd=40;33;01:cd=40;33;01:or=40;31;01:mi=00:su=37;41:sg=30;43:ca=00:tw=30;42:ow=34;42:st=37;44:ex=01;32:*.7z=01;31:*.ace=01;31:*.alz=01;31:*.apk=01;31:*.arc=01;31:*.arj=01;31:*.bz=01;31:*.bz2=01;31:*.cab=01;31:*.cpio=01;31:*.crate=01;31:*.deb=01;31:*.drpm=01;31:*.dwm=01;31:*.dz=01;31:*.ear=01;31:*.egg=01;31:*.esd=01;31:*.gz=01;31:*.jar=01;31:*.lha=01;31:*.lrz=01;31:*.lz=01;31:*.lz4=01;31:*.lzh=01;31:*.lzma=01;31:*.lzo=01;31:*.pyz=01;31:*.rar=01;31:*.rpm=01;31:*.rz=01;31:*.sar=01;31:*.swm=01;31:*.t7z=01;31:*.tar=01;31:*.taz=01;31:*.tbz=01;31:*.tbz2=01;31:*.tgz=01;31:*.tlz=01;31:*.txz=01;31:*.tz=01;31:*.tzo=01;31:*.tzst=01;31:*.udeb=01;31:*.war=01;31:*.whl=01;31:*.wim=01;31:*.xz=01;31:*.z=01;31:*.zip=01;31:*.zoo=01;31:*.zst=01;31:*.avif=01;35:*.jpg=01;35:*.jpeg=01;35:*.jxl=01;35:*.mjpg=01;35:*.mjpeg=01;35:*.gif=01;35:*.bmp=01;35:*.pbm=01;35:*.pgm=01;35:*.ppm=01;35:*.tga=01;35:*.xbm=01;35:*.xpm=01;35:*.tif=01;35:*.tiff=01;35:*.png=01;35:*.svg=01;35:*.svgz=01;35:*.mng=01;35:*.pcx=01;35:*.mov=01;35:*.mpg=01;35:*.mpeg=01;35:*.m2v=01;35:*.mkv=01;35:*.webm=01;35:*.webp=01;35:*.ogm=01;35:*.mp4=01;35:*.m4v=01;35:*.mp4v=01;35:*.vob=01;35:*.qt=01;35:*.nuv=01;35:*.wmv=01;35:*.asf=01;35:*.rm=01;35:*.rmvb=01;35:*.flc=01;35:*.avi=01;35:*.fli=01;35:*.flv=01;35:*.gl=01;35:*.dl=01;35:*.xcf=01;35:*.xwd=01;35:*.yuv=01;35:*.cgm=01;35:*.emf=01;35:*.ogv=01;35:*.ogx=01;35:*.aac=00;36:*.au=00;36:*.flac=00;36:*.m4a=00;36:*.mid=00;36:*.midi=00;36:*.mka=00;36:*.mp3=00;36:*.mpc=00;36:*.ogg=00;36:*.ra=00;36:*.wav=00;36:*.oga=00;36:*.opus=00;36:*.spx=00;36:*.xspf=00;36:*~=00;90:*#=00;90:*.bak=00;90:*.crdownload=00;90:*.dpkg-dist=00;90:*.dpkg-new=00;90:*.dpkg-old=00;90:*.dpkg-tmp=00;90:*.old=00;90:*.orig=00;90:*.part=00;90:*.rej=00;90:*.rpmnew=00;90:*.rpmorig=00;90:*.rpmsave=00;90:*.swp=00;90:*.tmp=00;90:*.ucf-dist=00;90:*.ucf-new=00;90:*.ucf-old=00;90:',
  depsTargetTargetPropagated: '',
  COLLAB_WS_URL: 'ws+unix:///run/idx/collab.sock',
  npm_package_version: '0.0.1',
  cmakeFlags: '',
  NIX_SSL_CERT_FILE: '/nix/store/jb2mh4asq1klvf3nzj9blr2q6dyhwkrb-nss-cacert-3.107/etc/ssl/certs/ca-bundle.crt',
  outputs: 'out',
  NIX_STORE: '/nix/store',
  TMPDIR: '/tmp/nix-shell-898-0',
  GIT_ASKPASS: '/nix/store/divcdafslqr6z13ck2wxsmb1n11l462n-code-oss/extensions/git/dist/askpass.sh',
  PROMPT_COMMAND: '__vsc_prompt_cmd_original',
  MONOSPACE_ON_START_COMMANDS: '{}',
  WORKSPACE_SLUG: 'astro-starlight-14124245',
  LD: 'ld',
  MONOSPACE_ENV_CFG_HASH: 'fd0b178bc140ddf603b314a6bf13bcc33dca1cd6ac36d2c23350907224f89312',
  TEMPLATE_REPO_URL: 'github:withastro/astro.new/main?dir=.idx-templates/latest',
  INIT_CWD: '/home/user/astro-starlight',
  READELF: 'readelf',
  npm_package_scripts_preview: 'astro preview',
  npm_lifecycle_script: 'astro dev "--verbose" "2"',
  doCheck: '',
  VSCODE_GIT_ASKPASS_EXTRA_ARGS: '',
  depsBuildBuild: '',
  COLLAB_YJS_ROOM: '/collab',
  NPM_CONFIG_PREFIX: '~/.global_modules',
  IDX_CHANNEL: 'nixpkgs_25_05',
  TERM: 'xterm-256color',
  npm_package_name: 'project',
  IDX_ENV_CONFIG_FILE_PATH: '/home/.idx/.state.json',
  SIZE: 'size',
  propagatedNativeBuildInputs: '',
  ACLOCAL_PATH: '/usr/share/aclocal',
  npm_config_prefix: '/home/user/.global_modules',
  MONOSPACE_PREVIEW_CONFIG: '{"previews":{"web":{"activity":"","command":["npm","run","dev","--","--port","$PORT","--hostname","0.0.0.0"],"cwd":"","env":{},"manager":"web"}}}',
  npm_package_type: 'module',
  strictDeps: '',
  USER: 'user',
  npm_config_frozen_lockfile: '',
  npm_package_dependencies_astro: '^5.6.1',
  VSCODE_GIT_IPC_HANDLE: '/tmp/vscode-git-71c19bacdd.sock',
  TZDIR: '/etc/zoneinfo',
  AR: 'ar',
  AS: 'as',
  MONOSPACE_RECOVERY_MODE: '',
  TEMP: '/tmp/nix-shell-898-0',
  NIX_BINTOOLS_WRAPPER_TARGET_HOST_x86_64_unknown_linux_gnu: '1',
  NIX_CFLAGS_LINK: '-L/usr/lib -L/usr/lib32',
  npm_lifecycle_event: 'dev',
  SHLVL: '1',
  NIX_BUILD_TOP: '/tmp/nix-shell-898-0',
  NM: 'nm',
  ENVIRONMENT_SERVICE_PATH: '/run/idx/env-service.sock',
  NIX_CFLAGS_COMPILE: '-idirafter /usr/include -frandom-seed=ybc2z8sdnl',
  patches: '',
  passAsFile: 'buildCommand',
  buildInputs: '/nix/store/avxq10l7nmk2p6n650i9aqqycy5iis52-pnpm-8.15.9',
  LOCALE_ARCHIVE: '/usr/lib/locale/locale-archive',
  npm_config_user_agent: 'pnpm/8.15.9 npm/? node/v22.18.0 linux x64',
  PERMANENT_TAG: 'priceless-mendel-99',
  PNPM_SCRIPT_SRC_DIR: '/home/user/astro-starlight',
  npm_execpath: '/nix/store/avxq10l7nmk2p6n650i9aqqycy5iis52-pnpm-8.15.9/libexec/pnpm/bin/pnpm.cjs',
  MONOSPACE_ON_CREATE_COMMANDS: '{"default":{"openFiles":["src/pages/index.astro"]},"install-deps":"/nix/store/9y6v72r9zkl7xfc5bmx66zrl9idql2fj-install-deps","install-extensions":"/nix/store/v57kil8r6v0758hwgdi5v3pi8lkb6qa3-install-extensions"}',
  LC_CTYPE: 'C.UTF-8',
  SSL_CERT_FILE: '/nix/store/jb2mh4asq1klvf3nzj9blr2q6dyhwkrb-nss-cacert-3.107/etc/ssl/certs/ca-bundle.crt',
  NODE_PATH: '/home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/node_modules:/home/user/astro-starlight/node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules:/home/user/astro-starlight/node_modules/.pnpm/node_modules',
  depsBuildTarget: '',
  OBJCOPY: 'objcopy',
  out: '/nix/store/ybc2z8sdnlbmqb58zv119ia52z12mhsb-shell',
  npm_package_scripts_dev: 'astro dev "--verbose" "2"',
  GOOGLE_CLOUD_WORKSTATIONS: 'true',
  STRIP: 'strip',
  VSCODE_GIT_ASKPASS_MAIN: '/nix/store/divcdafslqr6z13ck2wxsmb1n11l462n-code-oss/extensions/git/dist/askpass-main.js',
  XDG_DATA_DIRS: '/nix/store/g7i75czfbw9sy5f8v7rjbama6lr3ya3s-patchelf-0.15.0/share:/run/opengl-driver/share:/run/opengl-driver-32/share:/usr/local/share:/usr/share',
  TMP: '/tmp/nix-shell-898-0',
  npm_package_scripts_start: 'astro dev',
  OBJDUMP: 'objdump',
  BROWSER: '/nix/store/divcdafslqr6z13ck2wxsmb1n11l462n-code-oss/bin/helpers/browser.sh',
  PATH: '/home/user/astro-starlight/node_modules/.bin:/nix/store/avxq10l7nmk2p6n650i9aqqycy5iis52-pnpm-8.15.9/libexec/pnpm/dist/node-gyp-bin:/nix/store/smkzrg2vvp3lng3hq7v9svfni5mnqjh2-bash-interactive-5.2p37/bin:/nix/store/g7i75czfbw9sy5f8v7rjbama6lr3ya3s-patchelf-0.15.0/bin:/nix/store/kaj8d1zcn149m40s9h0xi0khakibiphz-gcc-wrapper-14.3.0/bin:/nix/store/8adzgnxs3s0pbj22qhk9zjxi1fqmz3xv-gcc-14.3.0/bin:/nix/store/p2ixvjsas4qw58dcwk01d22skwq4fyka-glibc-2.40-66-bin/bin:/nix/store/rry6qingvsrqmc7ll7jgaqpybcbdgf5v-coreutils-9.7/bin:/nix/store/87zpmcmwvn48z4lbrfba74b312h22s6c-binutils-wrapper-2.44/bin:/nix/store/ap35np2bkwaba3rxs3qlxpma57n2awyb-binutils-2.44/bin:/nix/store/avxq10l7nmk2p6n650i9aqqycy5iis52-pnpm-8.15.9/bin:/nix/store/rry6qingvsrqmc7ll7jgaqpybcbdgf5v-coreutils-9.7/bin:/nix/store/392hs9nhm6wfw4imjllbvb1wil1n39qx-findutils-4.10.0/bin:/nix/store/xw0mf3shymq3k7zlncf09rm8917sdi4h-diffutils-3.12/bin:/nix/store/4rpiqv9yr2pw5094v4wc33ijkqjpm9sa-gnused-4.9/bin:/nix/store/l2wvwyg680h0v2la18hz3yiznxy2naqw-gnugrep-3.11/bin:/nix/store/c1z5j28ndxljf1ihqzag57bwpfpzms0g-gawk-5.3.2/bin:/nix/store/w60s4xh1pjg6dwbw7j0b4xzlpp88q5qg-gnutar-1.35/bin:/nix/store/xd9m9jkvrs8pbxvmkzkwviql33rd090j-gzip-1.14/bin:/nix/store/w1pxx760yidi7n9vbi5bhpii9xxl5vdj-bzip2-1.0.8-bin/bin:/nix/store/xk0d14zpm0njxzdm182dd722aqhav2cc-gnumake-4.4.1/bin:/nix/store/cfqbabpc7xwg8akbcchqbq3cai6qq2vs-bash-5.2p37/bin:/nix/store/gj54zvf7vxll1mzzmqhqi1p4jiws3mfb-patch-2.7.6/bin:/nix/store/22rpb6790f346c55iqi6s9drr5qgmyjf-xz-5.8.1-bin/bin:/nix/store/xlmpcglsq8l09qh03rf0virz0331pjdc-file-5.45/bin:/nix/store/lqkbc74a6fr7d2dc8zrlachmyl356rks-nix-index-0.1.8/bin:/nix/store/dlzcxfyhwpvbwi907qsamgsqvi09gvd2-nix-2.24.14/bin:/nix/store/2sdryc7221z85p07g7q385qvf2rn0kl0-fzy-1.0/bin:/nix/store/divcdafslqr6z13ck2wxsmb1n11l462n-code-oss/bin/remote-cli:/usr/bin:/usr/sbin:~/.global_modules/bin:/google/idx/builtins/bin:node_modules/.bin:/home/user/flutter/bin:/home/user/.pub-cache/bin:/opt/android/platform-tools',
  propagatedBuildInputs: '',
  npm_config_node_gyp: '/nix/store/avxq10l7nmk2p6n650i9aqqycy5iis52-pnpm-8.15.9/libexec/pnpm/dist/node_modules/node-gyp/bin/node-gyp.js',
  npm_package_dependencies__astrojs_starlight: '^0.35.2',
  npm_package_dependencies_sharp: '^0.34.2',
  CC: 'gcc',
  NIX_CC: '/nix/store/kaj8d1zcn149m40s9h0xi0khakibiphz-gcc-wrapper-14.3.0',
  IDX_TOKEN_SOCK: '/run/idx/token.sock',
  depsBuildTargetPropagated: '',
  depsBuildBuildPropagated: '',
  NIX_CC_WRAPPER_TARGET_HOST_x86_64_unknown_linux_gnu: '1',
  npm_config_registry: 'https://registry.npmjs.org/',
  CONFIG_SHELL: '/nix/store/cfqbabpc7xwg8akbcchqbq3cai6qq2vs-bash-5.2p37/bin/bash',
  __structuredAttrs: '',
  npm_node_execpath: '/nix/store/vrqcpwq576gar2i430lj91v37b7k8jw2-nodejs-22.18.0/bin/node',
  RANLIB: 'ranlib',
  NIX_HARDENING_ENABLE: 'bindnow format fortify fortify3 pic relro stackclashprotection stackprotector strictoverflow zerocallusedregs',
  NIX_LDFLAGS: '-rpath /nix/store/ybc2z8sdnlbmqb58zv119ia52z12mhsb-shell/lib -L/usr/lib -L/usr/lib32',
  nativeBuildInputs: '',
  name: 'shell',
  TERM_PROGRAM: 'vscode',
  depsHostHostPropagated: '',
  VSCODE_IPC_HOOK_CLI: '/tmp/vscode-ipc-02785fc3-dbc0-4b48-a572-a163fa6ddca1.sock',
  DEBUG: 'astro:*,vite:*',
  NODE_ENV: 'development'
}
2025-09-10T14:27:20.914Z vite:resolve 6.50ms @astrojs/starlight/routes/static/404.astro -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/routes/static/404.astro
2025-09-10T14:27:20.914Z vite:resolve 6.64ms @astrojs/starlight/routes/static/index.astro -> /home/user/astro-starlight/node_modules/.pnpm/@astrojs+starlight@0.35.2_astro@5.13.7/node_modules/@astrojs/starlight/routes/static/index.astro
2025-09-10T14:27:20.926Z vite:deps (client) removing old cache dir /home/user/astro-starlight/node_modules/.vite/deps
2025-09-10T14:27:20.948Z vite:hmr [file change] .astro/content-modules.mjs.tmp
2025-09-10T14:27:20.950Z vite:hmr (client) [no modules matched] .astro/content-modules.mjs.tmp
2025-09-10T14:27:20.950Z vite:hmr (ssr) [no modules matched] .astro/content-modules.mjs.tmp
2025-09-10T14:27:20.963Z vite:resolve 5.98ms cssesc -> /home/user/astro-starlight/node_modules/.pnpm/cssesc@3.0.0/node_modules/cssesc/cssesc.js
2025-09-10T14:27:20.966Z vite:resolve 0.49ms aria-query -> /home/user/astro-starlight/node_modules/.pnpm/aria-query@5.3.2/node_modules/aria-query/lib/index.js
2025-09-10T14:27:20.970Z vite:resolve 3.64ms axobject-query -> /home/user/astro-starlight/node_modules/.pnpm/axobject-query@4.1.0/node_modules/axobject-query/lib/index.js
2025-09-10T14:27:20.980Z vite:deps scanning for dependencies...
2025-09-10T14:27:21.016Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:21.016Z vite:cache [memory-hmr] src/content.config.ts
2025-09-10T14:27:21.017Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:21.017Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:21.017Z vite:cache [memory-hmr]  astro:content
2025-09-10T14:27:21.029Z vite:cache [memory-hmr] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/runtime.js
2025-09-10T14:27:21.042Z vite:cache [memory-hmr] /node_modules/.pnpm/astro@5.13.7_typescript@5.9.2/node_modules/astro/dist/content/data-store.js
2025-09-10T14:27:21.053Z vite:deps ✨ static imports crawl ended

 astro  v5.13.7 ready in 7804 ms

┃ Local    http://localhost:4321/
┃ Network  use --host to expose

14:27:21 watching for file changes...
2025-09-10T14:27:21.071Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:21.073Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:21.073Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:21.078Z vite:deps Scan completed in 97.52ms: no dependencies found
2025-09-10T14:27:21.084Z vite:deps creating package.json in /home/user/astro-starlight/node_modules/.vite/deps_temp_70e439d3
2025-09-10T14:27:21.486Z vite:deps Dependencies bundled in 400.70ms
2025-09-10T14:27:21.487Z vite:hmr [file change] starlight_logs.md
2025-09-10T14:27:21.490Z vite:hmr (client) [no modules matched] starlight_logs.md
2025-09-10T14:27:21.490Z vite:hmr (ssr) [no modules matched] starlight_logs.md
2025-09-10T14:27:21.491Z vite:deps ✨ using post-scan optimizer result, the scanner found every used dependency
2025-09-10T14:27:21.494Z vite:deps creating _metadata.json in /home/user/astro-starlight/node_modules/.vite/deps_temp_70e439d3
2025-09-10T14:27:21.495Z vite:deps renaming /home/user/astro-starlight/node_modules/.vite/deps_temp_70e439d3 to /home/user/astro-starlight/node_modules/.vite/deps
2025-09-10T14:27:21.495Z vite:deps ✨ dependencies optimized
To permanently add this package to your environment, please add [1;92mpkgs.pnpm_8[m to the list of packages in your dev.nix file, then rebuild your environment
pnpm is not installed, but available in the following packages, pick one to run it, Ctrl+C to cancel.

