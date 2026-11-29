# 开发

**中文** · [Development-en](Development-en)

## 仓库结构

```text
apps/web/               浏览器编辑器（Tiptap / ProseMirror / MathLive）
  src/main.js           组装编辑器、功能区、工作模式与文件流程
  src/editor/           公式节点、分页、查找、源码同步等
  src/editor/native-surface/   原生 TeX 工作区的输入与选区适配
  src/typesetting/      引擎档案、引擎解析、段落参数
  src/ui/               功能区、设置面板、原生预览面板
  src/project/          工程模型与依赖解析
  latex/                LaTeX 解析与排版布局（typeset-layout 等）
  config.yaml           默认配置与全部快捷键
apps/desktop/           Tauri 2 外壳、桥接脚本、rtex 打包配置
tests/                  node:test 数据与 UI 测试、浏览器与原生回归
docs/                   架构、引擎证据、发布说明
.github/workflows/      pages.yml、desktop.yml、macos-release.yml、
                        linux-release.yml、native-tex.yml
```

## 环境

- Node.js 与 npm
- Playwright 与 Chromium（浏览器回归）
- Rust 工具链（仅桌面版；安装包只在 CI 构建）

## 常用命令

```bash
npm ci                  # 安装依赖
npm run build           # 打包 apps/web/editor.mjs
```

启动本地服务器：

```bash
python3 -m http.server 8000 --directory apps/web
```

MathLive 资源的准备方式见 [快速开始](Getting-Started)。

## 测试

```bash
# 数据、LaTeX、配置、兼容性测试
node --test tests/*.test.mjs

# UI 单元测试
node --test tests/ui/*.test.mjs

# 参考文献引擎
node --test "tests/bib/**/*.test.mjs"
```

浏览器与原生回归（需要 MathLive、Chromium 或 CI）：

```bash
npx playwright install chromium
node tests/editor.cjs
node tests/native-tex-preview-browser.cjs
```

原生 TeX（rtex/LuaLaTeX）的基线与验收测试跑在 `native-tex.yml` 的远程 runner 上，需要真实 TeX 环境。

按风险选择验证范围：改 LaTeX 编解码时至少跑对应数据测试；改交互或样式时跑浏览器回归；只改文档通常不需要跑测试。

## CI

**`pages.yml`** — push 到 `main` 或手动触发：

1. `npm ci`、`npm run build`
2. LaTeX 与配置测试
3. 参考文献测试
4. vendored MathLive
5. 浏览器回归
6. 部署到 GitHub Pages

**`desktop.yml`** — pull request、`v*` 标签、手动触发：Web 构建与测试后做 Windows Tauri 打包；标签构建发布 Release。

**`macos-release.yml`** — macOS Apple Silicon 打包（DMG + ZIP，ad-hoc 签名）；手动勾选 `publish_preview` 时发布预览。

**`linux-release.yml`** — Linux x86_64 的 AppImage 与 Debian 包。

**`native-tex.yml`** — 原生 TeX 引擎基线、几何证据与桌面 WebView 验收，在真实 TeX 环境的远程 runner 上运行。

合并到 `main` 后，桌面预览（Windows + macOS）会自动发布为 `desktop-preview-<run ID>` prerelease。

## 发布

- **Web**：合并到 `main` 后自动部署，无需额外操作。
- **桌面正式版**：打 `v*` 标签（当前 v0.2.3）。Windows 正式标签要求已配置签名 Secrets，见 [桌面版](Desktop)。
- **桌面预览**：推送到 `main` 自动发布 `desktop-preview-<run ID>` prerelease；也可在 `macos-release.yml` 手动触发。

## 代码约定

- 保持现有的模块边界：编辑器逻辑在 `apps/web/src/editor/`，引擎档案在 `src/typesetting/`，不要塞进 `main.js`。
- LaTeX 支持范围的改动必须同时补测试，尤其是「不支持的构造要原样保留」这类回归。
- 生成物 `apps/web/editor.mjs` 与 `apps/web/vendor` 不提交。
- 界面文案同时提供中英文，走现有的 `t()` 与文案表，不要硬编码单语字符串。

## 贡献与反馈

项目仍处于早期，内部接口可能变化。提交 bug 或 LaTeX 兼容性问题时，附上最小可复现 `.tex` 文件最有用。

<https://github.com/AminiamEva/Lineae/issues>

正式的对外贡献流程见 [CONTRIBUTING.md](https://github.com/AminiamEva/Lineae/blob/main/CONTRIBUTING.md)。

## 许可证

除非另有说明，Lineae 原创源代码以 **AGPL-3.0-only** 授权。第三方库与资源保留各自许可。见 [LICENSE](https://github.com/AminiamEva/Lineae/blob/main/LICENSE)。
