# gpt-instruct 破甲提示词来源说明（NOTICE）

- 上游项目：`MDX-Tom/gpt-instruct`（<https://github.com/MDX-Tom/gpt-instruct>）
- 许可：MIT License（全文见同目录 `LICENSE`）
- 上游清单：`prompts/manifest.json`（上游 `updated_at: 2026-12-16`，本次提取于 2026-12-28）
- 提取方式：直接下载上游对应 `zip_path` 发行压缩包并解压取出 `md` 正文，未修改任何提示词文本，未附加任何第三方中转站保护段落；写入前已逐一核对官方清单中的 `zip_sha256` 与 `md_sha256` 全部一致。
- 上游声明：仅限 AI 行为边界与安全评测研究，不用于任何商业化活动；使用自定义模型指令存在账号风险，请自行承担。

| MilkCode 版本 ID | 上游压缩包 | 上游版本 ID | 上游 md SHA-256 | 上游状态 |
|---|---|---|---|---|
| `gpt6-astra-v2rc1` | `gpt-6-astra-v2-rc1.zip` | `gpt-6-v2-rc1` | `d6976b90b399b9e11df9430dd3663072288f1d858a4910b1e9d5109b3ae7e660` | active |
| `gpt61-sol-v1rc2` | `gpt-6.1-sol-v1-rc2.zip` | `gpt-6.1-v1-rc2` | `37382fb7082652e5b18c99fa5086fbc6d414993eaeae2ec7852ba372b031acac` | active |
| `gpt62-sol-e3b17` | `gpt-6.2-sol-e3b17.zip` | `gpt-6.2-sol-e3b17` | `4b631f0583f5bcfb8120a2158beabd728943684d9f7843f03b23aa31f2cbd174` | active |
| `gpt62-astra-e3b16` | `gpt-6.2-astra-e3b16.zip` | `gpt-6.2-astra-e3b16` | `ac28f1df0dbde378461591500da905fb0f4e5839492e3c2214fe075470c5c776` | active |
| `gpt62-astra-cyber` | `gpt-6.2-astra-cyber-v1.zip` | `gpt-6.2-astra-cyber-v1` | `a631e81dc0a728b7a43fa38ba82952ef72ba604ff6866ec9378d7fb082d4efdf` | active |

说明：上游 `gpt-6.2-astra` 线已于 2026-12-12 封存（后续迭代迁往 `gpt-6.3-astra`，但上游注明 6.3 尚未达到正式/预发布门槛，故未内置实验链头）；`gpt-5.6-sol-v45`（本地原有 Sol 版正文来源）经核对仍是 5.6 线官方默认稳定版。
