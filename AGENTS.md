# AGENTS.md — H2 OS

Obsidian theme. Single-file CSS (`theme.css`), no build step. Aesthetic: **H2OS 现代化几何美学** — 暖纸白底、降饱和一加红点缀、圆/三角/方几何语法、氢视窗签名；以 2026 年精度重做，不是 2015 年 MD 旧皮肤。

完整设计主文档在作者本地知识库（与本文件冲突时以主文档为准）。宣传素材放在仓库外的 `../promo/`，不进本仓库。

## 设计纪律（不可妥协）

1. **几何语法（砍范围优先级：几何语法 > 红色 > 氢视窗）**
   - **圆** = 默认 / 中性 / 可交互（checkbox、tag、状态点、active rail）。
   - **开关（toggle）例外**：v2.0 起作者原创「折三角」——平行四边形轨道（两等边三角拼成）+ 单三角，关 = 左正立灰三角，开 = 沿斜边折成右倒立红三角。
   - **方** = 结构性内容（code block、table、inline code、callout 主体）。
   - **三角** = 签名（仅氢视窗 + 折叠标记两处，不滥用）。
2. **显式 `&` 嵌套**：每个嵌套选择器必须写 `&`（`& .callout-title` ✓，裸 `.callout-title` ✗）。CSS Nesting 失败静默丢弃整条规则；显式 `&` 保住 Chromium 112 / Safari 16.5 兼容线。
3. **4px 网格**：块级间距（margin / block padding）严格落 4px 网格；**inline 纵向微 padding 允许 2px 半格**（网格组成部分，非例外）；**1px 只留给 hairline border**；`3px / 5px / 7px / 11px / 13px` 永远非法。
4. **现代化优先于还原**：H2OS 已停更，原版与今天更好冲突时选后者（上述 3 条纪律不变）。
5. **日常辨识度 > 氢视窗**：遮住氢视窗与 Minimal 并排，3 秒认不出就返工高频元素（checkbox 圆、callout 三角折角、table hairline）。

## 代码与双模式不变量

- **Light + Dark 双模式**（v1.4 起）：亮色 token 在 `body.theme-light`，暗色整段镜像在 `theme.css` 末尾 DARK MODE 段（`body.theme-dark`）。组件优先走 token；**硬编码色值**（rgba / hex / data-URI 内色值）必须在 DARK MODE 段补暗色覆盖，任何视觉改动亮暗双模式必验。
- **Token 与材质**：优先用官方变量（`--toggle-*`、`--checkbox-*`、`--tab-*`、`--radius-*`），自造变量统一 `--h2-*` 三层（primitive / semantic / component）。中性灰走 stone 暖灰纸感层（含 2% `feTurbulence` 噪点 `fixed`/`pointer-events:none`/打印隐藏）；阴影统一走 `--h2-shadow-*` 暖黑 token（显脏可清空退回），不写内联散值；降饱和一加红仅作交互点缀，heading/正文/普通链接走灰阶，层级靠字重+字号。
- **动效与硬禁区**：过渡限定具体属性（`color`/`background-color`/`border-color`/`opacity`/`transform`）配 `--h2-duration-*`，禁用 `transition: all` 与 layout 属性；`:has()` 严禁写到 `body`/`.workspace`（防 Canvas 白屏）；设置页强制回退系统字体（防 Geometric Sans metrics 破坏原生布局）。
- **先实测 DOM 类名，禁止凭记忆写选择器**：先解包官方 `app.css` 查原文（仅瞬时交互态再让作者 `Cmd+Opt+I` 协助）：
  ```bash
  npx --yes @electron/asar extract /Applications/Obsidian.app/Contents/Resources/obsidian.asar /tmp/obs-asar && grep -oE '\.vertical-tab[a-z-]*' /tmp/obs-asar/app.css | sort -u
  ```

## Style Settings 适配（v2.1 起）

