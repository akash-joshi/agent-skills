# agent-skills

A collection of AI agent skills, custom agents, and workflows for Claude Code. Built for engineers, consultants, and founders who want AI agents that actually do useful work.

By [Akash Joshi](https://thewriting.dev).

## What's in here

### 🎯 [Cold Outreach Skills](skills/cold-outreach/)

7 skills for client acquisition through cold outreach, social selling, and content-led growth. Built for solo consultants and freelancers.

| Skill | Description |
|-------|-------------|
| [keyword-search](skills/cold-outreach/keyword-search/) | Find people actively looking for your service on X/LinkedIn/Telegram |
| [cold-dm](skills/cold-outreach/cold-dm/) | Write outreach messages that get replies |
| [follow-up-sequences](skills/cold-outreach/follow-up-sequences/) | Multi-channel follow-up cadences (most deals close on touch 3-5) |
| [content-selling](skills/cold-outreach/content-selling/) | Inbound content strategy for client leads |
| [profile-optimization](skills/cold-outreach/profile-optimization/) | Convert profile visitors into clients |
| [prospecting-lists](skills/cold-outreach/prospecting-lists/) | ICP-based systematic list building |
| [discovery-calls](skills/cold-outreach/discovery-calls/) | Run calls that close deals |

### 💡 [Startup Idea Skills](skills/startup-ideas/)

6 skills for finding bootstrapped startup ideas with real demand and shipping them, built on Charlie Ward's B.R.O.T.H. framework. For solo founders and indie hackers optimising for ~$10k MRR in 12 months.

| Skill | Description |
|-------|-------------|
| [demand-first-validation](skills/startup-ideas/demand-first-validation/) | Demand-first mindset, the four failure modes, and the competitor reality check |
| [founder-market-fit](skills/startup-ideas/founder-market-fit/) | Generate ideas from your own skills, scars, and network (Begin With Yourself) |
| [trend-research](skills/startup-ideas/trend-research/) | Find demand with Google Trends, Ahrefs, Exploding Topics → a competitor list |
| [idea-scoring](skills/startup-ideas/idea-scoring/) | Score and cull a shortlist down to one committed idea (Order & Cull) |
| [market-entry-strategies](skills/startup-ideas/market-entry-strategies/) | The four ways to enter a proven market: downmarket, upmarket, repurpose, be early |
| [ship-v1](skills/startup-ideas/ship-v1/) | Study competitors, build a simple v1 fast, interview users (Heat & Ship) |

### 🎫 [Ticket Agent](agents/ticket.md)

A custom Claude Code agent that turns a ticket ID into a reviewed draft pull request, one TDD commit at a time.

```
/ticket ABC-123
```

The end-to-end flow:

1. Read the ticket, linked designs and docs, and scout the codebase.
2. Create a worktree, clarify gray areas with [discuss](skills/discuss/), and write a TDD plan.
3. Execute the plan commit by commit, then push.
4. Run [recursive-review](skills/recursive-review/): Codex reviews the branch, real findings get fixed, and the loop stops when a round finds only nits. [recursive-claude-review](skills/recursive-claude-review/) runs the same loop with Claude through OpenCode.
5. Run a requirements pass: Codex (`/codex:adversarial-review`) and a Claude subagent each try to prove the branch does not meet the ticket, in parallel.
6. For UI changes, record a before/after demo with [playwright-cli](skills/playwright-cli/references/before-after-evidence.md): one annotated video and two cropped screenshots, from the base and the branch served side by side.
7. Open a draft PR with a [pr-description](skills/pr-description/) body and watch CI.

Your job is to review the final diff and the evidence.

Full writeup: [Hand Claude a Ticket, Get Back a Merge Request](https://thewriting.dev)

**Prerequisites:** Project tracker MCP server (Jira, Linear, GitHub Issues, etc.), `gh` or `glab` CLI, the [Codex plugin for Claude Code](https://github.com/openai/codex-plugin-cc), `playwright-cli` and `ffmpeg` for UI evidence, Figma MCP server (optional).

### 📐 [Design Doc](skills/design-doc/)

Write a design doc for a proposed change following a structured engineering format. Covers scoping, drafting, iteration, and publishing to Notion.

### 💬 [Discuss](skills/discuss/)

Clarify gray areas in proposed work before planning. Surfaces implementation choices that would change the outcome, walks through them with concrete options, and produces a context file that plan mode or downstream agents can consume.

```
/discuss ABC-123 - should we use WebSockets or SSE for the streaming endpoint?
```

Use before `/ticket` on any non-trivial feature where multiple reasonable implementations exist.

### 🔍 [Adversarial Review](skills/adversarial-review/)

Run independent Claude and Codex reviews in parallel, check findings against the requirements, and fix substantive issues until both reviewers find only nits or no actionable findings. Supports a single read-only requirements pass when requested.

Requires access to both reviewers. Follow your project’s rules for sharing source code with model providers.

### 🔁 [Recursive Review](skills/recursive-review/)

Run `/codex:review` on a branch in rounds. Fix the real findings each round, with a failing test first and one commit per round, and stop once a round turns up only nits. Includes a triage rule for real findings versus nits and a [reviewer-checks](skills/recursive-review/references/reviewer-checks.md) list to grow from your own team's review comments.

Requires the [Codex plugin for Claude Code](https://github.com/openai/codex-plugin-cc).

### 🔁 [Recursive Claude Review](skills/recursive-claude-review/)

The same loop with Claude Opus as the reviewer, run through an OpenCode session. Use it as a second, independent reviewer after the Codex loop.

Requires OpenCode and the [opencode-sessions](skills/opencode-sessions/) skill.

### 📝 [Pull Request Descriptions](skills/pr-description/)

Write pull request and merge request descriptions that lead with the human consequence, explain the conceptual change, and give reviewers trustworthy verification.

### 🐯 [Tiger-Style Coding](skills/tiger-style-coding/)

Apply TigerBeetle's [TIGER_STYLE.md](https://github.com/tigerbeetle/tigerbeetle/blob/main/docs/TIGER_STYLE.md) principles to any language and project. Enforces safety > performance > developer experience: 70-line function cap, runtime assertions, bounded loops and retries, explicit library options, zero-dependency bias.

Load when writing, reviewing, or refactoring code — or when configuring AI coding agents on how to write code for your codebase. Includes a review checklist that catches sprawl, unbounded work, and undocumented dependencies in agent-generated PRs.

### 🧭 [Context Engineering](skills/context-engineering/)

The new rules of context engineering for Claude 5 generation models, based on [Thariq's writeup](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models) after Anthropic cut ~80% of Claude Code's system prompt with no eval loss.

Encodes the seven shifts (rules → judgement, examples → interface design, everything-upfront → progressive disclosure, and four more), an audit checklist for existing system prompts / CLAUDE.md / AGENTS.md / skills, and a meta-rule for how to encode a newly-discovered failure mode without bloating base context.

Load when writing or auditing system prompts, CLAUDE.md, AGENTS.md, or skills; when a prompt or skill feels bloated; or when you're tempted to add "ALWAYS do X" / "NEVER do Y" rules.

### 📚 [LLM Wiki](skills/llm-wiki/)

Build a persistent, compounding knowledge base as interlinked markdown files, based on [Andrej Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). Unlike RAG (which rediscovers knowledge from scratch per query), the wiki compiles knowledge once and keeps it current - cross-references, contradiction flags, and synthesis are already there.

```
"ingest this article into my research wiki"
"what does my wiki say about transformer inference?"
"lint my wiki - find orphans and broken links"
```

Three layers (immutable raw sources, agent-owned wiki pages, a schema that constrains structure), with ingest/query/lint operations. Works as an Obsidian vault out of the box - wikilinks, graph view, Dataview - including headless sync for agents running on servers.

### 🎙️ [Voicenotes](skills/voicenotes-skill/)

Connect AI agents to the [Voicenotes](https://voicenotes.com) API. Semantic search across notes, retrieve full transcripts, filter by tags or date range, and create text notes through natural conversation.

```
"pull my meeting notes from last Tuesday about the API redesign"
```

Requires a `VOICENOTES_API_KEY` - grab one from https://voicenotes.com/app?open-claw=true#settings.

### 🎭 [Playwright CLI](skills/playwright-cli/)

Drive a real browser from the command line with `playwright-cli`. Navigate, click, fill forms, and read accessibility snapshots that give the agent stable element refs instead of brittle selectors.

```
"log into the staging dashboard and check the settings page renders"
```

Ten reference guides cover the parts agents usually get wrong: reusing an authenticated session across runs, saving and loading storage state, mocking network requests, recording video and traces, generating Playwright tests from a live session, and recording annotated before/after evidence for a PR.

Requires `npm install -g @playwright/cli`, and `ffmpeg` if you want video.

### 🖥️ [OpenCode Sessions](skills/opencode-sessions/)

Drive local OpenCode sessions from the shell. List, create, rename, and delete sessions, launch plan-mode agents, pin runs to a specific model, and track parallel ticket agents.

### 📐 [AGENTS.md](./AGENTS.md)

Engineering rules the agent follows. TDD enforcement, commit format, plan structure, code-style guidance. Drop this at the root of your repo (or `~/AGENTS.md` for global rules) — it's the source of truth for how all agents in this repo behave.

## Install

### npx skills (Recommended)

```sh
# Install all skills
npx skills add akash-joshi/agent-skills

# Install just cold outreach skills
npx skills add akash-joshi/agent-skills --skill cold-dm keyword-search follow-up-sequences

# List available skills
npx skills add akash-joshi/agent-skills --list
```

Works with Claude Code, Cursor, Codex CLI, and Gemini CLI. Auto-detects your agent and installs to the right directory.

### Manual

```sh
# Everything
git clone https://github.com/akash-joshi/agent-skills.git

# Just cold outreach skills
cp -r agent-skills/skills/cold-outreach/*/ .agents/skills/

# Ticket agent + engineering rules
cp agent-skills/AGENTS.md ~/AGENTS.md
mkdir -p ~/.claude/agents && cp agents/ticket.md ~/.claude/agents/ticket.md

# Individual skills
mkdir -p ~/.claude/skills/discuss && cp skills/discuss/SKILL.md ~/.claude/skills/discuss/SKILL.md
```

## License

MIT
