# 配置

**中文** · [Configuration-en](Configuration-en)

Lineae 的界面偏好和快捷键使用 YAML 配置。仓库里的 `apps/web/config.yaml` 是**默认值**，也是全部可用键的参考；用户修改后的内容保存在浏览器本地。

## 工作方式

- 默认配置随应用打包，启动时与本地保存的覆盖值合并。
- 本地修改写入 `localStorage` 的 `lineae.config`，只保存被改动的部分。
- 「文件 → 导出 YAML」导出合并后的完整配置；「文件 → 导入 YAML」应用一个配置文件并立即持久化。
- 配置解析或校验失败时，界面在状态栏显示原因，并继续使用上一份有效配置。

> 未知键会被拒绝。拼写错误不会静默忽略，而是直接报 `Unknown setting`。

## 默认配置

```yaml
version: 2

typesetting:
  defaultEngine: lualatex  # lualatex | xelatex | pdflatex

interface:
  sourceFontSize: 16      # 源码视图字号，11–32 的整数（px）
  toolbarAutoHide: false  # 文档视图自动折叠功能区
  sourceToolbarAutoHide: true
  sidebar:
    files: true           # 文件树
    includes: true        # 文件包含
    outline: true         # 大纲
    citations: false      # 引用
  language: auto          # auto | en | zh-CN | zh-Hant
  theme: system           # system | light | dark
  zoom: 100               # 50–300 的整数，百分比
  zoomOnCtrlWheel: true   # Ctrl+滚轮 / 触摸板捏合缩放文档
  continuedTables: true   # 超过一页的表格自动拆分并重复表头
  formattingMarks: true   # 显示段落标记等格式符号
  caretMotion: true       # 光标移动动画
  toolbar: [open, saveAs, download, language, assets]

editing:
  indentOnSave: true      # 显式保存时格式化缩进
  smartFences: true       # 自动补全 $、\( \) 等数学围栏
  autoReplaceLigatures: false
  ligatures:
    ff: ﬀ
    fi: ﬁ
    fl: ﬂ
    ffi: ﬃ
    ffl: ﬄ

keybindings:
  chordTimeoutMs: 1500    # 组合序列的超时，100–10000 ms
  global:
    save: [ctrl+s, mod+s]
    open: [mod+o, ctrl+o]
    saveAs: [mod+shift+s, ctrl+shift+s]
    newProject: [mod+shift+n, ctrl+shift+n]
    openProject: [mod+shift+o, ctrl+shift+o]
    toggleFiles: mod+p
    documentMode: mod+e 1
    sourceMode: mod+e 2
    splitMode: mod+e 3
    settings: [mod+comma, ctrl+comma]
    toggleRibbon: mod+alt+r
    shortcutPriority: null  # 「快捷键优先」切换键，默认不绑定
    formattingMarks: mod+8
    zoomIn: [ctrl+equal, mod+equal, ctrl+plus, mod+plus, ctrl+shift+plus, mod+shift+plus]
    zoomOut: [ctrl+minus, mod+minus]
    zoomReset: [mod+0, ctrl+0]
  editor:
    insertDisplayMath: mod+f
    insertInlineMath: mod+shift+f
    insertEquation: mod+alt+f
    insertCases: mod+e shift+c
    toggleBox: mod+e b
    editMath: mod+e e
    alignLeft: mod+e l
    alignRight: mod+e r
    alignCenter: mod+e i
    find: mod+e f
    leaveEnvironment: [mod+j, ctrl+j]
    leaveAllEnvironments: [mod+shift+j, ctrl+shift+j]
    leaveFile: [mod+alt+j, ctrl+alt+j]
    # 浏览器保留 Ctrl+T，无法送达页面；Ctrl+E T 是等价别名。
    toggleContextMarker: [mod+e t, mod+alt+t]
    ignoreBrowserZoomReset: null
    literalBacktick: alt+backtick
    undo: mod+z
    redo: [mod+y, mod+shift+z]
    toggleBold: mod+b
    toggleItalic: null
    toggleStrike: null
    toggleUnderline: null
    toggleCode: null
    toggleCodeBlock: mod+alt+c
    toggleBlockquote: null
    toggleBulletList: mod+shift+8
    toggleOrderedList: mod+shift+7
    paragraph: mod+alt+0
    section: mod+alt+1
    subsection: mod+alt+2
    subsubsection: mod+alt+3
    hardBreak: mod+enter
    dollar: '$'
    toggleSuperscript: [mod+6, ctrl+6]
    toggleSubscript: [mod+shift+minus, ctrl+shift+minus]
    codeLanguage: mod+e shift+l
    insertTable: mod+shift+6
    openTikz: mod+shift+t
  paragraph:
    toggleIndent: [mod+i, ctrl+i]
  table:
    addRow: mod+e shift+r
    addColumn: mod+e shift+c
    deleteRow: mod+e x
    deleteColumn: mod+e y
  math:
    superscript: [mod+6, ctrl+6]
    subscript: [mod+minus, ctrl+minus]
    leaveEnvironment: [mod+j, ctrl+j]
    leaveFormula: [mod+shift+j, ctrl+shift+j]
    leaveFile: [mod+alt+j, ctrl+alt+j]
    addRow: mod+e r
    addColumn: mod+e c
    toggleDisplayStyle: mod+e t
    literalFence: mod+e shift+p
    left: mod+l
    right: mod+r
    frac: mod+f
    sqrt: [mod+2, ctrl+2]
    indexedRoot: [mod+shift+2, ctrl+shift+2]
    int: mod+i
    matrix: [mod+shift+m, ctrl+shift+m]
    pmatrix: [mod+m, ctrl+m]
    bmatrix: [mod+alt+m, ctrl+alt+m]
    Bmatrix: [mod+alt+shift+m, ctrl+alt+shift+m]
    sum: [mod+shift+s, ctrl+shift+s, ctrl+alt+s]
    prod: mod+shift+p
    iint: [mod+shift+i, ctrl+shift+i]
    iiint: [mod+alt+shift+i, ctrl+alt+shift+i]
    oint: alt+i
    oiint: alt+shift+i
    undo: mod+z
    redo: [mod+y, mod+shift+z]
    palette: backslash
    nextSlot: tab
    previousSlot: shift+tab
    enterLine: enter
    eraseObject: [backspace, delete]
  source:
    find: mod+f
    replace: mod+h
    undo: mod+z
    redo: [mod+y, mod+shift+z]
    zoomIn: [mod+equal, mod+plus]
    zoomOut: mod+minus
    zoomReset: mod+0
    indent: tab
    outdent: shift+tab
    complete: ctrl+space
  system:
    copy: mod+c
    cut: mod+x
    paste: mod+v
    selectAll: mod+a
```