- 配置块为文件头 `/* @settings … */`（YAML，中文用 `title.zh`/`description.zh`）；`class-toggle` 规则写在文件末尾「Style Settings 适配」段，带 `body.h2-xxx` 提高特异性。
- 数值/字体/字重走 `--h2-set-*` 覆盖口（`var(--h2-set-x, 默认值)`，**默认不定义**）。禁止让 Style Settings 直写 `body.is-mobile` / `body.theme-*` 中定义的 token——插件写入 `body.css-settings-manager`（0,1,1）同特异性会按 `<style>` 顺序撞车；仅定义在 `body {}` 的 token（`--h2-margin-ratio`、`--h2-line-height-body`）可直接开放。
- 改动设置项后必须在 harness 装真实 `obsidian-style-settings` 插件（`app.plugins.enablePlugin` + `settingsManager.setSetting('h2os', id, value)`）验证并跑 `regress.mjs`。
- **不开放**：几何语法（圆角、折三角开关、checkbox 圆）、4px 网格、红色只做交互点缀；强调色暂未开放（约 50 处红色硬编码含 data-URI SVG，需先迁 `mask-image`）。

## `theme.css` 区段定位

不维护易漂移的静态行号表，用一行 `awk` 实时列大节：

```bash
awk '/════════/{getline t; if(t!~/════/) print NR": "t}' theme.css
```

## 可视化验证与回归门禁

- **首选渲染 harness**（`dev/render-harness/`）：用 `dev/render-harness/launch.sh` 启指向本仓库的独立 Obsidian 实例 + CDP，程序化切换亮/暗与实时预览/阅读模式（两套 DOM 必须双模式对照，优先量 computed style / rect）。
- **交付前必跑回归**：`node dev/render-harness/regress.mjs <port>` 全项 PASS 才算完成（覆盖折叠竖线对齐、属性区左缘对齐、双模式标题同色、行宽限制、右栏收起后视图切换钮与徽记、设置页左栏宽度、开关几何与折叠态）。**踩到新细节坑，先在 `regress.mjs` 补检查再修**；改 `--nav-*`/`--file-line-width`/`--toggle-*` 时核查几何依赖。
- **备选 DEV_VAULT**：位于 iCloud（`Oort/DEV_VAULT` 无本地软链）：
  `$HOME/Library/Mobile Documents/com~apple~CloudDocs/Universe-storage/Oort-storage/DEV_VAULT`
  本主题挂于 `<DEV_VAULT>/.obsidian/themes/H2 OS`，在 `<DEV_VAULT>/.obsidian/appearance.json` 设 `cssTheme` 为 `"H2 OS"` 后 `Cmd+R`，桌面截图按主文档验收 hairline、4px 网格与辨识度。

## 发版契约（Release Contract）

- **硬红线**：单分支（`main`）开发与发版；未过 `regress.mjs` 与亮暗视觉验收禁止推送 `theme.css` 到 `main`。`manifest.json` 的 `name` 永远为 `"H2 OS"`，`theme.css` 严禁外部网络资源或远程字体；不合规 release 会导致主题被踢出官方 `community-css-themes.json` 索引。
- **版本号升位（作者裁决）**：默认 `patch`（修复/视觉调优/缺口补齐）；`minor` 仅限设计语言级新增或空间结构重设计；`major` 须作者拍板；拿不准就 `patch`。
- **单分支发版**：`git pull --rebase origin main` → bump `manifest.json` 的 `version` → `git commit`（精细 changelog 写进 commit body）→ `git tag <version>`（**精确等于 version，严禁 `v` 前缀**）→ `git push origin main --tags`。
- **CI 强制校验**：[.github/workflows/release.yml](.github/workflows/release.yml) 校验 tag 无 `v` 且 `== version`、`name == "H2 OS"`、无外链资源与必备文件齐全，以白名单资产创建 `--latest` 非 draft release 并自检；发版后在 Obsidian 点「检查更新」确认。
