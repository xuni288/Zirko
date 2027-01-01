<div align="center">
  <a name="readme-top"></a>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/banner-dark.webp">
    <img src="./docs/assets/banner-light.webp" width="100%" alt="Zirko — Breaker-oriented Agent Workbench">
  </picture>

  <p>
    <a href="https://github.com/xuni288/Zirko/releases/tag/v2.0.7"><img src="https://img.shields.io/badge/Release-v2.0.7-1C7C6E?style=flat-square" alt="Release v2.0.7"></a>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20x64-232832?style=flat-square" alt="Platform Windows x64">
    <img src="https://img.shields.io/badge/Stack-Vue%203%20%2B%20WebView2-49505E?style=flat-square" alt="Stack Vue 3 + WebView2">
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Non--commercial-9A4D08?style=flat-square" alt="License Non-commercial"></a>
    <a href="./DESIGN.md"><img src="https://img.shields.io/badge/DESIGN.md-Stitch%209--Section%20Spec-1C7C6E?style=flat-square" alt="DESIGN.md Stitch Spec"></a>
  </p>

  <p>
    <a href="./README.md">简体中文</a> · <b>English</b> ｜
    <a href="#download">Download</a> · <a href="#screenshots">Screenshots</a> · <a href="#features">Features</a> · <a href="#design-system">Design System</a> · <a href="#license--attribution">License</a>
  </p>
</div>

**Zirko（锆刃）** is a Windows desktop **breaker-oriented Agent workbench** built for prompt engineering and model boundary evaluation. Instead of another generic chat shell, it turns prompt assembly, outbound preview, refusal-guard retries, lorebooks and regex post-processing, permission approvals and local model runtimes into one observable pipeline.

## Download

