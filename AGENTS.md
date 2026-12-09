# AGENTS.md

Mermaid Walkthrough is an Obsidian community plugin in plain JavaScript with no build step. The `main.js`, `styles.css` and `manifest.json` in the repo root are what gets released, and every release goes through the Obsidian plugin review. These rules cover that review and [Obsidian's plugin guidelines](https://docs.obsidian.md/plugins/releasing/guidelines). If a change needs to break one, stop and ask.

## Rules

### Build and dependencies

- Don't add a build step, TypeScript or a `package.json`. Edit the root files directly.
- Only require `obsidian` and `@codemirror/*`. Don't use Node or Electron APIs: they crash on mobile.
- Keep `release.yml` attesting and uploading `main.js` and `styles.css` unchanged from checkout.

### Security and network

- Don't make network calls: no `fetch`, XHR, `WebSocket`, `requestUrl` or `import()`, and no remote URLs in JS or CSS.
- Don't use `eval`, `new Function`, `atob`/`btoa`, encoded blobs or minified code.
- Don't use `innerHTML`, `outerHTML` or `insertAdjacentHTML`. Use `createEl`/`createDiv`/`createSpan`, and `el.empty()` to clear.

### Vault

- Read only: `read`/`cachedRead`, lookups and `vault.on`. Ask before any write, delete or rename, since it adds a review disclosure.
- Look files up with `getFileByPath`/`getAbstractFileByPath`, not by looping over `getFiles()`.
- Use the Vault API, not `vault.adapter`. Run built or user-given paths through `normalizePath()`.

### App, workspace and lifecycle

- Use `this.app`, never the global `app` or `window.app`.
- Don't use `globalThis`. Use `window`, or `activeWindow` for popout windows.
- Use `getActiveViewOfType()` or `workspace.activeEditor`, not `workspace.activeLeaf`.
- Don't keep references to views. Find them with `getLeavesOfType()`.
- Clean up with `registerEvent`, `registerDomEvent` and `registerInterval`. Don't detach leaves in `onunload`.
- To change an editor extension, mutate the registered array and call `workspace.updateOptions()`.

### Commands

- Don't set default hotkeys.
- Use `callback` when a command always runs, `checkCallback` when it depends on state, and `editorCallback` when it needs an editor.

### UI text

- Use sentence case everywhere: settings, commands, buttons and notices.
- In settings, use no top-level heading, keep "settings" out of headings, and add `setHeading()` sections only when there's more than one. Don't use `<h1>`/`<h2>`.

### Code

- Use `const`/`let`, never `var`. Prefer `async`/`await` to `.then()` chains.
- Use `console.error` only. No `console.log`, `debug`, `info` or `warn`.
- Don't use regex lookbehind (`(?<=`, `(?<!`), which iOS before 16.4 doesn't support.

### CSS and styling

- Don't use `:has()` (it triggers broad selector invalidation) or `@import`. Toggle a class or `hidden` from JS instead.
- Put colors and looks in `styles.css` with Obsidian's CSS variables. In JS, set only computed geometry, either as an inline style or a CSS variable.
- Scope every selector to `mw-` classes. Don't restyle `body`, `:root` or Obsidian's UI.

### Manifest

- Keep `id` as `mermaid-walkthrough`. Don't put "Obsidian" or "Plugin" in `name` or `description`, and end the description with a period.
- `version` is `x.y.z` and must equal the release tag. Update `versions.json` when `minAppVersion` changes.

## Before you finish

Run these greps. Each should print nothing:

```sh
grep -nE 'fetch\(|XMLHttpRequest|WebSocket|EventSource|requestUrl|sendBeacon|import\(|https?://' main.js
grep -nE 'eval\(|new Function|atob\(|btoa\(|document\.write|innerHTML|outerHTML|insertAdjacentHTML' main.js
grep -nE 'vault\.(modify|create|delete|trash|rename|process|append|copy|getFiles)|\.adapter\b|processFrontMatter' main.js
grep -nE 'require\(' main.js | grep -vE '"obsidian"|"@codemirror/'
grep -nE '\bglobalThis\b|(^|[^.[:alnum:]_$])app\.|window\.app|activeLeaf|\bvar |console\.(log|debug|info|warn)|hotkeys:|\.detach\(|\(\?<[=!]|createEl\("h[1-6]"' main.js
grep -nE ':has\(|@import' styles.css
```

Then run `node --check main.js`.
