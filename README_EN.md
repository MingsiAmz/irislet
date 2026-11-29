# irislet

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Tauri](https://img.shields.io/badge/Tauri-2.12-blue.svg)](https://tauri.app)
[![Vue](https://img.shields.io/badge/Vue-3.5-42b883.svg)](https://vuejs.org)
[![Vite](https://img.shields.io/badge/Vite-8-646cff.svg)](https://vite.dev)
[![Rust](https://img.shields.io/badge/Rust-edition%202024-orange.svg)](https://www.rust-lang/)

[简体中文](./README.md) | **English**

> A lightweight, cross-platform desktop reader for Markdown and Org-mode documents.

---

## Overview

**irislet** is a desktop document viewer built around one idea: *reading*. It is powered by [Tauri 2](https://tauri.app) and [Vue 3](https://vuejs.org), rendering through the system's native webview, so it starts fast and stays small. There are no editor menus, no formatting toolbar, no project tree — just one job:

**Render Markdown and Org files cleanly.**

- Supports both **Markdown** (via `quikdown`) and **Org-mode** (via the `uniorg` pipeline)
- Three ways to open a document: the file dialog, drag-and-drop, or launching from your file manager / command line
- A sidebar keeps the files you opened recently, one click away
- Light, dark, and follow-system themes, all driven by CSS variables
- Fully local: documents are read and rendered on your machine, and the app makes no network requests

| Meta | Value |
| --- | --- |
| App name | irislet |
| Version | 0.1.0 |
| Identifier | `com.mingsiamz.irislet` |
| License | MIT |
| Repository | [github.com/MingsiAmz/irislet](https://github.com/MingsiAmz/irislet) |

## Features

### Opening documents

- **File dialog** — pick a `.md`, `.markdown`, or `.org` file through the native OS dialog
- **Drag and drop** — drop a file onto the window; a dashed outline highlights while a drag is in progress
- **Open externally** — after installation, double-click a document in your file manager, or run `irislet <path>` from a terminal

### Reading experience

- **Two rendering engines** — Markdown goes through `quikdown` for speed; Org-mode goes through a `unified` pipeline (`uniorg-parse` → `uniorg-rehype` → `rehype-stringify`)
- **Careful typography** — dedicated styling for headings, paragraphs, lists, blockquotes, code blocks, tables, images, horizontal rules, and task-list states (`.todo` / `.done`)
- **Recent files** — the sidebar lists previously opened documents by file name; entries that no longer resolve are dropped automatically when a read fails
- **Theme switching** — light / dark / follow-system, persisted in `localStorage` and updated live when the OS theme changes

### Engineering

- Everything runs locally; no server, no telemetry, no network access at runtime
- File access is constrained through Tauri **capabilities** — read Markdown/Org text, write only inside the app data directory
- Release builds enable `lto`, `opt-level = 3`, `codegen-units = 1`, and `strip` to minimize artifact size

## Tech Stack

| Layer | Technology | Version |
| --- | --- | --- |
| Desktop framework | Tauri | 2.12 |
| UI framework | Vue (`<script setup>`) | 3.5 |
| Build tooling | Vite / @vitejs/plugin-vue | 8.3 / 6.0 |
| Frontend language | JavaScript (ESM) | — |
| Backend language | Rust (edition 2024) | 1.85+ |
| Markdown renderer | quikdown | 1.3 |
| Org renderer | unified / uniorg-parse / uniorg-rehype / rehype-stringify | 11 / 3.2 / 2.2 / 10 |
| Tauri plugins | dialog / fs / opener / cli | 2.x |

## Prerequisites

### General

| Dependency | Minimum | Notes |
| --- | --- | --- |
| Node.js | `^20.19.0 \|\| >=22.12.0` | Enforced by Vite 8's `engines` field |
| npm | 10+ | pnpm or yarn work as well |
| Rust | stable (edition 2024 support, i.e. 1.85+) | Install via [rustup](https://rustup.rs) |

> Developed and verified on Node.js v24.21.0 / npm 11.19.0 / Rust 1.100.0.

### Platform dependencies

<details>
<summary><b>Windows</b></summary>

- [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) (MSVC v143 + Windows SDK)
- [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (bundled with Windows 11; install separately on Windows 10)

</details>

<details>
<summary><b>macOS</b></summary>

```bash
xcode-select --install   # Xcode Command Line Tools
```

</details>

<details>
<summary><b>Linux</b></summary>

```bash
sudo apt install libwebkit2gtk-4.1-dev build-essential curl wget file \
  libxdo-dev libssl-dev libayatana-appindicator3-dev librsvg2-dev
```

</details>

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Start the development environment

```bash
npm run tauri dev
```

This boots the Vite dev server on a fixed port (`1420`, `strictPort`), compiles the Rust backend, and launches the desktop app with frontend hot module replacement and Rust hot reload both active.

> Use `npm run dev` when you only want to iterate on the UI. A plain browser has no Tauri APIs, though, so file access and drag-and-drop will not work.

### 3. Build artifacts

```bash
npm run tauri build
```

- Vite bundles the frontend into `dist/`
- Rust compiles in release mode and produces installers (Windows `.msi` / `.exe`, macOS `.dmg` / `.app`, Linux `.deb` / `.AppImage`, depending on the target platform and `bundle.targets`)
- Artifacts land in `src-tauri/target/release/bundle/`

## npm Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server at `http://localhost:1420` |
| `npm run build` | Build the frontend into `dist/` |
| `npm run preview` | Preview the built frontend from `dist/` |
| `npm run tauri dev` | Run the full Tauri desktop development environment |
| `npm run tauri build` | Build the frontend and bundle the desktop app |
| `npm run tauri <sub>` | Pass through any Tauri CLI subcommand (e.g. `tauri icon`, `tauri info`) |

## Project Structure

```text
irislet/
├── index.html                  # Frontend entry HTML
├── vite.config.js              # Vite config (fixed port 1420, ignores src-tauri)
├── package.json                # Dependencies and scripts
├── public/                     # Static assets (tauri.svg / vite.svg)
├── dist/                       # Frontend build output (generated by vite build)
├── drag-test.md                # Sample document for testing drag-and-drop
└── src/                        # ── Frontend ──
    ├── main.js                 # Vue app entry, mounts the App component
    ├── App.vue                 # Main UI: sidebar, reading pane, drag & theme logic
    └── assets/
        ├── render.js           # Rendering pipeline: renderMarkdown() / renderOrg()
        ├── save.js             # Recent-file persistence: savePath() / loadPath() / removePath()
        ├── theme.js            # Theme logic: resolveDark() / applyTheme() / toggleTheme()
        └── theme.css           # Global styles and light/dark CSS variables
└── src-tauri/                  # ── Rust backend ──
    ├── src/
    │   ├── main.rs             # Desktop binary entry point
    │   └── lib.rs              # Tauri builder, plugin registration, take_opened_file command
    ├── capabilities/
    │   ├── default.json        # Main window permissions (fs / dialog / opener)
    │   └── desktop.json        # Desktop-only CLI plugin permissions
    ├── tauri.conf.json         # Window config, file associations, bundle settings
    ├── Cargo.toml              # Rust crate dependencies and release profile
    └── gen/android/            # Scaffold generated by `tauri android init` (experimental)
```

## Implementation Notes

### Rendering pipeline

`src/assets/render.js` uses a different strategy per format:

- **Markdown** — `quikdown(source)` returns an HTML string synchronously: fast, no async pipeline needed.
- **Org-mode** — `unified().use(parseOrg).use(uniorg2rehype).use(stringify)` processes asynchronously; the final `String(file)` yields the HTML.

In `src/App.vue`, `filterExt(path)` picks the renderer by extension: `.org` goes to the Org pipeline, everything else to Markdown.

### Three ways to open a file

1. **Dialog** — `open()` from `@tauri-apps/plugin-dialog` → `readTextFile()` → render
2. **Drag and drop** — Tauri's native `dragDropEnabled` plus `getCurrentWebview().onDragDropEvent()`; the extension is validated before the file is opened
3. **External launch** — on non-macOS platforms the Rust side reads the first CLI argument into the `OpenedFile` state and hands it to the frontend through the `take_opened_file` command and the `opened-file` event

### Recent-file persistence

`src/assets/save.js` stores the recent paths as a JSON array in `path.json` inside the app data directory:

- Windows: `%APPDATA%\com.mingsiamz.irislet\path.json`
- macOS: `~/Library/Application Support/com.mingsiamz.irislet/path.json`
- Linux: `~/.local/share/com.mingsiamz.irislet/path.json`

The sidebar displays names via `getFileNameWithoutExt()`. Clicking an entry resolves the full path from the file name; if the read fails, `removePath()` prunes the stale entry.

### Theming

`src/assets/theme.css` defines two sets of CSS variables (`--bg`, `--text`, `--accent`, `--code-bg`, …) toggled through `<html data-theme="...">`. `theme.js` resolves the effective state (querying `prefers-color-scheme` when set to `system`), persists the choice in `localStorage`, and listens for OS theme changes.

## Permission Model

File access is declared minimally in `src-tauri/capabilities/default.json`:

| Permission | Allowed scope |
| --- | --- |
| `fs:allow-read-text-file` | `$APPDATA/**`, `**/*.md`, `**/*.markdown`, `**/*.org` |
| `fs:allow-write-text-file` | `$APPDATA/**` (used only to persist `path.json`) |
| `fs:allow-exists` / `fs:allow-mkdir` | `$APPDATA`, `$APPDATA/**` |
| `dialog:allow-open` | Opening the file dialog |
| `opener:default` | Handing links / files to the system default program |

In other words: **the app can read Markdown and Org text files, but can only write to its own app data directory** — it cannot modify your documents.

## Known Limitations

- **Read-only** — viewing and rendering are supported; editing, saving, and exporting are not
- **Extension support** — only `md`, `markdown`, and `org` are recognized
- **Duplicate names** — the sidebar matches paths by file name (without extension), so same-named files in different folders collide in the list, and the first match wins on lookup
- **CSP disabled** — `tauri.conf.json` sets `"csp": null`; the rendered HTML comes from local files, but no content security policy is layered on top
- **macOS external open** — CLI argument parsing is currently enabled only on non-macOS platforms (macOS relies on the system open event)
- **Mobile** — `src-tauri/gen/android` is only the scaffold produced by `tauri android init`; it is neither adapted nor verified, so please do not treat it as a supported platform

## Roadmap

Planned directions — contributions welcome:

- Document editing with auto-save
- Directory tree / multi-level file browsing
- Full-text search
- Relative-path resolution for images and attachments inside the app
- Syntax highlighting for code blocks

## Contributing

1. Fork the repository and create a branch: `git checkout -b feature/your-feature`
2. Install dependencies and verify your setup: `npm install && npm run tauri dev`
3. Keep commit messages clear and follow the existing style (frontend JavaScript + ESM, backend Rust)
4. Open a pull request describing the motivation for the change and how you verified it

Recommended dev setup: VS Code with [Vue - Official](https://marketplace.visualstudio.com/items?itemName=Vue.volar), [Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode), and [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer).

## License

Released under the [MIT License](./LICENSE). Copyright © 2026 MingsiAmz.

## Links

- [Tauri documentation](https://tauri.app/start/)
- [Tauri v2 platform prerequisites](https://tauri.app/start/prerequisites/)
- [Vue 3 documentation](https://vuejs.org/)
- [quikdown](https://github.com/nulldown/quikdown)
- [uniorg](https://github.com/ethercrow/uniorg)
