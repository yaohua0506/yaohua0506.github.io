# AGENTS.md

纯静态个人简历站（GitHub Pages），无构建、无依赖、无测试框架。改完直接刷新 `index.html` 即可，**不要**引入 npm、打包器或前端框架。

## 仓库结构

- `index.html` —— 页面结构 + 全部中文文案 + 页内内联 JS（主题、选项卡、弹层、滚动交互）。
- `style.css` —— 设计令牌、明暗主题、组件、响应式、打印样式；顶部注释有 15 节目录。
- `img/`、`img/tool-icons/` —— 本地图片与工具品牌图标；`Resume.pdf` 被导航、Hero、侧栏三处引用，文件名大小写敏感。
- `参考资料/`（已 gitignore）是私人简历/面试资料，不是站点资源，不要提交或链接。
- 内容维护的详细对照表见 `README.md`；本文件只记录容易踩的坑和约束。

## 验证（无自动化测试）

每次改动至少检查：直接打开 `index.html` → 明/暗主题 → 375 / 768 / 1024 / 1440 宽度 → `Ctrl+P` 打印预览 → 键盘 Tab 与 `Esc` 关闭弹层。部署就是 `git push` 到 `main`，GitHub Pages 从仓库根目录自动重建。

## 硬约束

- **零外部请求**：不加 CDN、web font、远程图片或脚本；图标用内联 SVG 或 `img/tool-icons/` 本地文件。页面承诺断网可打开。
- **颜色只用 CSS 变量**：浅色令牌在 `:root`，暗色在 `:root[data-theme="dark"]`，打印在 `@media print` 覆盖。硬编码颜色会同时破坏暗色与打印。
- **文案唯一来源是 `index.html`**，不要另建 JSON / Markdown 数据源。

## 容易改错的地方

- **主题防白闪**：`<head>` 内联脚本必须在 `style.css` 之前写入 `data-theme`；按钮切换写入 `localStorage.theme`。不要把这个脚本挪到 body 末尾。
- **选项卡降级**：无 JS 时三组面板应全部展开，`.js` 类由底部脚本加到 `<html>` 后才显示选项卡。不要在 HTML 里预置 `hidden`；新增/删除面板要同步 `id` / `aria-controls` / `aria-labelledby` / `aria-selected` / `tabindex`，否则 ARIA 与方向键切换会错。
- **hash 同步**：工作经历与成果选项卡启用 `hashSync`，面板 `id` 就是可分享锚点，改 id 会破坏旧链接；技能选项卡不启用。
- **共用弹层**：唯一的 `<dialog id="qrModal">` 同时处理 `data-qr`（二维码）和 `data-photo`（获奖大图），后者切 `is-photo` 类。新增入口只需加带 `data-*` 的 `<a>`，不要再建第二个 dialog。
- **数字多处重复**：专利数（13）同时出现在成果选项卡、`.pub-note` 与 Hero `hero-stats`；论文/报告数在选项卡与 `.pub-note` 各一份；侧栏技能 `data-v` 必须与 `aria-label="熟练度 N 分…"` 一致；姓名出现在 Hero、侧栏、`<title>`、`og:title`（`og:title` 目前仍是旧的 `hhh`，改身份信息时别漏）。
- **分区编号**：`01–05` 由 CSS 计数器（`.section h2::before`）按 DOM 顺序生成（概览首屏无标题、不计入编号），增删分区不用手改数字，但要同步顶部导航与 `README` 分区表。
- **打印**：`@media print` 负责展开所有被 JS 隐藏的面板、隐藏选项卡/导航/主题按钮、把暗色令牌压成浅色。动了选项卡或布局必须回归打印。
- **响应式断点**：1140 / 900 / 760 / 640 / 520px，另有 `min-width: 901px and max-height: 950px` 的矮屏压缩；≤900px 侧栏变顶部并隐藏侧栏技能与荣誉。新增区块时检查这几档。
