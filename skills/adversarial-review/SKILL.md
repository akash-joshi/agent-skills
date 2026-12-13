---
name: adversarial-review
description: Run independent Claude and Codex adversarial reviews simultaneously, fix substantive findings, validate, and repeat until only nits or no actionable findings remain. Use for adversarial fix-and-review requests, dual-model recursive reviews, or requests to keep fixing and reviewing a PR or stack until clean.
---

# Adversarial review and fix loop

The outcome is a validated change with no substantive findings left after completed independent Claude and Codex passes. Review comments are an intermediate step. Invoking this workflow authorises the local fixes and validation needed to reach that outcome; do not ask for confirmation between rounds. Honour an explicit read-only constraint, and preserve the session's separate boundaries for commits, pushes, PR edits, comments, merges and deployment.

## Finding eligibility

Present a finding only after checking all three against the pinned source and agreed scope:

- **Requirement.** Identify the promised behaviour and its source in the ticket, accepted decisions, supported contract or existing caller behaviour. Respect accepted staging and non-goals. Do not invent a stronger requirement to turn an accepted trade-off or wording preference into a bug.
- **Reachability.** Trace a supported input, caller or deployment state through the changed code to a concrete failure and user, service or operational consequence. Source inspection can prove the path; a production incident or executed test is not required. Establish any external-state assumptions. A scenario requiring hypothetical infrastructure drift, an unsupported configuration or a future change is insufficient unless handling that state is an explicit requirement.
- **PR causality.** Explain what the PR introduces, worsens or newly exposes. Existing behaviour alone is insufficient. A new consumer of existing behaviour qualifies only when it demonstrably violates the agreed requirement.

Apply this gate to every delegated suggestion before showing it to the user. Reviewer agreement and confidence scores do not replace verification. Discard candidates that fail the gate. Do not relabel them as findings, nits, test requests or leading questions. Report material unavailable evidence as a validation limit. Discuss optional improvements or open design choices only when requested, clearly outside findings. If no candidate passes, say there are no concrete actionable findings.

## Read-only requirements review

Use this mode when the user explicitly requests a one-round, read-only requirements review. It overrides the normal fix-and-repeat outcome and stop condition.

Pin the PR head and comparison base; read the complete diff, ticket, acceptance criteria, PR description, relevant design and rollout decisions, and existing review threads. Use the project's reviewer environment and snapshot rules below. Launch independent Claude and Codex reviewers in parallel on the same immutable snapshot and requirements before waiting for either. Do not seed either with the coordinator's findings or preferred conclusion.

Ask each reviewer to trace each requirement and acceptance criterion to the PR's behaviour and evidence, classifying it as achieved, missing, explicitly deferred, or unverified. Also check the intended user or operator outcome beyond the ticket's literal wording and surface relevant architectural or source-of-truth choices when supported by programme context. Distinguish current gaps, accepted staging, future limitations and open decisions; do not manufacture requirements or describe hypothetical future data as an existing defect. Require exact source links, pinned code locations, concrete consequences and evidence limitations. Separate source inspection and author or CI claims from independently verified runtime evidence.

Both reviewers operate read-only: no source edits, installations, tests, commits, pushes, PR changes, comments, messages, deployment or credential reads. Complete one round; do not fix, run tests, repeat, or seek a clean-loop stop condition in this mode. The coordinator verifies findings against the source and requirements before presenting them.

If Claude is unavailable or automatic approval rejects disclosure, proceed with the available Codex review. Do not retry a rejected disclosure through another command, subagent, chat, provider or prompt. When permitted, a fresh independent Codex requirements reviewer can provide an additional fallback, but it is not Claude and does not complete the Claude-and-Codex pair. Report the actual reviewers, unavailable sources and the rejection's stated reason. The user's earlier authorisation need not be requested again merely because this skill calls for Claude; comply with any actual approval requirement and higher-priority instructions. If the source changes during review, discard mixed-snapshot conclusions and review the newly pinned snapshot before counting it.

## Establish the scope

Read a supplied handoff first. Resolve the live PR heads, comparison bases, ticket/specification, accepted decisions and pending work. Preserve unrelated changes.

Record each stacked PR's own base and head. Review producer/consumer contracts across the stack without charging deliberately separate work against the wrong PR. Use the actual merge-base for committed changes: a two-dot comparison against an advancing main branch can include unrelated work.