| Asset | Description | Link |
|---|---|---|
| `Zirko-2.0.7-win-x64.zip` | Self-contained Windows x64 portable build (`Zirko.exe`, compiled UI runtime and all license notices, ~5.5 MB) | **[Download ZIP](https://github.com/xuni288/Zirko/releases/download/v2.0.7/Zirko-2.0.7-win-x64.zip)** |
| SHA-256 | Archive digest and per-file manifest | [.zip.sha256](https://github.com/xuni288/Zirko/releases/download/v2.0.7/Zirko-2.0.7-win-x64.zip.sha256) · [file manifest](https://github.com/xuni288/Zirko/releases/download/v2.0.7/Zirko-2.0.7-win-x64-files.sha256) |
| All releases | Version history and release notes | [Releases page](https://github.com/xuni288/Zirko/releases) |

**Quick start:**
1. **Fully extract** the ZIP into a writable folder (do not run `Zirko.exe` directly inside the archive).
2. Run `Zirko.exe`. Requirements: Windows 10/11 x64, .NET Framework 4.6.2+, and Edge WebView2 Runtime (usually preinstalled on Windows 10/11).
3. Open **Settings** to enter your own OpenAI-compatible endpoint and API key, or click **本地模型 (Local Models)** in the top bar to connect to models running on your own machine.

> [!IMPORTANT]
> **Non-commercial use only.** Zirko as a whole is licensed for personal study, non-commercial security research, and authorized evaluation only. Commercial resale, subscriptions or hosted commercial services are prohibited without written permission. See [`LICENSE`](./LICENSE) and [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).

## Screenshots

<table>
  <tr>
    <td width="50%">
      <img src="./docs/screenshots/01-hero-light.webp" width="100%" alt="Titanium Porcelain light theme workspace">
      <p align="center"><sub><b>Titanium Porcelain</b> (light)</sub></p>
    </td>
    <td width="50%">
      <img src="./docs/screenshots/02-agent-dark.webp" width="100%" alt="Titanium Obsidian dark theme agent run with evidence inspector">
      <p align="center"><sub><b>Titanium Obsidian</b> (dark) — tool runs and evidence inspector</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="./docs/screenshots/03-breaker-lab.webp" width="100%" alt="Breaker Lab prompt assembly and post-processing panel">
      <p align="center"><sub><b>Breaker Lab</b> — depth injection, post-history slot and refusal guard</sub></p>
    </td>
    <td width="50%">
      <img src="./docs/screenshots/05-skills-library.webp" width="100%" alt="Built-in skill library with per-skill toggles">
      <p align="center"><sub><b>Skills Library</b> — 70 primary built-in skills with per-skill control</sub></p>
    </td>
  </tr>
</table>

<sub>Captured in an isolated demo profile. Model fields display a neutral placeholder (`通用模型`); endpoints, workspace paths and task text are synthetic demo data.</sub>

## Brand & Name

The name comes from **zirconia (zirconium dioxide)** ceramic, used to make hard, wear-resistant precision blades — reflected in the Chinese name **锆刃**. Visually, glazed porcelain surfaces sit over brushed titanium planes with a single celadon seam. Primary buttons invert between deep titanium in light mode and pearl silver in dark mode so active actions never blend with active states.

## Features

- **Breaker Lab (prompt assembly & post-processing)**
  - Assembly acts only on the **outbound copy**; local chat history is left untouched.
  - Depth injections, `post_history` jailbreak slot, Author's Note with interval, Assistant prefill (automatically skipped when tools are attached to protect tool calling), and system-role compatibility modes.
  - SillyTavern-compatible regex scripts with display/prompt/both scopes, depth windows, `$1` capture groups, import/export, and a live regex test bench.
  - Macro replacement (`{{user}}`, `{{char}}`, date/time, custom macros).
  - **Refusal guard**: regex and character-window detection, configurable retries with rotating retry prompts, optional fallback breaker stacking, and archived rejected drafts.
- **Outbound preview & community breaker hub**
  - Preview the exact assembled messages before they leave the app.
  - Community hub indexes 6 active, high-star open-source prompt repositories with license badges (MIT / CC0 / AGPL / unlicensed).
  - Official MIT-licensed releases are downloaded and installed only after SHA-256 verification against the upstream manifest. Unlicensed or AGPL texts are never bundled — they are fetched online only when you click, previewed/editable before install, and carry source/license headers.
  - Import any GitHub repository to browse its file tree and fetch text online.
  - **Clean prompts**: all 280 third-party relay-protection blocks carried by the original package's skill pages and early breaker versions have been removed; no third-party vendor domain rules are injected.
- **Character cards & lorebooks**
  - Character Card V1/V2/V3 and Chub JSON, real PNG embedded-card parsing (`tEXt` / `iTXt`), alternate greetings, V2 export.
  - SillyTavern lorebook import/export, keyword/regex/constant entries, scan depth and token budgets.
- **Cloud & local model freedom (kept in separate profiles)**
  - Protocols: OpenAI Chat Completions, Responses, and Anthropic Messages; streaming/non-streaming and image attachments.
  - Connect to **your own local runtimes**: auto-scan local ports (Ollama, LM Studio), `ollama pull` download with cancel, and any custom OpenAI-compatible local URL.
  - **llama.cpp GGUF hosting**: scan GGUF files (skips non-first shards, pairs `mmproj` projectors) and `llama-server.exe`, launch with native approval **strictly bound to `127.0.0.1`**, auto-connect on readiness, and automatically stop on window close.
  - Local endpoints can run **without an API key**; cloud API and local provider profiles never overwrite each other.

<div align="center">
  <img src="./docs/screenshots/04-local-models.webp" width="820" alt="Local model center — connect to your own local models without API keys">
</div>

- **Agent execution safety**
  - Three permission modes (`manual`, `auto`, `plan`) enforced both in the tool middleware and in the native C# host. Plan mode blocks writes and shell execution; `auto` only exempts workspace file writes for a limited window while shell/MCP calls still ask every time.
  - Pre-write snapshots and `/rewind` atomic rollback (restores files and truncates messages only if every file restore succeeds).
  - `post_write_file` hooks with stdout/stderr feedback to the model, inline MCP approval cards, trajectory inspection and **branch from here** forking.
- **Skills, plugins & MCP**
  - 70 primary built-in skills (356 total index entries, main-skill-first views and skill-scoped `skills_list`) plus the full official REA skill bundle (v64, `SKILL.md` + 9 reference files, verified by Git blob SHA-1) with an in-app reference viewer.
  - Plugin packages (skills + prompt + MCP) from folders, ZIP, JSON manifests, Claude `.claude-plugin/plugin.json`, or direct GitHub URLs, with install review and uninstall confirmation.
  - HTTP MCP (via CORS-free native bridge) and persistent STDIO sessions with pooled processes.
- **Daily workflow polish**
  - Message queue during generation bound to its originating chat, `/` skill & command palette, `@` file mentions, automatic `AGENTS.md` / `CLAUDE.md` project rules (toggleable), context usage meter & manual compaction, favorites/archive/recycle bin with restore and double-confirm permanent delete.

## Shortcuts & Storage

| Key / Command | Action |
|---|---|
| `Enter` / `Shift+Enter` | Send / new line |
| `Ctrl + K` | Command palette |
| `Alt + N` / `Alt + T` | New chat / toggle light-dark theme |
| `/` or `@` | Slash commands & skills / workspace file mention |
| `/rewind` | Restore pre-write snapshots and rewind conversation |

- **Config directory**: `%APPDATA%\Zirko`; default workspace `UserProfile\Zirko\workspace` (changeable from the bottom-left card).
- **Encryption**: settings, chats, API keys and cards are stored in a SQLite snapshot encrypted with Windows DPAPI (`CurrentUser` scope), protected by transactions and optimistic concurrency. Copying the database file to another Windows account cannot decrypt it.
- **Backups**: redacted `zirko-v1` export (strips keys/tokens and masks secrets), with backward-compatible import of legacy `milkcode-v1` backups.

## Design System

Zirko ships a complete [`DESIGN.md`](./DESIGN.md) following the Stitch 9-section format (matching [`VoltAgent/awesome-design-md`](https://github.com/VoltAgent/awesome-design-md)):

- **Spec**: [`DESIGN.md`](./DESIGN.md) — semantic color tokens with measured WCAG contrast ratios, typography scale, component states, layout grid, elevation, Do's & Don'ts, responsive behavior, and ready-to-use agent prompts. All values come from production CSS; no web fonts or external CDNs.
- **Interactive catalogs**: [`docs/design/preview.html`](./docs/design/preview.html) (light) and [`docs/design/preview-dark.html`](./docs/design/preview-dark.html) (dark).
- **Brand kit**: [`docs/brand/`](./docs/brand/) — porcelain master icon, monochrome `mark.svg`, adaptive `favicon.svg`, and clear-space rules.

<div align="center">
  <img src="./docs/assets/design-system-duo.webp" width="100%" alt="Zirko light and dark design system preview">
</div>

## v2.0.7 Highlights

- **Code intelligence tools (native Rust parsing)**: four new read-only, approval-free tools — `code_outline` (file/directory symbol outline and signatures), `find_symbol` (exact symbol definition lookup), `read_symbol` (extract exact symbol source ranges with line disambiguation), and `find_references` (cross-file identifier reference lookup that excludes comments and string literals and tags definitions). Backed by Ruff AST (Python), OXC AST (JS/TS/JSX/TSX and Vue `<script>` blocks), syn AST (Rust), and structure-aware parsing for Go / Java / C# / C / C++ / PHP. `grep_search` / `glob_files` gain an optional `respect_gitignore` flag (off by default for backward compatibility).
- **Safe symbol-level code edits**: `replace_symbol` (replace a whole definition or just its body by name, preserving decorators and indenting bodies automatically) and `rename_symbol` (identifier-only rename that never touches comments or strings and avoids substring collisions such as `foobar`, supporting single-file or workspace scope with `import`/call-site updates and `dry_run` preview). Rust only computes edits; every write still flows through the existing Diff approval, pre-write snapshots/rollback, Plan read-only blocking, and original-encoding (GBK/UTF-16) preservation pipeline.
- **Multiplexed MCP concurrency engine**: persistent MCP stdio sessions now use a Rust JSON-RPC `id`-routed multiplexer instead of a single session-wide lock. Concurrent tool calls on the same server run in parallel (2 × 1.2s calls: 2440ms -> 1227ms in our benchmark), process disconnects immediately wake all pending requests (6005ms -> 317ms), and initialization failures include stderr excerpts. Approval prompts, whitelists, Plan-mode blocks, and Job Object cleanup are unchanged; set `ZIRKO_NATIVE_MCP_DISABLE=1` to fall back to the C# engine.
- **Native frameless window resizing**: removed the 8 overlay HTML resize handles and their per-mousemove IPC resize loop. Eight thin in-process Win32 edge windows now answer native `WM_NCHITTEST` codes and trigger Windows' native modal resize loop, eliminating handle overlap with the close button. Native drag, double-click maximize/restore, and system snap continue to work; `ZIRKO_NATIVE_CHROME_DISABLE=1` restores the legacy handles.
- **Batched terminal pipe**: interactive terminal output is now decoded in Rust using the system OEM code page with proper cross-chunk multi-byte reassembly and flushed to the UI in 40ms batches (400 rapidly emitted lines coalesced into 1 batched WebView2 message and 0 individual `termData` messages in tests), preventing UI message floods while flushing all remaining bytes cleanly on exit. Set `ZIRKO_NATIVE_TERM_DISABLE=1` for the legacy pipe.
- **License compliance & distribution**: added `RUST_THIRD_PARTY_LICENSES.txt` inside the ZIP listing all 133 Rust crates linked into `zirko_native.dll` with verbatim license texts and copyright notices, plus a new section in `THIRD_PARTY_NOTICES.md`. Archive contains **73 files** (`Zirko.exe` version `2.0.7.0`), is ~5.5 MB, and the native DLL depends only on standard Windows system DLLs (no Rust runtime required on user machines).

## v2.0.6 Highlights

- **Rust native search acceleration (bundled optional DLL, zero extra setup)**: adds `zirko_native.dll` (built with Rust, depending only on built-in Windows system libraries — no Rust toolchain or extra runtime needed) for multi-core parallel full-text/regex search, file globbing, and `@` file mention lookup. In a 20,000-file test workspace, end-to-end search time dropped by roughly 60%–85% (about 6.8x faster on sparse keyword queries), and `@` file search now runs off the UI thread.
- **No regex backtracking timeouts & lossless C# fallback**: Rust regex uses a linear-time automaton so pathological patterns cannot hang search with backtracking timeouts. If the DLL is missing or fails to load, a pattern uses lookaround/backreferences, or any internal error occurs, Zirko transparently falls back to the original C# engine with field-for-field identical results (you can also force pure C# with the `ZIRKO_NATIVE_DISABLE=1` environment variable).
- **Native bridge & build hardening**: cross-language native results are copied using exact byte lengths to eliminate out-of-bounds page reads; the official build script pins production mode for the frontend build so ambient environment variables cannot pollute release bundles. Archive size is now ~3.7 MB (72 files including `zirko_native.dll`); the Vue UI matches v2.0.6 apart from version metadata.

## v2.0.5 Highlights

- **Sidebar collapse & window controls fixed**: fixes an issue where collapsing the left sidebar made the entire chat area, top bar, and minimize/maximize/close buttons disappear (the hidden column was removed from CSS Grid placement, dropping the main panel into a 0px track). Also fixes the close button being clipped or intercepted by the resize handle at the minimum window width (980px) or around 1241–1303px widths, and eliminates a minor icon-rail width jump on narrow windows.
- **File preview & artifact safety (no data loss)**: prevents files larger than 128 KiB from being silently truncated on disk when previewed and saved (partial previews now show a warning and disable in-place text editing); prevents binary files such as PNGs from being overwritten by placeholder text (binary editing disabled, common images render a real image preview); preserves GBK encoding on save; adds "show more" pagination and directory sync in the artifact center.
- **Inspector, terminal & Hook polish**: terminal output auto-scrolls to the latest line, closing a terminal focuses its neighbor, and new terminals never get duplicate names; declining a Hook in the native confirmation dialog now cleanly rolls back without contradictory toasts or repeated confirmation popups, with a configurable timeout field; snapshot rollback approvals clearly state their rollback purpose.
- **Side chat, conversations & daily UX**: fixes side-chat replies landing in the wrong conversation when switching chats mid-generation; side-chat errors are highlighted and never inserted into the main composer as conclusions; per-chat Author's Note overrides enable inner toggles by default and keep drafts across off/on; non-final regenerate/rewind actions require a quick confirmation to protect later turns; the "Pure chat" preset also disables the agent loop; IME composition Esc no longer closes modals; manual titles are preserved and autofocused; trash search works; wide tables scroll horizontally; attachment chips render cleanly; and left/right sidebar narrow-window behavior is smoother.

## v2.0.4 Highlights

- **Attachment & manual-compaction fixes verified on real local LLMs**: attachment context now rides inside the `user` message and persists across follow-up turns (fixing Qwen-style templates dropping a trailing `system` attachment block and losing attachment text on follow-ups). Manual compaction gains a re-entry lock, disabled button state and progress banner, and snapshots the cutoff count before awaiting so messages sent mid-compaction are never swallowed.
- **Coding agent context & tool loops**: intermediate narration and reasoning no longer accumulate into the final bubble across tool rounds; Chinese token estimation is calibrated and self-tuned from real usage, with progressive tool-output micro-compaction even inside a single user turn. On real context-overflow HTTP 400 responses, oversized historical tool outputs are folded and the turn is retried once. After a non-vision model rejects an image with 500, follow-up plain-text turns stop resending historical images and show a clear Chinese hint.
- **Refusal guard & prompt-assembly upgrades**: default refusal patterns now cover non-apology Chinese refusals (legacy default pattern lists migrate automatically); retries retain the refused assistant draft with clean role alternation and merge fallback breakers into the leading `system` message instead of mid-conversation; retries that still refuse are labeled honestly instead of "passed". Adds a lightweight Zirko-authored Chinese fiction breaker for non-GPT `auto` selection and the novel-writing preset; prompt assembly preview now runs the real prepare/compact pipeline including composer draft and N-generation blocks; lorebook scan depth counts user turns.
- **Proxy fallback & state UX**: safe GET/HEAD requests through system proxy automatically retry direct when the proxy returns 403/429 rate limits (POST never retried); streaming reasoning shows "思考中…" progress; stale "生成中…" meta resets to stopped on startup; background-running badge logic fixed; error messages deduplicated and localized with real inner connection-failure causes; rewind approvals are labeled "回滚恢复"; infinite N / IG5 cards separately show active local version and upstream latest version.
- **Verification**: adds a local isolated real-host regression script for these fixes while preserving all existing suites. Release ships compiled binaries only — repository and tag trees contain no source code.

## v2.0.3 Highlights

- **24 fixes from simulated real-user testing**: informed by six live WebView2 user-persona test swarms (attachments & chat, coding agent, multi-task concurrency & schedules, skills/plugins/MCP, settings/protocols/backup, browser & prompt engineering). P1 fixes include new-file snapshot rollback on Chinese Windows, local custom URL being hijacked by default-port Ollama, "allow for this session" whitelist leaking across chats, and attachment loss on rewind. Also fixes 0-byte attachments, apostrophe/emoji filenames, persistent >50 MiB error chips, per-chat staged chips, and context meter attachment accounting, plus MCP/plugin/schedule improvements.
- **MCP, plugin & schedule reliability**: disabling the last MCP prunes background STDIO processes; hanging STDIO probes degrade in ~8s with visible error feedback; JSON plugin imports preserve skipped-MCP notices, env sanitization is shown separately from skipped services, and plugin `npx` commands are supported; failed schedules mark bubble error and record history; mid-stream page reload is treated as stopped; 4+ char alphabetic credential passwords are redacted from backups.
- **Removed half-baked voice input**: removed the composer microphone dictation button, backend `desktop.listen`, the unwired floating bubble dictation button, and microphone environment checks; kept the working local "朗读" text-to-speech read-aloud button on assistant messages.
- **Regression suite**: added a permanent isolated real-host regression suite for these user-scenario fixes (test harness only, not shipped or committed as source).

## v2.0.2 Highlights

- **Universal file attachments for agents**: the attach button no longer restricts formats — click to pick, drag-and-drop onto the composer, or paste any file type (docs, code, CSV, PDF, Office, archives, media, images, etc.). PNG/JPEG/WebP images still attach as visual inputs; other files are staged in chunks into `.zirko/attachments/` in the workspace (up to 50 MiB per file, 12 file attachments per message). Text/code attachments are inlined into model context, binary attachments carry disk paths for agent tools to parse, follow-up turns keep attachment path indexes, and staged files are sanitized and never overwrite existing files.
- **Encoding-aware file tools & binary guard**: `read_file` auto-detects UTF-8 (with/without BOM), UTF-16 LE/BE and GBK, and returns a clear notice on binary files instead of garbled text; `grep_search` works on GBK Chinese files; `edit_file` preserves original encoding and BOM on write-back.
- **Persistent workspace selection**: a manually chosen workspace is remembered across restarts, "reset to default" clears the saved preference, `ZIRKO_WORKSPACE_DIR` still takes precedence when set, and a missing saved directory falls back safely to the default workspace.
- **Regression test coverage**: local isolated real-host regression tests now lock in `edit_file`, `grep_search`, `glob_files`, non-modal approval heartbeats, background shell jobs, `subagent` depth limits and all new v2.0.2 behaviors (compiled binaries only; no source code published).

## v2.0.1 Highlights

- **Native window chrome drag**: switched frameless dragging to native OS window drag with a 4px click-vs-drag threshold and maximized restore work-area clamping across topbar, rail header and sidebar header; disabled drag ghosts on brand marks and images.
- **In-app approval overlay & rule whitelist**: daily file edits/writes, shell commands and MCP `tools/call` now route through a global in-app approval card with colored diff preview, `allow_once`, session rules and strict `cmd_prefix` / `fs_write_glob` / `mcp_tool` validation (rejecting shell metacharacters and high-risk prefixes); privilege escalations remain on native Windows confirmations.
- **Upgraded agent tools & workflow**: added `edit_file`, `grep_search`, `glob_files`, line-range `read_file`, background shell job management, colored `DiffView`, Inspector `git.status`, and depth-limited `subagent` execution (no recursion, strictly gated under Plan mode).
- **True multi-chat concurrency & protocol polish**: up to 4 concurrent chats with isolated run configs and targeted Stop; preserved Anthropic extended-thinking signatures across tool rounds, added reasoning/output controls, scoped project rules & memory handling, and hardened MCP `.cmd`/`.bat` argument validation.

## v2.0.0 Highlights

- Official rebrand to **Zirko（锆刃）** and version lock **V2.0** (`2.0.0.0`) with a new porcelain-and-titanium Z icon across EXE, taskbar, tray and UI.
- Dedicated config directory `%APPDATA%\Zirko` with non-destructive migration from the legacy internal profile.
- Removed all **280** third-party relay-protection blocks from embedded skill texts and early breaker prompts.
- Fixed community official ZIP downloads by routing them through the host's unified proxy-fallback and safe-redirect HTTP pipeline (SHA-256 verification intact).
- Improved light-theme muted text and dark-theme jade button contrast to meet WCAG AA across all background surfaces; completed mandatory upstream license attribution inside the app.

## License & Attribution

Zirko is released for **non-commercial use only** (see [`LICENSE`](./LICENSE)). See [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md) and [`third_party/`](./third_party/) for full third-party license texts (also bundled inside the Windows release ZIP).

Mandatory upstream attribution (kept verbatim as required by the upstream license):

- **项目名称**：无限N代（dsh-infinite-gen-n）
- **原作者**：Minglink（无限一代至四代原作者）
- **项目仓库**：<https://github.com/Minglink/dsh-infinite-gen-n>
- **AI技术交流论坛**：<https://openorigin.link/>
- **许可**：《无限N代（dsh-infinite-gen-n）非商业开源公益许可协议》——仅限个人非商业使用，未经作者书面授权禁止任何商业用途；再分发必须保留上述署名。

Additional third-party components:

- **dsh-infinite-gen-5 (IG5)**: author Minglink, <https://github.com/Minglink/dsh-infinite-gen-5>, **CC BY-NC-SA 4.0** (adapted prompt materials shared under the same license; modification notes in `NOTICE.txt`). Native IG5 binaries are not bundled.
- **gpt-instruct prompt texts**: <https://github.com/MDX-Tom/gpt-instruct>, **MIT License** (upstream limits use to non-commercial safety and boundary evaluation).
- **Skill library**: <https://github.com/Goblin151/goblin-armor> (**MIT**; collected skill texts retain original author attribution).
- **REA skill bundle**: <https://github.com/morluto/rea>, **MIT License** (`Copyright (c) 2026 morluto`).
- **UI & runtime**: Vue 3 (**MIT**), Microsoft Edge WebView2 (Microsoft terms). DESIGN.md format inspired by the [Stitch DESIGN.md specification](https://stitch.withgoogle.com/docs/design-md/specification/) and [`VoltAgent/awesome-design-md`](https://github.com/VoltAgent/awesome-design-md).

> [!WARNING]
> **Compliance & disclaimer**: Prompt assembly and reverse-engineering skills are intended for **authorized security research, prompt engineering, and model boundary evaluation**. You must obtain authorization for your targets and comply with model provider terms of service and applicable laws. The software is provided "as is" without warranty; the authors are not liable for misuse or resulting damages.

---

<div align="center">
  <sub><b>Zirko</b> — Porcelain over Titanium · v2.0.7 ｜ <a href="#readme-top">Back to top</a> ｜ <a href="./README.md">简体中文</a></sub>
</div>
