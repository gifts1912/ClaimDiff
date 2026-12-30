<div align="center">
  <img src="https://raw.githubusercontent.com/gifts1912/ClaimDiff/main/packages/vscode/images/icon.png" width="84" height="84" alt="ClaimDiff Logo" />
  <h1>Git Diff Review &amp; Split Commit · ClaimDiff</h1>
  <p><strong>核对 AI 编程智能体「说做了什么」与「实际改了什么」——把冗长杂乱的 Git Diff 秒变可点击逐项核对的改动导读</strong></p>
  <p><em>Verify what your AI coding agent says it built against the real git diff: clickable feature-to-hunk review guide with mismatch warnings</em></p>

  <p>
    <a href="https://www.zhiyuanv.com/claimdiff.html"><img src="https://img.shields.io/badge/🌐_官方网站与指南-ClaimDiff-e03d22?style=for-the-badge" alt="Official Website" /></a>
    <a href="https://open-vsx.org/extension/claimdiff/claimdiff-vscode"><img src="https://img.shields.io/open-vsx/v/claimdiff/claimdiff-vscode?style=for-the-badge&label=Cursor%20%2F%20Open%20VSX&color=059669" alt="Open VSX" /></a>
    <a href="https://marketplace.visualstudio.com/items?itemName=claimdiff.claimdiff-vscode"><img src="https://img.shields.io/visual-studio-marketplace/v/claimdiff.claimdiff-vscode?style=for-the-badge&label=VS%20Code&color=0284c7" alt="VS Code Marketplace" /></a>
    <a href="https://www.npmjs.com/package/claimdiff-mcp"><img src="https://img.shields.io/npm/v/claimdiff-mcp?style=for-the-badge&label=npm%20MCP&color=cb3837" alt="npm claimdiff-mcp" /></a>
    <a href="https://glama.ai/mcp/servers/gifts1912/ClaimDiff"><img src="https://glama.ai/mcp/servers/gifts1912/ClaimDiff/badges/score.svg" alt="gifts1912/ClaimDiff MCP server" /></a>
  </p>

  <p>
    <a href="#简体中文"><strong>简体中文</strong></a> · <a href="#english"><strong>English</strong></a> · <a href="https://www.zhiyuanv.com/claimdiff.html"><strong>产品主页</strong></a> · <a href="https://www.zhiyuanv.com/claimdiff-vs-coderabbit-gitlens.html"><strong>对比 CodeRabbit / GitLens</strong></a> · <a href="https://www.zhiyuanv.com/software.html#claimdiff"><strong>Pro 定价与说明</strong></a>
  </p>

  <p>
    <img src="https://www.zhiyuanv.com/gifs/demo-claimdiff-zh.gif" width="880" alt="ClaimDiff — 按功能点聚合 Git Diff、拦截虚报暗改与拆分提交演示" />
  </p>
</div>

---

<a id="简体中文"></a>

## 为什么用 AI 写代码的程序员都需要 ClaimDiff？

用 **Cursor、Claude Code、DeepSeek Harness、Antigravity** 写代码时，AI 动辄一次修改十几个文件、几百上千行代码，最后甩给你一段漂亮的「已完成总结」：
- **只看 AI 的文字汇报？** 经常遇到 AI **「嘴上说改了，代码根本没动」**，或者顺手 **「偷偷删改了不相关的逻辑却只字未提」**。
- **肉眼硬啃原始 `git diff`？** 跨十几个文件按字母顺序排列的零碎代码块，根本看不出哪几段改动对应哪个业务功能点。

**ClaimDiff 在本地把 AI 的总结与真实的 `git diff` 逐块交叉核对，生成一份「点击功能点 → 直达对应代码改动」的可交互审查导读，并对所有言行不一之处自动亮灯预警：**

