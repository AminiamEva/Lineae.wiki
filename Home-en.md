# Lineae Wiki (English)

**Write naturally. Typeset beautifully.**

[中文](Home) · **English**

Lineae is a **WYSIWYG LaTeX editor** under active development, aimed at papers, lecture notes, and technical documents. It reads and writes ordinary `.tex` files; the goal is not merely to replace LaTeX commands with a graphical interface, but to make **the typesetting in the editor match the result of compiling the same document with a TeX engine as closely as possible**.

> **Current status: v0.2.3.** The web app uses JS typesetting calibrated against XeLaTeX / LuaLaTeX / pdfLaTeX engine profiles. The desktop apps (Windows x64, macOS Apple Silicon, Linux x86_64) bundle rtex 0.0.8 (LuaLaTeX) and open documents by default in a **native typesetting workspace** that edits pages rendered by real TeX. Multi-file projects, TikZ / CircuiTikZ editing, and header/footer & page-break editing are available. Full parity with compiled output remains a goal the project keeps closing in on.

- Use online: <http://lineae.aminiam.com/>
- Source and issues: <https://github.com/AminiamEva/Lineae>
- Downloads: <https://github.com/AminiamEva/Lineae/releases>

## Quick navigation

| Page | Audience | Content |
| --- | --- | --- |
| [Getting Started](Getting-Started-en) | New users | Online use, desktop downloads, local build |
| [Features](Features-en) | New users | What can be edited today, and the limits |
| [Shortcuts](Shortcuts-en) | Users | All default key bindings |
| [Configuration](Configuration-en) | Users | `config.yaml` options and custom shortcuts |
| [LaTeX Support](LaTeX-Support-en) | Users | Supported syntax, source preservation, round-trip limits |
| [Desktop](Desktop-en) | Users | Windows / macOS / Linux downloads and known limits |
| [Architecture](Architecture-en) | Developers | Editor, engines, native workspace, project model |
| [Development](Development-en) | Developers | Repo layout, build, tests, CI |
| [FAQ](FAQ-en) | Everyone | Common questions and misconceptions |

Every page exists in Chinese as well; links look like `<Page>` (e.g. [Home](Home)), and each page header links back.

## Four design principles

- **Aim for true WYSIWYG.** Judge the editing view by its agreement with compiled TeX output, not simply by whether a construct can be edited visually.
- **Keep LaTeX as the document format.** Work with ordinary `.tex` files and preserve unsupported material rather than replacing it with a proprietary representation.
- **Separate rendering from compilation, but connect their results.** The interactive renderer stays responsive while a real TeX engine provides the reference; the desktop app puts both in one workspace.
- **Make limitations explicit.** Prefer reliable source preservation and a clear fallback to inaccurate previews or lossy conversion.

## License

Original source code is licensed **AGPL-3.0-only**; third-party libraries and assets keep their own licenses.
