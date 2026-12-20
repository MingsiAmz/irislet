<script setup>
import { open } from "@tauri-apps/plugin-dialog";
import { readTextFile } from "@tauri-apps/plugin-fs";
import { renderMarkdown, renderOrg } from "./assets/render.js";
import { ref, onMounted } from "vue";
import {
    savePath,
    loadPath,
    getFileNameWithoutExt,
    removePath,
} from "./assets/save.js";
import { resolveDark, applyTheme, toggleTheme } from "./assets/theme.js";
import { invoke } from "@tauri-apps/api/core";
import { listen } from "@tauri-apps/api/event";
import { getCurrentWebview } from "@tauri-apps/api/webview";

const content = ref("");
const filePath = ref("");
const fileNames = ref([]);
const theme = ref("system");
const isDragging = ref(false);
const visibleSideBar = ref(false);

async function openFile() {
    const selected = await open({
        multiple: false,
        directory: false,
        filters: [
            {
                name: "Markdown / Org",
                extensions: ["md", "markdown", "org"],
            },
        ],
    });
    if (!selected) return;
    const path = selected;
    filePath.value = path;
    try {
        await savePath(path);
    } catch (e) {
        console.error("failed to save recent file path:", e);
    }
    await refreshFileNames();
    await filterExt(path);
}

async function filterExt(path) {
    const text = await readTextFile(path);
    const ext = path.split(".").pop()?.toLowerCase();
    if (ext == "org") {
        content.value = await renderOrg(text);
    } else {
        content.value = await renderMarkdown(text);
        console.log(content.value);
    }
}

async function refreshFileNames() {
    fileNames.value = await getFileNameWithoutExt();
}

async function openPath(path) {
    filePath.value = path;
    try {
        await savePath(path);
    } catch (e) {
        console.error("failed to save:", e);
    }
    await refreshFileNames();
    await filterExt(path);
}

async function update(displayName) {
    let list = await loadPath();
    let target = list.find((p) => {
        let n = p.split(/[\\/]/).pop() || "";
        return n === displayName || n.replace(/\.[^.]+$/, "") === displayName;
    });
    if (!target) {
        await refreshFileNames();
        return;
    }
    try {
        await filterExt(target);
    } catch {
        await removePath(target);
        await refreshFileNames();
    }
}

function onToggleTheme() {
    toggleTheme(theme);
}

const SUPPORTED_EXTS = ["md", "markdown", "org"];

async function dragging(paths) {
    if (!paths || paths.length == 0) return;
    const path = paths[0];
    const ext = path.split(".").pop()?.toLowerCase();
    if (!ext || !SUPPORTED_EXTS.includes(ext)) {
        console.warn("unsupported file type:", ext);
        isDragging.value = false;
        return;
    }
    isDragging.value = false;
    try {
        await openPath(path);
    } catch (e) {
        console.error("failed to open dropped file:", e);
    }
}

function toggleSideBar() {
    visibleSideBar.value = !visibleSideBar.value;
}

onMounted(async () => {
    refreshFileNames();
    const saved = localStorage.getItem("theme");
    if (saved) theme.value = saved;
    applyTheme(theme);
    window
        .matchMedia("(prefers-color-scheme: dark)")
        .addEventListener("change", () => {
            if (theme.value == "system") applyTheme(theme);
        });
    const opened = await invoke("take_opened_file");
    if (opened) await openPath(opened);
    await listen("opened-file", (e) => openPath(e.payload));
    // Listens for files dropped into the window
    await getCurrentWebview().onDragDropEvent((e) => {
        const payload = e.payload;
        if (payload.type === "enter" || payload.type === "over") {
            isDragging.value = true;
        } else if (payload.type === "drop") {
            isDragging.value = false;
            dragging(payload.paths || []);
        } else {
            isDragging.value = false;
        }
    });
});
</script>

