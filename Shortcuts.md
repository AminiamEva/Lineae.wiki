# 快捷键

**中文** · [Shortcuts-en](Shortcuts-en)

以下是 `apps/web/config.yaml` 中的默认绑定。全部可以在 [配置](Configuration) 中改写。

- `mod` 在 Windows/Linux 上是 `Ctrl`，在 macOS 上是 `Cmd`。
- 两个按键用空格分隔表示**组合序列**（chord），例如 `mod+e c` 表示先按 `Ctrl/Cmd+E`，再按 `C`。默认超时 1500 ms。
- 快捷键按**作用域**匹配，同一按键在不同作用域可以有不同的含义。作用域优先级从高到低大致为：表格 → 数学 → 段落 → 编辑器 → 源码 → 全局。

## 全局

| 操作 | 默认按键 |
| --- | --- |
| 保存 / 另存为 | `mod+s` / `mod+shift+s` |
| 打开文档 | `mod+o` |
| 新建工程 / 打开工程 | `mod+shift+n` / `mod+shift+o` |
| 显示 / 折叠工程侧栏 | `mod+p` |
| 文档 / 源码 / 分栏模式 | `mod+e` `1` / `2` / `3` |
| 设置 | `mod+,` |
| 切换功能区（ribbon） | `mod+alt+r` |
| 格式标记 | `mod+8` |
| 放大 / 缩小 / 重置缩放 | `mod+=` / `mod+-` / `mod+0` |

## 编辑器（正文）

| 操作 | 默认按键 |
| --- | --- |
| 撤销 / 重做 | `mod+z` / `mod+y` 或 `mod+shift+z` |
| 粗体 | `mod+b` |
| 代码块 | `mod+alt+c` |
| 无序列表 / 有序列表 | `mod+shift+8` / `mod+shift+7` |
| 正文 / 一二三级标题 | `mod+alt+0` / `1` / `2` / `3` |
| 强制换行 | `mod+enter` |
| 插入行间公式 | `mod+f` |
| 插入行内公式 | `mod+shift+f` |
| 插入编号公式（equation） | `mod+alt+f` |
| 插入分段函数（cases） | `mod+e` `shift+c` |
| 编辑当前公式 | `mod+e` `e` |
| 切换公式外框 | `mod+e` `b` |
| 左对齐 / 右对齐 / 居中 | `mod+e` `l` / `r` / `i` |
| 查找替换 | `mod+e` `f` |
| 退出当前环境 / 全部环境 / 当前文件 | `mod+j` / `mod+shift+j` / `mod+alt+j` |
| 切换上下文标记（标题/列表编号等） | `mod+e` `t` |
| 输入反引号字面量 | `` alt+` `` |
| 上标 / 下标 | `mod+6` / `mod+shift+-` |
| 插入表格 | `mod+shift+6` |
| 打开 TikZ 编辑器 | `mod+shift+t` |
| 输入 `$` | `$` |

## 段落

| 操作 | 默认按键 |
| --- | --- |
| 切换缩进 | `mod+i` |

## 表格

| 操作 | 默认按键 |
| --- | --- |
| 增加行 / 增加列 | `mod+e` `shift+r` / `mod+e` `shift+c` |
| 删除行 / 删除列 | `mod+e` `x` / `mod+e` `y` |

## 数学（公式内）

| 操作 | 默认按键 |
| --- | --- |
| 上标 / 下标 | `mod+6` / `mod+-` |
| 分式 | `mod+f` |
| 平方根 / 高次根 | `mod+2` / `mod+shift+2` |
| 积分 | `mod+i` |
| 双重 / 三重积分 | `mod+shift+i` / `mod+alt+shift+i` |
| 环路积分 / 环路体积分 | `alt+i` / `alt+shift+i` |
| 求和 / 求积 | `mod+shift+s` / `mod+shift+p` |
| 矩阵 | `mod+shift+m` |
| pmatrix / bmatrix / Bmatrix | `mod+m` / `mod+alt+m` / `mod+alt+shift+m` |
| 增加行 / 增加列 | `mod+e` `r` / `mod+e` `c` |
| 切换 display style | `mod+e` `t` |
| 左定界符 / 右定界符 | `mod+l` / `mod+r` |
| 命令补全面板 | `\` |
| 下一个 / 上一个占位槽 | `tab` / `shift+tab` |
| 撤销 / 重做 | `mod+z` / `mod+y` 或 `mod+shift+z` |
| 退出环境 / 退出公式 / 退出文件 | `mod+j` / `mod+shift+j` / `mod+alt+j` |
| 字面围栏 | `mod+e` `shift+p` |
| 公式内换行 | `enter` |
| 删除当前结构 | `backspace` / `delete` |

## 源码模式

| 操作 | 默认按键 |
| --- | --- |
| 查找 / 替换 | `mod+f` / `mod+h` |
| 撤销 / 重做 | `mod+z` / `mod+y` 或 `mod+shift+z` |
| 缩进 / 反缩进 | `tab` / `shift+tab` |
| 源码缩放 / 重置 | `mod+=` / `mod+-` / `mod+0` |
| 自动补全 | `ctrl+space` |

## 说明

- macOS 上浏览器保留的按键（如 `Cmd+T`）无法送达页面；`Ctrl+E T`（即 `mod+e t`）作为切换上下文标记的别名。
- 组合键中的反斜杠可写 `backslash`，逗号可写 `comma`。
- 自定义 YAML 覆盖项继续生效；新默认值不会覆盖用户保存的自定义设置。
- **快捷键优先**（Edge/Chrome，网页版）：状态栏按钮会请求网页全屏与 Keyboard Lock，让浏览器把已有快捷键优先发给 Lineae；需要安全连接与浏览器支持，开启后按钮变为「退出快捷键优先」。可用 `keybindings.global.shortcutPriority` 配置切换键（默认不绑定）。API 调用成功不代表所有系统快捷键都已送达，macOS 系统保留键仍需真机验证。
