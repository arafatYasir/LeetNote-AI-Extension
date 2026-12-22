# AGENTS.md

Chrome Manifest V3 extension (vanilla TypeScript + Vite, no framework) that reads the active LeetCode problem/solution and asks Gemini for structured study notes. There are no tests, lint, CI, or formatter configs — `tsc` is the only static check.

## Commands

- `npm.cmd run build` — runs `tsc` (typecheck only, `noEmit`) then `vite build` into `dist/`. Use `npm.cmd` on this machine; `npm.ps1` is blocked by PowerShell execution policy.
- `npm.cmd run dev` — Vite dev server for the popup UI only. It does **not** produce an installable extension.
- Verify changes by `npm.cmd run build`, then load/reload `dist/` via `chrome://extensions` (Developer mode → Load unpacked). Popup code reloads on reopen; after content-script changes also reload the extension and refresh the LeetCode tab.

## Architecture

- `src/main.ts` — popup controller/entrypoint. All element lookups go through `getElement()`, which throws if an id is missing: any DOM change in `index.html` must keep ids in sync (and vice versa). Loads `src/style.css`.
- `src/content.ts` — content script injected only on `https://leetcode.com/problems/*`. Scrapes title (`h1[data-e2e-locator="question-title"] > a`) and statement (`div[data-track-load="description_content"]`), waits up to 5s for them by default, and answers `{ type: "GET_PROBLEM" }` runtime messages with `ProblemResult`.
- `src/problem.ts` — popup → tab messaging (`chrome.tabs.sendMessage`).
- `src/editorCode.ts` — injects `readMonacoCode` into the page's `MAIN` world via `chrome.scripting.executeScript` to read `window.monaco`. The injected function is serialized: it must remain self-contained (no imports or outer-scope references). It selects the first Monaco model whose language is not `plaintext`.
- `src/gemini.ts` — direct `fetch` to `https://generativelanguage.googleapis.com/...` using the stored key in the `x-goog-api-key` header; model is hardcoded as `gemini-3.5-flash-lite`. 30s `AbortController` timeout.
- `src/storage.ts` — API key persisted in `chrome.storage.local` under `geminiApiKey`.
- `src/prompt.ts` — prompt construction plus two schemas that must stay in sync: `RESPONSE_SCHEMA` (Gemini's uppercase OpenAPI-style schema) and `GeneratedNoteSchema` (zod). If note fields change, also update `renderNote` in `src/main.ts`, which only renders for `verdict === "looks_correct"`; other verdicts display `issues`.

## Build/packaging gotchas

- `public/manifest.json` is copied verbatim into `dist/`. Never edit `dist/` — it is generated and gitignored.
- `vite.config.ts` has fixed entries: `popup` → `index.html`, `content` → `src/content.ts`, with `entryFileNames: '[name].js'`. The manifest expects `index.html` and `content.js`, so do not rename these entries.
- Adding an API host or model endpoint requires updating `host_permissions` in `public/manifest.json` (currently only the Gemini API host) as well as `src/gemini.ts`.
- Popup URL validation (`isLeetCodeProblemUrl`) only accepts exact `/problems/<slug>` pages; content script matches `/problems/*`. Popup data is cached at open time and has no refresh button — reopen the popup to re-read.

## TypeScript constraints

`verbatimModuleSyntax` is on: use `import type` for type-only imports. `erasableSyntaxOnly` is on: no enums, namespaces, or constructor parameter properties. `noUnusedLocals`/`noUnusedParameters` fail the build.
