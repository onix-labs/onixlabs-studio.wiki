# Getting started

## Install a release

Download the build for your platform from
[Releases](https://github.com/onix-labs/onixlabs-studio/releases): a `.dmg` (or `.zip`) for macOS on
Apple Silicon or Intel, an `.exe` installer for Windows, an `.AppImage` for Linux.

Releases are **not code-signed** yet. macOS will say the app cannot be opened because the developer
cannot be verified — right-click the app and choose Open, or run
`xattr -d com.apple.quarantine "/Applications/ONIXLabs Studio.app"`. Windows SmartScreen will warn on
first run — choose More info → Run anyway.

## Build from source

### Prerequisites

- **Node.js 24** — the exact version is in `.nvmrc`; with nvm, `nvm use` selects it.
- Platform build tools for native modules: `node-pty` is rebuilt against Electron on install
  (Xcode command-line tools on macOS, Visual Studio Build Tools on Windows, `build-essential` and
  Python on Linux).

### Install and run

```bash
git clone https://github.com/onix-labs/onixlabs-studio.git
cd onixlabs-studio
npm install              # also rebuilds node-pty for the Electron ABI
npm run electron:serve   # renderer with live reload + the Electron shell
```

`electron:serve` serves the Angular renderer on `127.0.0.1:4200`, builds the Electron main and preload
bundles, and launches the app pointed at the dev server.

### Build and package

```bash
npm run build            # the Angular renderer
npm run build:electron   # type-check + bundle main and preload
npm run dist             # a distributable for the current platform (into release/)
npm run dist:mac         # …or a specific platform
npm run dist:win
npm run dist:linux
```

### Test, lint and format

```bash
npm test                 # unit tests (Vitest)
npm run test:coverage    # with the coverage thresholds CI enforces
npm run e2e              # end-to-end (Playwright, drives the built app — build first)
npm run lint             # ESLint
npm run format           # Prettier (write); format:check to verify
```

The full command table, the green gate and the toolchain gotchas are on
[Build, test and tooling](Build-Test-and-Tooling).

## First launch

A fresh install opens the [setup wizard](Setup-Wizard): appearance, a check of what is installed on
the machine, a plugin catalogue for each slot, and a sign-in step for each AI provider you install. It
runs again after a version change, showing only what is new. Everything it asks is in Settings
afterwards; `STUDIO_SKIP_SETUP=1` suppresses it for one launch.

## Language servers, debug adapters and AI providers

Studio ships none of these. Language servers, debug adapters, decoders, container engines and AI
providers are all installed on demand from a curated catalogue — through the wizard or the Plugin
Manager. Hosted providers are configured under Settings › AI, whose pages come from the harness
plugins you have installed; local models run through the AI Model Manager (Ollama today). See
[Plugins](Plugins) and [Agent access and permissions](Agent-Access-and-Permissions).