## 快捷键写法

| 写法 | 含义 |
| --- | --- |
| `ctrl+s` | 单个组合键 |
| `ctrl+e c` | 组合序列：先 `Ctrl+E`，松开后再按 `C` |
| `[ctrl+y, mod+shift+z]` | 多个等价绑定 |
| `null` | 显式禁用该命令 |
| `mod` | Windows/Linux 上为 `Ctrl`，macOS 上为 `Cmd` |

可用修饰键：`mod`、`ctrl`、`meta`、`alt`、`shift`。快捷键最多包含两段；第一段必须含 `ctrl`、`alt` 或 `meta`（也可以是功能键），第二段可以是普通字符，不能是 `Escape`。`mod` 在 macOS 上转为 `Command`，Windows/Linux 上为 `Ctrl`；明确填写 `meta` / `cmd` 时不做平台转换。大写字母表示 `Shift` + 对应字母。组合键中的反斜杠可写 `backslash`，逗号可写 `comma`。

## 校验规则

| 设置 | 允许值 |
| --- | --- |
| `version` | 必须是 `2` |
| `typesetting.defaultEngine` | `lualatex`、`xelatex`、`pdflatex` |
| `interface.language` | `auto`、`en`、`zh-CN`、`zh-Hant` |
| `interface.theme` | `system`、`light`、`dark` |
| `interface.zoom` | 50–300 的整数 |
| `interface.sourceFontSize` | 11–32 的整数 |
| `interface.toolbar` | `open`、`saveAs`、`download`、`language`、`assets` 的子集，不可重复 |
| `interface.*` 开关 | `true` / `false` |
| `editing.ligatures` 的键 | 2–8 个英文字母 |
| `editing.ligatures` 的值 | 单个字符，或 `null` 表示不替换 |
| `keybindings.chordTimeoutMs` | 100–10000 的整数 |

`version: 1` 的旧配置会在读取时自动迁移：`interface.language`、`interface.zoom` 保留，旧版 `keybindings.math` 里的 `moveToSuperscript`、`moveToSubscript`、`moveAfterParent` 会映射到新结构。

## 常见用法

**只改主题和缩放：**

```yaml
version: 2
interface:
  theme: dark
  zoom: 120
```

合并时只覆盖列出的键，其余保持默认。

**让 `Ctrl+F` 在正文里也插入分式（不推荐）：**

```yaml
version: 2
keybindings:
  editor:
    find: null
  math:
    frac: [ctrl+f]
```

**换一个序列超时：**

```yaml
version: 2
keybindings:
  chordTimeoutMs: 800
```
