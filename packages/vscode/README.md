# AI代码审查与Git拆分提交 · ClaimDiff (Git Diff Review & Split Commit)

**[English Guide ↓](#english-guide) · [🌐 官方网站与文档](https://www.zhiyuanv.com/claimdiff.html) · [📦 GitHub Releases](https://github.com/zhiyuanvision-lang/ClaimDiff/releases)**

**AI Agent 一次改几十个文件、上千行代码，传统按文件平铺的 Git Review 工具早已扛不住。**  
**ClaimDiff** 专为 AI Agent 编程（Cursor / Claude Code / Copilot / DeepSeek / Antigravity）量身打造：围绕 Agent 输出的**每一个优化点与功能项，自动聚合散落在多文件中的全部代码修改**，把杂乱庞大的 `git diff` 变成一份**按意图组织的可点击改动导读**，成倍提升 Code Review 效率；同时自动亮灯预警**「说了没改」的虚报与「改了没说」的暗改**。

![ClaimDiff 按优化点聚合代码改动演示](https://www.zhiyuanv.com/gifs/demo-claimdiff-zh.gif)

---

## ⚡ 为什么用 ClaimDiff 审 AI 代码？

| 痛点场景 | **ClaimDiff（改动核对导读）** | 肉眼硬翻原始 `git diff` | 只看 AI 总结汇报 |
| :--- | :--- | :--- | :--- |
| **跨文件找逻辑** | **点击功能点，自动聚合展示对应的全部改动块，一键跳到源码行** | 按文件名字母序零碎排列，来回跳转极累 | 看不到真实代码改动 |
| **防 AI 漏改虚报** | **声明的功能点找不到对应代码改动时立即预警** | 需人工逐条核实 | 完全无法察觉 |
| **防 AI 顺手暗改** | **未被任何功能点认领的野生改动块、未声明函数改动全部标出** | 极易淹没在大段改动中漏看 | AI 不提就彻底隐身 |
| **代码隐私安全** | **源码、Diff 与总结 100% 纯本机处理，绝不上传服务器** | 纯本机 | 云端审查工具需上传代码 |

> **边界说明**：核对对上了只说明相关文件与符号确实被改过，不代表逻辑一定正确——ClaimDiff 帮你省去跨文件找改动的机械体力活，把注意力留给核心逻辑把关。

## ✅ 审完就能处理完

- **只看新变化**：agent 返工后，只看你上次看过之后新增或改过的代码。
- **批注退回**：在功能点、改动块或某一行上写意见，生成返工指令交给 agent。
- **按功能点撤销**：确认后改回原样，撤销前自动备份，可恢复最近一次。
- **按功能点提交**：一次大改动拆成几个提交，钩子和签名照常，只提交不推送。

撤销和提交只针对未提交的改动；ClaimDiff 不检查之后代码能否编译和运行。

## 🚀 30 秒快速使用

1. **配合 AI 自动导读（推荐）**：在项目根目录运行一次：
   ```bash
   npx -y claimdiff-mcp@latest install --cursor
   ```
   （Claude Code 用户将 `--cursor` 换为 `--claude`。）安装后 Agent 改完代码会自动把结构化总结写入 `.claimdiff/summary.md`（自动加入 `.git/info/exclude` 不污染 Git），完成核对并自动弹出导读面板。
2. **随时手动打开**：点击编辑器左侧 **Git 源代码管理栏顶部的核对图标（`打开改动导读`）**，或按 `Cmd+Shift+P` / `Ctrl+Shift+P` 执行 **`ClaimDiff: 打开改动导读`**。

## 🎁 价格与免费试用

- **ClaimDiff Pro 订阅**：中国大陆微信支付连续包月 ¥3.9 / 月，其他地区银行卡连续包年 $19.9 / 年；自动续费，可随时取消，取消后可用到已付费的周期结束。同一账号可在 VS Code、Cursor、Claude Code、Antigravity、DeepSeek Harness 多端通用，7 天无理由全额退款：每笔扣费（含试用结束后的首笔和每次续费）后 7 天内可申请该笔全额退款。
- **新用户免费试用 7 天**：首次订阅时登录并在微信签约自动续费（或填写银行卡），当天不扣费，7 天后才收取第一笔费用；试用期内取消不产生任何费用。
- 未开通 Pro 时可以免费体验内置的交互示例导读（命令面板里的 `ClaimDiff: 体验交互式改动导读示例`）；核对自己的改动需要 Pro。源码与改动 100% 留在本机。
- 此前已买断的用户权益不变，永久有效。详见 [官方网站](https://www.zhiyuanv.com/software.html#claimdiff)。

---

<a id="english-guide"></a>

## English Guide — Git Diff Review & Split Commit · ClaimDiff

**AI coding agents edit too much code for traditional Git review tools. ClaimDiff is purpose-built for agentic coding.**

When Cursor, Claude Code, Copilot, or DeepSeek modifies dozens of files and hundreds of lines in a single turn, flat alphabetical `git diff` dumps break down. **ClaimDiff** aggregates scattered code changes around every feature and optimization point your agent produced, turning an overwhelming diff into a **clickable, intent-grouped change guide** that multiplies code review speed:

![ClaimDiff Interactive Feature-to-Diff Aggregation Demo](https://www.zhiyuanv.com/gifs/demo-claimdiff-en.gif)
- **Click any claimed feature** to inspect the exact diff hunks behind it, and click any hunk to jump straight to the file and line.
- **Catch unimplemented claims**: Get warned when the summary claims a feature or file path that has no matching change in `git diff`.
- **Catch silent edits**: Get warned when `git diff` contains leftover hunks that no feature mentions, or edits in a listed file that touch none of the declared function/class names.
- **100% Local Privacy**: Your source code, diffs, file paths, and summaries never leave your computer. (A match means the related code was changed, not that the logic is bug-free.)
- **See only what is new** after the agent reworks its changes.
- **Send it back**: write notes on a feature, hunk or line and turn them into a rework instruction.
- **Revert by feature** after confirming; files are backed up first and the latest revert can be restored.
- **Commit by feature**: split one large change into separate commits with your usual hooks and signing. Nothing is pushed.

Revert and commit work on uncommitted changes only. ClaimDiff does not check that the code still builds afterwards.

### Quick Start
1. **Auto-wire your project for Cursor or Claude Code**:
   ```bash
   npx -y claimdiff-mcp@latest install --cursor
   npx -y claimdiff-mcp@latest install --claude
   ```
   When the agent finishes coding, it writes `.claimdiff/summary.md`, checks it against `git diff`, and opens the guide automatically.
2. **Manual Open**: Click the **ClaimDiff checklist icon** in the Source Control (`Git`) title bar, or run **`ClaimDiff: Open Change Guide`** from the Command Palette.

### Trial & Pricing
**ClaimDiff Pro** is a subscription: $19.9 / year by card (¥3.9 / month through WeChat Pay in mainland China), one account for all supported editors and AI clients. New subscribers get a **7-day free trial**: sign in and enter a card (or sign the WeChat auto-renewal contract), nothing is charged for 7 days, and cancelling during the trial costs nothing. Cancel any time; access lasts to the end of the paid period, and there is a 7-day money-back guarantee: any charge (the first one after the trial and every renewal) is refunded in full if you ask within 7 days of that charge. Without Pro the built-in interactive demo (`ClaimDiff: Try Interactive Change Guide Demo`) is free; checking your own changes needs Pro. Earlier one-time purchases remain valid forever. Details at [zhiyuanv.com/claimdiff.html](https://www.zhiyuanv.com/claimdiff.html).
