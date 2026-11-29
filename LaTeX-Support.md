# LaTeX 支持范围

**中文** · [LaTeX-Support-en](LaTeX-Support-en)

Lineae 不是完整的 LaTeX 解释器。它识别一个明确的语法子集，把识别到的部分变成可编辑节点，把识别不到的部分**原样保留为源码块**。

## 导入流程

```text
.tex 源码
   |
   v
保留前言、document 边界与不透明源码块
   |
   v
识别受支持的块级与行内语法
   |
   v
ProseMirror 文档树（可编辑）
```

导出时反向进行：受支持的节点重新序列化为 LaTeX，不透明块按原文输出。

> 本页描述的是**网页版 JS 排版管线**的子集。桌面版的原生 LuaLaTeX 工作区由真实 TeX 引擎排版渲染，构造覆盖以真实引擎为准；未支持部分同样按源码保留。

## 支持的构造

**文档结构**

- `\documentclass`、`\usepackage` 等前言内容原样保留
- `\title`、`\author`、`\maketitle`
- `\section`、`\subsection`、`\subsubsection`，含带星号形式、短标题与跟随 label；**不支持 `chapter` / `part`**
- `\label`、`\ref`、`\eqref`、`\autoref`、`\pageref`、`\cite`、目录（静态 key；引用页码等编译结果不提供）
- `\footnote`（仅简单、无嵌套花括号的单行参数）
- 段落、换行、注释（注释在受支持区块被编辑后可能不保留）

**文本格式**

- `\textbf`、`\textit`（完整支持）；`\emph`、`\textsl`、`\texttt`、`\textsc`、`\fbox`、`\underline`、`\sout`、`uline` / `uuline` / `uwave`（部分映射）
- 字体、字号（`zihao` / `setlength` 按源码映射保留）、颜色命令中的一部分
- `\textsuperscript`、`\textsubscript`

**列表与块**

- `itemize`、`enumerate`、`description`（基本嵌套；不支持任意 `enumitem` 配置）
- 引用块与代码块（`lstlisting` 仅限无选项或单个 `language` 选项；`verbatim` / `minted` / `\verb` 内容受保护但保留为源码）
- `abstract`、`center`、`quote`
- `\hrule` 分隔线

**表格**

- `tabular` 的基本结构、部分列格式说明、`\multicolumn` / `\multirow`
- `booktabs` 的 `\toprule`、`\midrule`、`\bottomrule`
- `tblr`（tabularray）、`tabularx`、`longtable` 与表格浮动体：保留原始源码，单元格编辑只对源码区间打补丁（PR #26 模型）
- 适配器限制：`tblr` 的 `\SetCell` 仅支持跨列（跨行保留 Raw）；`tabularx` 的 `\multicolumn` 可解析，multirow 等未适配情况保留 Raw

**数学**

- 行内 `$...$`、`\(...\)`（仅常见单行形式；复杂或多行输入可能保留 Raw）
- 行间 `\[...\]`、`$$...$$`、`equation`（含星号）及选定的对齐环境：`align`、`alignat`、`flalign`、`gather`、`multline`、`eqnarray`；`cases`、`aligned`、`matrix`、`array` 等内部环境整体保存为数学字符串
- `\tag`、`\notag`、`\nonumber` 与 label 部分**恢复**（不提供 TeX 计数器语义）
- 常用命令、矩阵、上下标、分式、根式、积分与大型运算符由 MathLive 呈现；能否显示/编辑某个命令是 MathLive 层的能力

**图**

- `figure` 环境中的 `\includegraphics`
- `\caption`、`\label`、对齐与位置参数中的一部分
- 宽度仅接受 `linewidth` / `textwidth` 的数字倍数或 `cm` / `mm` / `pt`；不接受 `height`、裁剪或旋转选项
- 导入时不扁平化多图与 `subfigure` / `minipage` 布局（保留 Raw）；编辑器面板可在受支持的单图上做裁剪、缩放或合并为子图（见 [功能概览](Features)）

**定理类**

- `theorem`、`lemma`、`proposition`、`corollary`、`definition`、`remark`、`proof`

## 不支持的内容怎么办

不在子集内的构造（自定义环境、复杂宏包命令、特殊表格等）会尽量成为**不透明源码块**：

- 在可视模式下按源码显示，不会被误当作普通文字。
- 在「源码」视图中可以完整编辑。
- 导出时按原样写回。

这就是「明确说明限制」原则的落地方式：宁可显示源码，也不做有损的猜测。

## 往返保真

| 场景 | 行为 |
| --- | --- |
| 打开后不做修改，直接导出 | 保留原始源码 |
| 编辑了某个受支持的区块 | 该区块重新序列化，空白、注释、命令写法可能变化 |
| 只编辑正文段落 | 前言和不透明块不受影响 |
| 在源码视图中整体替换 | 重建可编辑投影；富文本历史被重置 |

**目前没有通用的无损往返。** 如果你依赖精确的源码形式（例如提交给期刊的定稿），请在编辑后用版本控制或外部 diff 核对。

## 排版保真

即使语法被正确识别，网页版的编辑画面也不等于编译结果：

- 断行与页内断页是近似计算，按真实 XeLaTeX 输出校准但不保证一致。
- 字体度量与字距按引擎档案（XeLaTeX / LuaLaTeX / pdfLaTeX）近似。
- 数学公式的尺寸、上下标位置和间距是近似值。
- 复杂宏包的展开结果无法在浏览器里复现。

桌面版的原生 LuaLaTeX 工作区由真实 TeX 渲染，是排版一致性的参照。这些差距在网页版仍是核心待办。参见 [架构](Architecture) 中的「保真度边界」。

## 报告兼容性问题

如果某个构造被错误识别、被当成普通文字，或导出后语义改变，请附上一个**最小可复现的 `.tex` 文件**：

<https://github.com/AminiamEva/Lineae/issues>

最小示例比整篇论文更有用，也更容易变成回归测试。
