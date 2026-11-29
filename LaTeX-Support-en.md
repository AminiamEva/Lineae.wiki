# LaTeX Support (English)

[中文](LaTeX-Support) · **English**

Lineae is not a full LaTeX interpreter. It recognises a clearly defined syntax subset, turns recognised parts into editable nodes, and keeps everything else **verbatim as source blocks**.

## Import pipeline

```text
.tex source
   |
   v
Keep preamble, document boundary, opaque source blocks
   |
   v
Recognise supported block and inline syntax
   |
   v
ProseMirror document tree (editable)
```

Export runs the pipeline in reverse: supported nodes are re-serialised to LaTeX, opaque blocks are written back verbatim.

> This page describes the **web JS typesetting pipeline** subset. The desktop native LuaLaTeX workspace is typeset and rendered by the real TeX engine, so construct coverage follows the engine; unsupported parts are likewise kept as source.

## Supported constructs

**Document structure**

- Preamble content such as `\documentclass` and `\usepackage` is kept verbatim
- `\title`, `\author`, `\maketitle`
- `\section`, `\subsection`, `\subsubsection`, including starred forms and short titles
- `\label`, `\ref`, `\eqref`, table of contents
- `\footnote`
- Paragraphs, line breaks, comments (comments inside an edited supported block may not survive)

**Text formatting**

- `\textbf`, `\textit`, `\underline`, `\sout`
- A subset of font, size, and colour commands
- `\textsuperscript`, `\textsubscript`

**Lists and blocks**

- `itemize`, `enumerate`, `description`
- Block quotes and code blocks
- `\hrule`

**Tables**

- Basic `tabular` structure
- Selected column format specifiers
- `\multicolumn`
- `booktabs` `\toprule`, `\midrule`, `\bottomrule`
- `tblr` (tabularray), `tabularx`, `longtable`, and table floats: the original source is kept and cell edits patch source ranges only (PR #26 model)

**Math**

- Inline `$...$`, `\(...\)`
- Display `\[...\]`, `equation`, `align`, and selected AMS environments
- Numbering control via `\tag`, `\tag*`, `\notag`, `\nonumber`
- Common commands, matrices, scripts, fractions, roots, integrals, and big operators

**Figures**

- `\includegraphics` inside `figure`
- `\caption`, `\label`, and a subset of width, alignment, and placement options

**Theorem-like**

- `theorem`, `lemma`, `proposition`, `corollary`, `definition`, `remark`, `proof`

## What happens to unsupported content

Constructs outside the subset (custom environments, complex package commands, exotic tables, etc.) become **opaque source blocks** where possible:

- Shown as source in the visual mode, never mistaken for plain text.
- Fully editable in Source view.
- Written back verbatim on export.

This is the "make limitations explicit" principle in practice: showing source is preferred over lossy guessing.

## Round-trip fidelity

| Scenario | Behaviour |
| --- | --- |
| Open, make no changes, export | Original source is preserved |
| Edit a supported block | That block is re-serialised; whitespace, comments, and command spelling may change |
| Edit only prose paragraphs | Preamble and opaque blocks are unaffected |
| Replace everything in Source view | The editable projection is rebuilt; rich-text history resets |

**There is no universally lossless round trip.** If you depend on exact source spelling (e.g. a camera-ready journal submission), verify with version control or an external diff after editing.

## Typesetting fidelity

Even when the syntax is recognised correctly, the web editing view is not the compiled result:

- Line breaking and page breaking are approximations, calibrated against real XeLaTeX output but not guaranteed to match.
- Font metrics and kerning approximate the selected engine profile (XeLaTeX / LuaLaTeX / pdfLaTeX).
- Math sizing, script placement, and spacing are approximations.
- Expansion results of complex packages cannot be reproduced in the browser.

The desktop native LuaLaTeX workspace, rendered by real TeX, is the reference for typesetting fidelity; these gaps remain core TODOs for the web. See "Fidelity boundary" in [Architecture](Architecture-en).

## Reporting compatibility issues

If a construct is misrecognised, treated as plain text, or changes meaning after export, attach a **minimal reproducible `.tex` file**:

<https://github.com/AminiamEva/Lineae/issues>

A minimal example is far more useful than a whole paper, and easier to turn into a regression test.
