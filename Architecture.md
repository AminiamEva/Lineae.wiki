# 架构

**中文** · [Architecture-en](Architecture-en)

Lineae 的编辑模型是 ProseMirror 文档树，由 Tiptap 承载；MathLive 负责交互式数学输入；独立的 LaTeX 模块负责解析与序列化。`.tex` 源码始终是正式文档，TeX 引擎是最终排版的权威。桌面版在此之上提供由真实 LuaLaTeX 渲染的原生工作区。

## 分层

```text
浏览器界面 / Tauri 外壳（功能区、状态栏、设置面板）
        |
        v
工作模式：Document / Source / Split
        |
        v
Tiptap / ProseMirror  <---->  MathLive
        |
        v
LaTeX 导入与导出（源码逐字节保留）
        |
        +---- 已识别语法 -> 可编辑文档节点
        |
        +---- 未识别语法 -> 保留的源码块
        |
        v
      .tex 文件 / 工程

排版引擎档案（XeLaTeX / LuaLaTeX / pdfLaTeX）
        |
        +---- 网页版：JS 排版管线（布局 + 分页）
        +---- 桌面版：原生 LuaLaTeX 工作区（rtex 渲染 + 混合编辑）

BibTeX / BibLaTeX 模块
        +---- 解析、校验、编辑、序列化、引用检查
```

## 编辑器

- `src/main.js` 组装编辑器、功能区、源码视图、工程侧栏和显示控制。
- 所有变更走 ProseMirror transaction，因此选区映射、撤销和重做是统一的。
- Document / Source / Split 三种工作模式共享同一文档模型；源码模式是整篇文档的显式编辑，应用后重建可编辑投影。

### 排版引擎与分页

- `latex/typeset-layout.mjs` 根据 `\documentclass` 和字体/行距声明推导字号、基线、缩进与页面容量，并在块与段落视觉行边界规划分页。pdfLaTeX 路径额外检测字体宏包（`lmodern`、`mathpazo`、`newtxtext`、`helvet` 等）来推导 Computer Modern 字体栈。
- `src/typesetting/engine-profile.mjs` 为三种引擎提供统一的引擎档案接口：`documentStyle()`、段落参数与 CJK 精度评估。
- `src/typesetting/engine-resolution.mjs` 从源码推断引擎：`% !TeX program` magic comment、引擎原语（`\XeTeX…`、`\directlua`）与特征宏包（`xeCJK`、`luatexja`）。显式选择优先，推断冲突时回落全局默认，并把冲突标到源码位置。
- `src/editor/typeset-pagination.js` 只生成背景纸张和 `translate` 样式；不向 ProseMirror 文档插入节点，也不把布局状态写到可编辑节点。
- `latex/geometry.mjs` 在没有 `geometry` 宏包时使用 `article.cls` 的原生页面尺寸，而不是 geometry 的默认边距。
- `assets/fonts/latin-modern` 内置 Latin Modern OTF；pdfLaTeX 档案改用 Computer Modern / CMU 字体栈。

### 原生 TeX 工作区（桌面版）

- `src/ui/native-tex-preview.mjs` 与 `src/editor/native-surface/` 实现由 rtex 0.0.8（捆绑分发）渲染页面的直接编辑：文字、行内与行间公式、表格。
- 混合编辑管线（`docs/native-tex/hybrid-line-editing.md`）：ProseMirror 在编辑期间拥有输入、合成、选区与历史，原生页面拥有确认的字形；过时字形在页面绘制出匹配版本前被遮罩；主段落变化按主机增量重建，迟到的完整页不会回滚更新的段落墨迹。
- 会话由 Rust 的 `tex_session.rs` 托管（实验性、仅限受信任文档）：优先使用捆绑 rtex，其次自动检测本机 TeX Live（`RTEX_TEXLIVE_BIN`、`LINEAE_RTEX_PATH` 可覆盖），缺失工具会被报告而不是静默替换引擎。
- 字形绘制器无法绘制的内容（Type 1/TTC 字体、图片、TikZ 等）使用版本冻结的整页 PDF 与捆绑的 PDF.js 4.10.38 渲染；「导出干净 PDF」仅对已确认的当前帧可用。
- 未识别或过期的几何从不回写猜测的源码范围；编辑只应用到「验证过的源码区间」。
- 传统 JS 排版管线保留为后备，可在设置中切回（重启生效）。

