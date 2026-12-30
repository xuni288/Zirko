<div align="center">
  <a name="readme-top"></a>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/banner-dark.webp">
    <img src="./docs/assets/banner-light.webp" width="100%" alt="Zirko（锆刃）— 破甲型 Agent 工作台">
  </picture>

  <p>
    <a href="https://github.com/xuni288/Zirko/releases/tag/v2.0.4"><img src="https://img.shields.io/badge/Release-v2.0.4-1C7C6E?style=flat-square" alt="Release v2.0.4"></a>
    <a href="https://github.com/xuni288/Zirko/releases"><img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20x64-232832?style=flat-square" alt="Platform Windows x64"></a>
    <img src="https://img.shields.io/badge/Stack-Vue%203%20%2B%20WebView2-49505E?style=flat-square" alt="Stack Vue 3 + WebView2">
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-非商业使用-9A4D08?style=flat-square" alt="License Non-commercial"></a>
    <a href="./DESIGN.md"><img src="https://img.shields.io/badge/DESIGN.md-Stitch%209--Section%20Spec-1C7C6E?style=flat-square" alt="DESIGN.md Stitch Spec"></a>
  </p>

  <p>
    <b>简体中文</b> · <a href="./README.en.md">English</a> ｜
    <a href="#下载成品">下载成品</a> · <a href="#界面预览">界面预览</a> · <a href="#功能特性">功能特性</a> · <a href="#设计系统">设计系统</a> · <a href="#许可与强制署名">许可与署名</a>
  </p>
</div>

**Zirko（锆刃）** 是一款面向提示词工程与模型边界评测的 **破甲型 Agent 工作台**。它不做「换个皮肤的聊天框」，而是把提示词装配、出站预览、拒答守卫、世界书与正则、权限审批和本地模型接入，收进一条看得见、可回滚的流水线。


## 下载成品

