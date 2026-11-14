# 桌面版

桌面预览版把现有的 `apps/web` 编辑器包进 Tauri 2 外壳，目标是验证**离线使用、原生文件对话框和项目导出**。它只提供 Windows x64 构建，并且只在 GitHub Actions 的 Windows runner 上打包。

> 预览版本号 `0.1.1`，没有更新通道，也不承诺发布稳定性。Web 版仍是主目标。

## 下载与安装

在 [Releases](https://github.com/AminiamEva/Lineae/releases) 找到最新的正式版或预览版：

| 文件 | 说明 |
| --- | --- |
| `Lineae_0.1.1_x64-setup.exe` | 离线 NSIS 安装包，内置 WebView2 运行时，约 220 MB |
| `Lineae-portable.zip` | 免安装版，解压后运行，要求系统已安装 WebView2 |

安装包体积主要来自离线 WebView2。便携版只有几 MB，因为它复用系统运行时。

## 代码签名

打 `v*` 标签时，Tauri 会在把程序嵌入 NSIS 之前调用 Authenticode 签名命令，并继续签名卸载程序和最终安装包；每次签名及最终产物都会用 `signtool verify /pa` 验证。签名需要仓库提供以下 Secrets：

| Secret | 用途 |
| --- | --- |
| `WINDOWS_CERTIFICATE` | 代码签名证书的 base64 PKCS#12（`.pfx`） |
| `WINDOWS_CERTIFICATE_PASSWORD` | `.pfx` 密码 |
| `WINDOWS_TIMESTAMP_URL` | 可选，RFC 3161 时间戳服务器，默认 DigiCert |

没有配置 `WINDOWS_CERTIFICATE` 时，`preview` 标签仍会构建未签名产物；正式标签会在构建开始前失败，避免发布未签名版本。PR 和普通分支构建不要求证书。

公开受信任的证书需要单独取得；CI 本身无法生成受信任身份。Azure Trusted Signing 等云 HSM 服务需要改用对应的 `signCommand`。配置好上述 PFX Secrets 后，后续标签构建会自动签名，不需要再改代码。

请在本机运行以下命令配置，不要把证书或密码粘贴到 Issue 或聊天中：

```powershell
pwsh apps/desktop/scripts/configure-signing.ps1 -Certificate C:\secure\lineae.pfx
```

脚本会安全提示输入密码，检查 PFX 是否包含私钥及代码签名用途，再通过 `gh secret set` 写入三项 Secrets；不会输出证书或密码。

## 包含的功能

- 离线 Windows x64 NSIS 安装包与便携版可执行文件
- 原生「打开 / 保存 / 另存为」对话框，处理 UTF-8 `.tex`
- 原生 ZIP / YAML 导出，复用 Web 版的项目导出代码
- 内置 MathLive 脚本、字体、品牌资源与编辑器 bundle

## 不包含的功能

- XeLaTeX 编译与 PDF 预览
- 文件监听与自动重载
- 自动更新

这些在预览阶段有意排除，见 [功能概览](Features)。

## 实现方式

`apps/desktop/src-tauri` 是 Rust 外壳：

- 创建 `main` 窗口，加载打包后的 Web 应用。
- 在页面加载前注入 `src/bridge.js`，把 Web 版的 File System Access 调用映射到原生能力。
- `scripts/stage.mjs` 只把运行时文件从 `apps/web` 复制到 `apps/desktop/dist`，编辑器源码和测试夹具不会进入安装包。
- 主窗口启用 WebView2 缩放控制（`zoom_hotkeys_enabled`），让 `Ctrl+滚轮` 与触摸板捏合手势能送达页面，由文档缩放接管，而不是缩放整个界面。

IPC 命令：

| 命令 | 作用 |
| --- | --- |
| `open_tex` | 打开原生选择器并读取 UTF-8 文件 |
| `pick_save_tex` | 打开原生保存选择器并记录目标路径 |
| `write_tex` | 只写入通过原生对话框选择过的路径 |
| `save_bytes` | 保存 ZIP / YAML 导出内容 |

Rust 侧维护一份「对话框选择过的路径」白名单。IPC 不能写任意路径，webview 也拿不到宽泛的文件系统权限。

## 构建

`.github/workflows/desktop.yml`（Desktop Preview）在每个 pull request、每个 `v*` 标签和手动触发时运行：

1. Web 构建并 vendored MathLive
2. 数据测试、UI 测试、参考文献测试、Playwright 浏览器回归
3. Tauri 打包
4. 收集 `Lineae_0.1.0_x64-setup.exe` 与 `Lineae-portable.zip`

PR 与手动构建上传名为 `lineae-desktop-<sha>` 的 artifact；标签构建把产物附到 GitHub Release。标签名包含 `preview` 时发布 prerelease，否则发布正式版。

本地不构建安装包。本地开发只编辑源码并安装 CI 产物。

## 手动验收清单

使用 CI 产物，不要用本地构建。

1. 断开网络，运行安装包并启动 Lineae。
2. 从**完整路径包含中文**的目录打开一个 `.tex` 文件。
3. 编辑、保存、关闭、重新打开，确认内容与路径不变。
4. 用「另存为」写入另一个中文命名目录。
5. 导出项目 ZIP，确认其中包含编辑后的 `.tex` 和所需资源。
6. 在行内公式后放置光标，切换到 Windows 中文输入法，输入拼音，确认首字母光标位置与候选上屏正确。
7. 在已安装 WebView2 的机器上运行便携版，重复第 2–6 步。

记录 workflow run 链接、产物名称和每一步结果。

## 已知限制

- 只接受 UTF-8 `.tex`；格式错误会在状态栏报告。
- 便携版假定系统已有 WebView2；离线安装包会在缺失时安装它。
- 无代码签名，Windows SmartScreen 可能提示未知发布者。
- 缩放、光标动画、页边整段选择等交互与 Web 版一致，但触摸板捏合只能在真实设备上验证。
- 桌面版不会跟随 Web 版自动更新，需要重新下载安装包。
