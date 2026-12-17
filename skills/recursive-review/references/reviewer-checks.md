# Reviewer checks

Checks that human reviewers have asked for on past PRs. A reviewer must report a breach as a should-fix finding with file:line evidence. A breach is acceptable only when the PR description gives a reason for it.

This file is a starting set. Replace the examples with your own team's review comments as they come up: when a reviewer asks for something that applies beyond one PR, add it here with a one-line example.

## Existing patterns

- A new helper, wrapper, module, fallback or try/catch must not do a job that existing code already does another way. Search for the other callers of the same API. If the change works around a constraint (such as a circular import) instead of fixing its cause, report it. Example: a feature-flag check wrapped in its own module with a blanket catch, when every other caller calls the flag client inline.
- A workaround for a constraint needs evidence that the plain version fails, such as the failing check's output. Without it, report the workaround. Example: a workaround for an import loop that the circular-import check never flagged.
- Import through a folder's barrel file when it has one. A deep import that bypasses the barrel needs a reason in the PR description.

## Logging

- Log one event per unit of work, such as one event per HTTP request, written after the handler returns, with all of the request's fields on it. Do not split one request into received, completed and summary events that someone must join later. Add a second event only when the first one is the signal and the later one can be lost.

## Scope

- Do not add support for a protocol feature that the current spec removed, or that no client is known to use, unless production data shows a client uses it. Put that data in the PR description. Example: handling JSON-RPC batches in an MCP server, which the MCP spec removed in 2025-06-18.

## Documentation

- A README tells a reader how to use, run and operate the code: which events exist, which fields they carry and where to look. Keep implementation details, such as parse limits, batch handling or hashing rules, in the code and its tests, not in the README.
