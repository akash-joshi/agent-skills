---
name: recursive-claude-review
description: Run repeated Claude Opus branch reviews through OpenCode, fix substantive findings, and rerun until only nits or no actionable issues remain. Use whenever the user asks to recursively review a branch, iteratively run /review-branch, or keep reviewing and fixing until the review is clean, especially with a requested OpenCode model.
---

# Recursive Branch Review

Use this workflow when the user wants a branch reviewed, findings fixed, and the review repeated until substantive issues are exhausted.

## Workflow

1. Resolve the exact repository, worktree, branch, and comparison base. Review the user-designated worktree; do not silently substitute another checkout. Check for existing uncommitted work and preserve it.
2. Check that the OpenCode service is reachable using the `opencode-sessions` skill. Create or reuse a clearly named session rooted at the target worktree.
3. Start the run with the requested model and reasoning variant. For Opus 5.5 high, use the locally configured OpenCode model ID for Claude Opus 5.5 and the `high` variant. Verify the session transcript reports the requested provider, model, and variant before continuing. If verification fails, stop that run and recreate it correctly.
4. Ask the OpenCode session to run its branch review command (for example `/review-branch` or `/review`) against the full branch diff. Let it complete the prescribed review passes and return concrete findings with file and line locations, impact, and evidence.
5. Classify findings by whether they identify a real bug, regression, security issue, data-integrity issue, performance risk, or meaningful design problem. Treat style preferences and low-impact nits separately. Fix substantive findings in the target worktree, add or adjust focused tests where useful, and preserve unrelated changes. Do not commit, push, merge, or publish unless the user asks.
6. After each substantive fix, run the relevant focused checks and run the same review command again on the updated diff. Continue while a pass produces substantive findings.
7. Stop when a completed pass reports no substantive findings, including when it reports only nits. Do not keep looping on the same nit. If a substantive finding cannot be fixed or verified, explain the blocker and leave it open rather than claiming the branch is clean.
8. Report the worktree and branch reviewed, verified model and variant, each substantive issue fixed, focused checks run, final review outcome, and any remaining nits or blockers.

## Boundaries

- Keep all code edits in the selected worktree.
- Use the repository's review and testing instructions.
- Do not broaden the task to unrelated cleanup.
- Do not claim review completion unless the final recursive pass completed with no substantive findings.