<template>
    <div
        id="main"
        @dragover.prevent
        @dragenter.prevent
        @dragleave.prevent
        @drop.prevent
        :class="{ 'drag-over': isDragging, 'side-hidden': visibleSideBar }"
    >
        <div class="container">
            <div id="side-menu">
                <button id="btn-start-file" @click="openFile">打开文件</button>
                <nav
                    id="file-names"
                    v-for="(name, i) in fileNames"
                    @click="update(name)"
                    :key="i"
                >
                    {{ name }}
                </nav>
                <button
                    id="theme-toggle"
                    class="theme-btn"
                    @click="onToggleTheme"
                >
                    <span v-if="theme == 'system'">A</span>
                    <span v-else-if="theme == 'light'">☀</span>
                    <span v-else>☾</span>
                </button>
            </div>
            <div id="content" v-html="content"></div>
        </div>

        <button id="toggle-visible-side" @click="toggleSideBar">
            <span v-if="!visibleSideBar"><</span>
            <span v-else>></span>
        </button>
    </div>
</template>

<style scoped>
* {
    transition: all 0.5s ease-in-out;
}

#main {
    display: flex;
    flex-direction: column;
    height: 100vh;
    padding: 16px;
    gap: 12px;
}

#main.drag-over {
    outline: 2px dashed var(--accent);
    outline-offset: -2px;
}

.container {
    flex: 1;
    display: flex;
    gap: 16px;
    min-height: 0;
    max-height: 100%;
}

#side-menu {
    width: var(--sidebar-w);
    flex-shrink: 0;
    display: flex;
    flex-direction: column;
    gap: 6px;
    padding: 10px;
    padding-top: 50px;
    background: var(--bg-elevated);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    box-shadow: var(--shadow);
    overflow: auto;
    transition:
        width 0.25s ease,
        padding 0.25s ease,
        opacity 0.25s ease,
        background 0.25s ease,
        border-color 0.25s ease;
    min-height: 0;
}

.side-hidden #side-menu {
    width: 0;
    padding: 0;
    opacity: 0;
    border: none;
    pointer-events: none;
}

#side-menu > * {
    flex-shrink: 0;
}

#side-menu > #btn-start-file {
    position: fixed;
    top: 5px;
    left: 0px;
    transform: translate(20%, 50%);
    width: 190px;
    height: 40px;
}

#side-menu button {
    appearance: none;
    border: none;
    cursor: pointer;
    padding: 9px 12px;
    border-radius: 8px;
    font-size: 13px;
    font-weight: 600;
    color: #fff;
    background: var(--accent);
    transition:
        filter 0.15s ease,
        transform 0.1s ease;
}

#side-menu button:hover {
    filter: brightness(1.08);
}

#side-menu button:active {
    transform: scale(0.98);
}

#file-names {
    cursor: pointer;
    padding: 7px 10px;
    border-radius: 7px;
    font-size: 13px;
    color: var(--text-muted);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    transition:
        background 0.15s ease,
        color 0.15s ease;
}

#file-names:hover {
    background: var(--bg-hover);
    color: var(--text);
}

#file-names:active {
    background: var(--bg-active);
}

#content {
    flex: 1;
    overflow-y: auto;
    padding: 32px 40px;
    background: var(--bg-elevated);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    box-shadow: var(--shadow);
    line-height: 1.75;
    font-size: 15px;
    color: var(--text);
    word-break: break-word;
    overflow-wrap: anywhere;
    transition:
        background 0.25s ease,
        border-color 0.25s ease;
}

#side-menu #theme-toggle {
    margin-top: auto;
}

#toggle-visible-side {
    position: fixed;
    left: calc(var(--sidebar-w) + 16px + 12px);
    top: 45%;
    transform: translate(-80%, -50%);
    z-index: 100;
    width: 18px;
    height: 56px;
    border: 1px solid var(--border);
    border-radius: 0 8px 8px 0;
    background: grey;
    color: var(--text-muted);
    cursor: pointer;
    font-size: 11px;
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0.4;
    transition:
        left 0.3s ease,
        transform 0.3s ease,
        opacity 0.15s ease;
}

#toggle-visible-side:hover {
    opacity: 1;
    color: var(--text);
}

.side-hidden #toggle-visible-side {
    left: 0;
    border-radius: 0 8px 8px 0;
    transform: translate(-60%, -50%);
}

.side-hidden #toggle-visible-side:hover {
    transform: translate(-10%, -50%);
}

#side-menu #toggle-visible-side {
    transition: 0.25s;
    background-color: darkslategray;
    position: absolute;
    opacity: 0;
    width: 5px;
    height: 125px;
    left: 252px;
    top: 45%;
    transform: translate(100%, -50%);
    transform: scale(0.5);
}

#side-menu:hover #toggle-visible-side {
    opacity: 0.5;
}

