# irislet

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Tauri](https://img.shields.io/badge/Tauri-2.12-blue.svg)](https://tauri.app)
[![Vue](https://img.shields.io/badge/Vue-3.5-42b883.svg)](https://vuejs.org)
[![Vite](https://img.shields.io/badge/Vite-8-646cff.svg)](https://vite.dev)
[![Rust](https://img.shields.io/badge/Rust-edition%202024-orange.svg)](https://www.rust-lang.org/)

**简体中文** | [English](./README_EN.md)

> 一个轻量、跨平台的 Markdown / Org-mode 桌面阅读器。

---

## 简介

**irislet** 是一个专注于「阅读」的桌面文档查看器。它基于 [Tauri 2](https://tauri.app) + [Vue 3](https://vuejs.org) 构建，使用系统原生 WebView 渲染，启动快、体积小，没有编辑器的复杂功能——它只做一件事：**把 Markdown 和 Org 文件干净地呈现出来**。

- 同时支持 **Markdown**（`quikdown`）与 **Org-mode**（`uniorg` 解析管线）两种格式
- 三种打开方式：文件对话框选择、拖拽到窗口、从系统文件管理器 / 命令行直接打开
- 侧边栏保留最近打开过的文件，一键切换
- 亮色 / 暗色 / 跟随系统三种主题，样式基于 CSS 变量
- 纯本地应用：所有文档都在本机读取与渲染，不产生任何网络请求

| 项目信息 | 值 |
| --- | --- |
| 应用名 | irislet |
| 版本 | 1.0.0 |
| 应用标识 | `com.mingsiamz.irislet` |
| 许可证 | MIT |
| 仓库 | [github.com/MingsiAmz/irislet](https://github.com/MingsiAmz/irislet) |

## 功能特性

### 打开文档

- **文件对话框**：通过系统原生对话框选择 `.md` / `.markdown` / `.org` 文件
- **拖拽打开**：直接把文件拖进窗口即可打开，拖拽过程中窗口显示虚线高亮边框
- **外部打开**：安装后可在系统文件管理器中双击文档，或在命令行执行 `irislet <文件路径>` 直接打开

### 阅读体验

- **双格式渲染**：Markdown 使用 `quikdown` 快速转换；Org-mode 使用 `unified` 管线（`uniorg-parse` → `uniorg-rehype` → `rehype-stringify`）
- **完整的排版细节**：标题、段落、列表、引用块、代码块、表格、图片、分隔线、任务列表勾选状态（`.todo` / `.done`）均有专门样式
- **最近文件列表**：侧边栏列出历史打开过的文档（按文件名显示），失效条目会在读取失败时自动移除
- **主题切换**：亮色 / 暗色 / 跟随系统，选择结果保存在 `localStorage`，系统主题变化时自动跟随

### 工程特性

- 前后端完全本地化，运行期不依赖任何服务器
- 通过 Tauri **capabilities** 精确约束文件访问范围（只读 Markdown/Org 文本，只写应用数据目录）
- Release 构建开启 `lto` + `opt-level = 3` + `codegen-units = 1` + `strip`，产物体积最小化

## 技术栈

| 层级 | 技术 | 版本 |
| --- | --- | --- |
| 桌面框架 | Tauri | 2.12 |
| 前端框架 | Vue（`<script setup>`） | 3.5 |
| 构建工具 | Vite / @vitejs/plugin-vue | 8.3 / 6.0 |
| 前端语言 | JavaScript（ESM） | — |
| 后端语言 | Rust（edition 2024） | 1.85+ |
| Markdown 渲染 | quikdown | 1.3 |
| Org 渲染 | unified / uniorg-parse / uniorg-rehype / rehype-stringify | 11 / 3.2 / 2.2 / 10 |
| Tauri 插件 | dialog / fs / opener / cli | 2.x |

## 环境要求

### 通用

| 依赖 | 最低版本 | 说明 |
| --- | --- | --- |
| Node.js | `^20.19.0 \|\| >=22.12.0` | 由 Vite 8 的 `engines` 约束 |
| npm | 10+ | 或使用 pnpm / yarn |
| Rust | stable（edition 2024 支持，即 1.85+） | 通过 [rustup](https://rustup.rs) 安装 |

> 本项目在 Node.js v24.21.0 / npm 11.19.0 / Rust 1.100.0 环境下开发与验证。

### 平台依赖

<details>
<summary><b>Windows</b></summary>

- [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)（含 MSVC v143 与 Windows SDK）
- [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)（Windows 11 已内置；Windows 10 需单独安装）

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

## 快速开始

### 1. 安装依赖

```bash
npm install
```

### 2. 启动开发环境

```bash
npm run tauri dev
```

该命令会先启动 Vite 开发服务器（固定端口 `1420`，`strictPort`），再编译并运行 Rust 后端，前端热更新与 Rust 热重载同时生效。

> 仅调试前端 UI 时可以用 `npm run dev`，但纯浏览器环境没有 Tauri API，文件读写、拖拽等能力会失效。

### 3. 构建产物

```bash
npm run tauri build
```

- 前端先由 Vite 打包到 `dist/`
- Rust 以 release 模式编译并生成安装包（Windows `.msi` / `.exe`，macOS `.dmg` / `.app`，Linux `.deb` / `.AppImage` 等，取决于目标平台与 `bundle.targets`）
- 安装包位于 `src-tauri/target/release/bundle/`

## npm 脚本

| 命令 | 说明 |
| --- | --- |
| `npm run dev` | 启动 Vite 开发服务器（`http://localhost:1420`） |
| `npm run build` | 构建前端静态资源到 `dist/` |
| `npm run preview` | 本地预览 `dist/` 构建产物 |
| `npm run tauri dev` | 启动完整的 Tauri 桌面开发环境 |
| `npm run tauri build` | 构建前端并打包桌面应用 |
| `npm run tauri <sub>` | 透传任意 Tauri CLI 子命令（如 `tauri icon`、`tauri info`） |

## 项目结构

```text
irislet/
├── index.html                  # 前端入口 HTML
├── vite.config.js              # Vite 配置（固定端口 1420，忽略 src-tauri 监听）
├── package.json                # 依赖与脚本
├── public/                     # 静态资源（tauri.svg / vite.svg）
├── dist/                       # 前端构建产物（由 vite build 生成）
├── drag-test.md                # 拖拽功能验证用示例文档
└── src/                        # ── 前端源码 ──
    ├── main.js                 # Vue 应用入口，挂载 App 组件
    ├── App.vue                 # 主界面：侧边栏、阅读区、拖拽与主题交互
    └── assets/
        ├── render.js           # 渲染管线：renderMarkdown() / renderOrg()
        ├── save.js             # 最近文件持久化：savePath() / loadPath() / removePath()
        ├── theme.js            # 主题逻辑：resolveDark() / applyTheme() / toggleTheme()
        └── theme.css           # 全局样式与亮/暗主题 CSS 变量
└── src-tauri/                  # ── Rust 后端 ──
    ├── src/
    │   ├── main.rs             # 桌面端二进制入口
    │   └── lib.rs              # Tauri Builder、插件注册、take_opened_file 命令
    ├── capabilities/
    │   ├── default.json        # 主窗口权限（fs / dialog / opener）
    │   └── desktop.json        # 桌面端 CLI 插件权限
    ├── tauri.conf.json         # 窗口配置、文件关联、bundle 设置
    ├── Cargo.toml              # Rust crate 依赖与 release profile
    └── gen/android/            # `tauri android init` 生成的移动端骨架（实验性）
```

## 实现说明

### 渲染管线

`src/assets/render.js` 对两种格式采用不同策略：

- **Markdown**：`quikdown(source)` 同步返回 HTML 字符串，速度快、无需异步管线。
- **Org-mode**：`unified().use(parseOrg).use(uniorg2rehype).use(stringify)` 异步处理，最终 `String(file)` 得到 HTML。

`src/App.vue` 中的 `filterExt(path)` 根据扩展名自动选择渲染器：`.org` 走 Org 管线，其余走 Markdown 管线。

### 三条打开路径

1. **文件对话框** → `open()`（`@tauri-apps/plugin-dialog`）→ `readTextFile()` → 渲染
2. **拖拽** → Tauri 原生 `dragDropEnabled` + `getCurrentWebview().onDragDropEvent()` → 校验扩展名后打开
3. **外部启动** → Rust 侧在非 macOS 平台读取首个命令行参数存入 `OpenedFile` 状态，并通过 `take_opened_file` 命令与 `opened-file` 事件交给前端

### 最近文件持久化

`src/assets/save.js` 将最近文件路径以 JSON 数组形式保存在应用数据目录下的 `path.json`：

- Windows：`%APPDATA%\com.mingsiamz.irislet\path.json`
- macOS：`~/Library/Application Support/com.mingsiamz.irislet/path.json`
- Linux：`~/.local/share/com.mingsiamz.irislet/path.json`

侧边栏通过 `getFileNameWithoutExt()` 提取文件名展示；点击条目时按文件名回查完整路径，若读取失败则调用 `removePath()` 清理该失效条目。

### 主题机制

`src/assets/theme.css` 定义亮色与暗色两套 CSS 变量（`--bg`、`--text`、`--accent`、`--code-bg` 等），通过 `<html data-theme="...">` 切换；`theme.js` 负责解析最终明暗状态（`system` 时读取 `prefers-color-scheme`）并写入 `localStorage`，同时监听系统主题变化事件。

## 权限模型

文件访问权限在 `src-tauri/capabilities/default.json` 中最小化声明：

| 权限 | 允许范围 |
| --- | --- |
| `fs:allow-read-text-file` | `$APPDATA/**`、`**/*.md`、`**/*.markdown`、`**/*.org` |
| `fs:allow-write-text-file` | `$APPDATA/**`（仅用于保存 `path.json`） |
| `fs:allow-exists` / `fs:allow-mkdir` | `$APPDATA`、`$APPDATA/**` |
| `dialog:allow-open` | 打开文件对话框 |
| `opener:default` | 使用系统默认程序打开链接 / 文件 |

即：**应用可以读取 Markdown / Org 文本文件，但只能写入自己的应用数据目录**，无法修改用户文档。

## 已知限制

- **只读**：目前仅支持阅读与渲染，暂不支持编辑、保存、导出
- **扩展名限制**：仅识别 `md`、`markdown`、`org`
- **同名文件**：侧边栏按文件名（不含扩展名）匹配路径，不同目录下同名文件在列表中会重名，且回查时命中首个匹配项
- **CSP 未启用**：`tauri.conf.json` 中 `"csp": null`，渲染结果来自本地文件转换，但未额外施加内容安全策略
- **macOS 外部打开**：命令行参数解析逻辑目前仅在非 macOS 平台启用（macOS 需依赖系统 open 事件）
- **移动端**：`src-tauri/gen/android` 仅为 `tauri android init` 生成的骨架，尚未做适配与验证，请勿视为受支持的平台

## 路线图

以下为计划中的方向，欢迎贡献：

- 文档编辑与自动保存
- 目录树 / 多级文件浏览
- 全文搜索
- 图片与附件资源在应用内的相对路径解析
- 代码高亮

## 参与贡献

1. Fork 本仓库并创建分支：`git checkout -b feature/your-feature`
2. 安装依赖并验证开发环境：`npm install && npm run tauri dev`
3. 保持提交信息清晰，代码遵循现有风格（前端 JavaScript + ESM，后端 Rust）
4. 提交 Pull Request，并在描述中说明变更动机与验证方式

开发环境推荐：VS Code + [Vue - Official](https://marketplace.visualstudio.com/items?itemName=Vue.volar) + [Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode) + [rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)。

## 许可证

本项目基于 [MIT License](./LICENSE) 开源，版权所有 © 2026 MingsiAmz。

## 相关链接

- [Tauri 官方文档](https://tauri.app/start/)
- [Tauri v2 平台依赖](https://tauri.app/start/prerequisites/)
- [Vue 3 文档](https://vuejs.org/)
- [quikdown](https://github.com/nulldown/quikdown)
- [uniorg](https://github.com/ethercrow/uniorg)
