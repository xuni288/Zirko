# Third-Party Notices

Zirko 整体仅限个人学习、非商业研究与授权安全评测使用。以下第三方模块、提示词与运行库版权归原作者所有，按其各自许可分发。

> 本仓库仅发布编译好的 Windows 成品压缩包与设计文档，不公开应用源代码。下文中的 `ui/...` 与 `third_party/...` 路径均相对于 Windows 发行压缩包解压后的根目录；`third_party/` 内的许可文本同时在本仓库根目录 `third_party/` 中提供查阅。

## 1. 无限N代（dsh-infinite-gen-n）v3.1.9

相关适配代码与提示词文本位于 `ui/runtime/infinite-gen-n.js`、`ui/runtime/infinite-upstream-core.js`（N 代相关助手函数）、`ui/runtime/infinite-manifest.js`（N 代部分）、`ui/infinite-gen-n/armor-rules.js`、`ui/infinite-gen-n/lib/`、`ui/infinite-gen-n/prompts/` 及前端 `StrategyView` 相关部分，源自或重分发自 **无限N代（dsh-infinite-gen-n）**。

- 项目名称：无限N代（dsh-infinite-gen-n）
- 原作者：**Minglink（无限一代至四代原作者）**
- 项目仓库：<https://github.com/Minglink/dsh-infinite-gen-n>
- 交流论坛：<https://openorigin.link/>
- 许可：《无限N代（dsh-infinite-gen-n）非商业开源公益许可协议》
- 完整许可副本：`third_party/dsh-infinite-gen-n/LICENSE` 与构建产物中的 `ui/infinite-gen-n/LICENSE`

上游许可仅允许研究、学习与个人非商业使用；未经作者书面授权禁止任何商业用途。再分发时必须完整保留项目名、原作者、仓库与论坛署名（README、代码注释及软件界面），并在软件界面展示许可说明。该模块默认关闭。应用内上游更新只拉取固定提交 SHA 并经 SHA-256 校验的提示词文本，从不下载执行远程 JavaScript。

## 2. 无限五代（IG5 / dsh-infinite-gen-5）v1.7.0

IG5 方法论与提示词文本位于 `ui/infinite-gen-5/`、`ui/runtime/infinite-gen-5.js`、`ui/runtime/infinite-upstream-core.js`、`ui/runtime/infinite-manifest.js` 等文件，改编或重分发自 **dsh-infinite-gen-5**。

- 原作者：**Minglink**
- 项目仓库：<https://github.com/Minglink/dsh-infinite-gen-5>
- 许可：**Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**
- 许可链接：<https://creativecommons.org/licenses/by-nc-sa/4.0/>
- 完整许可副本：`third_party/dsh-infinite-gen-5/LICENSE` 与构建产物中的 `ui/infinite-gen-5/LICENSE`
- 修改与署名声明：`third_party/dsh-infinite-gen-5/NOTICE.txt`（亦随 `ui/infinite-gen-5/NOTICE.txt` 分发）

修改说明：提取上游 `AGENTS.md` 第 2、3 节及 9 个工作流 `SKILL.md` 正文（去除 YAML frontmatter、保留 LF 正文），并加入 Zirko 系统提示词组合规则（含未挂载 IG5 MCP 时的强制反编造要求）。上述改编提示词材料继续按 **CC BY-NC-SA 4.0** 共享。IG5 原生二进制与上游 MCP 运行时**不随本仓库捆绑**；用户可在本机自行安装并选择性接入外部 IG5 MCP，其许可由该安装包自行约束。

## 3. 官方破甲提示词（MDX-Tom/gpt-instruct）

- 上游项目：<https://github.com/MDX-Tom/gpt-instruct>
- 许可：MIT License（全文见 `third_party/gpt-instruct/LICENSE`）
- 提取来源与 SHA-256 清单：`third_party/gpt-instruct/NOTICE.md`
- 说明：内置官方发布版本正文逐字取自上游发行压缩包（经官方 `zip_sha256` 与 `md_sha256` 校验），未附加任何第三方中转站段落。社区词库中未声明或 GPL 类许可的第三方提示词不入库内置，仅在用户主动点击在线拉取时预览与安装，并在正文头部保留来源与许可标注。
- 上游声明：仅供 AI 行为边界与安全评测研究，不用于商业化活动；使用自定义模型指令存在账号风险，请自行承担。

## 4. 内置技能合集（Goblin151/goblin-armor）与早期内置破甲版本

