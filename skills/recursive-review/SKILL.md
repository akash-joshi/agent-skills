---
name: recursive-review
description: Run a Codex review loop on a branch or PR, fixing the real findings each round and stopping once a round turns up only nits. Use when asked to "review recursively", "keep reviewing until clean", "run /codex:review and fix what comes up", or to self-review a PR in rounds. Covers how to run each round, how to tell a real finding from a nit, how to fix quickly (scoped tests, one commit per round), when to stop, and how to back out rounds that turn out to be nits.
---

A review loop earns its keep while each round finds real defects. It stops paying once the reviewer starts hardening code against inputs nothing can produce. This skill runs the loop and applies that stop rule.

## Prerequisites

- The [Codex plugin for Claude Code](https://github.com/openai/codex-plugin-cc), which installs `/codex:review`, `/codex:adversarial-review` and the `codex-companion.mjs` runtime they share.
- A logged-in Codex CLI (`/codex:setup` checks this).

## Before the first round

- Sync the checkout Codex will read. Codex reviews local git state, so the local branch must match the remote: `git fetch`, then confirm `git diff origin/<branch> --stat` is empty before any `git reset --hard origin/<branch>`.
- Check for orphaned jobs from earlier runs: `node "$CLAUDE_PLUGIN_ROOT/scripts/codex-companion.mjs" status`. Cancel only your own stale jobs, with `cancel <job-id>`.
- If your tests or commits must run in a remote dev environment (a dev container, a cloud workspace), commit, push and test there. Codex still runs locally against a synced checkout of the same branch.

## Running a round

```bash
export CLAUDE_PLUGIN_ROOT="$HOME/.claude/plugins/cache/openai-codex/codex/<version>"
node "$CLAUDE_PLUGIN_ROOT/scripts/codex-companion.mjs" review --wait --base main --scope branch > /tmp/codex-rN.out 2>&1
sed -n '/# Codex Review/,$p' /tmp/codex-rN.out
```

- The model and reasoning effort come from `~/.codex/config.toml`. `review` accepts `--model` for a one-off override but has no `--effort` flag.
- Write the output to a file. Piping through `tail` hides all progress until the run ends, so a live run looks dead.
- A round can outlast one 10-minute Bash call. If it moves to the background, wait on its PID in the foreground (`while kill -0 "$PID"; do sleep 10; done`) instead of ending the turn.
- Don't end the turn between rounds with a summary that reads as final. Give a one-line update and start the next round.

## Triage every finding

Check each finding against the code before acting. Read the file, the tool schema or the fixture it cites. Codex can be wrong, or can be looking at code already slated for removal.

A finding is real when it is one of these:

- a false pass or false fail in a gating check or test, reachable with an input the code accepts today
- a correctness bug in shipped code
- wrong or misleading text that ships to users or to a model (instructions, prompts, tool descriptions, user-facing docs)
- a breach of an item in `references/reviewer-checks.md`, which lists what human reviewers have asked for on past PRs. Plain `review` cannot take this list, so check the diff against it yourself after the last round. When a human reviewer asks for something new that applies beyond one PR, add it to that file.

A finding is a nit when it is one of these:

- about an input the code or fixture cannot produce today, such as number formats beyond the fixture's values
- only affecting a non-gating or informational check
- a wording or comment-only change
- a repeat of a finding already declined, with no new evidence
- aimed at code already planned for removal

Fix real findings. Decline nits with a one-line reason in your update to the user. Don't fix nits just to quiet the reviewer: the next round will find a smaller one.

## Fixing a round, fast

- Test first: write the failing test, watch it fail, then fix.
- Run only the test files the change touches. Don't run the whole suite, and don't run the same tests in two environments.
- Format the changed files with the repo formatter before committing, so the pre-push hook doesn't fail on formatting.
- Make one commit per round, on top of the branch. Say what was wrong and why the fix is right. Never amend a pushed commit, and never push with `--no-verify`. If a local hook fails for environment reasons, you are in the wrong environment.
- Stage and commit only your own files by path, since another session may be working on the same branch.
- After pushing, sync the local checkout before the next round.

## When to stop

Stop when a round returns no findings, or when every finding in it is a nit. If the loop passes about ten rounds without reaching that point, stop anyway and report: it is probably chasing contrived cases.

If earlier rounds turn out in hindsight to have fixed only nits, back them out with a single `git revert --no-commit <newest> … <oldest>` commit. Confirm the tree matches the last worthwhile commit with `git diff --cached <commit> --stat`. Don't reset and force-push, because other sessions may share the branch.

## After the loop

- Report a table of rounds: the commit, what it fixed, and whether it was real or a nit. List the nits you declined, with reasons.
- If the loop changed behaviour, rewrite the PR description to match the final branch, using the `pr-description` skill.
- Watch CI on the final push until it is green.
- Never post review replies or PR comments yourself. Draft them for the user to post.
