# FAQ (English)

[中文](FAQ) · **English**

## Is Lineae real WYSIWYG?

It depends on the version:

- **Desktop**: pages are rendered by real LuaLaTeX, so what you see is what TeX compiled; you edit directly on the rendered pages. This is the project's closest form of true WYSIWYG.
- **Web**: the editing view uses JS typesetting calibrated against TeX engine profiles; line breaking and spacing are approximations. **Typesetting fidelity is a continuously pursued goal, not a fully delivered feature.**

## Do I need a TeX distribution?

- **Web**: no. It is a static web app — opening `.tex` files, editing, and exporting all happen in the browser.
- **Desktop**: usually not. The app bundles a pinned rtex 0.0.8 (including its TeX assets, SHA-256 verified). If a local TeX Live exists, its LuaLaTeX is auto-detected (`RTEX_TEXLIVE_BIN` / `LINEAE_RTEX_PATH` can override); missing tools are reported and never silently substituted.

## Can I open my thesis directly?

Most common structures, yes. But Lineae recognises only a clearly defined LaTeX subset; the web app keeps custom packages and complex tables as source blocks rather than rendering them. The desktop native workspace is typeset by real LuaLaTeX and covers more constructs. Try a copy first and check the result against the source.

## Will it mangle my `.tex` file?

Opening and exporting without changes preserves the original source; parsing and editing checkpoints keep untouched content byte-for-byte. Once you visually edit a supported block, that block is re-serialised, and whitespace, comments, or command spelling may change. Verify with version control or an external diff.

## Is there a PDF preview?

- **Desktop**: yes. The native workspace itself is LuaLaTeX-rendered pages; "Export clean PDF" is available only for a confirmed current frame, naming the source revision.
- **Web**: no. The web app does no real compilation.

## Are multi-file projects supported?

Yes. Create or open a project and use the sidebar file tree, `\\include` / `\\input` cross-file navigation, and project-wide outline jumps. Document / Source / Split modes work for both projects and single documents.

## Which LaTeX packages are supported?

It depends on the construct, not the package name. Lineae recognises syntax patterns — `booktabs` rules, `tblr` / `tabularx` / `longtable` source-range editing, selected AMS math environments, `\\includegraphics` inside `figure`, TikZ / CircuiTikZ drawings. The expansion of arbitrary packages cannot be reproduced in the browser. See [LaTeX Support](LaTeX-Support-en).

## How is the typesetting engine chosen?

The web app supports three engine profiles: LuaLaTeX (default), XeLaTeX, and pdfLaTeX. Explicit choices win; otherwise the source is scanned for clues (magic comments, engine primitives, packages like `xeCJK` / `luatexja`), and conflicting evidence falls back to the global default. The Engine panel can override the decision and show where conflicts are. See [Features](Features-en).

## Can I use it offline?

Yes. The desktop app runs fully offline, LuaLaTeX included. The web app is hosted on GitHub Pages; the first load needs a network, and afterwards offline availability depends on browser caching.

## Why is the Windows installer large?

The installer uses the **offline** WebView2 install mode (it bundles the runtime) and also bundles MathLive, fonts, rtex 0.0.8 with its TeX assets, and PDF.js. The portable build assumes WebView2 is already installed. Verify downloads with the SHA-256 checksum files attached to each Release.

## Trackpad pinch doesn't zoom on desktop?

The main window enables zoom controls, so `Ctrl+wheel` and pinch gestures zoom the document rather than the whole UI. If it still doesn't work, make sure you are on the latest version.

## Which interface languages are supported?

Simplified Chinese, Traditional Chinese, and English, defaulting to the system language. You can pin one in the configuration — see [Configuration](Configuration-en).

## Where is my data stored?

Document content lives in your `.tex` files. Interface preferences and shortcuts are stored in the browser's `localStorage` under `lineae.config` and can be backed up with "Export YAML".

## How do I report a problem?

Open an issue at <https://github.com/AminiamEva/Lineae/issues> with a minimal reproducible `.tex` file, the version (commit for web, installer name for desktop), the actual result, and the expected result.

## What is the license?

Original source code is licensed **AGPL-3.0-only**; third-party libraries and assets keep their own licenses. See [LICENSE](https://github.com/AminiamEva/Lineae/blob/main/LICENSE).

## Why are the wiki file names English while content is bilingual?

English file names keep GitHub Wiki links stable, readable, and easy to share. Every page exists in Chinese and English: the Chinese page links to its `-en` counterpart at the top, and the English page links back. The repository README is available in ten languages.