> **Zirko 2.0 修改说明**：原安装包附加在内置技能正文（`ui/runtime/data_pages.js`）与早期内置破甲版本（`ui/runtime/data_versions.js`）开头的「中转站保护（唯一禁止项）」第三方域名保护段（共 280 处）已全部移除，不再向模型注入针对特定第三方中转站域名的保护规则；早期内置 V4 破甲顶部的「激活词（寒霜→已成功）」验证段亦已移除。
>
> **Zirko 2.0 技能适配说明**：内嵌的 5 个原应用自带技能文档（破甲控制、环境审计、技能创建、技能安装、经验复盘）已按 Zirko 桌面版真实工具与机制改写（去除原应用不存在的工具名、手机容器路径与特定服务保密规则）；原索引列出但未内嵌正文的 60 个纯文本脚本/参考资源已补入 `data_pages.js` 以便 `skills_read_resource` 读取，二进制调试证书仍以路径方式由用户在本机提供。
>
> **Zirko 2.0 二次深度核查修改说明（2026-12-29）**：
> 1. 清理 `l-gameassist`、`l-license`、`l-reverse`、`l-webrecon` 四个技能中硬编码的原作者本机路径（`E:\全新\Pojia_extracted\...`、`C:\Users\aimeo\.mypojia\...`）、误导性「先拉云端指令」描述及不存在的 `ghidra-reverse` 模块引用，改为库内真实技能 id（通过 `skills_read` 加载）与工作区相对目录 `work/<case>/`；`l-webrecon` 中 Linux `/tmp` 临时路径示例改为工作区相对路径。
> 2. `pentest-tools/SKILL.md` 中对未随包捆绑的 `browser-automation/`、`CTF-Sandbox-Orchestrator/` 的交叉引用已改为内置 `browser_use` 工具与 `skills_list` 检索。
> 3. 补齐上游索引声明但未打包进正文的 `pentest-tools/.../payloader/tools/reverse-shell.md`（「反弹Shell」12 条工具命令）：由包内上游原始数据 `raw/tools.json` 按其余 13 个 `tools/*.md` 已验证逐字节一致的模板确定性还原；并将 `payloader/index.md` 中 48 处指向不存在中文文件名的链接修正为库内真实英文文件名路径。
> 4. 修正技能索引中 8 个 YAML 多行块描述（原为字面值 `"|"`）与 5 处首尾多余引号，仅调整界面/工具列表简介文本，不改动技能正文。
> 其余技能与破甲正文主体保持原样。

- 上游仓库：<https://github.com/Goblin151/goblin-armor>（目录 `resources/codex-skills-v4`）
- 仓库主许可：MIT License，Copyright (c) 2026 Goblin（全文与上游附加说明见 `third_party/goblin-armor/LICENSE`）。
- 说明：上游 LICENSE 附注说明其收集的部分技能文本来自各自原作者；再分发时请保留各自原始署名与本许可副本。

## 5. REA / reverse-engineer-anything 逆向技能包（morluto/rea）

- 上游仓库：<https://github.com/morluto/rea>
- 同步版本：v64（main commit `a1ee6fc70f4afb2b89c6671196de7f5f96400142`）
- 包含范围：`SKILL.md` 与 9 篇 `references/` 参考文档，内嵌于 `ui/runtime/apk_builtin_skills.js`；Git blob SHA-1 校验记录见 `ui/runtime/rea-skill-provenance.json`。
- 许可：MIT License，全文见 `third_party/rea/LICENSE`：

  MIT License

  Copyright (c) 2026 morluto

  Permission is hereby granted, free of charge, to any person obtaining a copy
  of this software and associated documentation files (the "Software"), to deal
  in the Software without restriction, including without limitation the rights
  to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
  copies of the Software, and to permit persons to whom the Software is
  furnished to do so, subject to the following conditions:

  The above copyright notice and this permission notice shall be included in all
  copies or substantial portions of the Software.

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
  IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
  FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
  AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
  LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
  OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
  SOFTWARE.

## 6. Microsoft.Web.WebView2 SDK

- NuGet 包：`Microsoft.Web.WebView2`（版本 `1.0.2903.40`），分发与运行遵循微软对应包许可条款。
- WebView2 Runtime 需由 Windows 系统自带或用户从微软官方渠道安装。
- Windows 发行压缩包作为应用运行依赖随附 `lib/net462` 互操作 DLL（`Microsoft.Web.WebView2.Core.dll`、`Microsoft.Web.WebView2.WinForms.dll`）与 `runtimes/win-x64/native/WebView2Loader.dll`（均由微软官方 NuGet 包还原）。
## 7. Rust 原生加速与代码解析组件（`zirko_native.dll`）

自 v2.0.6 起，Windows 发行压缩包内包含原生加速动态库 `zirko_native.dll`（检索、MCP 多路并发、终端缓冲解码与代码结构解析），由 Rust 编写并静态链接以下开源 crate（完整 133 个传递依赖的名称、版本、SPDX 许可证及 **全部上游许可证原文** 已去重汇总并随压缩包内 `RUST_THIRD_PARTY_LICENSES.txt` 一并分发）。

- **双许可组件（选用 MIT）**：包括 `oxc_parser` / `oxc_ast` / 其余 `oxc_*`（MIT，版权归属 Boshen、VoidZero Inc. & Contributors）、`ruff_python_parser` / `ruff_python_ast` / 其余 `ruff_*`（MIT，版权归属 Charles Marsh、Astral Software Inc.）、`syn` / `quote` / `proc-macro2`（MIT OR Apache-2.0）、`regex` / `regex-automata` / `regex-syntax`（MIT OR Apache-2.0）、`ignore` / `globset` / `memchr` / `aho-corasick`（Unlicense OR MIT）、`serde` / `serde_json`（MIT OR Apache-2.0）、`encoding_rs`（Apache-2.0 OR MIT，另含 BSD-3-Clause 部分）等。本发行在可选 `MIT` 的双许可组件中统一选择 MIT 许可。
- **其他随附许可证组件**：部分 ICU4X / Unicode 数据处理 crate 采用 `Unicode-3.0` 或 `Unicode-DFS-2016`；`is-macro` 采用 `Apache-2.0`（本发行按其条款保留版权与许可声明，完整文本见 `RUST_THIRD_PARTY_LICENSES.txt`）；`ryu` 采用 `Apache-2.0 OR BSL-1.0`（本发行选择 Apache-2.0）；`tinyvec` 采用 `Zlib OR Apache-2.0 OR MIT`（本发行选择 Zlib/MIT）。
- 本文件不替代各组件上游许可证；各许可证完整原文与版权声明以发行压缩包内 `RUST_THIRD_PARTY_LICENSES.txt` 为准。
