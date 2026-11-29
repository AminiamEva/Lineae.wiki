# Getting Started (English)

[中文](Getting-Started) · **English**

## Use online

Open <http://lineae.aminiam.com/>. This is the version automatically deployed from `main` after every CI pass; nothing to install and no local TeX distribution required.

## Desktop (Windows / macOS / Linux)

Download the latest release (currently **v0.2.3**) from [Releases](https://github.com/AminiamEva/Lineae/releases):

| Platform | Artifacts |
| --- | --- |
| Windows x64 | Offline installer / portable ZIP |
| macOS Apple Silicon | DMG / app ZIP (ad-hoc signed) |
| Linux x86_64 | AppImage / Debian package |

The desktop app bundles LuaLaTeX and opens documents in the **native typesetting workspace** by default: pages are rendered by real LuaLaTeX and you edit text, math, tables, and TikZ drawings directly on the rendered result. See [Desktop](Desktop-en).

## Run locally (web)

### Requirements

- Node.js and npm
- A modern browser (recent Chromium or Firefox)
- Python 3 or any static HTTP server

### Build

```bash
git clone https://github.com/AminiamEva/Lineae.git
cd Lineae
npm ci
npm run build
```

`npm run build` bundles `apps/web/src/main.js` into `apps/web/editor.mjs` with esbuild. The bundle is a build artifact and is not committed.

### Prepare MathLive

MathLive ships as a separate browser asset and must be placed in `apps/web/vendor/mathlive`:

```bash
archive="$(npm pack mathlive@0.108.0 --silent)"
mkdir -p apps/web/vendor/mathlive
tar -xzf "$archive" -C apps/web/vendor/mathlive --strip-components=1 package/mathlive.min.js package/fonts
rm "$archive"
```

### Start a local server

```bash
python3 -m http.server 8000 --directory apps/web
```

Then open <http://localhost:8000>.

> Do not double-click `apps/web/index.html`. The page uses ES modules and `fetch`; the browser's same-origin policy blocks them under `file://`.

## First steps

1. The app opens on the **start page**, where you can create a document from the blank template catalog, or open an existing `.tex` file or project.
2. Edit text, math, and tables directly; constructs the web app does not support are kept as source blocks, visible in Source mode.
3. `Ctrl+S` (macOS: `Cmd+S`) saves. If the browser supports the File System Access API the file is written back, otherwise it falls back to a download.
4. Create or open a **project** to manage multi-file documents: sidebar file tree, `\include`/`\input` navigation, and outline jumps. See [Features](Features-en).
5. Use "Export YAML / Import YAML" to back up or move your interface and shortcut configuration. See [Configuration](Configuration-en).

## Next steps

- [Features](Features-en): what can be edited directly today.
- [LaTeX Support](LaTeX-Support-en): check whether your document's syntax is in the supported subset.
- [Shortcuts](Shortcuts-en): math input relies heavily on shortcuts.
