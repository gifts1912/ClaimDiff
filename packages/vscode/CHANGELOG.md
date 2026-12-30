# Changelog

## 0.2.30 — 2026-12-30

改进推荐反馈统计，区分卡片展示位置与实际可见时长，并遵循推荐偏好设置。

Improve recommendation feedback measurement, including which suggestions were visible and for how long. Respect the selected recommendation preference.

## 0.2.29 — 2026-12-30

按当前工作场景推荐相关工具，支持服务端更新推荐内容。菜单卡片实际可见后才记录曝光，独立于任务提示的展示频率。

Improve related tool suggestions with workflow context and remotely managed recommendations. Keep menu impressions separate from task prompts.

## 0.2.28 - 2026-12-30

- Record completed CLI reviews and exports separately from previews and empty results.

## 0.2.25 (2026-12-29)

- Show when all current changes have been reviewed and there are no new differences.

## 0.2.24 (2026-12-29)

- Retry a temporarily occupied tool name once during a DeepSeek Harness reload and cancel pending registration when the workspace closes.

## 0.2.23 (2026-12-28)

- Fixed WeChat Pay QR codes getting cut off in short sidebars. A checkout view is counted only after the code loads and is visible.

## 0.2.22 (2026-12-28)

- Keep unaffected review tools available when DeepSeek Harness rejects one tool. Clean up registrations when a workspace closes.

## 0.2.21 (2026-12-26)

- Billing & Account UI: Remove legacy 7-day refund copy and in-plugin refund button across web panels, paywall banners, and skill guides.

## 0.2.20 (2026-12-25)

- DeepSeek Harness desktop app: syncing a purchase made on the website now opens the browser with one click, instead of showing a link to click again.

## 0.2.19 (2026-12-25)

- DeepSeek Harness: the "+" page in the right sidebar now has a card for this plugin that says what it does; a click opens the plugin.
- DeepSeek Harness: when a session moves into a Git worktree, the plugin follows it there.
- DeepSeek Harness: introductions from several Yunfan plugins now share one card that leaves by itself and shows in at most two starts, instead of a strip per plugin.
- Pro purchases made on the website can be synced into the plugin with one click, and members are counted correctly.

## 0.2.18 (2026-12-23)

- In DeepSeek Harness the AI can now use ClaimDiff by itself: its tools are available in the conversation, with a skill that tells the AI when to call them. Before, ClaimDiff was only a panel there.

## 0.2.17 (2026-12-23)

- Recommendations of our other tools look the same everywhere: one card with an icon, a title and a line of text. A click anywhere on the card opens the product's page.
- If signing in cannot be finished after the code was accepted, the message now says to ask for a new code instead of blaming the mail service.
- NoteHandoff is described as a notes app for everyone, not only developers.

## 0.2.16 (2026-12-22)

- The Pro window is shorter: it no longer links to the page of the plugin you already have.
- New users see one recommendation of NoteHandoff, our free AI notes app, the first time they open the panel. It appears once per computer, and "don't recommend this" turns it off.
- Recommendations of NoteHandoff share one card design.

## 0.2.15 (2026-12-22)

- Signing in to Pro now works where the home folder cannot be written, such as inside a sandboxed agent. The sign-in is kept in a temporary folder or in memory instead, and the panel says that you may need to sign in again later.

## 0.2.14 (2026-12-22)

- Fixed: the link that switches the payment window between WeChat Pay and a bank card did nothing.
- Easier to read: stronger contrast for the example strip and the payment status, and the price note always matches the amount charged.

## 0.2.13 (2026-12-22)

- 3 reviews of your own changes are free; after that Pro is needed. The built-in example stays free.
- The upgrade window says what is free and what the step needs.
- The payment window can switch between WeChat Pay and a bank card.

## 0.2.12 (2026-12-21)

