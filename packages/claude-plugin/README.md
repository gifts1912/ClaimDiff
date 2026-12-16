# Git Diff Review & Split Commit · ClaimDiff

Git diff review & split commit purpose-built for AI coding agents. Traditional file-by-file `git diff` tools break down when Claude edits a dozen files and hundreds of lines in a single turn.

When Claude finishes editing code, **ClaimDiff** organizes scattered multi-file edits into a structured feature-by-feature review guide in `.claimdiff/summary.md`, mapping each change to its exact relative file paths and modified functions, classes, or routes — and cross-checking every claimed feature against the real `git diff` so unimplemented claims and unexplained edits are caught immediately.

## Key Capabilities

- **Feature-First Change Guides**: Groups multi-file edits around user-recognizable features rather than alphabetical file diffs.
- **Four-Way Diff Cross-Verification**: Verifies `.claimdiff/summary.md` against `git diff` for unbacked claims (`claimedButNoCode`), stale paths (`claimedPathsNotInDiff`), unnamed symbol edits (`inListedFileButNotNamed`), and silent edits (`unclassified`).
- **Plain Markdown & Git Native**: Stores guides in standard `.claimdiff/summary.md` right inside your repository.

## Privacy & Local Processing

100% local, zero-telemetry skill package: this Claude Directory skill ships only declarative Markdown instructions, executes no background code, makes zero external network calls, and sends no usage data off-platform. Your source code, `git diff`, file paths, and `.claimdiff/summary.md` stay strictly on your computer and are never uploaded to any server.

- **Product Guide & Documentation**: https://zhiyuanv.com/claimdiff.html
- **Source & Releases**: https://github.com/gifts1912/ClaimDiff
- **Privacy Policy**: https://zhiyuanv.com/software.html#claimdiff-privacy
- **Support**: mailto:contact@zhiyuanv.com
