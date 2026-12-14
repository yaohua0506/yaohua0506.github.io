<h1 align="center">
胡耀华 · 个人简历
</h1>

<div align="center">

[![](https://img.shields.io/github/stars/yaohua0506/yaohua0506.github.io?style=flat)](https://github.com/yaohua0506/yaohua0506.github.io/stargazers)
[![](https://img.shields.io/github/forks/yaohua0506/yaohua0506.github.io?style=flat)](https://github.com/yaohua0506/yaohua0506.github.io/network/members)
[![](https://img.shields.io/github/issues/yaohua0506/yaohua0506.github.io)](https://github.com/yaohua0506/yaohua0506.github.io/issues)
[![](https://img.shields.io/github/last-commit/yaohua0506/yaohua0506.github.io)](https://github.com/yaohua0506/yaohua0506.github.io/commits/main)
[![](https://img.shields.io/badge/dependencies-0-brightgreen)](https://github.com/yaohua0506/yaohua0506.github.io)

</div>

<p align="center">整车动力经济性专家 × AI 驱动整车性能开发 · 纯静态零依赖 · 深空极简 + 明暗双主题</p>

在线预览：<https://yaohua0506.github.io/>

站点本体只有 `index.html` + `style.css` 两个代码文件，加上 `img/` 下的本地图片，不加载任何 CDN、字体或前端框架，断网双击也能正常打开。

## 主要特点

- **零依赖零请求**: 界面图标是内联 SVG，工具链用本地品牌图标（`img/tool-icons/`），字体用系统字体栈，图片全部本地存放，没有任何外部资源请求，首屏无需等待网络。
- **明暗双主题**: 浅色与暗色各一套设计令牌，默认跟随操作系统设置，导航栏右侧的按钮可手动切换并写入 `localStorage`；`<head>` 里的内联脚本在首屏渲染前就确定主题，暗色用户不会看到白闪。
- **项目叙事**: 阿尔特经历按「整车动力经济性开发」与「AI 多智能体与仿真平台」两段职责展开，覆盖山子高科 A0 级增程 SUV、奇瑞中 VAN3.0 混动、动力经济性多智能体系统与插电式混合动力汽车动力经济性仿真能力建设项目四个平级项目，并附获奖提示与代表性项目表；2026 阿尔特X光计划 AI 大赛二等奖（洞察奖）在项目段的获奖提示与荣誉区两处呈现。
- **侧栏名片**: 头像、姓名、职位与「北京 · 20 年汽车工程」一眼可见；下方是 7 条带细描边图标的专业技能与 4 条获奖荣誉摘要，联系方式为两列网格（邮箱整行，微信与 GitHub 并排），微信点击后弹出二维码名片。
- **工作经历选项卡**: 阿尔特（2025.07 — 至今）/ 福田康明斯（2013.04 — 2025.04）/ 奇瑞汽车（2006.07 — 2013.04）按任职时间倒序排列，桌面吸顶、≤640px 横向滚动，支持方向键切换；面板 `id`（如 `#exp-panel-iat`）可直接作为 hash 链接分享，打开后自动切到对应公司；关闭 JS 时三家公司内容按顺序全部展开。
- **技术能力选项卡**: 整车工程（6 项）/ AI 工程（8 项）/ 工具链（7 组）三个选项卡，与工作经历共用同一套交互逻辑但桌面不吸顶，≤640px 三列等宽排布；关闭 JS 时三组内容全部展开；整车工程与 AI 工程只展示技能名 + 描述两列，不带熟练度评分（≤640px 单列堆叠）。工具链按 7 个语义分组展示（整车仿真 / AI 与编排 / 模型与推理 / 深度学习 / 开发环境与工具 / 语言与框架 / 数据与检索），标签配本地品牌图标（`img/tool-icons/` 共 35 个文件），均有官网、点击直达（新窗口打开）。成果区沿用同一套选项卡逻辑，分为专利 / 论文 / 经验报告三组，面板 `id` 同样支持 hash 直链。
- **深空极简**: 浅色白底、暗色近黑底，indigo 单一强调色，四档文字层级、分区编号、卡片化经历，长页面也有清晰的视觉落点。
- **滚动交互**: 顶部阅读进度条、导航自动高亮当前区块、内容滚动淡入，并遵循 `prefers-reduced-motion` 自动降级。
- **响应式**: 在 375 / 768 / 1024 / 1440 四档宽度实测，主要宽度断点为 1140 / 900 / 760 / 640 / 520px；窄屏侧栏回落为顶部区块，表格自动堆叠成卡片；桌面矮屏（≤950px 高）压缩侧栏间距，仍放不下时侧栏内部滚动。
- **打印友好**: `Ctrl + P` 可直接存成 PDF，无论当前是明是暗都强制输出浅色版，并自动展开被选项卡隐藏的面板，隐藏导航、阅读进度条、头像与主题按钮。
- **可访问性**: 语义化标签、`focus-visible` 键盘焦点环、跳转正文的 skip link，正文对比度达到 WCAG AA；微信二维码与获奖证书 / 奖杯大图共用原生 `<dialog>` 弹层，自带焦点圈定与 ESC 关闭。

## 快速开始

1. 克隆本仓库（或直接 fork 后改名成 `USERNAME/USERNAME.github.io`）：

    ```powershell
    git clone https://github.com/yaohua0506/yaohua0506.github.io.git
    ```

1. 打开 `index.html`，按「[内容维护](#内容维护)」一节的对照表替换文字内容。
1. 用你自己的 PDF 覆盖 `Resume.pdf`，**文件名保持 `Resume.pdf`**（大小写敏感）；导航栏的 `CV` 与侧栏的「下载 CV」入口目前已在 `index.html` 中注释，恢复后即可指向该文件。
1. 换掉头像，参考「[更换头像](#更换头像)」。
1. `commit` 并 `push` 到 `main`，GitHub Pages 约 1 分钟后自动重新构建。

## 页面结构

**布局**：

- **顶部导航**（吸顶，60px）：`概览 · 教育 · 经历 · 技能 · 成果 · 荣誉`，最右侧是明暗主题切换按钮；滚动时高亮当前区块并显示顶部进度条
- **左侧栏**（默认宽 300px，≤1140px 收窄为 276px；`position: sticky; top: 60px`）：头像、姓名、职位、元信息（城市 / 年限）、联系方式（两列网格：邮箱整行，微信与 GitHub 并排）、7 条带图标的专业技能与 4 条获奖荣誉摘要
- **右侧栏**：内容区，随页面滚动
- 屏幕宽度 ≤900px 时，侧栏回落成顶部区块，导航变成可横向滑动的一行；此时隐藏专业技能与获奖荣誉（正文已有），只保留元信息与联系方式。桌面端矮屏（≤950px 高）会自动压缩头像与侧栏间距，侧栏放不下时在内部滚动

**正文**：

| 顺序 | 分区 | 锚点 | 格式说明 |
|---|---|---|---|
| — | 概览 Overview（首屏封面，无分区编号） | `#about` | Hero 封面 `.hero`（姓名 / 职位 / 文案 / 关键数字） |
| 1 | 教育背景 Education | `#education` | 时间 + 学校 + 专业 + 学位，配校徽 `img/HIT-dark.png` |
| 2 | 工作经历 Experience | `#experience` | 公司选项卡 `.exp-tabs`（阿尔特 2025.07 — 至今 / 福田康明斯 2013.04 — 2025.04 / 奇瑞汽车 2006.07 — 2013.04，按任职时间倒序）+ `.exp` 卡片（公司/职位/时间地点）+ `.bullets` 职责列表（整车动力经济性开发 / AI 多智能体与仿真平台）+ 获奖提示 `.award-callout` + 代表性项目表 `.table`；阿尔特段落含山子高科 A0 级增程 SUV、奇瑞中 VAN3.0 混动、动力经济性多智能体系统与插电式混合动力汽车动力经济性仿真能力建设项目四个平级项目 |
| 3 | 技术能力 Skills | `#skills` | 分组选项卡 `.skill-tabs`（整车工程 6 项 / AI 工程 8 项 / 工具链 7 组，不吸顶）+ 技能名 / 描述两列 `.skill-list` + 工具链标签 `.tags`（7 个语义分组，图标文件 35 个） |
| 4 | 专利 · 论文 · 经验报告 Publications | `#publications` | 成果选项卡 `.pub-tabs`（专利 13 项 / 论文 3 篇 / 经验报告 12 篇）+ `.pub-cards` 卡片（标题 / 类型状态 / 时间 / 署名，专利标题可点击查看原文） |
| 5 | 获奖与荣誉 Honors | `#honors` | `[A1]` 编号 + 奖项 + 日期 + 角色/项目 + 奖杯 / 证书缩略图（点击看大图）；2026 阿尔特X光计划 AI 大赛二等奖（洞察奖）置顶展示并配奖杯缩略图 |

> 表格在 760px 以下自动堆叠成卡片（`th.t-key` 变成卡片标题，`td[data-label]` 显示字段名）。
> 分区标题的 `01–05` 编号由 CSS 计数器按 DOM 顺序自动生成（概览首屏无标题、不计入编号），增删分区不用手改序号。

## 目录结构

```
.
├── index.html     页面结构 + 全部文字内容 + 内联脚本（主题 / 选项卡 / 弹层 / 滚动交互）
├── style.css      设计令牌 + 明暗双主题 + 组件样式 + 响应式 + 打印样式
├── img/           本地图片：头像、校徽、公司 logo、微信二维码、奖杯与证书图（`*-thumb.webp` 为缩略图）等
│   └── tool-icons/ 工具链品牌图标（35 个，SVG / PNG，见下方来源说明）
├── Resume.pdf     简历占位文件，请替换成你自己的（文件名保持不变）
├── .nojekyll      告诉 GitHub Pages 不要用 Jekyll 处理
├── .gitignore     忽略私人资料、临时截图与系统文件
├── AGENTS.md      开发约束与易错点（维护站点时先读）
└── README.md      本文件
```

`img/douyin-qr.png`（原抖音二维码）与 `img/IP.jpg` 当前都没有被页面引用，可按需清理。

**工具链图标来源**：彩色 Logo 取自 [devicon](https://devicon.dev/)（MIT）与 [simple-icons](https://simpleicons.org/)（CC0），其中 Claude Code 使用 Claude 星芒标识，MinerU 用官方仓库 SVG，ModelScope、GGUF、FAISS 用本地 PNG，llama.cpp 取自 [ggml-org/llama.brand](https://github.com/ggml-org/llama.brand)（CC BY-NC 4.0，用于标识项目），AVL Cruise 取自本机安装目录 `resource\svgicons\ProductIcons\cruise.svg`，AMESim 取自 `Amesim\AMESim.ico` 的 256px 帧，Strata 取自官方 logo lockup 裁剪出的三道横条标识（`strata.svg`）；均为各品牌商标，仅用于标识对应工具。新增图标时放进 `img/tool-icons/`，在 `.tag`（`a` 或 `span`）里加一个 16×16 的 `<img class="tool-ico">` 即可；横向长条 Logo 追加 `tool-ico--wide`，深色剪影追加 `tool-ico--dark`，深底亮字的双色图标追加 `tool-ico--swap`，暗色主题下需要提亮的彩色图标追加 `tool-ico--lift`（AMESim 在用）。

## 视觉规范

- **明暗双主题**: 所有颜色走 CSS 变量。浅色令牌定义在 `:root`，暗色令牌定义在 `:root[data-theme="dark"]`，由 `<html data-theme="light|dark">` 切换。
- **配色**:
  - 强调色 `--accent: #4f46e5`（indigo）；文字链接与高亮另用 `--accent-strong`，浅色 `#4338ca`、暗色 `#818cf8`，保证深底上的对比度
  - 背景 `--bg` 浅色 `#ffffff` / 暗色 `#0a0a0b`，卡片 `--surface` 浅色 `#ffffff` / 暗色 `#141416`
  - 文字分 `--text / --text-2 / --text-3 / --text-4` 四档
- **主题切换**: 首次访问读 `prefers-color-scheme`，点击导航按钮后写入 `localStorage.theme`，之后以用户选择为准；未手动选择时跟随系统变化。
- **字体**: 系统字体栈 `--font-sans` / `--font-mono`（Segoe UI / PingFang SC / Cascadia Code 等），零外部请求。
- **侧栏图标**: 专业技能每条一个 14×14 内联 SVG，`stroke-width: 1.7`、圆头圆角，`currentColor` 取 `--text-3`，暗色与打印自动跟随；奖项年份用 mono 10px 小字。
- **间距**: 分区之间 `48px`，卡片内边距 `24–26px`，圆角 `10 / 14px`。
- **动效**: 过渡统一 `180–200ms`；滚动淡入由页面底部内联脚本控制，`prefers-reduced-motion: reduce` 时全部关闭。
- **打印**: `@media print` 会用浅色令牌覆盖当前主题，去掉阴影与彩色底，并保证表格分页时不被拆断。

## 内容维护

简历正文唯一来源是 `index.html`，改文字时直接改对应区块即可：

| 要改的内容 | 在 index.html 里找 |
|---|---|
| 姓名 | Hero 的 `<h1 class="hero-name">`、侧栏 `<p class="side-name">` 与页脚 `.footer`（三处保持一致） |
| 页面标题 / 分享信息 | `<head>` 里的 `<title>`、`<meta name="description">`、`og:title`、`og:description`；`og:title` 目前仍是旧值 `hhh` |
| 侧栏元信息（城市 / 年限） | `<ul class="side-meta">` |
| 侧栏专业技能 / 获奖荣誉 | `.side-skills` 下的 `.side-bio.side-skill` 与 `.side-honors` 下的 `.side-awards` |
| 侧栏技能图标 | 每条技能 `<li>` 开头的 `.side-skill-ico`，14×14 内联 SVG，换图标只改 `<path d="…">` |
| 联系方式 | `<ul class="social-icons">`（邮箱、微信、GitHub；「下载 CV」入口已注释，恢复时取消 `index.html` 中的注释） |
| 微信二维码 | 对应 `<a>` 上的 `data-qr`（图片路径）、`data-title`（弹层标题）、`data-alt`（替代文字），图片放 `img/`；获奖配图改用 `data-photo`，共用同一个弹层 |
| 关键数字 | Hero 内的 `<ul class="hero-stats">` |
| 首屏个人简介 | `#about` 下的 `.hero-sub` |
| 一段工作经历 | `<article class="exp exp-panel">`，整块复制/删除，并同步选项卡按钮与 `aria-controls`；面板 `id` 同时是可分享锚点，改名会破坏旧链接 |
| 任职时间 | 选项卡 `.exp-tab-meta`、卡片 `.exp-when`（中文）与 `.exp-when .en`（英文），一家公司共 3 处，需一起改 |
| 核心职责 | `.bullets` 下的 `<li>`，新增条目照抄一行 |
| 技术能力技能条目 | `.skill-list` 下的 `<li>`，两行：`.skill-name` + `.skill-desc`，新增照抄一条 |
| 代表性项目 | `<table class="table table-stack">`，新增行照抄 `<tr>`，首列用 `<th scope="row" class="t-key">` |
| 专利 / 论文 / 经验报告 | `.pub-panel` 下的 `<ul class="pub-cards">`，新增卡片照抄 `<li>`，并按顺序改 `.pub-num`；面板 `id`（`#patents` / `#papers` / `#reports`）是可分享锚点 |
| 工具链标签 | `.tags` 下的 `<li><a class="tag" href="…">`；外链统一 `target="_blank" rel="noopener noreferrer"`。如需保留不可点的内部标签，用 `<li><span class="tag">` |
| 获奖 / 学历 | `.awards li` / `.edu li`；获奖缩略图用 `data-photo` 指向大图 |
| 主题颜色 | `style.css` 顶部的 `:root` 与 `:root[data-theme="dark"]` |
| 更新时间 | 页脚 `.footer` |

**改专利 / 论文 / 报告数量时**，同步成果选项卡上的 `13 项 / 3 篇 / 12 篇` 与对应 `.pub-note`；专利数还出现在首屏 `hero-stats`，共三处要一起改，论文与报告数各两处。

**加一个新的二维码入口**（例如小红书）只需复制一个 `<li>`，改掉图标、文案和三个 `data-*` 属性，弹层不用动：

```html
<li>
  <svg class="ico" viewBox="0 0 24 24" aria-hidden="true"><path d="..." /></svg>
  <a href="img/xhs-qr.png" target="_blank" rel="noopener"
     data-qr="img/xhs-qr.png" data-title="小红书扫码关注"
     data-alt="小红书二维码，扫码关注">小红书<span class="en">RED · 扫码关注</span></a>
</li>
```

## 更换头像

头像位于侧栏顶部，文件是 `img/avatar.webp`（444×444，WebP，约 10 KB），由 `.avatar` 容器内的 `<img>` 引用，CSS 负责圆形裁剪：

```css
.avatar { border-radius: 50%; overflow: hidden; }
.avatar img { display: block; width: 100%; height: 100%; object-fit: cover; }
```

`.avatar` 的径向渐变作为图片加载前的占位，加载完成后被图片覆盖。

更换时：

1. 准备一张正方形头像图（建议 444×444 或更大），转成 WebP 覆盖 `img/avatar.webp`。
2. 若主体不在正中，调整 `object-position`（例如 `object-position: 50% 40%`）微调裁剪重心。
3. `<img>` 上的 `width="148" height="148"` 用于占位防抖动，与 CSS 默认显示尺寸一致，改尺寸时两边同步即可。

## 替换简历

`Resume.pdf` 现在仍是占位文件。用你自己的 PDF 覆盖它，**文件名保持 `Resume.pdf`**（大小写敏感）。
导航栏的 `CV` 与侧栏的「下载 CV」入口当前在 `index.html` 中被注释掉，需要时取消注释即可指向新文件。

## 深浅色主题

- **默认**：跟随操作系统（`prefers-color-scheme`）。
- **手动切换**：点击导航栏右侧按钮，浅色显示月亮、暗色显示太阳，选择写入 `localStorage.theme`。
- **防白闪**：`<head>` 里的内联脚本在样式表加载前就设置 `data-theme`，暗色用户不会先看到白屏再变黑。
- **打印**：`@media print` 强制使用浅色令牌，暗色主题下导出的 PDF 仍是白底黑字。
- **想固定成某一个主题**：把 `<head>` 脚本里的 `data-theme` 直接写死即可，或删除脚本、在 `<html>` 上写死 `data-theme="dark"`。

## 本地调试

1. 直接双击 `index.html`，改完存盘刷新即可，不需要构建步骤。
1. 想模拟手机效果，浏览器开发者工具里切到 375px / 768px 宽度查看。
1. 想检查打印效果，`Ctrl + P` 打开打印预览，A4 纸张下确认分页是否合适。
1. 想检查暗色主题，点击导航栏右侧按钮，或直接给 `<html>` 加上 `data-theme="dark"`。

## 部署方式

- 仓库名必须是 `用户名.github.io`，且为 **Public**
- Settings → Pages → **Source 选 `Deploy from a branch`**，分支 `main`，目录 `/ (root)`
- 每次 `git push` 到 `main`，Pages 会自动重新构建，约 1 分钟生效

日常更新：

```powershell
git add -A
git commit -m "更新内容"
git push
```

## 已知占位

- `og:title` 仍是旧值 `hhh | Vehicle Power Performance …`；`<title>` 与 `<meta name="description">` 已改为 `Yaohua Hu` / 胡耀华，改身份信息时四处一起同步。
- `Resume.pdf` 仍是 858 字节的占位文件。
