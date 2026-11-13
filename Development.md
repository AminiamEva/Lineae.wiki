# 开发

## 仓库结构

```text
apps/web/           浏览器编辑器（Tiptap / ProseMirror / MathLive）
  src/main.js       组装编辑器、工具栏、源码视图与文件流程
  src/editor/       公式节点、光标动画、LaTeX 编解码、查找、引用等
  config.yaml       默认配置与全部快捷键
  pages.css         页面排版与交互样式
apps/desktop/       Tauri 2 外壳、桥接脚本、打包配置
tests/              node:test 数据与 UI 测试，editor.cjs 浏览器回归
docs/               架构、路线图、参考文献引擎文档
.github/workflows/  pages.yml（Web 部署）、desktop.yml（桌面预览）
```

## 环境

- Node.js 与 npm
- Playwright 的 Chromium（仅浏览器回归需要）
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

# 浏览器回归（需要 MathLive 与 Chromium）
npx playwright install chromium
node tests/editor.cjs
```

按风险选择验证范围：改动 LaTeX 编解码时至少跑对应数据测试；改动交互或样式时跑 `tests/editor.cjs`；只改文档通常不需要跑测试。

## CI

**`pages.yml`** —— push 到 `main` 或手动触发：

1. `npm ci`、`npm run build`
2. LaTeX 与配置测试
3. 参考文献测试
4. vendored MathLive
5. 浏览器回归
6. 部署到 GitHub Pages

**`desktop.yml`** —— pull request、`v*` 标签或手动触发：

1. 同样的 Web 构建与测试
2. Tauri Windows 打包
3. 上传 `lineae-desktop-preview-<sha>` artifact
4. 标签构建把安装包与便携版附到 prerelease

## 发布

- **Web**：合并到 `main` 后自动部署，无需额外操作。
- **桌面预览**：打一个 `v0.1.0-preview.N` 标签并推送，`desktop.yml` 会构建并发布 prerelease。

```bash
git tag -a v0.1.0-preview.3 -m "Lineae desktop preview v0.1.0-preview.3"
git push origin v0.1.0-preview.3
```

## 代码约定

- 保持现有的模块边界：编辑器逻辑放 `apps/web/src/editor/`，不要塞进 `main.js`。
- LaTeX 支持范围的改动必须同时补测试，尤其是「不支持的构造要原样保留」这类回归。
- 生成的 `apps/web/editor.mjs` 与 `apps/web/vendor` 不提交。
- 界面文案同时提供中英文，走现有的 `t()` 与文案表，不要硬编码单语字符串。

## 贡献与反馈

项目仍处于早期，内部接口可能变化。发现 bug 或 LaTeX 兼容性问题时，附上最小可复现的 `.tex` 文件最有用：

<https://github.com/AminiamEva/Lineae/issues>

正式的对外贡献流程尚未建立，见 [CONTRIBUTING.md](https://github.com/AminiamEva/Lineae/blob/main/CONTRIBUTING.md)。

## 许可证

除非另有说明，Lineae 原创源代码以 **AGPL-3.0-only** 授权。第三方库与资源保留各自许可。见 [LICENSE](https://github.com/AminiamEva/Lineae/blob/main/LICENSE)。