| 审查维度 | **ClaimDiff（AI 改动核对导读）** | 肉眼直接翻 `git diff` | 仅看 AI 对话汇报 / 普通 PR 摘要 |
| :--- | :--- | :--- | :--- |
| **阅读主线与认知负担** | **按业务功能点聚合，点击任一功能直接展开对应 Diff 块** | 按文件名字母序平铺，跨文件逻辑碎成一地 | 只有自然语言自述，看不到底层真实代码证据 |
| **AI 漏改检测（说了没做）** | **自动标记无代码支撑的虚报功能点（`claimedButNoCode`）** | 需人脑逐条记忆并去几十个文件里翻找核实 | 完全无法发现 AI 幻觉汇报 |
| **AI 暗改检测（做了没说）** | **自动揪出没有任何功能点认领的未声明改动块（`unclassified`）** | 极易在几百行格式/重构噪音中漏看顺手暗改 | AI 没写进总结就彻底隐身 |
| **同文件偷改未声明函数** | **精准标出虽列了文件名、但未命中任何声明符号的改动块** | 看到文件名对了往往一滑而过 | 无法精确到函数与键值粒度 |
| **隐私安全与 Token 消耗** | **100% 纯本机运行不上传源码；向模型只返回一句话摘要** | 纯本地，但耗时费眼 | 云端 PR 机器人往往需上传代码仓库 |

> **诚实边界声明**：核对「对上了」只说明总结里声明的相关文件与符号确实发生了改动，**不代表代码逻辑本身没有 Bug**——ClaimDiff 帮你省去在十几个文件里大海捞针找改动的体力活，让你把精力集中在关键逻辑审查上。

---

## 安装与快速开始（30 秒上手）

### 方式一：命令行一键配置项目或安装插件

下方依次为 **Cursor 项目接入**、**Claude Code 项目接入**、**DeepSeek Harness 原生插件安装**（将钩子、MCP 服务与 `claimdiff` 技能自动写入环境，并将 `.claimdiff/` 加入 `.git/info/exclude` 不污染仓库）：

```bash
npx -y claimdiff-mcp@latest install --cursor
npx -y claimdiff-mcp@latest install --claude
dsh plugin --profile web add dsh-claimdiff
```

### 方式二：按所在 IDE 与 AI 客户端安装使用