### 工程模型

- `src/project/` 维护工程文件树、`\include` / `\input` 依赖图与主文件解析。
- 引擎选择按工程解析（`project.resolveTypesetting`），冲突诊断定位到具体文件与源码位置。
- Document 模式支持跨文件的连续编辑与跨文件选择、替换；大纲跳转跨文件工作。

## LaTeX 编解码

- `src/editor/latex-codec.js` 在受支持 LaTeX 与编辑器树之间转换；解析与编辑检查点逐字节保留未触碰的源码。
- `latex/document.mjs` 保留前言、document 边界和不透明源码块。
- `latex/inline.mjs` 识别受支持的行内语法；`latex/tables.mjs` 识别受限的 tabular 语法，`latex/tblr.mjs` 与 `latex/tabularx.mjs` 把受支持的源码表格适配到现有 Table 节点并保留源码区间，保证单元格编辑只打补丁；`latex/packages.mjs` 解析导出时需要的宏包依赖。

## 参考文献模块

BibTeX/BibLaTeX 引擎与编辑器界面分离，拥有自己的公开 API 与测试：

- 解析、校验、条目编辑、序列化
- 诊断
- 扫描 `.tex` 中的引用
- 编译前预检

文档：`docs/bib-engine/`（[API](https://github.com/AminiamEva/Lineae/blob/main/docs/bib-engine/API.md)、[架构](https://github.com/AminiamEva/Lineae/blob/main/docs/bib-engine/ARCHITECTURE.md)）。

## 构建与部署

- 依赖锁定在 `package-lock.json`，CI 使用 `npm ci`。
- esbuild 把 `apps/web/src/main.js` 打包为 `apps/web/editor.mjs`。
- MathLive 作为独立资源 vendored 到 `apps/web/vendor/mathlive`。
- `editor.mjs` 和 vendor 资源属于部署产物，不提交到仓库。

`pages.yml` 在每次 push 到 `main` 时构建、运行 LaTeX / 配置 / 参考文献 / 浏览器回归测试，然后部署到 GitHub Pages（<http://lineae.aminiam.com/>）。

桌面产物由 `desktop.yml`（Windows）、`macos-release.yml`（Apple Silicon）与 `linux-release.yml`（x86_64）构建；原生 TeX 的基线与验收由 `native-tex.yml` 在真实 TeX 环境的远程 runner 上运行。见 [开发](Development) 与 [桌面版](Desktop)。

## 保真度边界

网页版 JS 排版**没有**按 TeX 的断行或任意宏包展开进行校准：

- 字体度量、字距、段落间距是近似值。
- 受支持区块被编辑后，源码中的空白、注释和命令写法可能改变。
- 复杂宏包构造与源码细节需要专门的适配器和无损语法模型。

桌面版原生工作区由真实 LuaLaTeX 渲染，是排版一致性的参照与目标形态；网页版排版管线继续按引擎档案校准度量、数学布局、间距与分页。

## 相关文档

- [V3 架构](https://github.com/AminiamEva/Lineae/blob/main/docs/V3_ARCHITECTURE.md)
- [原生 TeX 迁移](https://github.com/AminiamEva/Lineae/blob/main/docs/native-tex/README.md)
- [双引擎基线](https://github.com/AminiamEva/Lineae/blob/main/docs/dual-engine/)
- [编辑器架构](https://github.com/AminiamEva/Lineae/blob/main/docs/EDITOR_ARCHITECTURE.md)
