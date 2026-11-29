# 桌面版

**中文** · [Desktop-en](Desktop-en)

桌面版把 `apps/web` 编辑器包进 Tauri 2 外壳，当前支持三个平台：

| 平台 | 产物 | 签名 |
| --- | --- | --- |
| Windows x64 | 离线 NSIS 安装包（内置 WebView2 运行时）、便携 ZIP | 正式 `v*` 标签要求 Authenticode 签名 |
| macOS Apple Silicon（macOS 13.0+） | DMG、应用 ZIP | ad-hoc 签名（未公证） |
| Linux x86_64 | AppImage、Debian 包 | 未签名 |

最新版本为 **v0.2.3**（见 [Releases](https://github.com/AminiamEva/Lineae/releases)）。每个产物都附带 SHA-256 校验文件，下载后请核对。

> 桌面版按 commit 与 CI run ID 识别构建，不依赖应用版本号本身。测试预览版前请备份文档并导出偏好。

## 原生 LuaLaTeX 工作区

与网页版最大的区别：桌面版**捆绑 rtex 0.0.8**（固定发布版，含 TeX 资源，SHA-256 校验），默认在原生 LuaLaTeX 工作区打开文档（可在设置切回传统 JS 工作区，重启生效）。

- 页面由真实 LuaLaTeX 渲染，文字、公式、表格直接在渲染结果上编辑
- 混合编辑：输入、合成、选区与历史由 ProseMirror 拥有，原生页面拥有确认的字形；过时字形在匹配版本绘制前被遮罩
- 启动会话前有单独的**原生信任对话框**（LuaLaTeX 可执行 Lua，临时目录与禁用 shell-escape 不是沙箱）
- 字形绘制器无法绘制的内容用版本冻结的整页 PDF 和捆绑的 PDF.js 4.10.38 渲染
- 应用会自动检测本机 TeX Live 的 LuaLaTeX（macOS `/Library/TeX/texbin`、Windows 系统盘最新年份目录），`RTEX_TEXLIVE_BIN` / `LINEAE_RTEX_PATH` 可显式指定

## 包含的功能

- 原生「打开 / 保存 / 另存为」对话框，处理 UTF-8 `.tex` 与工程
- 原生 ZIP / YAML 导出，复用 Web 版的项目导出代码
- 捆绑 MathLive 脚本、字体、品牌资源、编辑器 bundle、rtex 0.0.8 及其 TeX 资源、PDF.js 4.10.38（离线 PDF 渲染）
- macOS 原生窗口菜单与平铺快捷键

## 不包含的功能

- 文件监听与自动重载
- 自动更新

## 代码签名（Windows）

打 `v*` 标签时，Tauri 会在把程序嵌入 NSIS 之前调用 Authenticode 签名命令，并继续签名卸载程序和最终安装包；每次签名及最终产物都会用 `signtool verify /pa` 验证。签名需要仓库提供以下 Secrets：

| Secret | 用途 |
| --- | --- |
| `WINDOWS_CERTIFICATE` | 代码签名证书的 base64 PKCS#12（`.pfx`） |
| `WINDOWS_CERTIFICATE_PASSWORD` | `.pfx` 密码 |
| `WINDOWS_TIMESTAMP_URL` | 可选，RFC 3161 时间戳服务器，默认 DigiCert |

没有配置 `WINDOWS_CERTIFICATE` 时，预览标签仍会构建未签名产物；正式标签默认要求证书，手动触发的发布也可显式设置 `allow_unsigned: true` 选择未签名分发，但工作流会校验相关二进制确实未签名，且发布说明必须披露这一状态。

在本机配置（不要把证书或密码粘贴到 Issue 或聊天中）：

```powershell
pwsh apps/desktop/scripts/configure-signing.ps1 -Certificate C:\secure\lineae.pfx
```

macOS 产物使用 ad-hoc 签名，未公证，首次打开需在「系统设置 → 隐私与安全性」中允许。

## 实现方式

`apps/desktop/src-tauri` 是 Rust 外壳：

- 创建 `main` 窗口，加载打包后的 Web 应用；macOS 上提供原生窗口菜单。
- 在页面加载前注入 `src/bridge.js`，把 Web 版的 File System Access 调用映射到原生能力。
- `scripts/stage.mjs` 复制运行时文件（含 rtex 资源）到 `apps/desktop/dist`；编辑器源码和测试夹具不会进入安装包。
- 主窗口启用缩放控制，让 `Ctrl+滚轮` 与触摸板捏合手势能送达页面，由文档缩放接管。

IPC 命令：

| 命令 | 作用 |
| --- | --- |
| `open_tex` | 打开原生选择器并读取 UTF-8 文件 |
| `pick_save_tex` | 打开原生保存选择器并记录目标路径 |
| `write_tex` | 只写入通过原生对话框选择过的路径 |
| `save_bytes` | 保存 ZIP / YAML 导出内容 |

Rust 侧维护一份「对话框选择过的路径」白名单。IPC 不能写任意路径，webview 也拿不到宽泛的文件系统权限。

## 构建与预览发布

- **`desktop.yml`**（Windows）— 在 pull request、`v*` 标签和手动触发时运行；标签构建发布 Release。
- **`macos-release.yml`**（macOS Apple Silicon）— 手动触发时可勾选 `publish_preview` 发布预览。
- **`linux-release.yml`**（Linux x86_64）— 协同版本发布。
- 合并到 `main` 后，桌面预览会**自动**以 `desktop-preview-<run ID>` prerelease 发布（Windows + macOS）。

本地不构建安装包。本地开发只编辑源码并安装 CI 产物。

## 已知限制

- 只接受 UTF-8 `.tex`；格式错误会在状态栏报告。
- Windows 便携版假定系统已有 WebView2；离线安装包会在缺失时安装它。
- 未签名/未公证的产物可能触发 SmartScreen 或 Gatekeeper 提示。
- 桌面版不会自动更新，需要重新下载安装包。