- VS Code: the card payment page opens beside the panel instead of over it, so paying no longer hides the panel (with two or more editor groups open it takes a tab as before).
- Narrow panels: the refund confirmation and error messages are no longer cut off.


## 0.2.11

- Buying by card (outside mainland China): the card form starts loading as soon as the Pro window or the account panel appears, comes back into the panel by itself when it was slow to load, and is drawn dark in a dark panel.
- VS Code: the card payment page opens in the editor's own browser tab (VS Code 1.109 or later) instead of sending you to the system browser.
- An account that already has Pro is no longer handed an unpaid order.


## 0.2.10 (2026-12-18)

- Fixed: in a narrow panel the account panel was cut off on the left.
- Suggestions of other Yunfan tools now come from the server and only appear at a pause: right after you finish something, or once a result has been on screen for a while. Never while you are typing or a dialog is open. The card is smaller, uses the host's light or dark colours, and its menu has "Don't recommend this product".
- The account panel lists "More tools", and stays inside the window in narrow panels.
- DeepSeek Harness: the plugin now updates itself when a new version is out; elsewhere a small note says a newer version is available.
- DeepSeek Harness: welcome hints from several Yunfan plugins share one corner, one at a time, instead of covering each other and the panel.
- Paying by card: the card form opens inside the panel, and the buy button is always in view.

## 0.2.9 (2026-12-17)

- Fixed: the ClaimDiff panel did not open in newer DeepSeek Harness versions (0.3.0 and its previews).

## 0.2.8 (2026-12-17)

- Update public repository and issue tracker links to `https://github.com/gifts1912`.

- Free for your first 5 reviews, without sign-in. Everything done on the same repository's changes, or on the same two commits, within two hours is one use; the built-in demo never counts.
- Buying shows the WeChat Pay code at once, also inside Claude, Antigravity and the editor's own panel. Pro unlocks on payment; linking an email comes afterwards.

## 0.2.7 (2026-12-15)

- Domestic edition detection now selects Domestic (¥3.9 / month, WeChat Pay) whenever Chinese appears anywhere in the OS preferred language list (macOS `AppleLanguages`, Windows `User Profile\Languages` / `LocaleName`, Linux `LANGUAGE`), even when not the primary language, with `navigator.languages` fallback in client scripts.
- Replaced the paywall and account panel bundle link with NoteRecall cross-promotion (`https://www.zhiyuanv.com/noterecall.html`).

## 0.2.6 (2026-12-14)

- Migrate Official MCP Registry namespace to `com.zhiyuanv/claimdiff` and mirror public repo on GitLab.

## 0.2.5 (2026-12-14)
- ClaimDiff Pro is now a subscription: ¥3.9 / month through WeChat Pay in mainland China, $19.9 / year by card elsewhere. New subscribers get a 7-day free trial after signing in and subscribing; nothing is charged during it, and you can cancel any time.
- The 7-day trial without an account is gone: without Pro the interactive demo stays free, and checking your own changes needs Pro.
- Earlier one-time purchases remain valid forever.

## 0.2.4 (2026-12-12)

- Review output follows the working tree from the December real-use test.

## 0.2.3 (2026-12-11)

- New store title "Git Diff Review & Split Commit · ClaimDiff", with a description and search keywords picked by what people type in each store.
- Refreshed demo GIFs and social preview.

## 0.2.2

- Store listings now share one source (`listing.json`): the title "Git Diff & AI Code Review · ClaimDiff", core capabilities, and the same search keywords on every host.
- Entry points are easier to find in DeepSeek Harness, Antigravity and Cursor.

## 0.2.1

- New store title and description: "Git Diff & AI Code Review · ClaimDiff", with search keywords and GitHub topics to match.
- Refreshed demo GIFs and social preview.

## 0.2.0

- See only what was added or edited since you last looked.
- Write notes on a feature, hunk or line and turn them into a rework instruction (`claimdiff_feedback`).
- Revert a feature, group or hunk after confirmation, with a backup and restore.
- Commit reviewed changes one feature at a time.
- The free trial is now 7 days, with the full feature set.
- Fixed the item actions being hidden on narrow panels.

