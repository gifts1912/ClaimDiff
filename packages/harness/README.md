# Git Diff Review & Split Commit · ClaimDiff (for DeepSeek Harness)

**Code review purpose-built for AI coding agents — right inside the DeepSeek Harness sidebar.**

AI agents routinely modify dozens of files and hundreds of lines in a single turn — far too much for traditional file-by-file Git diff tools. Click **`ClaimDiff`** on the document preview toolbar to aggregate scattered code changes around every feature and optimization point your agent produced, multiplying code review speed:

![ClaimDiff Demo](https://www.zhiyuanv.com/gifs/demo-claimdiff-en.gif)

- **Click each claimed feature** to see the exact `git diff` hunks behind it.
- **Catch unimplemented claims**: Highlights features in `.claimdiff/summary.md` that have no matching code changes.
- **Catch silent edits**: Flags diff hunks that no feature mentions, as well as hunks in listed files that contain none of the declared function/class/key names.
- **Finish the review**: see only what changed after a rework, send notes back to the agent, and revert or commit one feature at a time (uncommitted changes only; ClaimDiff does not check that the code still builds).
- **100% Local Privacy**: Source code, git diffs, and summaries stay strictly on your machine. (A match only shows the related code was changed, not that it is bug-free.)

## Quick Install & Usage

```bash
dsh plugin --profile web add dsh-claimdiff
```

1. Open a new tab in the right sidebar and pick the **ClaimDiff** card on its guide page to open the change guide for the session's repository — or, while previewing any document, click **`ClaimDiff`** in the top-right preview toolbar.
2. Pro is a subscription ($19.9 / year by card, or ¥3.9 / month through WeChat Pay in mainland China) with a **7-day free trial** for new subscribers: sign in and subscribe, nothing is charged for 7 days, cancel any time. One account covers all supported IDEs & AI clients. Without Pro the built-in interactive demo guide is free.
3. Official Website: https://www.zhiyuanv.com/claimdiff.html
