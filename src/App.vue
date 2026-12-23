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
		return (
			n === displayName ||
			n.replace(/\.[^.]+$/, "") === displayName
		);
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
	window.matchMedia("(prefers-color-scheme: dark)").addEventListener(
		"change",
		() => {
			if (theme.value == "system") applyTheme(theme);
		},
	);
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
		:class="{
			'drag-over': isDragging,
			'side-hidden': visibleSideBar,
		}"
	>
		<div class="container">
			<div id="side-menu">
				<button id="btn-start-file" @click="openFile">
					打开文件
				</button>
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
					<span v-else-if="theme == 'light'"
						>☀</span
					>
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
	left: 0;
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
	opacity: 0;
	transition:
		left 0.3s ease,
		transform 0.3s ease,
		opacity 0.15s ease;
}

#toggle-visible-side:hover {
	opacity: 1;
	color: var(--text);
}

#main:has(#side-menu:hover) #toggle-visible-side {
	opacity: 0.4;
}

.side-hidden #toggle-visible-side {
	left: 0;
	opacity: 0.4;
	border-radius: 0 8px 8px 0;
	transform: translate(-60%, -50%);
}

.side-hidden #toggle-visible-side:hover {
	opacity: 1;
	transform: translate(-10%, -50%);
}

#setting {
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

.theme-btn {
    display: none;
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