## 0.1.11

- Added a zero-repo interactive Change Guide demo (`claimdiff open --demo`, `ClaimDiff: Try Interactive Change Guide Demo`, empty-workspace / non-git panel 1-click demo, and DeepSeek Harness first-run welcome pill) showcasing multi-file feature grouping, unbacked claim warnings, and silent edit detection.
- Added personalized trial-expiry Value Recap (`opens` & `edits`) in the upgrade dialog, account panel, VS Code status bar, and DeepSeek Harness returning-user bar, plus automated WorkBuddy skill bundle packaging.

## 0.1.10

- Scoped `packages/claude-plugin/` to a pure declarative Markdown workflow skill linking to `zhiyuanv.com/claimdiff.html` without undeclared local MCP server commands (`DP_TAG_BOUNCE` compliance).

## 0.1.9

- Aligned Claude plugin `displayName` to `AI Code Review & Git Diff · ClaimDiff` for directory search discovery, and scoped `packages/claude-plugin/LICENSE.md` to the pure-Markdown Claude Skill package (zero telemetry and zero external network calls).

## 0.1.8

- Added interactive 3-step VS Code walkthrough, gentle 5-star review / GitHub Star invitation, and `ClaimDiff: Rate 5 Stars` command.
- Added real-UI bilingual animated demo GIFs across GitHub, npm, Open VSX, VS Code Marketplace, and DeepSeek Harness listings, plus `llms-install.md` for one-click Cline MCP setup.
- Added WorkBuddy (`claimdiff-workbuddy`), Qoder plugin (`claimdiff-qoder`), and version-synced Qoder single-skill submission bundle (`claimdiff-qoder-skill`).

## 0.1.7

- Refined marketplace descriptions and agentic code-review keywords for massive multi-file diffs.

## 0.1.6

- Unified Chinese and English marketplace display title to `AI Code Review & Git Diff · ClaimDiff` and optimized search keyword ordering across stores.

## 0.1.5

- Added a custom editor for `.claimdiff/summary.md` in VS Code, Cursor, and Antigravity IDE, with an editor title action to open the change guide directly in the editor pane.
- Improved Antigravity IDE and sidecar integration: `claimdiff_open` opens the native editor pane when available, resolves the active repository automatically when no path is passed, and supports sandboxed sidecar query parameters.
- Refreshed the change guide UI with summary stat badges, collapsible file diff cards, and direct open-in-editor links.

## 0.1.4

- Signed-in Pro accounts stay signed in: a session now lasts 30 days from its last use, and a brief sign-out from the server no longer drops Pro while you are offline.
- If a WeChat QR code expires, "Refresh" now restarts the purchase instead of doing nothing.
- After the trial, `claimdiff check` and `claimdiff export` in the terminal show the paywall like every other surface.
- Release hardening: the MCP Registry workflow pins and checksums its publisher, and the store token is no longer passed on the command line.

## 0.1.3

- Updated store titles, bilingual documentation, Official MCP Registry manifest (`server.json`), and DeepSeek Harness Chinese detail page (`README.zh.md`).

## 0.1.2

- New icon.

## 0.1.1

- Plugin manifests for Cursor and other agent-plugin directories, and author and logo metadata for Google Antigravity.
- Packaging: the VS Code Marketplace listing now has an icon and a changelog.

## 0.1.0

First release.

- Click a feature in the agent's summary to see the code behind it, grouped by file.
- Warnings when a feature has no code behind it, when code is changed but no feature mentions it, and when a listed file's change contains none of the names given for it.
- Works with VS Code, Cursor, Claude Code, Antigravity and DeepSeek Harness; one account and one purchase for all of them.
- 3-day free trial, then a one-time purchase (¥39.9 / $19.9).