.theme-btn {
    position: fixed;
    left: 24px;
    bottom: 24px;
    z-index: 100;
    width: 40px;
    height: 40px;
    padding: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 16px;
    line-height: 1;
    cursor: pointer;
    color: var(--text);
    background: var(--bg-elevated);
    border: 1px solid var(--border);
    border-radius: 50%;
    box-shadow: var(--shadow);
    transition:
        transform 0.15s ease,
        background 0.25s ease,
        box-shadow 0.15s ease;
    opacity: 0.1;
    transform: scale(0.5) translate(-80%, 80%);
}

.theme-btn:hover {
    opacity: 1;
    background: var(--bg-active);
    transform: scale(1.08) rotate(-10deg);
}

.theme-btn:active {
    transform: scale(0.94);
}
</style>

<style>
#content p {
    display: block;
    margin: 0.8em 0;
    white-space: pre-line;
}

#content h1,
#content h2,
#content h3,
#content h4 {
    line-height: 1.3;
    font-weight: 700;
    margin: 1.6em 0 0.6em;
}

#content h1 {
    font-size: 1.9em;
    border-bottom: 1px solid var(--border);
    padding-bottom: 0.3em;
}

#content h2 {
    font-size: 1.5em;
    border-bottom: 1px solid var(--border);
    padding-bottom: 0.25em;
}

#content h3 {
    font-size: 1.25em;
}

#content h4 {
    font-size: 1.05em;
}

#content a {
    color: var(--accent);
    text-decoration: none;
}

#content a:hover {
    text-decoration: underline;
}

#content ul,
#content ol {
    padding-left: 1.6em;
    margin: 0.6em 0;
}

#content li {
    margin: 0.25em 0;
}

#content li > p {
    margin: 0.2em 0;
}

#content blockquote {
    margin: 1em 0;
    padding: 0.4em 1em;
    border-left: 4px solid var(--accent);
    background: var(--accent-soft);
    border-radius: 0 6px 6px 0;
    color: var(--text-muted);
}

#content img {
    max-width: 100%;
    border-radius: 8px;
}

#content hr {
    border: none;
    border-top: 1px solid var(--border);
    margin: 1.8em 0;
}

#content .todo,
#content span.todo {
    color: #e5484d;
    font-weight: 700;
}

#content .done,
#content span.done {
    color: #30a46c;
    font-weight: 700;
}

#content .quikdown-table {
    border-collapse: separate;
    border-spacing: 0;
    width: 100%;
    margin: 1.2em 0;
    font-size: 0.93em;
    border: 1px solid var(--border);
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
}

#content .quikdown-thead .quikdown-th {
    background: var(--bg-hover);
    font-weight: 600;
    text-align: left;
    padding: 10px 14px;
    border-bottom: 2px solid var(--border);
    border-right: 1px solid var(--border);
    white-space: nowrap;
}

#content .quikdown-tbody .quikdown-td {
    padding: 8px 14px;
    border-top: 1px solid var(--border);
    border-right: 1px solid var(--border);
    vertical-align: top;
    color: var(--text);
}

#content .quikdown-table .quikdown-tr > *:last-child {
    border-right: none;
}

#content .quikdown-tbody .quikdown-tr:nth-child(even) .quikdown-td {
    background: var(--bg-hover);
}

#content .quikdown-tbody .quikdown-tr:hover .quikdown-td {
    background: var(--accent-soft);
    transition: background 0.15s ease;
}

#content .quikdown-code {
    font-family: var(--font-mono);
    font-size: 0.88em;
    background: var(--code-bg);
    color: var(--accent);
    padding: 0.15em 0.45em;
    border-radius: 5px;
    border: 1px solid var(--border);
}

#content .quikdown-pre {
    background: var(--code-bg);
    border: 1px solid var(--border);
    border-radius: 10px;
    margin: 1.2em 0;
    padding: 16px 18px;
    overflow-x: auto;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
}

#content .quikdown-pre .quikdown-code {
    background: none;
    border: none;
    padding: 0;
    color: var(--text);
    font-size: 0.86em;
    line-height: 1.65;
    white-space: pre;
}

#content .quikdown-pre::-webkit-scrollbar {
    height: 8px;
}

#content .quikdown-pre::-webkit-scrollbar-thumb {
    background: var(--border);
    border-radius: 4px;
}
</style>
