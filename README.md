# Chrome Extension Template

A starter template for building Chrome extensions with **Manifest V3**, **React 19**, **Tailwind CSS v4**, and **Bun**.

Features a custom build pipeline (no Webpack/Vite), WebSocket-based hot reload for development, and a clean project
structure with background script, content script, options page, and popup scaffolding ready to go.

## Tech Stack

- **Runtime / Bundler** -- [Bun](https://bun.sh)
- **UI** -- [React 19](https://react.dev) with JSX automatic runtime
- **Styling** -- [Tailwind CSS v4](https://tailwindcss.com) via PostCSS
- **Language** -- TypeScript (ESNext, strict mode)
- **Linter / Formatter** -- [Biome](https://biomejs.dev)
- **Git Hooks** -- [Lefthook](https://github.com/evilmartians/lefthook)
- **Chrome APIs** -- Manifest V3 with typed `@types/chrome`

## Project Structure

```
chrome-extension-template/
├── config/                 # Build tooling (Bun-based)
│   ├── build.ts            #   Production build script
│   ├── cwd.ts              #   Working directory setup
│   ├── pack.ts             #   Release .zip packaging
│   ├── server.ts           #   WebSocket server for dev hot-reload
│   └── watch.ts            #   File watcher for development
├── public/                 # Static assets (copied to build output)
│   ├── icons/              #   Extension icons (16/32/48/128 px)
│   ├── main.css            #   Tailwind CSS entry point
│   ├── manifest.json       #   Chrome extension manifest (MV3)
│   ├── options.html        #   Options page HTML shell
│   └── schema.json         #   JSON Schema for manifest validation
├── src/                    # Source code
│   ├── background.ts       #   Service worker (background script)
│   ├── contentScript.ts    #   Content script
│   ├── options/            #   Options page (React)
│   │   └── index.tsx
│   ├── popup/              #   Popup (React)
│   │   ├── App.tsx
│   │   └── index.tsx
│   └── utils.ts            #   Shared utilities
├── biome.json              # Biome config
├── lefthook.yml            # Git hooks config
├── postcss.config.js       # PostCSS config
├── tsconfig.json           # TypeScript config
└── package.json
```

## Prerequisites

- [Bun](https://bun.sh) (v1.0+)
- TypeScript 5.9+
- Google Chrome (or any Chromium-based browser)

## Getting Started

### Install dependencies

```bash
bun install
```

### Development

Start the file watcher with WebSocket hot-reload:

```bash
bun dev
```

This will:

1. Run an initial production build into `./build`
2. Watch `src/` and `public/` for changes
3. Rebuild on file changes (100ms debounce)
4. Notify connected clients via WebSocket (port 8080) to trigger extension reload

### Load the extension in Chrome

1. Open `chrome://extensions/`
2. Enable **Developer mode** (top-right toggle)
3. Click **Load unpacked** and select the `./build` directory
4. The extension is now active

### Production build

```bash
bun run build
```

Outputs bundled files to `./build`.

### Package for release

```bash
bun run pack
```

Runs a full build, then creates a versioned `.zip` in `./release/` (e.g.
`release/chrome-extension-template-v0.1.0.zip`).

## Available Scripts

| Script              | Command                                    | Description                                        |
|---------------------|--------------------------------------------|----------------------------------------------------|
| `bun dev`           | `bun run config/watch.ts --dir=src,public` | Development mode with file watching and hot-reload |
| `bun run build`     | `bun run config/build.ts`                  | Production build to `./build`                      |
| `bun run pack`      | `bun run config/pack.ts`                   | Build + package into `.zip`                        |
| `bun run lint`      | `bun biome lint`                           | Lint source files                                  |
| `bun run format`    | `bun biome format`                         | Format source files                                |
| `bun run typecheck` | `tsc --noEmit`                             | TypeScript type checking                           |
| `bun run fix`       | `lint --fix && format --fix && typecheck`  | Auto-fix lint/format issues and type-check         |

## Build System

The project uses a fully custom build pipeline built on Bun's native APIs -- no Webpack, Vite, or Rollup.

**`config/build.ts`** -- Cleans `./build`, bundles TypeScript/JSX entrypoints with `Bun.build()`, copies static assets
from `public/`, processes CSS through PostCSS/Tailwind, and copies icons.

**`config/watch.ts`** -- Runs an initial build, then uses `fs.watch` to monitor source directories. Debounces rebuilds
and publishes the extension ID via WebSocket after each successful build.

**`config/server.ts`** -- Bun HTTP + WebSocket server on port 8080. Publishes to a `reload-extension` channel so browser
clients can trigger `chrome.runtime.reload()`.

**`config/pack.ts`** -- Runs the full build, then creates a ZIP archive using AdmZip, outputting to
`./release/{name}-v{version}.zip`.

## Utilities

`src/utils.ts` provides helper functions for common extension tasks:

| Function                   | Description                                  |
|----------------------------|----------------------------------------------|
| `$(selector)`              | Typed `document.querySelector` shorthand     |
| `$$(selector)`             | Typed `document.querySelectorAll` shorthand  |
| `waitFor(ms)`              | Promise-based delay (default 1000ms)         |
| `waitForElement(selector)` | Wait for a DOM element using `element-ready` |
| `getCurrentTab()`          | Get the active tab via Chrome Tabs API       |
| `storage.set(key, value)`  | Write to `chrome.storage.sync`               |
| `storage.get(key)`         | Read from `chrome.storage.sync`              |

## Git Hooks

Configured via Lefthook:

- **pre-commit** -- Runs Biome `check --write` on staged `.js`, `.ts`, `.json` files
- **pre-push** -- Runs a full build to verify the project compiles

## Customization

1. Update `public/manifest.json` with your extension's name, description, permissions, and icons
2. Add your popup UI in `src/popup/`, options page in `src/options/`
3. Implement background logic in `src/background.ts`
4. Add content script logic in `src/contentScript.ts` and declare it in the manifest
5. Update `package.json` metadata (name, version, etc.)

To add a new HTML page (e.g. a new tab override):

1. Create the HTML file in `public/` (e.g. `newtab.html`)
2. Create the corresponding source directory and entry point (e.g. `src/newtab/index.tsx`)
3. Add the entrypoint to the `resolveEntryPoints` array in `config/build.ts`
4. Add the relevant manifest field (e.g. `chrome_url_overrides.newtab`)

## Environment Variables

| Variable              | File               | Purpose                                                          |
|-----------------------|--------------------|------------------------------------------------------------------|
| `CHROME_EXTENSION_ID` | `.env.development` | Extension ID used by the dev WebSocket server to trigger reloads |

## License

[MIT](license) -- Konstantin Chistiakov, 2026
