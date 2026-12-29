# DESIGN.md — Zirko（锆刃）Design System

> 格式遵循 [Stitch DESIGN.md 规范](https://stitch.withgoogle.com/docs/design-md/specification/)（与 `VoltAgent/awesome-design-md` 的 9 章结构一致），面向 AI 编码代理与前端贡献者。所有 token 与组件数值均直接取自生产代码 `frontend/src/styles/app.css`，对比度按 WCAG 2.1 相对亮度公式实测计算，非理论估算。
>
> 配套可视化样张：
> - 浅色目录：[`docs/design/preview.html`](docs/design/preview.html)
> - 深色目录：[`docs/design/preview-dark.html`](docs/design/preview-dark.html)
> - 品牌标志包与单色派生：[`docs/brand/`](docs/brand/)（`mark.svg` / `favicon.svg` / 材质主图标）

---

## 1. Visual Theme & Atmosphere

**核心意象：以瓷破金（Porcelain over Titanium）。** Zirko（锆刃）的名字取自氧化锆陶瓷刀具——坚硬、耐磨、切面锋利；视觉语言同样建立在**白瓷釉面**与**拉丝钛金属**的冷暖与刚柔对照上。

- **双主题对偶，而非一深一浅的反转滤镜**：
  - **浅色「钛银瓷白」**：冷调钛银灰画布（`#F3F5F8`）托起纯白釉面卡片（`#FFFFFF`），深钛墨色正文，青瓷（Celadon）作刃口细线。整体像一块瓷白实验台，干净、低温、精确。
  - **深色「钛黑曜石」**：低发射深曜石画布（`#101318`）+ 石墨蓝灰卡片（`#181D25`），正文用珍珠银（`#EEF1F6`）而非刺眼的纯白，青瓷提亮为薄荷青瓷（`#58CCB3`）。适合长时间审阅提示词、正则脚本与工具轨迹。
- **材质克制，不用 AI 套模板风格**：禁止紫色/靛蓝霓虹渐变、发光球体、玻璃拟态泛滥、大面积高饱和色块。层级由**表面明度差、1px 细描边、内高光与接触阴影**建立。
- **反相主行动（Inverted Primary）**：浅色主题主按钮是深钛黑（`#232832`），深色主题主按钮反相为珍珠银（`#E8EDF4`）。品牌色青瓷**不用于主 CTA 底色**，只用于选中缝、焦点环、开关、链接和成功状态——这让「当前可执行的动作」与「当前已激活的状态」一眼可分。
- **密度与留白**：工具型工作台，信息密度中等偏高（正文 13px、控件高 27–33px），但消息流与悬浮输入岛周围留出明确呼吸空间（输入岛最大宽 840px，下方 14px 安全边距）。面向模型状态、运行阶段与错误原因给足解释文字，不做沉默的状态图标。

## 2. Color Palette & Roles

### 2.1 浅色主题「钛银瓷白」（默认）

| Role | Token | Hex | 功能角色与使用边界 |
|---|---|---|---|
| Canvas / 画布 | `--bg` | `#F3F5F8` | 主工作区背景、滚动底色 |
| Panel / 面板 | `--bg-panel` | `#FAFBFD` | 顶栏、页签栏背景 |
| Surface / 釉面卡片 | `--surface` | `#FFFFFF` | 卡片、输入框、弹窗主表面 |
| Surface 2 / 次级表面 | `--surface-2` | `#F6F8FA` | 软按钮（`.soft`）、表头、底部操作栏 |
| Surface 3 / 凹槽表面 | `--surface-3` | `#EDF0F5` | 默认徽标底、`kbd` 键帽底 |
| Rail / 导航轨 | `--rail-bg` | `linear-gradient(180deg,#F1F3F7 0%,#E8ECF2 100%)` | 58px 左导航轨垂直钛银渐变（唯一允许的线性渐变容器） |
| Sidebar / 会话侧栏 | `--sidebar-bg` | `#F7F8FB` | 248px 任务会话栏 |
| Hairline / 细描边 | `--line` | `#DFE4EC` | 卡片、面板常规 1px 边框 |
| Hairline Soft / 弱分割 | `--line-soft` | `#E9EDF3` | 列表内分隔线、软按钮边框 |
| Line Strong / 强调描边 | `--line-strong` | `#CCD3DE` | 输入岛边框、滑块关闭轨道、hover 边框 |
| Ink Primary / 主文字 | `--ink` | `#15181E` | 标题、正文、关键数值（不用纯黑 `#000`） |
| Ink Secondary / 次文字 | `--ink-2` | `#49505E` | 正文说明、标签、按钮默认文字 |
| Ink Tertiary / 辅助文字 | `--ink-3` | `#646B7A` | 辅助说明、占位提示、时间戳（浅色全底色均 ≥4.5:1） |
| Primary CTA / 主按钮 | `--primary` | `#232832` | 深钛主按钮底色（配 `--primary-hi #333B49` 顶部微高光） |
| Primary Hover | `--primary-hover` | `#141821` | 主按钮按下/悬停深钛色 |
| On Primary / 主按钮文字 | `--primary-ink` | `#FFFFFF` | 主按钮前景 |
| Jade / 青瓷强调 | `--jade` | `#1C7C6E` | 激活缝、链接、焦点环、开关开启轨 |
| Jade Strong / 青瓷深阶 | `--jade-strong` | `#146356` | 青瓷徽标文字（在 `--jade-soft` 上） |
| Jade Soft / 青瓷浅底 | `--jade-soft` | `#E6F4F1` | 选中态底、状态胶囊底 |
| Jade Line / 青瓷边 | `--jade-line` | `#B9E1D9` | 开启态胶囊描边 |
| Jade Ring / 焦点光晕 | `--jade-glow` | `rgba(28,124,110,.13)` | 输入框 3px 焦点环 |
| Info Blue | `--blue` / `--blue-soft` | `#2B63D9` / `#EDF3FF` | 信息提示（少量使用） |
| Feedback OK | `--ok` / `--ok-soft` / `--ok-line` | `#167344` / `#EBF8F0` / `#BFE7CD` | 成功状态（配合文字或 ✓，不单靠颜色） |
| Feedback Warn | `--warn` / `--warn-soft` / `--warn-line` | `#A35208` / `#FFF6E8` / `#F2D59E` | 未声明许可、审批提醒 |
| Feedback Error | `--err` / `--err-soft` / `--err-line` | `#C32B2B` / `#FDF0EF` / `#F4C6C3` | 危险按钮、错误边框（配 `--err-line`） |
| Code / Terminal | `--code-bg` / `--code-ink` / `--term-bg` | `#F4F6F9` / `#232A36` / `#12161D` | 行内代码块；终端区统一深底浅字 |
| Diff | `--diff-add-bg` / `--diff-del-bg` | `#EBF8EF` / `#FDF0EF` | 文件变更 diff 底色（带行号 gutter） |

### 2.2 深色主题「钛黑曜石」

| Role | Token | Hex | 功能角色 |
|---|---|---|---|
| Canvas / 画布 | `--bg` | `#101318` | 深曜石主背景 |
| Panel / 面板 | `--bg-panel` | `#14181F` | 顶栏背景 |
| Surface / 卡片 | `--surface` | `#181D25` | 卡片、输入框、弹窗 |
| Surface 2 / 次级 | `--surface-2` | `#1E242E` | 软按钮、底部操作栏 |
| Surface 3 / 凹槽 | `--surface-3` | `#272E3A` | 徽标默认底、`kbd` 底 |
| Sidebar | `--sidebar-bg` | `#13171E` | 会话侧栏 |
| Hairline | `--line` / `--line-soft` / `--line-strong` | `#2A313D` / `#222832` / `#394251` | 三级边框阶梯 |
| Ink | `--ink` / `--ink-2` / `--ink-3` | `#EEF1F6` / `#BCC4D0` / `#919BAA` | 三级文字（深色禁用纯白大面积正文） |
| Primary CTA（反相） | `--primary` / `--primary-ink` | `#E8EDF4` / `#151A22` | 珍珠银主按钮 + 深钛文字 |
| Jade | `--jade` / `--jade-strong` / `--jade-soft` | `#58CCB3` / `#74DCC5` / `#153029` | 深色提亮青瓷 |
| Feedback | `--ok` / `--warn` / `--err` | `#5AD993` / `#F0BC56` / `#FF8B8B` | 柔化去饱和状态色（底色分别为 `#12291C`、`#2B2110`、`#30181B`） |

### 2.3 实测 WCAG 对比度（WCAG 2.1 相对亮度公式）

| 组合 | 前景 / 背景 | 实测比值 | 等级 |
|---|---|---|---|
| 浅色主文字 on 卡片 | `#15181E` / `#FFFFFF` | **17.78 : 1** | AAA |
| 浅色次文字 on 卡片 | `#49505E` / `#FFFFFF` | **8.10 : 1** | AAA |
| 浅色辅助文字 on 画布 | `#646B7A` / `#F3F5F8` | **4.90 : 1** | AA（白底 5.35:1） |
| 浅色青瓷链接 on 卡片 | `#1C7C6E` / `#FFFFFF` | **5.05 : 1** | AA |
| 浅色青瓷徽标 on 浅青瓷底 | `#146356` / `#E6F4F1` | **6.30 : 1** | AA |
| 浅色成功/警告/错误文字 on 各自浅底 | `ok/warn/err` / `*-soft` | **5.38 / 5.20 / 5.10 : 1** | AA |
| 浅色主按钮文字 | `#FFFFFF` / `#232832` | **14.78 : 1** | AAA |
| 深色主文字 on 卡片 / 画布 | `#EEF1F6` / `#181D25` 或 `#101318` | **14.94 / 16.44 : 1** | AAA |
| 深色次文字 / 辅助文字 on 卡片 | `#BCC4D0` / `#919BAA` on `#181D25` | **9.62 / 6.02 : 1** | AAA / AA |
| 深色青瓷文字 on 卡片 | `#58CCB3` / `#181D25` | **8.62 : 1** | AAA |
| 深色反相主按钮文字 | `#151A22` / `#E8EDF4` | **14.84 : 1** | AAA |

### 2.4 品牌材质参考色（图标与横幅专用，勿直接当 UI 背景）

白瓷釉面 `#F4F4F1` → `#DCDCD8`；深钛棱面 `#232832`；钛银高光棱面 `#8D97A5`；青瓷棱线 `#2FA38E`（实体渲染材质色）。UI 组件仍使用 2.1/2.2 的语义 token。

## 3. Typography Rules

**零远程字体 / 零 CDN**。字体全部来自系统栈，保证离线、内网与 GitHub 构建环境 100% 可用。

- **界面与正文 `--font-sans`**：
  `"Inter","Segoe UI Variable Text","Segoe UI","PingFang SC","Microsoft YaHei UI","Microsoft YaHei",system-ui,sans-serif`
  （Windows 优先 Segoe UI Variable Text 拉丁字形 + 微软雅黑中文回退；macOS/Linux 自动回退 Inter/system-ui/PingFang SC。）
- **代码与等宽 `--font-mono`**：
  `"Cascadia Code","JetBrains Mono","Cascadia Mono",Consolas,ui-monospace,monospace`
- **数字对齐**：token 计数、统计、表格数值优先使用等宽字体或 `font-variant-numeric: tabular-nums`。

| Level | 实测字号 / 行高 | 字重 | 字距 | 典型用途 |
|---|---|---|---|---|
| Hero Title | 23px / 1.3 | 600 | `-0.018em` | 空状态主标题「今天让 Zirko 做什么？」 |
| Modal H2 | 15.5px / 1.35 | 600 | `-0.018em` | 弹窗标题（`.modal-head h2`） |
| Section Title | 14px / 1.4 | 600 | `-0.01em` | 卡片标题、设置分组标题 |
| Body | 13px / 1.55 | 400 | `0` | `body` 默认正文与消息正文 |
| Prompt Input | 13.5px / 1.55 | 400 | `0` | 悬浮输入岛 `.prompt-ta` |
| Button / Label | 12.5px / 1.4 | 500 | `0` | `.btn`、`.inp` 输入文字；`.field > label` 为 12px/600 |
| Small | 12px / 1.5 | 400 | `0` | `.small` 说明文字、代码块（12px/1.6） |
| Tiny / Meta | 11px / 1.5 | 400–500 | `0` | `.tiny`、`.badge`（11px/500）辅助元信息 |
| Micro Label | 10.5px | 500 | `0` | `kbd` 键帽；`.rnav` 10px/500 轨道标签（仅图标下方短词） |
| Brand Lockup | 11px | 700 | `-0.02em` | 顶栏 `.brand-txt`（左轨道品牌图标为 36px 白瓷方板） |

**规则：**
- 标题层级靠**字号差（23 → 15.5 → 14 → 13）**与 600 字重建立，不给正文堆粗体；中文强调优先用 `--ink` 与位置层级，而非斜体（中文无斜体设计，斜体会被机械倾斜）。
- 单行省略（`.ellipsis`）必须配 `title` 提示或可展开详情；代码、路径允许折行，长 URL 使用 `overflow-wrap: anywhere`。
- 最小正文不低于 12px；11px 仅用于次要元信息与徽标，颜色使用 `--ink-2` 或已达 AA 的 `--ink-3`。

## 4. Component Stylings

### 4.1 按钮 `.btn`

| 变体 | 样式定义 | 状态规范 |
|---|---|---|
| 默认（边框按钮） | `height:31px; padding:0 11px; border-radius:8px; font-size:12.5px; font-weight:500; background:var(--surface); border:1px solid var(--line); color:var(--ink-2); box-shadow:var(--shadow-xs)` | hover：`bg→--surface-2`、`border→--line-strong`、文字 `--ink`；transition 背景/边框 `var(--dur)`（.16s） |
| 主按钮 `.btn.primary` | `background:linear-gradient(180deg,var(--primary-hi),var(--primary)); color:var(--primary-ink); border-color:var(--primary)` | hover：`background:var(--primary-hover)`；一屏只保留一个主 CTA |
| 青瓷按钮 `.btn.jade` | `background:var(--jade); border-color:var(--jade)`，浅色文字 `#FFFFFF`、深色文字 `#101318`（深底薄荷青瓷上保证高对比） | 仅用于与青瓷状态直接绑定的确认，不与主按钮并排争抢 |
| 软按钮 `.btn.soft` | `background:var(--surface-2); border-color:var(--line-soft); box-shadow:none` | 次级批量操作、工具条按钮 |
| 幽灵按钮 `.btn.ghost` | `background:transparent; border-color:transparent; color:var(--ink-3)` | hover：`bg:var(--hover)`、文字 `--ink` |
| 危险按钮 `.btn.danger` | `color:var(--err); background:var(--err-soft); border-color:var(--err-line)` | 永久删除、清空等需二次确认的操作；与主按钮拉开间距 |
| 尺寸阶梯 | 默认 31px / `.sm` 27px（字号 11.5px，圆角 7px）/ `.xs` 23px（字号 11px，圆角 5px） | `.xs` 仅用于紧凑表格/卡片内行内动作，周围留出 ≥8px 间距 |
| 禁用态 | `:disabled { opacity:.45; cursor:not-allowed }` | 异步进行中按钮同时显示加载文案，不只禁用 |
| 焦点态 | 全局 `:focus-visible { outline:2px solid var(--jade); outline-offset:2px }` | 永不移除键盘焦点环 |

### 4.2 图标按钮与轨道按钮

- `.icon-btn`：`30×30px`，圆角 `7px`，默认文字色 `--ink-3`，hover `bg:var(--hover); color:var(--ink)`；选中态 `.icon-btn.on` 用 `background:var(--jade-soft); color:var(--jade)`。必须带 `title` 或 `aria-label`。
- 左导航轨道 `.rail` 宽 `58px`（≤1240px 时 `54px`），内含 `.brand-mark`（36×36 白瓷 Z 图标）与 `.rnav`（`46×46px` 圆角 10px，图标 17px + 10px 文字上下排列）。
- `.rnav` 当前选中态：白/深色釉面浮起卡片（`background:var(--surface); box-shadow:var(--shadow-card); border:1px solid var(--line-soft)`）+ **左侧 3px 青瓷缝指示**（`::before { left:-6px; top:14px; bottom:14px; width:3px; background:var(--jade); border-radius:0 3px 3px 0 }`）。

### 4.3 输入框 `.inp` 与悬浮输入岛

- `.inp` / `.sel`：高 `33px`，`padding:0 10px`，圆角 `8px`，`background:var(--surface)`，`1px solid var(--line)`，字号 `12.5px`；多行 `textarea.inp` 最小高 `72px`，内边距 `8px 10px`。
- 焦点态：`:focus { outline:none; border-color:var(--jade); box-shadow:0 0 0 3px var(--jade-glow) }`——用青瓷描边 + 柔光晕替代生硬的默认蓝框。
- 每个输入项遵循 `.field`（`margin-bottom:13px`）结构：上方显式 `<label>`（12px/600），下方辅助说明 `.hint`（11.5px `--ink-3`）。错误文案紧贴字段下方显示原因与修复建议。
- 悬浮输入岛 `.composer-card`：`background:var(--surface)`、`border:1px solid var(--line-strong)`、`border-radius:16px`、`padding:10px 12px 9px`、阴影 `0 12px 32px -20px rgba(18,26,40,.28),0 2px 6px rgba(18,26,40,.05)`；容器 `.composer-wrap` 居中 `max-width:840px`。`:focus-within` 时边框转 `--jade` 并加 3px `--jade-glow` 外环。

### 4.4 开关与徽标

- 开关 `.sw`：`32×19px` 胶囊轨道（`border-radius:999px`），默认轨道 `--line-strong`；内部滑块圆点 `15×15px` 白底 + `0 1px 3px rgba(0,0,0,.25)`；开启时轨道 `--jade`、圆点 `transform:translateX(13px)`，过渡 `var(--dur)`（.16s）。保留原生 `<input type="checkbox">` 可键盘聚焦与读屏。
- 徽标 `.badge`：`height:21px; padding:0 7px; border-radius:999px; font-size:11px; font-weight:500`，默认 `bg:--surface-3`；语义变体 `.jade` / `.ok` / `.warn` / `.err` 使用各自的 `*-soft` 底与深色文字。许可状态必须「颜色 + 文字」同时表达（例如 `MIT` / `未声明` / `AGPL-3.0` 文字标签）。

### 4.5 卡片、模态框、导航与消息

- `.card`：`background:var(--surface); border:1px solid var(--line); border-radius:12px; box-shadow:var(--shadow-card); overflow:hidden`；内部 padding 按密度取 12 / 14 / 16px。
- 顶栏 `.topbar`：高 `49px`，`background:var(--bg-panel)`，底部 `1px solid var(--line)`，`user-select:none`；左侧品牌与面包屑，右侧状态胶囊 + 模型选择 + 工具按钮 + `1px×20px` 竖分隔线（`.topbar-divider`）+ 自定义窗控。非交互区域支持窗口拖动，按钮区域不触发拖动。
- 消息头 `.m-avatar`：`22×22px` 圆角 `7px`，助手使用白瓷 Z 小图标（透明底），不叠加默认深色方块。
- 模态框：遮罩 `.modal-backdrop` 为 `rgba(15,20,30,.34)` + `backdrop-filter:blur(4px)`（模糊只用于背景退后，不用于装饰）；`.modal` `border-radius:16px`、`max-width:560px`（大号 `.lg` 为 `880px`）、`max-height:90vh`、`box-shadow:var(--shadow-pop)`；`.modal-head` `15px 19px` 内边距，`.modal-body` `18px 20px` 可滚动，`.modal-foot` 浅 `--surface-2` 底 + 右对齐按钮（`gap:8px`）。必须提供右上关闭与 Escape 关闭路径。

### 4.6 Shapes & Radius（形状与圆角阶梯）

- `--r-s: 8px`（输入框、默认按钮、标签小块）／ `--r-m: 12px`（卡片、轨道导航选中块）／ `--r-l: 16px`（模态框、输入岛）／ `--r-pill: 999px`（徽标、开关轨道、状态胶囊）。
- 紧凑按钮与图标按钮使用微调半径（5–7px）以保持内边距比例协调，但同一排工具条内按钮必须统一半径档位。
- 45° 斜切角只出现在品牌图形（Z 棱面与横幅接缝），不在普通按钮上做斜切裁角。

### 4.7 Iconography（图标规范）

- 界面线性图标统一单色 SVG：`.ic` 尺寸 `16×16px`、`stroke-width:1.7`、`stroke-linecap:round`、`stroke-linejoin:round`、`fill:none`、颜色 `currentColor`；左轨道 `.rnav` 内图标放大至 `17px`。
- 禁止用 Emoji 充当结构图标或功能按钮；文字状态徽标可配简单几何符号（✓ / ×）但必须伴随文字。
- 品牌主图标（白瓷方板棱面 Z）保持原始纵横比与包边，最小 24px 用于消息头像、36px 用于左轨道、54px 用于空状态 Hero；低于 24px 的单色场景改用 `docs/brand/mark.svg`（`currentColor`）。

### 4.8 Motion & Transitions（动效节奏）

- 统一 `--dur: .16s` 与缓动 `--ease: cubic-bezier(.2,.8,.2,1)`（快起缓停的 deceleration，符合抵达物体的自然感）。弹窗浮层入场约 `160–200ms`，退出短于入场。
- 只动画 `transform`、`opacity` 与颜色/边框色；禁止动画 `width`/`height`/`top`/`left` 造成回流。开关滑块用 `translateX`。
- 必须遵守 `prefers-reduced-motion: reduce`：在该媒体查询下关闭非必要过渡与位移，直接呈现最终状态。运行中的旋转指示不得成为唯一进度线索。

## 5. Layout Principles

### 5.1 桌面骨架栅格（真实 CSS）

```
.shell              grid-template-columns: 58px 248px minmax(0, 1fr)   /* 轨道 | 会话侧栏 | 主区 */
.shell.no-side      grid-template-columns: 58px 0    minmax(0, 1fr)    /* 会话侧栏折叠 */
.ws-layout          grid-template-columns: minmax(0, 1fr) var(--insp-w, 364px)  /* 消息流 | 右侧检查器 */
.ws-layout.no-insp  grid-template-columns: minmax(0, 1fr) 0           /* 检查器折叠 */
```

- **左轨道 58px + 会话侧栏 248px + 右侧检查器默认 364px**：三个信息层级各司其职——轨道管「去哪里」，侧栏管「哪条任务」，检查器管「这一步的证据、变更、策略与轨迹」。
- 主工作区 `.main-shell` 为纵向 flex 列（顶栏 49px → 会话工具条/页签 → 可滚动内容 `min-height:0` → 底部悬浮输入区），所有滚动都收敛在内容容器内部，`html,body,#app` 根层 `overflow:hidden` 不随消息滚动整页跳动。

### 5.2 间距刻度与留白哲学

- 4px 基准阶梯：`4 / 6 / 8 / 10 / 12 / 16 / 20 / 24 / 32`。组件内部 gap 多用 `6px`（按钮内图标与文字）与 `8px`（表单行、工具条）；卡片间距 `12–16px`；模态框 body 内边距 `18–20px`。
- 内容最大可读宽度：输入岛居中最大 `840px`，消息列 `.msg-inner` 居中最大 `800px`（约 65–75 个西文字符的行长上限，中文阅读舒适）；设置表单主区留出右侧空白，不拉满超宽屏。
- 网格工具类：`.grid-2`（两列 minmax(0,1fr)，gap 14px）、`.grid-3`（三列，gap 14px）、`.master-detail`（左列表 1.05fr 最小 300px / 右详情 1fr 最小 320px，gap 16px）。

## 6. Depth & Elevation

阴影强调「釉面浮在画布之上」而非浓重投影：用低透明度、大负 spread 与顶部 `inset 0 1px 0` 釉光模拟瓷器受光面。

| Level | Token / 值（浅色） | Token / 值（深色） | 使用场景 |
|---|---|---|---|
| 0 平面 | `none`（仅 `--line` 1px 描边） | `none`（仅 `--line` 描边） | 内嵌面板、表格行、代码块 |
| 1 卡片浮起 | `--shadow-card: 0 1px 2px rgba(18,24,38,.04), 0 8px 24px -18px rgba(18,24,38,.18), inset 0 1px 0 rgba(255,255,255,.9)` | `--shadow-card: 0 1px 2px rgba(0,0,0,.25), inset 0 1px 0 rgba(255,255,255,.04)` | `.card`、选中的 `.rnav.on` |
| 1.5 输入岛 | `0 12px 32px -20px rgba(18,26,40,.28), 0 2px 6px rgba(18,26,40,.05)` | 同结构，暗部透明度略深 | `.composer-card` 悬浮输入岛 |
| 3 弹层 | `--shadow-pop: 0 18px 48px rgba(16,22,34,.16), 0 4px 14px rgba(16,22,34,.08), 0 0 0 1px rgba(16,22,34,.05)` | `--shadow-pop: 0 20px 56px rgba(0,0,0,.55), 0 4px 16px rgba(0,0,0,.35), 0 0 0 1px rgba(255,255,255,.06)` | 模态框、下拉浮层、命令面板 |

**Z 轴层级刻度**：基础内容 `0–5`；左轨道 `z-index:5`；悬浮输入岛 `.composer-zone` `z-index:20`；命令面板/下拉浮层 `40–100`；模态框遮罩 `z-index:900`；Toast 提示 `z-index:1200`；保存警告横幅 `#saveWarning` `z-index:2000`。同层级浮层不叠加嵌套（弹窗内再开确认弹窗需共用同一遮罩栈并管理焦点返回）。

## 7. Do's and Don'ts

### Do（应当）
- 用 CSS 语义变量（`var(--ink-2)`、`var(--surface)`、`var(--jade)`）书写所有新组件颜色，并同步验证浅色与深色两套主题。
- 主行动按钮每屏最多一个（浅色深钛、深色珍珠银）；其余操作用默认/软按钮或幽灵图标按钮。
- 状态同时给出颜色 + 文字/图标（例如「✓ 已就绪」「未声明许可」）；审批、Plan 限制、回滚失败等原因直接写出可操作的下一步。
- 长任务保留证据链：工具调用参数摘要、文件 diff、审批结果、错误输出都能在消息流或右侧「轨迹」标签找到。
- 在公开文档与演示截图中，模型选择框与型号字段使用中性占位（如「通用模型」）或局部模糊，不暴露个人接口地址、Key 或私有路径。
- 图标按钮写 `title`/`aria-label`；交互元素可通过 Tab 到达并有可见青瓷焦点环。

### Don't（不要）
- 不要使用紫色/蓝色 AI 渐变按钮、发光球体、毛玻璃叠毛玻璃，或把 `--jade` 大面积涂满卡片背景。
- 不要在浅色主题把主按钮做成青瓷绿，或在深色主题继续用近黑的深钛按钮（会导致对比度不足）。
- 不要混用两套图标风格（描边 1.7px 线性图标与厚重填充卡通图标混排）、不要 Emoji 当按钮图标。
- 不要写死像素 hex（`#fff`、`#333`）在组件 `<style>` 中导致深色模式漏白；不要用纯黑 `#000000` 做正文或纯白 `#FFFFFF` 做深色正文。
- 不要篡改白瓷 Z 标志比例、给它加外发光或旋转；不要在品牌主图标外再套深色边框容器。
- 不要发明未经验证的模型名称、拒答通过率或功能开关文案。

## 8. Responsive Behavior

Zirko 是 Windows 桌面宿主应用（无边框窗口 + PerMonitorV2 DPI 感知），响应式重点是**窗口缩放与 DPI 缩放**，而非手机端断点。

- **默认与最小窗口**：默认逻辑尺寸 `1400×880`（按当前显示器 DPI 比例换算为物理像素），最小尺寸 `980×640`（`MinimumSize`），最大化严格钳制在工作区 `rcWork` 内不覆盖系统任务栏。
- **真实 CSS 断点（`app.css`）**：
  - `≤ 1240px`：左轨道收窄 `58px → 54px`，会话侧栏 `248px → 224px`，右侧检查器 `--insp-w` 从 `364px → 330px`。
  - `≤ 1050px`：`.inspire-grid`（空状态灵感卡）与 `.grid-3` 折叠为单列，`.master-detail` 折叠为上下单列。
- **用户主动折叠优先级高于自动挤压**：侧栏可通过顶栏折叠按钮收起（`.shell.no-side`），右侧检查器也可收起（`.ws-layout.no-insp`），保证消息列最小可读宽度 ≥480px。
- **触控与点击目标**：桌面鼠标场景下按钮最小可视高 23px（`.xs`），但常规交互按钮 31px、图标按钮 30×30px；密集列表中按钮间距保持 ≥8px，不依赖仅 hover 才出现的关键操作（会话行星标/归档/删除常驻可见，键盘可聚焦）。
- **高 DPI 与系统字体缩放**：宿主使用 `SetProcessDpiAwarenessContext(-4)` 物理像素对齐，WebView2 内 1 CSS px 对应原生像素比例，16px 专用图标帧保证任务栏清晰。如未来移植 Web 窄屏（<768px），会话侧栏与检查器应改为抽屉式覆盖层，顶栏次要文字标签收入溢出菜单，主输入区保持底部固定。

## 9. Agent Prompt Guide

### 9.1 快速配色速查

- **浅色**：画布 `#F3F5F8` ｜ 面板 `#FAFBFD` ｜ 卡片 `#FFFFFF` ｜ 次表面 `#F6F8FA` ｜ 描边 `#DFE4EC`
  正文 `#15181E` ｜ 次文字 `#49505E` ｜ 辅助文字 `#646B7A` ｜ 主 CTA `#232832`（字 `#FFFFFF`） ｜ 青瓷 `#1C7C6E`（浅底 `#E6F4F1`）
- **深色**：画布 `#101318` ｜ 面板 `#14181F` ｜ 卡片 `#181D25` ｜ 次表面 `#1E242E` ｜ 描边 `#2A313D`
  正文 `#EEF1F6` ｜ 次文字 `#BCC4D0` ｜ 辅助文字 `#919BAA` ｜ 主 CTA `#E8EDF4`（字 `#151A22`） ｜ 青瓷 `#58CCB3`（深底 `#153029`）

### 9.2 即用型提示词（复制给编码代理）

**提示词 1 — 新增一个浅色「钛银瓷白」工作台面板**
> 阅读根目录 `DESIGN.md`，按浅色「钛银瓷白」风格新增一个设置面板：外层画布 `var(--bg)`，卡片 `var(--surface)` 配 1px `var(--line)` 与 `border-radius:12px`、`var(--shadow-card)`。分组标题 14px/600 字重 `var(--ink)`，字段标签 12px/600 `var(--ink-2)` 置于输入框上方，输入框高 33px 圆角 8px，聚焦时 `border-color:var(--jade)` + `0 0 0 3px var(--jade-glow)`。面板底部只放一个深钛主按钮（`.btn.primary`），其余用软按钮 `.btn.soft`；所有过渡 `.16s cubic-bezier(.2,.8,.2,1)` 并支持 `prefers-reduced-motion`。禁止引入外部字体、紫色渐变与 Emoji 图标。

**提示词 2 — 深色「钛黑曜石」审批或确认模态框**
> 阅读 `DESIGN.md`，新增深色钛黑曜石审批弹窗：背景遮罩 `rgba(15,20,30,.34)` + `blur(4px)`，弹窗宽 `max-width:560px`、圆角 16px、表面 `var(--surface)`（`#181D25`）、阴影 `var(--shadow-pop)`。标题 15.5px/600 `var(--ink)`，正文 13px/1.55，次要用 `var(--ink-2)`；参数详情用 `var(--font-mono)` 代码块（底 `var(--code-bg)`、字 `var(--code-ink)`）。底部操作栏 `background:var(--surface-2)` 右对齐：左侧放 `.btn.danger` 拒绝/禁用操作并附后果说明，右侧主 CTA 用深色反相珍珠银（`var(--primary)` 配 `var(--primary-ink)`）。提供 Escape 关闭、Tab 焦点循环与关闭后焦点返回触发按钮。

**提示词 3 — 品牌横幅或设计样张页**
> 阅读 `DESIGN.md` 与 `docs/brand/`，制作 Zirko 品牌展示图：左侧以 `#F3F5F8` 钛银瓷白与 `#232832` 深钛墨色大字形成主文字块，主标题使用系统字体栈轻字距（`-0.02em`），右侧以 `#101318` 钛黑曜石斜切平面承托白瓷 Z 材质图标（`frontend/vendor/brand/zirko-icon.png`），两块之间用一条 2px 青瓷细线（`#1C7C6E` / `#58CCB3`）作为接缝与 45° 斜切呼应。整体无紫色、无霓虹发光、无玻璃拟态，文字简短克制（一句定位 + 一行能力清单），导出时同时给出浅色与深色 `<picture>` 自适应版本。

---

### 附：横排文字锁标（Lockup）标准 HTML 写法

用于 README 内嵌区块、文档页头或网页导览，标志用 `currentColor` 跟随文字色：

```html
<span style="display:inline-flex;align-items:center;gap:10px;font-weight:700;letter-spacing:-.02em;color:var(--ink)">
  <svg width="24" height="24" viewBox="0 0 32 32" fill="currentColor" aria-hidden="true">
    <path d="M5.5 6H26.5L13 22H26.5V26H5.5L19 10H5.5V6Z"/>
  </svg>
  Zirko <span style="font-weight:500;font-size:.72em;color:var(--ink-3);letter-spacing:0">锆刃</span>
</span>
```
