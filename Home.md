# Lineae Wiki

**Write naturally. Typeset beautifully.**

**中文** · [English](Home-en)

Lineae 是一款正在开发的 **LaTeX 所见即所得编辑器**，面向论文、讲义和技术文档。它直接读写普通 `.tex` 文件；目标不只是用图形界面代替 LaTeX 命令，而是让**编辑区里的排版尽量接近同一份文档经 TeX 引擎编译后的结果**。

> **当前状态：v0.2.3。** 网页版使用与 XeLaTeX / LuaLaTeX / pdfLaTeX 档案校准的 JS 排版；桌面版（Windows x64、macOS Apple Silicon、Linux x86_64）捆绑 rtex 0.0.8（LuaLaTeX），默认在**原生排版工作区**中直接编辑真实 TeX 渲染的页面。多文件项目、TikZ / CircuiTikZ 编辑、页眉页脚与分页符编辑均已可用。与编译结果的完全一致仍是持续逼近的目标。

- 在线使用：<http://lineae.aminiam.com/>
- 源码与问题反馈：<https://github.com/AminiamEva/Lineae>
- 下载：<https://github.com/AminiamEva/Lineae/releases>

## 快速导航

| 页面 | 适合谁 | 内容 |
| --- | --- | --- |
| [快速开始](Getting-Started) | 新用户 | 在线使用、桌面版下载、本地构建 |
| [功能概览](Features) | 新用户 | 现在能编辑什么、有哪些限制 |
| [快捷键](Shortcuts) | 用户 | 全部默认快捷键 |
| [配置](Configuration) | 用户 | `config.yaml` 选项与自定义快捷键 |
| [LaTeX 支持范围](LaTeX-Support) | 用户 | 支持的语法、源码保留机制、往返限制 |
| [桌面版](Desktop) | 用户 | Windows / macOS / Linux 下载与已知限制 |
| [架构](Architecture) | 开发者 | 编辑器、排版引擎、原生工作区与项目模型 |
| [开发](Development) | 开发者 | 仓库结构、构建、测试与 CI |
| [常见问题](FAQ) | 所有人 | 常见疑问与误解 |

每个页面都有英文版，链接形如 `<页面名>-en`（例如 [Home-en](Home-en)），各页面顶部也有切换入口。

## 四条设计原则

- **追求真正的所见即所得。** 判断编辑画面的标准是与 TeX 编译结果的一致程度，而不只是「这个结构能不能用鼠标改」。
- **继续以 LaTeX 为文档格式。** 使用普通 `.tex` 文件，无法识别的内容尽量原样保留，不转换成专有格式，也不悄悄改变语义。
- **渲染与编译分离，但结果要能对照。** 交互渲染保持响应速度，真实 TeX 引擎提供最终输出的参照；桌面版已经把两者放进同一个工作区。
- **把限制说出来。** 不支持的内容明确保留为源码，不用不准确的预览或有损转换掩盖。

## 许可证

原创源代码以 **AGPL-3.0-only** 授权；第三方库与资源保留各自许可。