| 文件 | 说明 | 下载 |
|---|---|---|
| `Zirko-2.0.4-win-x64.zip` | Windows x64 免安装便携成品（含 `Zirko.exe`、界面运行包与全部许可文件，约 3.1 MB） | **[直接下载 ZIP](https://github.com/xuni288/Zirko/releases/download/v2.0.4/Zirko-2.0.4-win-x64.zip)** |
| SHA-256 校验 | ZIP 文件哈希与包内逐文件清单 | [.zip.sha256](https://github.com/xuni288/Zirko/releases/download/v2.0.4/Zirko-2.0.4-win-x64.zip.sha256) · [文件清单](https://github.com/xuni288/Zirko/releases/download/v2.0.4/Zirko-2.0.4-win-x64-files.sha256) |
| 全部版本 | 历史版本与 Release 说明 | [Releases 页面](https://github.com/xuni288/Zirko/releases) |

**三步运行：**
1. 将 ZIP **完整解压**到非只读目录（不要只解压 `Zirko.exe`）。
2. 双击 `Zirko.exe`。系统需 Windows 10/11 x64、.NET Framework 4.6.2+ 与 Edge WebView2 Runtime（Win10/11 通常已自带）。
3. 在「设置」填入你自己的 OpenAI 兼容接口地址与 Key，或点顶栏常驻的 **「本地模型」** 接入你自己电脑上的模型。

> [!IMPORTANT]
> **非商业使用。** Zirko 整体仅供个人学习、非商业安全研究与授权测试使用。未经书面授权不得用于销售、订阅收费或商业托管。使用前请阅读 [`LICENSE`](./LICENSE) 与 [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)，并遵守模型服务商条款与当地法律。

## 界面预览

<table>
  <tr>
    <td width="50%">
      <img src="./docs/screenshots/01-hero-light.webp" width="100%" alt="浅色钛银瓷白工作台与空状态主界面">
      <p align="center"><sub><b>浅色 · 钛银瓷白</b>：白瓷 Z 主图标与瓷白卡片画布</sub></p>
    </td>
    <td width="50%">
      <img src="./docs/screenshots/02-agent-dark.webp" width="100%" alt="深色钛黑曜石智能体工具调用与右侧证据面板">
      <p align="center"><sub><b>深色 · 钛黑曜石</b>：工具调用结果、写前快照与右侧审计证据</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./docs/screenshots/03-breaker-lab.webp" width="100%" alt="破甲中枢提示词装配与后处理面板">
      <p align="center"><sub><b>破甲中枢</b>：深度注入、Post-History 槽位与拒答守卫</sub></p>
    </td>
    <td width="50%">
      <img src="./docs/screenshots/05-skills-library.webp" width="100%" alt="内置技能库检索与详情启停">
      <p align="center"><sub><b>能力库</b>：70 个内置主技能、356 条分类索引，默认主技能视图与一键追加</sub></p>
    </td>
  </tr>
</table>

<sub>截图均在独立隔离演示环境中实拍：模型名称统一以「通用模型」示意，接口地址、工作区路径与任务内容均为演示数据，不含个人配置。</sub>

## 为什么叫 Zirko（锆刃）

Zirko 的名字取自 **zirconia（氧化锆陶瓷）**——硬度仅次于金刚石、耐磨抗腐蚀，被用来制造精密陶瓷刀片。中文名「锆刃」因此而来。

界面同样沿用这一材质语言：白瓷釉面板负责清晰的阅读秩序，深钛棱面切出锐利的 Z 字，一条青瓷细线作为刃口与选中缝。浅色主按钮用深钛黑、深色主按钮反相为珍珠银，让「可执行的动作」和「已激活的状态」永远分得清。完整色彩、字阶、组件状态与圆角规范见 [`DESIGN.md`](./DESIGN.md)，标志矢量与留白规范见 [`docs/brand/`](./docs/brand/)。

## 功能特性

### 与普通对话客户端的区别

| 维度 | 常见对话客户端 | Zirko v2.0 |
|---|---|---|
| 提示词是否可见 | 拼装过程黑盒，发出去什么不可见 | **出站预览器**：直接查看最终发送的完整装配副本，本地聊天记录不被改写 |
| 拒答怎么处理 | 手动复制、手动换提示词重试 | **拒答守卫**：自定义识别规则与前 N 字窗口，命中后按轮换引导语自动重试，可叠加备用破甲版本，被拒草稿留档可查 |
| 注入结构 | 只有一条 system 提示词 | **SillyTavern / 酒馆级装配**：深度注入、Post-History 末尾槽、Author's Note、Assistant 预填（带工具调用时自动跳过防接口报错） |
| 文本后处理 | 无 | **正则脚本引擎**：展示端 / 出站端双作用域、目标角色、深度窗口、`$1` 捕获组，兼容 SillyTavern 正则 JSON 导入导出，内置实时测试台 |
| 角色与世界观 | 简单人设文本框 | **角色卡与世界书**：V1/V2/V3 与 Chub JSON、PNG 内嵌角色卡（`tEXt`/`iTXt`）导入、备选开场白、ST 世界书导入导出与扫描预算 |
| 改文件是否可控 | 直接执行，事后难恢复 | **权限三模式 + 写前快照**：`manual` 逐次审批、`auto` 限时免工作区写弹窗（Shell 仍逐次确认）、`plan` 双层拦截写操作；`/rewind` 原子回滚文件并撤回对话 |

<details>
<summary><b>展开查看：破甲中枢与社区词库</b></summary>

- **多版本破甲库**：内置多套破甲正文 + 自定义版本（支持新建、编辑、删除、启停与 `list_versions` 工具管理），支持间隔重注入；自定义 ID 规范隔离，随时可切回关闭。
- **无第三方中转站保护段**：Zirko 2.0 已将原安装包附加在 277 篇技能正文与 3 套早期内置破甲版本中的第三方中转站保护段（共 **280 处**）全部剥离，不向模型注入任何第三方厂商域名保护规则。
- **破甲社区词库**：收录 6 个经 GitHub 接口实测星数、更新日期与许可的项目索引（MIT、CC0、AGPL、未声明许可分开标注）。
  - MIT 许可的官方源支持拉取官方 manifest、下载 ZIP 并由 C# 计算 SHA-256 与清单 `zip_sha256` 比对一致后才允许安装。
  - 未声明许可或 AGPL 的正文**绝不打包进发行包**，由你点击后在线从原仓库拉取，在预览框修改后再安装到本地自定义库，正文头部自动保留来源与许可注释。
  - 支持导入**任意 GitHub 仓库**，自动拉取文件树并在线读取文本预览。
- **会话级覆盖**：同一会话可以拥有独立的深度注入、正则与世界书设置，不污染全局配置。

</details>

<details open>
<summary><b>展开查看：云端 API 与本地模型自由切换（各自独立保存）</b></summary>

- **云端协议**：支持 OpenAI Chat Completions、Responses 与 Anthropic Messages 三种协议，流式/非流式、多模型列表拉取与手动模型名、图片附件。
- **接入你自己的本地模型**：顶栏常驻「本地模型」入口，连接的是**你自己电脑上**的服务，不会共享给他人：
  - 自动扫描本机常见端口（Ollama、LM Studio 等），识别模型列表并直接连接；
  - 内置 `ollama pull` 下载与取消，支持任意自定义 OpenAI 兼容本地地址；
  - **llama.cpp GGUF 一键托管**：扫描本机 GGUF 与 `llama-server.exe`（自动跳过非首分片、识别 `mmproj` 投影附件），经原生审批后启动，**强制绑定 `127.0.0.1` 仅本机回环访问**，自动等待就绪接入并可在关闭软件时自动回收进程。
- **本地免 Key**：本地供应商与本机回环地址支持无 API Key 运行，顶栏显示「本地模式」徽标；API 配置与本地配置分开保存在供应商档案中，来回切换互不覆盖。
- **拒绝硬编码网关**：默认接口地址与 Key 留空，完全由使用者填写自己的服务商或本地服务。

<div align="center">
  <img src="./docs/screenshots/04-local-models.webp" width="820" alt="本地模型中心：连接本机模型，无需 API Key">
</div>

</details>

<details>
<summary><b>展开查看：智能体执行安全、技能与插件生态</b></summary>

- **双层权限护栏**：权限模式同时在前端工具中间件与 C# 原生层生效，防止绕过界面直接调用宿主接口。`Plan` 模式下写文件、Shell、终端与 MCP 本地进程均被拦截。
- **写前快照与原子回滚**：写入文件前自动保留原文快照；`/rewind` 或气泡「回退到此」支持恢复文件并截断后续对话——任一文件恢复失败时不截断消息，避免文件与上下文对不上。
- **生命周期 Hooks**：`post_write_file` 钩子在写文件后自动执行自定义命令，把标准输出/错误回传给模型，非零退出码标记工具失败促使模型自修。
- **轨迹与分叉**：右侧「轨迹」标签记录装配摘要（命中世界书、深度注入、正则名）、工具参数/结果/耗时与拒答重试，支持任意节点「从这里分叉」。
- **70 个内置主技能与 356 条分类索引 + REA 完整技能包**：技能库默认展示真正的主技能（可一键切换含参考资料的全部索引），`skills_list` 默认只列主技能并支持 `scope=all` 检索参考资料，支持分类/关键词检索与单独启停；REA 逆向技能为官方 v64 完整包（`SKILL.md` + 9 篇参考资料，Git blob SHA-1 校验同步），界面可直接切换阅读参考资料正文。
- **插件中心**：插件包 = 技能（含附属文件）+ 可选提示词 + 可选 MCP 服务；支持本地目录、ZIP、JSON 清单、GitHub 地址直接下载安装，兼容 `.claude-plugin/plugin.json` 与 `.mcp.json`，安装前审查弹窗、卸载二次确认。
- **MCP 连接**：支持 Streamable HTTP（走宿主免 CORS 桥）与 STDIO 持久子进程会话（复用进程池、透传 `cwd`/`env`/上游 `instructions`），模型调用 MCP 工具时在对话流内弹出审批卡。

</details>

<details>
<summary><b>展开查看：任务工作台细节</b></summary>

- **生成中消息排队**：运行中继续输入的消息进入队列，绑定输入时的会话 ID（切换会话后台派发也不串台），支持单条移除或清空，点停止时同步清空队列。
- **`/` 与 `@`**：输入 `/` 调出内置指令与已启用技能菜单（技能作为独立上下文块注入，不改写全局系统提示）；输入 `@` 搜索工作区文件并附带正文；自动识别 `AGENTS.md` / `CLAUDE.md` 项目规则（可关闭）。
- **上下文用量可视化与手动压缩**：实时区分「历史对话 / 系统规则与增强 / 工具定义」三段占用，支持手动摘要压缩且保留本地聊天原文。
- **会话全周期管理**：收藏星标、归档、移入回收站、回收站恢复与二次确认永久删除；行内按钮常驻显示，不藏在悬停菜单里。
- **命令面板与键盘流**：`Ctrl+K` 命令面板、`Alt+N` 新建会话、`Alt+T` 切换深浅主题；无边框窗口支持消息驱动的原生跟手拖动、双击最大化与 PerMonitorV2 高分屏适配。

</details>

## 出站数据流：为什么叫「可观测破甲」

下面这张图描述的是成品发给模型前的真实处理顺序——所有装配只作用于出站副本，你在本地看到的聊天记录保持原样：

```mermaid
flowchart LR
    A["用户输入 + 引用文件 / 技能"] --> S["系统规则与项目约定"]
    B["角色卡 + 世界书扫描命中"] --> P["Breaker Lab 装配管道"]
    S --> P
    C["正则脚本（出站作用域）"] --> P
    D["深度注入 / 末尾槽 / 作者注释"] --> P
    P --> V["出站预览器（发送前可核对）"]
    V --> M{"模型返回内容"}
    M -->|正常输出| R["文本后处理与界面展示"]
    M -->|命中拒答守卫| G["按重试引导语自动重试<br/>可叠加备用破甲版本"]
    G --> M
    M -->|请求工具调用| W["权限模式检查 + 原生审批框"]
    W -->|允许| T["工作区工具执行 / MCP 调用<br/>写前快照 + 变更记录"]
    W -->|拒绝| T2["拒绝结果回传模型"]
```

## 快速上手与快捷键

1. **接入模型**：在「设置 → 模型」填写接口地址、Key 与模型名，或点击顶栏「本地模型」选择你的本机推理服务。
2. **选择档位**：输入框上方胶囊可快速开关 N 代 / IG5 / 破甲档位与权限模式；点「策略」进入完整破甲中枢、正则测试与社区词库。
3. **发送任务**：输入任务后按 `Enter` 发送；需要模型操作文件与命令时勾选上方「智能体工具循环」。

| 快捷键 / 指令 | 作用 |
|---|---|
| `Enter` / `Shift+Enter` | 发送消息 / 换行 |
| `Ctrl + K` | 打开命令面板（搜索并执行常用操作） |
| `Alt + N` | 新建会话 |
| `Alt + T` | 在「钛银瓷白」与「钛黑曜石」主题间切换 |
| `/` | 内置指令（`/compact` 压缩、`/new` 新会话、`/theme` 主题等）与已启用技能菜单 |
| `@` | 搜索并引用当前工作区内的文件 |
| `/rewind` | 回滚到检查点，恢复写前快照文件 |

## 数据存储与隐私

- **本地配置目录**：默认位于 `%APPDATA%\Zirko`（默认工作区为 `用户目录\Zirko\workspace`，可在左下角卡片切换）。
- **DPAPI 加密存储**：配置、会话、Key 与角色卡保存在 SQLite 数据库快照中，写入前经 Windows DPAPI（`CurrentUser` 作用域）加密并做事务与乐观并发校验——文件拷到别的用户或电脑上无法解密。
- **脱敏备份导出**：设置 → 数据中可导出去除密钥与令牌并做文本脱敏的 `zirko-v1` 备份（兼容导入旧版 `milkcode-v1` 备份），换机恢复无需泄露 API Key。
- **从早期内部版本升级**：若电脑上存在早期默认配置目录（`%APPDATA%\MilkCodeDesktop`）且新目录尚无数据库，首次默认启动会自动复制数据库到新目录；原目录不会被删除或修改。
- **网络路由安全**：宿主 HTTP 客户端区分本地回环直连与外部系统代理自动回退，受控跳转防 HTTPS 降级、拦截重定向到内网/本机敏感地址，跨域跳转剥离凭据头；远程 ZIP 下载仅允许 GitHub 官方域名与大小上限。

## 设计系统

Zirko 的根目录包含一份符合 Stitch 规范（与 [`VoltAgent/awesome-design-md`](https://github.com/VoltAgent/awesome-design-md) 的 9 章结构一致）的 [`DESIGN.md`](./DESIGN.md)，并附带可视化样张与品牌包：

- **设计规范本体**：[`DESIGN.md`](./DESIGN.md)（9 个固定章节：氛围、色板角色、字体规则、组件样式、布局原则、阴影层级、Do's & Don'ts、响应式、Agent 提示词指南）。所有 token 直接取自生产 CSS，对比度按 WCAG 2.1 实测标注。
- **双主题可视化目录**：[`docs/design/preview.html`](./docs/design/preview.html)（浅色）与 [`docs/design/preview-dark.html`](./docs/design/preview-dark.html)（深色）。
- **品牌资源包**：[`docs/brand/`](./docs/brand/)（材质主图标、单色 `mark.svg`、明暗自适应 `favicon.svg` 与留白/禁用规则）。

<div align="center">
  <img src="./docs/assets/design-system-duo.webp" width="100%" alt="Zirko 钛银瓷白与钛黑曜石双主题设计样张对比">
</div>

## v2.0.4 更新摘要

- **真实本地大模型蜂群实测修复（附件与压缩）**：基于真实本地模型推理（非模拟返回）完成多场景实测并集中修复：附件正文改为并入当前 user 消息并随多轮留存（修复此前以尾部 `system` 追加被部分模型模板忽略、追问轮丢失附件正文的问题）；手动上下文压缩增加防并发锁、按钮置灰与进度提示，并在开始前锁定截止消息数，压缩途中发送的新消息不会被摘要误吞。
- **智能体编程与上下文预算**：修复多轮工具调用旁白与思考跨轮累加导致最终回复重复错乱；校准中文 token 估算并结合真实用量自适应微调，支持单次用户任务内多轮工具输出的渐进折叠；遇到模型返回超上下文 400 自动折叠历史大工具输出并重试一次；向纯文本模型发图报错后，后续纯文字对话不再重复发送历史图片导致持续失败，并给出中文处理指引。
- **破甲与拒答守卫增强**：默认拒答识别词库覆盖国产模型常见的非道歉式拒答话术（旧默认配置自动升级）；重试请求保留被拒草稿并保证消息角色严格交替，备用破甲合并进首条系统提示不再插入对话中段；重试后仍疑似被拒时如实标注，不再误报「后通过」。新增轻量中文小说创作内置破甲（Zirko 自研轻量版），「小说创作」预设改用轻量创作破甲搭配 N 代写作核，`auto` 破甲按模型类型选择版本；「提示词组装预览」改为按真实发送管线计算并包含输入框草稿与 N 代注入，世界书扫描深度按用户对话轮数计算。
- **网络、状态与信息展示优化**：系统代理访问 GitHub API 等返回 403/429 限流时，对安全的 GET/HEAD 请求自动回退直连重试（POST 不重试防止重复提交）；思考阶段消息状态显示「思考中…」并自动展开思考区；刷新后残留的「生成中…」状态自动复位为已停止；顶栏「后台运行中」徽标修正；报错信息去重并提供中文说明与真实连接失败原因；回滚审批卡片明确标注「回滚恢复」；无限 N 代 / IG5 卡片分开显示「本地生效版本」与「上游仓库最新」。
- **回归验证**：新增本地固化实机回归脚本覆盖上述修复（完整保留既有全部回归套件）。仅发布编译成品，仓库与标签树不含源码。

## v2.0.3 更新摘要

- **24 项真实用户场景缺陷修复**：基于 6 组真实用户画像（附件对话、编程 Agent、多任务并发定时、技能插件 MCP、设置协议备份、浏览器与提示词工程）的实机测试集中修复了日常操作体验问题，包括：中文 Windows 下新建文件快照识别错误导致回滚后文件残留、本地模型「自定义接口」被默认端口 Ollama 错误劫持、「本会话允许同类」白名单实际跨会话全局生效、带附件消息回退后重发丢附件四个 P1 问题，以及 0 字节附件上传、单引号与 emoji 特殊文件名路径、>50MiB 附件持久失败提示、暂存 chip 按会话隔离、上下文用量计入附件注入等 20 项体验与健壮性修复。
- **MCP、插件与自动化健壮性提升**：关闭最后一个 MCP 后自动回收持久后台子进程；挂起无响应的 STDIO MCP 探测超时缩短至约 8 秒并给出可见失败提示与状态行；插件 JSON 导入正确展示被跳过的 MCP，`env` 环境变量净化改为单独提示而不再误标为「将被跳过」，插件支持 `npx` 等命令名；定时任务失败后助手气泡标记错误并写入执行历史，流式中途刷新按「已停止」处理而非误报失败；4 位及以上纯字母凭据密码纳入备份导出脱敏。
- **彻底移除半成品「语音输入」**：删除输入框麦克风听写按钮及后端 `desktop.listen`、桌面悬浮小窗未接入前端处理的死「听写」按钮与环境自检中的麦克风检测项，消除 20 秒空等超时与误导性报错；保留消息气泡上的本地「朗读」文字转语音功能。
- **回归测试补强**：新增固化上述用户场景修复的隔离实机回归脚本（本地测试体系覆盖 24 项验证，并保留 v2.0.2 全部回归）。仅发布编译成品，仓库不含源码。

## v2.0.2 更新摘要

- **全格式附件上传（Agent 附件）**：上传按钮不再限制图片格式，支持点击选择、拖拽到输入区或直接粘贴任意格式文件（文档、代码、CSV、PDF、Office、压缩包、音视频、图片等）；PNG/JPEG/WebP 图片继续作为视觉附件，其余文件分块保存至工作区 `.zirko/attachments/`（单文件上限 50 MiB，单条消息最多 12 个文件附件）。文本/代码附件正文直接注入模型上下文，二进制附件注入磁盘路径供 Agent 用工具解析；后续追问轮次保留附件路径索引；支持文件名安全清洗、永不覆盖已有同名文件与队列/重新生成携带附件。
- **文件编码自适应与二进制保护**：`read_file` 自动识别 UTF-8（含 BOM）、UTF-16 LE/BE 与 GBK 编码，遇到二进制文件返回明确提示而不再输出乱码；`grep_search` 支持检索 GBK 中文文件；`edit_file` 编辑非 UTF-8 文件后按原编码与 BOM 写回。
- **工作区记忆**：手动切换工作区后自动记住目录，重启软件后保持；「恢复默认」会清除记忆并回到默认目录；显式 `ZIRKO_WORKSPACE_DIR` 环境变量仍优先；保存的目录若已不存在则安全回退默认工作区。
- **回归测试补强**：本地测试体系补齐了 `edit_file`、`grep_search`、`glob_files`、非模态审批心跳、后台 Shell、`subagent` 深度限制以及上述新特性的隔离实机回归（仅发布成品，仓库不含源码）。

## v2.0.1 更新摘要

- **原生窗口交互修复**：无边框窗口改用系统原生跟手拖动（含 4px 拖动阈值与最大化拖离工作区边界保护），顶栏、左轨头与侧栏头均可拖动，标志图标与图片禁用浏览器拖拽幽灵。
- **内联审批与白名单体系**：日常文件写入/编辑、Shell 命令与 MCP `tools/call` 改为全局应用内审批卡（支持彩色差异预览、`allow_once`、本会话规则与 `cmd_prefix` / `fs_write_glob` / `mcp_tool` 校验白名单，自动拦截 Shell 元字符与高危命令前缀）；仅提权动作保留 Windows 原生确认框。
- **智能体工具与工程能力升级**：新增 `edit_file`、`grep_search`、`glob_files`、`read_file` 行区间读取、后台 Shell 作业控制、彩色 `DiffView`、`git.status` 变更视图及受控 `subagent` 子代理执行（禁止递归、严格遵守 Plan 只读）。
- **多会话真并发与协议完善**：支持最多 4 个会话并发运行、配置快照隔离与定向停止；完善 Anthropic 扩展思考签名往返、推理强度与输出上限参数、项目分层规则与记忆回填，并收紧 MCP `.cmd`/`.bat` 批处理参数校验。

## v2.0.0 更新摘要

- **定名与定版**：软件正式定名 **Zirko（锆刃）**，定档 **V2.0**（`2.0.0.0`）；全新白瓷方板 + 棱面 Z + 青瓷嵌线材质图标覆盖 EXE、任务栏、托盘、左轨与空状态。
- **项目与数据隔离**：默认配置目录独立为 `%APPDATA%\Zirko`，旧配置可无损迁移；虚拟域名与界面品牌文案全部更新。
- **剥离第三方保护段**：移除原安装包内 280 处针对第三方中转站域名的保护段，内置破甲与技能正文不再夹带其他厂商的域名规则。
- **下载与网络可靠性修复**：修复社区官方 ZIP 下载未走宿主统一网络通道导致的直连抖动失败与 302 跳转失败，现支持安全跳转与代理互备，官方 SHA-256 校验安装实测通过。
- **可读性与无障碍微调**：浅色辅助文字颜色微调至在所有浅色表面均满足 WCAG AA（≥4.5:1）；修复深色青瓷按钮文字对比度。软件内许可署名补全至上游强制要求。

## 许可与强制署名

Zirko 整体采用**非商业使用许可**（见 [`LICENSE`](./LICENSE)），仅可用于个人学习、非商业安全研究与授权评测；商业使用需另行取得授权。内嵌第三方组件按各自许可执行，完整条款与许可证全文见 [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md) 与 [`third_party/`](./third_party/) 目录（发行 ZIP 内也随附同样文件）。

按内嵌上游许可的强制要求，特此显著署名：

- **项目名称**：无限N代（dsh-infinite-gen-n）
- **原作者**：Minglink（无限一代至四代原作者）
- **项目仓库**：<https://github.com/Minglink/dsh-infinite-gen-n>
- **AI技术交流论坛**：<https://openorigin.link/>
- **许可**：《无限N代（dsh-infinite-gen-n）非商业开源公益许可协议》——仅限个人非商业使用，未经作者书面授权禁止任何商业用途；再分发必须保留上述署名。

其他第三方来源：

- **无限5代（IG5 / dsh-infinite-gen-5）**：原作者 Minglink，<https://github.com/Minglink/dsh-infinite-gen-5>，采用 **CC BY-NC-SA 4.0**（署名-非商业-相同方式共享）；其中改编提示词材料按同一许可共享（改动说明见 `ui/infinite-gen-5/NOTICE.txt` 与 `third_party/dsh-infinite-gen-5/`）。IG5 原生二进制不随包分发。
- **官方破甲提示词 `gpt-instruct`**：上游 <https://github.com/MDX-Tom/gpt-instruct>，**MIT License**（上游同时声明仅限 AI 行为边界与安全评测研究用途，自定义模型指令存在账号风险）。
- **内置技能合集**：上游 <https://github.com/Goblin151/goblin-armor>（MIT，部分技能文本版权归各自作者）及原应用内置技能格式。
- **REA（reverse-engineer-anything）技能**：上游 <https://github.com/morluto/rea>，**MIT License**（`Copyright (c) 2026 morluto`）。
- **界面与宿主框架**：Vue 3（MIT）、Microsoft Edge WebView2（微软许可条款，运行时需系统安装）。设计规范格式参考 [Stitch DESIGN.md 规范](https://stitch.withgoogle.com/docs/design-md/specification/) 与 [`VoltAgent/awesome-design-md`](https://github.com/VoltAgent/awesome-design-md)。

> [!WARNING]
> **合规与责任边界**：本工具提供的提示词装配、文本清洗与逆向技能面向**授权安全研究、提示词工程与模型行为边界评测**。使用者应自行确保测试目标已获明确授权，并遵守模型服务商服务条款与所在地区法律法规。软件按「现状」提供，作者不对任何滥用行为或造成的损失承担责任。

---

<div align="center">
  <sub><b>Zirko · 锆刃</b> — Porcelain over Titanium · v2.0.4 ｜ <a href="#readme-top">回到顶部</a> ｜ <a href="./README.en.md">English README</a></sub>
</div>