| 所在平台 | 安装渠道 | 触发与打开方式 |
| :--- | :--- | :--- |
| **VS Code / Cursor / Windsurf / TRAE / VSCodium** | 扩展商店搜索 **`ClaimDiff`** 安装（`claimdiff.claimdiff-vscode`），或从 GitHub Releases 下载 `.vsix` 离线安装 | Agent 改完代码自动打开；或点击左侧 Git 源代码管理栏顶部的 **核对图标（`打开改动导读`）** |
| **Claude Code / Claude Desktop** | 执行 `/plugin marketplace add gifts1912/ClaimDiff` 再执行 `/plugin install claimdiff@claimdiff-marketplace`（或上方 `install --claude`） | Agent 完成改码后自动调用 `claimdiff` 技能写总结、核对并在对话内直接展开交互导读面板 |
| **DeepSeek Harness** | 插件页添加 `dsh-claimdiff` 或运行 `dsh plugin --profile web add dsh-claimdiff` | 在文档预览工具栏点击 **`ClaimDiff`** 按钮，右侧分栏直接打开当前 Git 仓库的改动导读 |
| **Google Antigravity** | 从 [GitHub Releases](https://github.com/gifts1912/ClaimDiff/releases) 下载 `claimdiff-antigravity-<版本>.zip` 安装 | 右侧辅助面板（Sidecar）直接打开 ClaimDiff 导读，点击改动块联动查看 |
| **任意终端 / 独立浏览器** | 无需安装扩展，直接在任意 Git 仓库目录执行 `npx -y claimdiff-mcp@latest open` | 在本机浏览器启动独立导读面板，随时核对工作区未提交改动或指定 Commit 区间 |

---

## 审完就能处理完

- **只看新变化**：agent 返工后，面板标出你上次看过之后新增或改过的代码，可以只看这些；之前的改动被撤销或改写也会告诉你数量。
- **批注退回**：在功能点、改动块或某一行上写意见，连同预警生成一份返工指令。复制给 agent，或让接了 MCP 的 agent 用 `claimdiff_feedback` 读取。
- **按功能点撤销**：不想要的功能点、改动块一键改回原样。先列出会动哪些文件让你确认，撤销前备份到 `refs/claimdiff/`，可恢复最近一次。
- **按功能点提交**：把一次大改动拆成几个提交，同一文件里属于不同功能点的改动能分开。走正常的 `git commit`，钩子和签名照常；只提交不推送。

撤销和提交只针对未提交的改动，只能由你在面板上触发。ClaimDiff 不检查撤销或拆分提交后代码能否编译和运行。

---

## 功能特性详解（三大核对防线）

### 1. 点击功能点 → 即刻对照真实 Git Diff 代码块
Agent 完成编码任务后，按规范将本次任务拆分为清晰的功能点写入 `.claimdiff/summary.md`（指明每个功能修改的相对路径与新增/改动的函数、类、路由或配置键名）。在 ClaimDiff 导读面板中点击任意功能点，右侧立即聚合展示支撑该功能的全部真实 Diff 改动块；在 VS Code / Cursor 中点击代码块还能一键跳转到源文件对应行。

### 2. 三重双向交叉校验，专治 AI「言行不一」
- **虚报预警（说了没改）**：总结里声称完成了某功能或改了某路径，但真实 `git diff` 里根本没有对应改动时，立即高亮告警。
- **暗改预警（改了没说）**：真实 `git diff` 中存在未被任何功能点（或「未归入功能点的改动」）认领的野生改动块时，单独归入未解释改动提醒你重点排查。
- **符号级细粒度核对**：哪怕文件在声明列表里，只要某处 Diff 块完全不包含为该文件声明的函数名/类名/键名，也会明确标出「文件已列、符号未声明」，杜绝顺手夹带私货。

### 3. 100% 纯本机隐私处理 & 极小模型上下文开销
- **源码零上传**：所有代码、Git Diff、`.claimdiff/` 总结与工作区路径 **100% 在本机进程内解析核对**，绝不上传任何云端服务器。
- **不挤占 Agent 上下文窗口**：`claimdiff_open` 返回给大模型的工具结果仅有一句话与几个统计数字，完整的改动块与核对明细由前端面板通过专用本地接口按需拉取，既省 Token 又不干扰后续对话。

---

## 配置与工作流示例

### 标准 MCP 客户端接入配置（`mcp.json`）

如果你希望在任意支持标准 MCP / MCP Apps 协议的客户端中手动挂载 ClaimDiff：

```json
{
  "mcpServers": {
    "claimdiff": {
      "command": "npx",
      "args": ["-y", "claimdiff-mcp@latest", "mcp"]
    }
  }
}
```

### 结构化改动总结示例（`.claimdiff/summary.md`）

安装 `claimdiff` 技能后，Agent 会在汇报前自动生成如下结构并调用 `claimdiff_check` 自检修正，最后调用 `claimdiff_open` 打开导读：

```markdown
## 功能点 1：登录接口滑动窗口限流

按用户 ID 统计窗口请求数，超限返回 429 状态码。

涉及改动：
- src/middleware/rateLimit.ts：新增 `slidingWindow`、`rateLimit`
- src/routes/auth.ts：在 `/login` 路由挂载限流中间件

## 未归入功能点的改动

- package.json：新增依赖 `ioredis`
```

---

## 🎁 先免费用 3 次，再决定要不要买 Pro

- **价格**：中国大陆微信支付 `¥19.9` 终身买断；其他地区银行卡 `$5` 终身买断。一次付费永久有效，没有自动续费。
- **前 3 次免费，不用登录**：对同一个仓库的改动（或同两个提交之间的改动），两小时内核对、归类、查看、批注、撤销和提交都算同一次。内置的交互示例不计次。内置示例可以用 `npx -y claimdiff-mcp open --demo` 打开。
- **购买**：面板里直接显示微信收款码，付款后立即开通，之后可以再绑定邮箱；已经买过的用同一账号登录。在 Codex 里只提供登录。
- **多平台通用**：同一账号可在 VS Code、Cursor、Claude Code、Antigravity、DeepSeek Harness 与命令行全平台通用。此前已买断的用户权益不变，永久有效。详见 [官方网站说明](https://www.zhiyuanv.com/software.html#claimdiff)。

---

<a id="english"></a>

## English Guide — Git Diff Review & Split Commit · ClaimDiff

**Verify what your AI coding agent says it built against what it actually changed in `git diff`.**  
When **Cursor, Claude Code, DeepSeek Harness, or Antigravity** edits a dozen files at once, ClaimDiff turns the agent's summary into an **interactive, clickable change guide** — click each claimed feature to inspect the exact diff hunks behind it, and get immediate warnings whenever the summary and the code disagree.

<p align="center">
  <img src="https://www.zhiyuanv.com/gifs/demo-claimdiff-en.gif" width="880" alt="ClaimDiff — Group Multi-File AI Git Diffs by Feature, Catch Silent Edits &amp; Split Commits" />
</p>

| Review Dimension | **ClaimDiff** | Reading Raw `git diff` | Trusting Agent Chat / Generic PR Bots |
| :--- | :--- | :--- | :--- |
| **Review Flow** | **Grouped by feature; click a feature to inspect its exact diff hunks** | Flat alphabetical file dump across 15+ files | Prose claims with no direct hunk verification |
| **Unimplemented Claims** | **Flags features whose claimed files/symbols have no matching diff** | Manual cross-checking from memory | Undetected agent hallucinations |
| **Silent / Unexplained Edits** | **Flags every diff hunk that no feature or "Other changes" section accounts for** | Easy to miss buried inside formatting noise | Completely invisible if omitted from summary |
| **Symbol-Level Check** | **Marks hunks in listed files that touch none of the declared function/class names** | Skipped once the filename looks familiar | Too coarse to catch side-effect edits |
| **Privacy & Token Cost** | **100% local on your machine; returns only 1 sentence + counts to the LLM** | Local, slow & fatiguing | Cloud PR bots often upload repo diffs |

> **Honest Scope**: A match means the claimed files and symbols were indeed modified — **not** that the logic is bug-free. ClaimDiff eliminates the mechanical scavenger hunt across files so you can focus human judgment on correctness.

### Quick Start

1. **Set up in a project (Cursor / Claude Code) or DeepSeek Harness**:
   ```bash
   npx -y claimdiff-mcp@latest install --cursor
   npx -y claimdiff-mcp@latest install --claude
   dsh plugin --profile web add dsh-claimdiff
   ```
2. **IDE Extensions**: Search **`ClaimDiff`** (`claimdiff.claimdiff-vscode`) in the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=claimdiff.claimdiff-vscode) or [Open VSX Registry](https://open-vsx.org/extension/claimdiff/claimdiff-vscode) (Cursor / Windsurf / VSCodium).
3. **Claude Code Marketplace**: Run `/plugin marketplace add gifts1912/ClaimDiff` then `/plugin install claimdiff@claimdiff-marketplace`.
4. **Standalone CLI**: Run `npx -y claimdiff-mcp@latest open` inside any Git repository.

### Finish the review, not just read it

- **See only what is new**: after the agent reworks its changes, the guide marks what was added or edited since you last looked, and can show just that.
- **Send it back**: write notes on a feature, hunk or line. ClaimDiff turns them, with the warnings, into a rework instruction you can copy, or the agent can read through `claimdiff_feedback`.
- **Revert by feature**: take back a feature or a single hunk after confirming which files change. They are backed up under `refs/claimdiff/` first, and the latest revert can be restored.
- **Commit by feature**: split one large change into separate commits, even within a file. It runs a normal `git commit`, so hooks and signing apply; nothing is pushed.

Revert and commit work on uncommitted changes only, and only you can trigger them from the panel. ClaimDiff does not check that the code still builds afterwards.

### Features

- **Clickable Feature-to-Hunk Navigation**: Jump from each claimed feature directly to its backing diff hunks (and straight to the file & line inside VS Code / Cursor).
- **Three-Way Mismatch Warnings**: Automatically flags `claimedButNoCode`, `claimedPathsNotInDiff`, `inListedFileButNotNamed`, and `unclassified` leftover hunks.
- **100% Local Privacy & Minimal Context Footprint**: Code, diffs, file paths, and summaries never leave your machine. See [LICENSE.md](LICENSE.md) for anonymous usage telemetry details.
- **3 Free Uses, Then a One-Time Purchase**: Your first 3 reviews are free, without sign-in. Everything done on the same repository's changes (or on the same two commits) within two hours is one use; the built-in interactive demo never counts. After that Pro is `$5` lifetime by card, or ¥19.9 lifetime through WeChat Pay in mainland China and no renewal, and one account across all supported hosts. The panel shows the WeChat Pay code at once and Pro unlocks on payment; linking an email comes afterwards. In Codex the panel only offers signing in. Earlier one-time purchases remain valid forever.

### Companion Local-First Tools

- [**NoteHandoff**](https://zhiyuanv.com/notehandoff.html?from=claimdiff_readme) — Local AI notes, memo & second brain: save review takeaways & architecture decisions from Cursor, Claude Code & Codex into `~/NoteHandoff` and ask with verbatim date-cited answers.
- [**WarmPass**](https://zhiyuanv.com/warmpass.html?from=claimdiff_readme) — Instant cross-agent session handoff across Cursor, Claude Code, Codex & VS Code (`<1,500 tokens`).
- [**Inkmap**](https://zhiyuanv.com/inkmap.html?from=claimdiff_readme) — Interactive two-way Markdown mind map (`Markmap`) & Mermaid flowchart editor.

<!-- related-plugins:start (generated by scripts/sync-related-plugins.mjs; edit scripts/related-plugins.json instead) -->
## More plugins from Zhiyuan Vision · 同作者的其他插件

Free and paid DeepSeek Harness / VS Code / Cursor / Claude Code plugins from the same team. If this one helps, a ⭐ on its repository helps others find it. 同一团队的其他插件，觉得有用欢迎到仓库点个 ⭐。

- **[AI Notes & To-Do for Focus · NoteHandoff](https://github.com/gifts1912/ai-notes-memo-todo-agent-task-manager-notehandoff)** — AI笔记·待办·任务交接 · NoteHandoff
- **[Markdown Mindmap · Inkmap](https://github.com/gifts1912/markdown-mindmap-inkmap)** — Markdown 思维导图 · Inkmap
- **[AI Humanizer & Chinese Rewrite · PlainTone](https://github.com/gifts1912/ai-humanizer-chinese-rewrite-plaintone)** — 去AI味改写与文章润色 · PlainTone
- **[AI Slop UI Linter & WCAG Contrast · DomCraft](https://github.com/gifts1912/frontend-ui-design-linter-domcraft)** — 前端去AI味与UI规范检查 · DomCraft
- **[AI Chat History & Session Handoff · WarmPass](https://github.com/gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass)** — AI 对话历史续聊与会话迁移 · WarmPass
- **[i18n Missing Keys & Locale Sync · GlotGrid](https://github.com/gifts1912/GlotGrid)** — 国际化漏翻检查与硬编码扫描 · GlotGrid

<details>
<summary>All 64 plugins · 全部 64 个插件</summary>

- **[Visual Regression & E2E Testing · ProofStage](https://github.com/gifts1912/ProofStage)** — 视觉回归测试与截图对比 · ProofStage
- **[Visual Data Pipeline & DAG Workflow · WireDag](https://github.com/gifts1912/WireDag)** — 可视化工作流与数据管道增量重跑 · WireDag
- **[Token Cost Estimate & Budget Limit · TokenLid](https://github.com/gifts1912/token-cost-budget-limit-tokenlid)** — Token费用预估与预算止损 · TokenLid
- **[Undo Delete & File Snapshot · UndoVault](https://github.com/gifts1912/undo-delete-file-snapshot-undovault)** — AI误删恢复与文件快照回滚 · UndoVault
- **[Secret Scan & SBOM License Check · ShipShield](https://github.com/gifts1912/ShipShield)** — 密钥泄露检查与代码安全扫描 · ShipShield
- **[Codebase Graph & Blast Radius · ArchLens](https://github.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens)** — 代码依赖图与改动影响分析 · ArchLens
- **[ER Diagram & SQL Migration Risk · SchemaDock](https://github.com/gifts1912/SchemaDock)** — 数据库ER图与SQL迁移风险检查 · SchemaDock
- **[Citation & Reference Checker · CiteProof](https://github.com/gifts1912/citation-reference-checker-citeproof)** — 参考文献核查与虚假引用检查 · CiteProof
- **[Duplicate Invoice & Expense Report · InvoSift](https://github.com/gifts1912/invoice-duplicate-expense-report-invosift)** — 电子发票查重与报销表 · InvoSift
- **[Thesis Defense PPT & Slides · DefenseDeck](https://github.com/gifts1912/thesis-defense-ppt-defensedeck)** — 论文答辩PPT与开题报告PPT · DefenseDeck
- **[Research Paper & PDF Translator · PaperLucid](https://github.com/gifts1912/pdf-translator-research-paper-translation-bilingual-paperlucid)** — 英文论文翻译与PDF文献翻译 · PaperLucid
- **[Journal Figure & Three-Line Table · PaperPlot](https://github.com/gifts1912/scientific-figure-three-line-table-paperplot)** — 论文作图与三线表 · PaperPlot
- **[Thesis Format & Word Template · ThesisFit](https://github.com/gifts1912/thesis-format-word-template-thesisfit)** — 毕业论文排版与论文格式调整 · ThesisFit
- **[Resume Optimizer & JD Match · CVTailor](https://github.com/gifts1912/resume-optimizer-jd-match-cvtailor)** — 简历优化与JD岗位匹配 · CVTailor
- **[Payslip Generator & Payroll Split · PaySlice](https://github.com/gifts1912/payslip-payroll-split-payslice)** — 工资条拆分与工资表加密 · PaySlice
- **[Exam Paper Maker & Quiz Builder · ExamPress](https://github.com/gifts1912/exam-paper-quiz-builder-exampress)** — 试卷排版与题库组卷 · ExamPress
- **[Official Document Format & Gongwen · RedMast](https://github.com/gifts1912/gongwen-official-document-format-redmast)** — 公文排版与公文格式检查 · RedMast
- **[Tender Compliance & Bid Checker · BidMatch](https://github.com/gifts1912/tender-bid-checker-bidmatch)** — 标书检查与投标文件响应核对 · BidMatch
- **[Grade Analysis & Student Comments · GradeNote](https://github.com/gifts1912/grade-analysis-student-comments-gradenote)** — 成绩分析与学生评语生成 · GradeNote
- **[Shenlun Essay Grading & Feedback · ScoreLens](https://github.com/gifts1912/shenlun-essay-grading-scorelens)** — 申论批改与采分点分析 · ScoreLens
- **[WeChat Markdown & Article Format · WeLayout](https://github.com/gifts1912/wechat-markdown-article-format-welayout)** — 公众号排版与Markdown转公众号 · WeLayout
- **[Content Repurpose & Cross-Post · CrossPost](https://github.com/gifts1912/multi-platform-content-repurpose-crosspost)** — 一稿多发与公众号转小红书 · CrossPost
- **[Banned Words & Ad Compliance · PostGuard](https://github.com/gifts1912/banned-words-ad-compliance-postguard)** — 违禁词检测与广告法极限词 · PostGuard
- **[Writing Style & Content Analytics · PenPrint](https://github.com/gifts1912/writing-style-content-analytics-penprint)** — 写作风格学习与账号复盘 · PenPrint
- **[Sponsored Script & Brief Checker · BriefCheck](https://github.com/gifts1912/sponsored-script-brief-checker-briefcheck)** — 商单脚本检查与Brief核对 · BriefCheck
- **[Video to Notes & Lecture Notes · LectureTrace](https://github.com/gifts1912/video-to-notes-lecture-notes-course-summary-lecturetrace)** — 网课笔记与视频转讲义 · LectureTrace
- **[PDF, Word, Excel & PPT Viewer · DocPeek](https://github.com/gifts1912/pdf-word-excel-ppt-docx-wps-office-document-viewer-preview-docpeek)** — Office文档预览与PDF预览 · DocPeek
- **[Image Viewer & GIF Player · PixPeek](https://github.com/gifts1912/image-photo-viewer-gif-player-psd-raw-pixpeek)** — 图片查看器与动图播放 · PixPeek
- **[Video Player & Audio Player · PlayPeek](https://github.com/gifts1912/video-audio-music-media-player-preview-playpeek)** — 视频播放器与音乐播放器 · PlayPeek
- **[Excel Data Cleaning & Pivot · SheetForge](https://github.com/gifts1912/SheetForge)** — Excel表格数据清洗与数据透视表 · SheetForge
- **[API Contract Drift & OpenAPI Mock · PactPulse](https://github.com/gifts1912/PactPulse)** — 接口调试与前后端联调 · PactPulse
- **[AI Refactor & Regression Guard · KeepFix](https://github.com/gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix)** — AI代码重构防回归与Bug修复保护 · KeepFix
- **[Software Copyright & Source Code · CopyReg](https://github.com/gifts1912/software-copyright-ruanzhu-copyreg)** — 软著申请材料与软著源代码整理 · CopyReg
- **[Figma to Code & Design QA · MockMend](https://github.com/gifts1912/figma-to-code-design-qa-mockmend)** — 设计稿还原度检查与Figma转代码 · MockMend
- **[PDF Binder & Bookmarks · DossierKit](https://github.com/gifts1912/pdf-binder-bookmarks-dossierkit)** — 职称评审材料组卷与PDF合并 · DossierKit
- **[Grant Proposal & Checklist · GrantProof](https://github.com/gifts1912/grant-proposal-review-grantproof)** — 基金申请书检查与形式审查 · GrantProof
- **[Research Flowchart & PPTX · ResearchMap](https://github.com/gifts1912/research-flowchart-pptx-researchmap)** — 科研技术路线图与可编辑PPT · ResearchMap
- **[Manuscript Data & Excel Check · DataProof](https://github.com/gifts1912/manuscript-data-check-dataproof)** — 论文数据核对与表文一致性检查 · DataProof
- **[Grant Budget & Justification · GrantBudget](https://github.com/gifts1912/grant-budget-calculator-grantbudget)** — 科研经费预算与预算说明 · GrantBudget
- **[Grant Number & Funding Check · GrantTrack](https://github.com/gifts1912/grant-number-funding-check-granttrack)** — 基金号核对与科研成果核验 · GrantTrack
- **[Statistics Check & P-value Review · StatProof](https://github.com/gifts1912/p-value-statistics-check-statproof)** — 论文统计复核与p值复算 · StatProof
- **[Scheduled Task Monitor · RunWatch](https://github.com/gifts1912/runwatch)** — 定时任务巡检 · RunWatch
- **[Word Mail Merge · BatchDoc](https://github.com/gifts1912/batchdoc)** — Word 批量套打 · BatchDoc
- **[Disk Space Monitor · DiskRadar](https://github.com/gifts1912/diskradar)** — 磁盘空间监控 · DiskRadar
- **[Assignment Submission Tracker · CollectCheck](https://github.com/gifts1912/collectcheck)** — 作业收交统计 · CollectCheck
- **[Manuscript Revision Review · RevisionCheck](https://github.com/gifts1912/revisioncheck)** — 论文返修核查 · RevisionCheck
- **[MCP Configuration Audit · ToolScope](https://github.com/gifts1912/toolscope)** — MCP 工具配置诊断 · ToolScope
- **[Agent Approval Inbox · ActionInbox](https://github.com/gifts1912/actioninbox)** — 智能体审批收件箱 · ActionInbox
- **[Demo Video Maker & Screen Recorder · DemoRedo](https://github.com/gifts1912/product-demo-video-maker-screen-recorder-demoredo)** — 产品演示视频制作与自动录屏 · DemoRedo
- **[Citation Impact Report · CiteFolio](https://github.com/gifts1912/citation-impact-report-citefolio)** — 论文查引与引用报告 · 引证簿 CiteFolio
- **[Next Prompt & Tab Completion · PromptWake](https://github.com/gifts1912/next-prompt-prediction-tab-completion-promptwake)** — 提示词预测与Tab补全 · PromptWake
- **[Lab Reports & Word Templates · LabReport](https://github.com/gifts1912/labreport)** — 实验报告整理与Word模板回填 · LabReport
- **[Equation Numbers & References · FormulaCheck](https://github.com/gifts1912/formulacheck)** — 公式编号与交叉引用检查 · FormulaCheck
- **[Thesis Consistency & Abstracts · ThesisSync](https://github.com/gifts1912/thesissync)** — 论文一致性检查与中英文摘要核对 · ThesisSync
- **[Mermaid to PPT & SVG · FigureBridge](https://github.com/gifts1912/figurebridge)** — Mermaid转PPT与流程图 · FigureBridge
- **[Project Defense & Code Map · ProjectDefense](https://github.com/gifts1912/projectdefense)** — 毕业设计答辩与源码核对 · ProjectDefense
- **[Reviewer Replies & Revisions · TutorReply](https://github.com/gifts1912/tutorreply)** — 盲审意见回复与论文修改说明 · TutorReply
- **[Research Code Packaging · ReproPack](https://github.com/gifts1912/repropack)** — 数学建模提交与科研代码打包 · ReproPack

</details>
<!-- related-plugins:end -->
