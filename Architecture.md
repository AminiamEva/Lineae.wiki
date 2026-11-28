# 架构

Lineae 的编辑模型是 ProseMirror 文档树，由 Tiptap 承载；MathLive 负责交互式数学输入；独立的 LaTeX 模块负责解析与序列化。`.tex` 源码始终是正式文档，TeX 引擎是最终排版的权威。

## 分层

```text
浏览器界面 / Tauri 外壳
        |
        v
Tiptap / ProseMirror  <---->  MathLive
        |
        v
LaTeX 导入与导出
        |
        +---- 已识别语法 -> 可编辑文档节点
        |
        +---- 未识别语法 -> 保留的源码块
        |
        v
      .tex 文件

BibTeX / BibLaTeX 模块
        |
        +---- 解析、校验、编辑、序列化
        +---- 对 .tex 源码做引用检查
```

## 编辑器

- `src/main.js` 组装编辑器、命令工具栏、源码视图、文件输入和显示控制。
- 所有变更走 ProseMirror transaction，因此选区映射、撤销和重做是统一的。
- 列表、标题、段落和表格使用编辑器自带的结构化命令，而不是直接改 DOM。

### 排版引擎与分页

- `latex/typeset-layout.mjs` 根据 `\documentclass` 和字体/行距声明推导字号、基线、缩进与页面容量，并在块与段落视觉行边界规划分页。pdfLaTeX 路径额外检测字体宏包（`lmodern`、`mathpazo`、`newtxtext`、`helvet` 等）来推导 Computer Modern 字体栈。
- `src/typesetting/engine-profile.mjs` 为三种引擎（XeLaTeX、LuaLaTeX、pdfLaTeX）提供统一的引擎档案接口：`documentStyle()`、段落参数与 CJK 精度评估。
- `src/typesetting/engine-resolution.mjs` 从源码推断引擎：`% !TeX program` magic comment、引擎原语（`\XeTeX…`、`\directlua`）与特征宏包（`xeCJK`、`luatexja`）。显式选择优先，推断冲突时回落全局默认。
- `src/editor/typeset-pagination.js` 只生成背景纸张和 `translate` 样式；不向 ProseMirror 文档插入节点，也不把布局状态写到可编辑节点。
- `latex/geometry.mjs` 在没有 `geometry` 宏包时使用 `article.cls` 的原生页面尺寸，而不是 geometry 的默认边距。
- `assets/fonts/latin-modern` 内置 Latin Modern OTF，用于接近 XeLaTeX 的字形与度量；pdfLaTeX 档案改用 Computer Modern / CMU 字体栈。
- 桌面版通过 `apps/web/src/ui/native-tex-preview.mjs` 提供基于 rtex/LuaLaTeX 的原生预览面板，与 JS 排版管线并行。

### 数学

- `src/editor/math-node.js` 把 MathLive 适配成行内原子节点。
- 公式输入通过 transaction 提交，不维护第二份文档状态。
- 命令补全覆盖数学命令；文档级命令菜单负责结构插入。

### 光标与选区

- `src/editor/caret-motion.js` 与 `src/editor/selection-motion.js` 共用页面坐标系和动画时钟。
- 文本高亮基于实测的文字运行位置；公式等原子节点使用自身边界。
- 浏览器与 ProseMirror 仍然拥有选区，动画只是把显示位置重新对准。
- IME 组字和「减少动态效果」偏好下使用原生渲染；MathLive 与表格单元格选区保留自己的绘制。
- `src/editor/space-overlay.js` 单独更新光标，与不可见字符标记分离。

### LaTeX 编解码

- `src/editor/latex-codec.js` 在受支持 LaTeX 与编辑器树之间转换。
- `latex/document.mjs` 保留前言、document 边界和不透明源码块。
- `latex/inline.mjs` 识别受支持的行内语法。
- `latex/tables.mjs` 识别简单表格语法。
- `latex/packages.mjs` 解析导出时需要的宏包依赖。

## 源码模式

源码模式是**整篇文档的显式编辑**。应用源码后会重建可编辑投影：

- 未识别构造仍然是不透明节点，只在源码模式中可编辑。
- 源码编辑会重置富文本历史。
- 这是当前保证「不丢失无法识别内容」的主要手段。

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

`desktop.yml` 在 PR、`v*` 标签和手动触发时构建 Windows 桌面预览包，标签构建发布 prerelease。见 [桌面版](Desktop)。

## 保真度边界

编辑器的浏览器布局**没有**按 XeLaTeX 的断行或任意宏包展开进行校准：

- 字体度量、字距、段落间距是近似值。
- 分页未实现，编辑区是连续排版。
- 受支持区块被编辑后，源码中的空白、注释和命令写法可能改变。
- 复杂宏包构造与源码细节需要专门的适配器和无损语法模型。

渲染与编译在架构上分离，但这**不是**接受不同视觉结果的理由。桌面版的 LuaLaTeX 原生预览提供了编译参照，用来逐步校准字体度量、数学布局、间距、断行，最终是页面布局。

## 相关文档

- [编辑器架构](https://github.com/AminiamEva/Lineae/blob/main/docs/EDITOR_ARCHITECTURE.md)
- [实现路线图](https://github.com/AminiamEva/Lineae/blob/main/docs/IMPLEMENTATION_ROADMAP.md)
- [桌面预览说明](https://github.com/AminiamEva/Lineae/blob/main/docs/desktop-preview.md)
