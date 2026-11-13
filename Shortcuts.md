# 快捷键

以下是 `apps/web/config.yaml` 中的默认绑定。全部可以在 [配置](Configuration) 中改写。

- `mod` 在 Windows/Linux 上是 `Ctrl`，在 macOS 上是 `Cmd`。
- 两个按键用空格分隔表示**组合序列**（chord），例如 `ctrl+e c` 表示先按 `Ctrl+E`，再按 `C`。默认超时 1500 ms。
- 快捷键按**作用域**匹配，同一按键在不同作用域可以有不同的含义。作用域优先级从高到低大致为：公式 → 表格 → 段落 → 编辑器 → 全局。

## 全局

| 操作 | 默认按键 |
| --- | --- |
| 保存 | `Ctrl+S` / `Cmd+S` |
| 放大文档 | `Ctrl+=`、`Ctrl++`、`Ctrl+Shift++` |
| 缩小文档 | `Ctrl+-` |
| 缩放回到 100% | `Ctrl+0` |

## 编辑器（正文）

| 操作 | 默认按键 |
| --- | --- |
| 撤销 / 重做 | `mod+z` / `mod+y`、`mod+shift+z` |
| 粗体 / 斜体 | `mod+b` / `mod+i` |
| 删除线 | `mod+shift+s` |
| 行内代码 | 未绑定 |
| 代码块 | `mod+alt+c` |
| 引用块 | 未绑定 |
| 无序列表 / 有序列表 | `mod+shift+8` / `mod+shift+7` |
| 正文 | `mod+alt+0` |
| 一级 / 二级 / 三级标题 | `mod+alt+1` / `mod+alt+2` / `mod+alt+3` |
| 强制换行 | `mod+enter` |
| 查找替换 | `Ctrl+F` |
| 插入行间公式 | `Ctrl+E` 然后 `C` |
| 编辑当前公式 | `Ctrl+E` 然后 `E` |
| 切换公式外框 | `Ctrl+E` 然后 `B` |
| 左对齐 / 右对齐 / 居中 | `Ctrl+E` 然后 `L` / `R` / `I` |
| 退出当前环境 | `Ctrl+J` |
| 退出全部环境 | `Ctrl+Shift+J` |
| 切换上下文标记（标题/列表编号） | `Ctrl+Alt+T`，或 `Ctrl+E` 然后 `T` |
| 输入反引号字面量 | `Alt+\`` |

## 段落

| 操作 | 默认按键 |
| --- | --- |
| 切换缩进 | `Ctrl+I` |

## 表格

| 操作 | 默认按键 |
| --- | --- |
| 增加行 | `Ctrl+E` 然后 `Shift+R` |
| 增加列 | `Ctrl+E` 然后 `Shift+C` |
| 表格整体对齐 | 左侧把手选中表格后 `Ctrl+E` 然后 `L` / `I` / `R` |

## 公式（仅当光标在公式内）

| 操作 | 默认按键 |
| --- | --- |
| 上标 / 下标 | `Ctrl+6` / `Ctrl+-` |
| 离开公式环境 | `Ctrl+0`、`Ctrl+J` |
| 离开公式 | `Ctrl+Shift+J` |
| 增加行 / 列 | `Ctrl+E` 然后 `R` / `C` |
| 切换 displaystyle | `Ctrl+E` 然后 `T` |
| 插入字面量围栏 | `Ctrl+E` 然后 `Shift+T` |
| 左括号 / 右括号 | `Ctrl+L` / `Ctrl+R` |
| 分式 | `Ctrl+F` |
| 平方根 / n 次根 | `Ctrl+2` / `Ctrl+Shift+2` |
| 积分 | `Ctrl+I` |
| 矩阵 / pmatrix / bmatrix / Bmatrix | `Ctrl+M` / `Ctrl+Shift+M` / `Ctrl+Alt+M` / `Ctrl+Alt+Shift+M` |
| 求和 | `Ctrl+Shift+S`、`Ctrl+Alt+S` |
| 连乘 | `Ctrl+Shift+P` |
| 二重 / 三重积分 | `Ctrl+Shift+I` / `Ctrl+Alt+Shift+I` |
| 环路积分 / 二重环路积分 | `Alt+I` / `Alt+Shift+I` |
| 公式内撤销 / 重做 | `Ctrl+Z` / `Ctrl+Y` |

> 注意 `Ctrl+0`、`Ctrl+F`、`Ctrl+I` 在公式内会被公式作用域接管：分别是「离开公式环境」「分式」「积分」，而不是全局的「缩放复位」和正文的「查找」「缩进」。

新插入的行内公式默认使用 `\displaystyle`。输入 `<-`、`<->`、`=>`、`<=`、`<=>` 会自动替换为对应箭头；替换后立即按 `Tab` 会让箭头逆时针旋转（→ ↑ ← ↓，双线箭头同理）。

## 鼠标与触控板

| 操作 | 行为 |
| --- | --- |
| `Ctrl+滚轮` | 缩放文档（可在配置中关闭） |
| 触摸板双指捏合 | 缩放文档（桌面版需 WebView2 缩放控制，已在预览版启用） |
| 左侧页边拖动 | 整段选中，光标为镜像指针 |
| 状态栏「分页 / 连续流」 | 在按页预览与连续滚动之间切换 |
| 单元格右键 | 表格操作菜单 |

## 自定义

快捷键写在 `config.yaml` 的 `keybindings` 下，用「文件 → 导入 YAML」应用，用「导出 YAML」备份。写法与校验规则见 [配置](Configuration)。