Review the complete intended result, including pending edits and new untracked source. `base...HEAD` alone omits uncommitted work. Use `git diff <merge-base> -- <scoped paths>` plus explicit reads of relevant untracked files. Compare each later PR to its immediate parent.

Follow the project's execution environment and isolation rules. Never read or copy `.env` files or credentials. Share source and requirements with a reviewer only where the user and project permit it.

## Run each review round in parallel

Freeze the source. Record refs and a patch or file-hash manifest including untracked source. Give both reviewers the same snapshot and requirements.

**Launch Claude and Codex before waiting for either.** Do not complete one review and then start the other. Use independent reviewer sessions; neither reviewer authors fixes. Keep first assessments independent rather than seeding one with the other's conclusions or the author's expected verdict.

Use `/review-branch` and its applicable language, test and Terraform specialists when available. Give specialists the explicit bases, pending/untracked scope and read-only boundary; their default `main...HEAD` must not silently narrow the review. The coordinating reviewer must verify findings and cover relevant callers, dependencies and cross-PR wiring.

For Claude, use an independent session or an authenticated review runtime. Honour an explicit model choice and verify which model actually ran.

For Codex, use a fresh independent Codex reviewer agent or an authenticated Codex review runtime. Verify what actually ran. An authentication failure or an empty transcript is not a completed review. If one route fails, use an available independent route within the same source/environment constraints. Do not transfer credentials or change permissions. If no compliant route works, report the blocker and do not claim the dual-review stop condition.

Give each reviewer:

- The worktree, refs, comparison commands, pending edits and untracked files.
- Linked requirements and accepted design or rollout decisions.
- The complete review scope, stacked producer/consumer contracts and exact installed dependency versions.
- Read-only operation: no edits, installs, tests, commits, pushes, publication, deployment or credential reads. The coordinator owns runtime checks.
- A request for reachable bugs, regressions, privacy/security failures, misleading observability, performance risks and meaningful test gaps, with file/line evidence and impact. Require an explicit substantive / only nits / no actionable findings verdict.

Keep source unchanged until both reports return. If code changes while a reviewer reads it, treat that as a mixed snapshot and obtain a final recheck of the frozen result before counting the pass as clean.

## Triage, fix, validate, repeat

Judge every finding against source and accepted requirements. Reviewer severity labels are proposals. Verify the concrete input/control path, dependency behaviour and operational impact before fixing it.

Fix substantive correctness, security, data-integrity, performance and observability defects. Do not promote an optional diagnostic, speculative future dependency change or preferred abstraction into a requirement. Record declined nits with a short rationale; revisit them only when new evidence changes the judgement.

For every substantive bug:

1. Write the smallest meaningful regression test and run it in the required environment to confirm the expected failure.
2. Implement the smallest reasonable fix, preserving unrelated work and the stack split.
3. Run focused checks appropriate to the change, including required formatting and type or infrastructure validation. Follow project testing rules; avoid unrelated suite runs.

After all accepted substantive findings from the round are fixed and validated, freeze the updated complete source and launch the next Claude and Codex passes simultaneously. Do not launch a separate paired review after every individual finding.

Use exact dependency error shapes when classifying SDK failures. Generic `Error` fixtures can hide the distinction between bad credentials, missing permission and an unavailable dependency. For logging/privacy changes, check what is actually serialised: child bindings and message strings as well as structured payloads. Preserve correlation when bounding client-controlled metadata.

Do not end after fixing a finding, after one model approves, or while the other review runs. Continue autonomously. If a reviewer finds a substantive defect in a fix, reproduce and fix it, then repeat both passes. Session authorisation persists between rounds.

## Stop and report

Stop when both completed reviews of the same final source have no substantive findings left after evidence-based triage. Only nits is a successful stopping point; do not keep editing to quiet style preferences. If a real defect or required check remains blocked, report it as unresolved instead of claiming completion.

Report worktrees/refs, fixes, checks actually run, both models' final verdicts and remaining nits or validation limits. Distinguish coordinator runtime evidence from static review and historical CI. Preserve a reviewable patch or diff including new files when work remains uncommitted. Carry through the user's publication boundary and project-required tracking updates.
