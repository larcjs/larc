# LARC

**Lightweight Asynchronous Relay Core** - A minimal, message-based framework for building reactive web applications with zero dependencies.

[![npm version](https://img.shields.io/npm/v/@larcjs/core?label=%40larcjs%2Fcore&color=blue)](https://www.npmjs.com/package/@larcjs/core)
[![npm version](https://img.shields.io/npm/v/@larcjs/ui?label=%40larcjs%2Fcomponents&color=blue)](https://www.npmjs.com/package/@larcjs/ui)
[![npm downloads](https://img.shields.io/npm/dm/@larcjs/core?label=downloads)](https://www.npmjs.com/package/@larcjs/core)
[![Core Tests](https://github.com/larcjs/larc/actions/workflows/core-tests.yml/badge.svg)](https://github.com/larcjs/larc/actions/workflows/core-tests.yml)
[![UI Tests](https://github.com/larcjs/larc/actions/workflows/ui-tests.yml/badge.svg)](https://github.com/larcjs/larc/actions/workflows/ui-tests.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)

## Status and verification

*Added during a documentation review (checked 2026-12-03 against v3.0.2). The rest of this README is unchanged.*

- **Status:** released library; `@larcjs/*` packages are published on npm from this monorepo. This repository (`larcjs/larc`) is the canonical, current source; `chrisrobison/pan` is the earlier origin repository.
- **Verified by source review:** the bus (`packages/core/pan-bus.mjs`: `pan:publish` / `pan:request` / `pan:reply` / `pan:subscribe` events, `pan:deliver` delivery, LRU retained map with `maxRetained` default 1000), `PanClient` request/reply (`timeoutMs` default 5000), the routing engine, the autoloaders and the React adapter.
- **Verified by running (Node v22.22.0, Playwright 1.61.0, Chromium only, Linux):**
  - `packages/core` Playwright suite: 140 passed and 1 failed on the first run; the failing test (`pan-routes.test.mjs` "should match by multiple types", `window.pan.routes` undefined) passed when re-run alone, so it looks flaky rather than broken. See [Tests](#tests).
  - Three example pages served locally render and work (see [Screenshots](#screenshots)).
- **Not verified:** the `packages/ui` test suite, Firefox and WebKit runs, the GitHub Actions run history, benchmarks (the `300k+ msg/s` figure elsewhere in the docs is unmeasured), the DevTools extension (its own `EXTENSION_TEST_RESULTS.md` in `larcjs/devtools` records a failed automated load), the React adapter, the CLI scaffolder, and the byte-size figures (9KB, 8KB, 3KB).
- **Security:** the spec lists security as a non-goal. The in-repo "security audit" documents (for example `packages/ui/docs/COMPONENT_SECURITY_AUDIT.md`) were written by an AI assistant and are not an independent third-party audit.

## Screenshots

Captured with headless Chromium from this repository served with `python3 -m http.server 8842 --bind 127.0.0.1` run in the repo root (no build step). Pages are the real files in `examples/`.

![PAN Tree Component Demo at /examples/pan-tree-demo.html: four tree components (read-only, editable, custom icons, programmatic control) driven by the PAN bus](docs/screenshots/larc-pan-tree-demo.png)

![PAN Tree demo after clicking Collapse All, scrolled to the Programmatic Control card: both nodes collapsed and the PAN Message Log showing api.node.collapsed messages for api1 and api2](docs/screenshots/larc-pan-tree-collapse-all.png)

![Notes App with Tree Navigation at /examples/notes-app-tree.html: a tree of folders and notes in the sidebar and an empty "Select a note" pane](docs/screenshots/larc-notes-app-tree.png)

Some other pages under `examples/` and `playground/` expect to be served from a different root and request module files that return 404 when served this way (for example `/ui/pan-bus.mjs`, `/core/components/pan-bus.mjs`), and the playground gallery loads sample data from an external site; those were not used for screenshots.

## Architecture

Components never import each other. Each one talks to a `<pan-bus>` element through bubbling, composed `CustomEvent`s (directly or via `PanClient`). The bus keeps a subscription list and a retained-message map, matches topic patterns, and re-dispatches `pan:deliver` events onto the subscribing element. Wildcard matching is single-segment only.

```mermaid
flowchart LR
  A["Component A<br/>PanClient"] -- pan:publish --> B(("pan-bus element"))
  C["Component B<br/>PanClient"] -- pan:subscribe --> B
  B -- pan:deliver --> C
  B -. "retained map (LRU)" .-> B
  D["Provider / connector"] -- "retained *.state" --> B
  A -- "request: replyTo + correlationId" --> B
  B -- pan:deliver --> D
  D -- "publish to replyTo" --> B
  B -- pan:deliver --> A
  I["pan-inspector / DevTools extension"] -- "subscribe *" --> B
  L["pan.js autoloader"] -- "import tag.mjs" --> C
```

## Quick start (as tested)

Commands that were actually run, from a clone of this repository:

```bash
python3 -m http.server 8842 --bind 127.0.0.1   # then open /examples/pan-tree-demo.html and /examples/notes-app-tree.html
```

The CDN snippet and `npm install @larcjs/core` instructions in [Quick Start](#quick-start) below were **not** run as part of this review and are untested here.

## Tests

Run (all Playwright, from `packages/core`; this is what was executed):

```bash
cd packages/core
npm install --no-save --no-package-lock --workspaces=false @playwright/test@1.61.0
PLAYWRIGHT_PORT=8843 PLAYWRIGHT_BASE_URL=http://127.0.0.1:8843 npx playwright test --project=chromium --workers=2
```

Observed: 140 passed, 1 failed (`pan-routes.test.mjs:192`, "should match by multiple types"); that test passed when run on its own. Notes from the run:

- `tests/lib/test-utils.mjs` defaults to `http://127.0.0.1:9323` unless `PLAYWRIGHT_BASE_URL` is set. `PLAYWRIGHT_PORT` alone changes only the web server started by `playwright.config.js`, so with a non-default port set only that way the tests fail with `ERR_CONNECTION_REFUSED`. Set both.
- The root `npm test` (all workspaces), `packages/ui` tests, and Firefox/WebKit projects were not run. The test counts quoted under [Testing](#testing) below were not reproduced; the chromium-only run above executed 141 tests in `packages/core`.

## Limitations

- Wildcard matching is single-segment only (`*` matches one topic segment); some changelogs still advertise `users.**`.
- Everything is in-page (optionally same-origin via `BroadcastChannel` in the state-sync component); there are no delivery guarantees, persistence or cross-origin semantics.
- Rate limiting keys on a self-reported client id, so it guards against accidents and is not a security boundary.
- The bus validates only topic, JSON-serialisability and size; published topic schemas are not enforced.
- Two autoloaders exist (`pan.js` and `pan.mjs`) with different resolution strategies.
- The component registry (`registry/registry.json`) lists 2 components (`pan-button`, `pan-card`); component discovery in practice is the autoloader's tag-to-file convention.
- The same code lineage also exists in `chrisrobison/pan`, `larcjs/core` and `larcjs/components`, which are older (v1.x) than this v3.0.2 monorepo.
- Performance, size, coverage and "production-ready" statements elsewhere in the documentation are not backed by measurements in this review.

## 📦 Using LARC in Your App

LARC provides a lightweight messaging bus and component library for building modern web applications. Perfect for microfront ends, event-driven architectures, and composable UIs.

### Installation

```bash
# Core messaging bus (required)
npm install @larcjs/core

# Optional: UI component library
npm install @larcjs/ui

# Or start with the lightweight version (9KB)
npm install @larcjs/core-lite
```

### Quick Start

```html
<!DOCTYPE html>
<html>
<head>
  <title>My LARC App</title>
</head>
<body>
  <!-- Your content here -->
  <div id="app"></div>

  <script type="module">
    // Import from CDN - includes bus and client
    import { PanClient, ensureBus } from 'https://cdn.jsdelivr.net/npm/@larcjs/core@3.0.1/index.js';
    
    // Ensure bus exists
    ensureBus();
    
    const client = new PanClient();
    await client.ready();

    // Subscribe to messages
    client.subscribe('user.login', (msg) => {
      console.log('User logged in:', msg.data);
      document.getElementById('app').innerHTML = `<h1>Welcome, ${msg.data.username}!</h1>`;
    });

    // Publish messages
    client.publish({
      topic: 'user.login',
      data: { username: 'alice', timestamp: Date.now() }
    });
  </script>
</body>
</html>
```

**Or use npm with a bundler:**
```javascript
import { PanClient, ensureBus } from '@larcjs/core';

ensureBus();
const client = new PanClient();
await client.ready();

client.subscribe('app.*', (msg) => console.log(msg));
client.publish({ topic: 'app.ready', data: { version: '1.0' } });
```

### Package Overview

**Core Packages:**
- **`@larcjs/core`** (v3.0.1) - Full-featured messaging bus with routing and debug tools
- **`@larcjs/core-lite`** (v3.0.1) - Lightweight 9KB version (perfect for production) ⭐
- **`@larcjs/ui`** (v3.0.1) - UI component library

**Add-ons:**
- **`@larcjs/core-routing`** (v3.0.1) - Dynamic message routing (8KB)
- **`@larcjs/core-debug`** (v3.0.1) - Debug and tracing tools (3KB)

**Framework Integrations:**
- **`@larcjs/react-adapter`** - React hooks for PAN bus
- **`create-larc-app`** - CLI for scaffolding new projects

**TypeScript Support:**
- **`@larcjs/core-types`** - Type definitions for @larcjs/core
- **`@larcjs/ui-types`** - Type definitions for @larcjs/ui

### Documentation

- 📖 [Full Documentation](https://larcjs.com)
- 🚀 [Getting Started Guide](./docs/guides/QUICK-START-GUIDE.md)
- 📚 [API Reference](./docs/reference/API-REFERENCE.md)
- 💡 [Examples](https://larcjs.com/examples/)
- ❓ [FAQ](./docs/guides/HN_FAQ.md)

---

## 🛠️ Developing LARC Locally

This section is for contributors who want to work on LARC itself.

### Prerequisites

- Node.js >= 22.0.0
- Git

### Setup

```bash
# Clone the repository
git clone https://github.com/larcjs/larc.git
cd larc

# Install all dependencies (npm workspaces)
npm install

# Or use pnpm if you prefer
pnpm install
```

### Repository Structure

```
larc/
├── packages/                   → Published packages (npm workspaces)
│   ├── core/                   → @larcjs/core
│   ├── ui/                     → @larcjs/ui
│   ├── core-lite/              → @larcjs/core-lite (9KB)
│   ├── core-routing/           → @larcjs/core-routing
│   ├── core-debug/             → @larcjs/core-debug
│   ├── core-types/             → TypeScript types
│   └── components-types/       → TypeScript types
├── apps/                       → Demo applications
├── examples/                   → Code examples
├── devtools/                   → Chrome DevTools extension
├── cli/                        → create-larc-app
├── react-adapter/              → React integration
├── registry/                   → Component registry
├── vscode-extension/           → VS Code extension
├── docs/                       → Documentation & guides
└── playground/                 → Interactive component explorer
```

### Development Workflows

#### Working on Core or Components

The core runtime and component library are in the packages directory:

```bash
# Work on core
cd packages/core
npm install
npm run build
npm test

# Work on components
cd packages/ui
npm install
npm run build
npm test
```

#### Working on Packages

```bash
# Work on core-lite
cd packages/core-lite
# Make changes...
npm run build:minify

# Work on types
cd packages/core-types
# Edit type definitions...
```

#### Using npm Workspaces

Run commands across all workspaces:

```bash
# Build all packages
npm run build

# Test all packages
npm run test

# Run specific workspace
npm run build --workspace @larcjs/core
npm run test --workspace @larcjs/ui
npm run dev --workspace @larcjs/site
```

#### Using pnpm (Alternative)

If you prefer pnpm, all the original scripts are preserved:

```bash
# Build all packages
pnpm run pnpm:build

# Test all packages
pnpm run pnpm:test

# Dev mode (parallel)
pnpm run pnpm:dev
```

### Publishing Packages

Packages are published to npm from the monorepo:

```bash
# Publish a specific package
cd packages/core-lite
npm publish

# Publish core or components
cd packages/core
npm publish

cd packages/ui
npm publish
```

### Running Examples

```bash
# Serve examples locally
cd examples
python3 -m http.server 8888
# Visit http://localhost:8888
```

### Building Documentation

```bash
# Build and serve docs
npm run dev --workspace @larcjs/site

# Or manually
cd site
npm run build
npm run serve
```

### Testing

**Current Status (February 2026):**
- ✅ **@larcjs/core:** 87 Playwright specs × Chromium, Firefox, WebKit = **261 executions**
- ✅ **@larcjs/ui:** 55 component specs × Chromium, Firefox, WebKit = **165 executions**
- ✅ **All workspaces:** **426 browser executions** on CI (Linux + macOS, Node 22)

```bash
# Test everything
npm test

# Test specific packages
npm run test:core
npm run test:ui

# Test with coverage
cd packages/core
npm run test:coverage
```

All UI components are tested end-to-end across Chromium, Firefox, and WebKit using Playwright, with artifacts uploaded from every CI run.

### Recent Highlights

- 🌗 **Site-wide dark mode + theme persistence** for docs, playground, and demos
- 🧩 **Unified Playground** with Gallery/Builder/Editor modes at https://larcjs.com/playground/
- 🛰️ **Hybrid dashboard demo refresh** (React + Vue + LARC) at https://larcjs.com/examples/hybrid-dashboard/
- 🧪 **Expanded CI matrix** now publishes artifacts for 426 test executions across browsers

## 🤝 Contributing

We welcome contributions! Here's how to get started:

1. **Fork** the repository
2. **Clone** your fork: `git clone https://github.com/YOUR-USERNAME/larc.git`
3. **Install** dependencies: `npm install`
4. **Create** a feature branch: `git checkout -b feature/my-feature`
5. **Make** your changes and add tests
6. **Test** your changes: `npm test`
7. **Commit** with clear messages
8. **Push** to your fork
9. **Submit** a pull request

See [CONTRIBUTING.md](./CONTRIBUTING.md) for detailed guidelines.

## 📋 Available Scripts

| Script | Description |
|--------|-------------|
| `npm run build` | Build all workspace packages |
| `npm run test` | Run tests across all packages |
| `npm run dev` | Start development mode |
| `npm run lint` | Lint all packages |
| `npm run serve` | Serve examples on port 8000 |
| `npm run build:core` | Build only @larcjs/core |
| `npm run build:ui` | Build only @larcjs/ui |
| `npm run test:core` | Test only @larcjs/core |
| `npm run dev:site` | Run documentation site |

For pnpm users, all scripts are available with the `pnpm:` prefix:
- `npm run pnpm:build`, `npm run pnpm:test`, etc.

## 📦 Published Packages

These packages are published to npm:

| Package | Version | Description |
|---------|---------|-------------|
| [@larcjs/core](https://npmjs.com/package/@larcjs/core) | 3.0.1 | Full-featured messaging bus |
| [@larcjs/core-lite](https://npmjs.com/package/@larcjs/core-lite) | 3.0.1 | Lightweight 9KB version ⭐ |
| [@larcjs/ui](https://npmjs.com/package/@larcjs/ui) | 3.0.1 | UI component library |
| [@larcjs/core-routing](https://npmjs.com/package/@larcjs/core-routing) | 3.0.1 | Message routing add-on |
| [@larcjs/core-debug](https://npmjs.com/package/@larcjs/core-debug) | 3.0.1 | Debug tools add-on |
| [@larcjs/core-types](https://npmjs.com/package/@larcjs/core-types) | 3.0.1 | TypeScript types |
| [@larcjs/ui-types](https://npmjs.com/package/@larcjs/ui-types) | 3.0.1 | TypeScript types |
| [@larcjs/react-adapter](https://npmjs.com/package/@larcjs/react-adapter) | 3.0.1 | React integration |
| [create-larc-app](https://npmjs.com/package/create-larc-app) | 3.0.1 | Project scaffolding CLI |

## 🔗 Links

- **Website**: [larcjs.com](https://larcjs.com)
- **Documentation**: [larcjs.com](https://larcjs.com/)
- **Examples**: [larcjs.com/examples](https://larcjs.com/examples/)
- **npm Organization**: [@larcjs](https://www.npmjs.com/org/larcjs)
- **GitHub**: [github.com/larcjs](https://github.com/larcjs)
- **Discord**: [Join our Discord](https://discord.gg/zjUPsWTu)

## 📄 License

MIT © LARC Contributors

---

**Note:** This repository uses npm workspaces for monorepo management. All packages are published under the `@larcjs` npm organization.

**Demo**: Check out the [Wiki Explorer](./docs/wiki-explorer.html) - a live demo showcasing LARC's tree navigation and markdown rendering components.
