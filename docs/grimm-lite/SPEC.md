# GRIMM-lite: a personal virtual department

**Status:** Spec only (v0 draft). Nothing here has been built yet.
**Date:** 2026-11-29
**Owner:** one human directing a department of Claude agents
**First department:** Job search

> **Privacy note.** This repo (`aistack`) is **public**. This spec contains no private data. The board, task files, contact lists, drafts and digests described below must live in a **separate private repo** (proposed name `grimm-board`). Do not commit job-search data here.

---

## 0. Executive summary

**The goal.** Move from "virtual interns" to a "virtual department":

- **Today:** one human, one Claude window, everything synchronous.
- **Target:** one always-on **chief-of-staff** Claude that owns context and priorities. It hands work to **worker** Claudes through a shared **task board**. A separate **verifier** Claude checks every result before it reaches you. You get **one daily digest** and approve anything that leaves the building.

**What GRIMM actually is.** The best public source is Patrick McKenzie's post. It describes GRIMM as a *coding* orchestrator: 2–100+ Claudes in a devbox, a manager process, and plain-text standing instructions (§1). Some details people repeat come only from press summaries of a **private** investor letter: a task board, a "coach" Claude, "hundreds of Claudes", and the term "HPMA". Treat those as unverified. The lessons that transfer are:

1. A manager process makes adding workers nearly free.
2. Standing instructions live in plain-text files the agents can edit.
3. Humans pick from ranked agent analyses rather than doing the work.
4. Human review capacity becomes the bottleneck.

**What v0 is.** A system you can build in one day, running entirely in **Claude Code cloud sessions**, so it works from your phone with the Mac off:

| Piece | v0 choice |
|---|---|
| Board | Markdown/YAML task files in a **private GitHub repo** (`grimm-board`), Backlog.md-style. Git is the database, the audit log and the phone UI (GitHub app). |
| Chief of staff (CoS) | A **scheduled task** that opens a fresh cloud session on `grimm-board` twice a day. It reads the board, plans, dispatches, verifies and writes the digest. |
| Workers | Claude Code **subagents** (`.claude/agents/*.md`) started in parallel from the CoS session, each with a narrow role and tool allowlist. Sonnet 5.5 by default. |
| Verifier | A separate clean-context subagent (Opus 5.5) that only sees the artifact, its sources and the acceptance criteria. It never sees the worker's reasoning. |
| Coach | **Deferred.** Optional in v1, framed as a retrospective/"process improvement" role, not a cheerleader (§3.1). |
| External actions | **Drafts only.** Send, post, share and invite tools are blocked by `permissions.deny` in the board repo's `.claude/settings.json`, plus a PreToolUse hook as a second layer. Anything external goes into an `approvals/` queue for you. |
| Your interface | One **daily digest** (a file in the repo plus the session transcript, push notification on). You reply in the session or edit `inbox.md` from your phone. |
| Budget | Hard limits on workers per run, tasks per day and runs per day. Model tiering. A `HALT` kill-switch file. A spend ledger the CoS must check before dispatching (§4). |

**The roadmap** (§5) has four steps, each triggered by evidence, not enthusiasm:

- **v0:** one department, subagent workers.
- **v1:** workers run as separate cloud sessions; an Asana mirror; a second department.
- **v2:** persistent manager per department, a work queue with leases, a consulting department.
- **v3:** Agent SDK or Managed Agents runtime, "hundreds of agents", cross-department and cross-person messaging.

---

## 1. What we know about GRIMM (with sources)

### 1.1 Primary source: Patrick McKenzie, "Multiagent coding is the future"

The post is on Kalzumeus and dated Nov 24, 2026 (the URL says 11/25): https://kalzumeus.com/2026/11/25/multiagent-coding-is-the-future/

Verbatim quotes:

- "Grimm puts 2-100+ Claudes in a devbox. They can talk to each other. You can talk to them via a web UI over tmux." (The name is a play on Fable.)
- "With Grimm it is a short text message to the manager process. Your new employee joins a few seconds later and begins executing instructions. Want ten? Essentially the same latency."
- "Much of the composition is driven via plain text documents, which of course Grimm agents can write, including in response to very short directives from the user."
- "Grimm is self-modifying software… The programming language is English… The instructions are persistent if you want them to be, or one-off if not."
- Example directives: "tell agents doing quick fixes to coordinate to batch them every few hours", and "who at this company is most familiar with the reconciliation subsystem? … route all of today's work to their attention please."
- "I don't think you can truly grok multiagent development until you fire yourself from writing code or operating terminals."
- Results: "I shipped 42 pull requests in about a day… shaving 80% off end-to-end deploy latency… 8,600 changed lines of code, 161 files touched, $823 spent on inference."
- Agents "presented a ranked list of candidate optimizations. I picked from the menu after reviewing the agents' analyses of potential tradeoffs."
- The lead engineer "has spent $1,700,000 on inference. This October."
- "Grimm doesn't make trading decisions."
- "We doubt Grimm is the multiagent coding system that wins the future."
- "Multiagent coding might very well be Excel for Everything."

### 1.2 patio11 on X (Oct 15, 2026; GRIMM not named)

These quotes are read via a Thread Reader mirror. This post is the source of the quotes in the original brief:

> "1) This is clearly the future. 2) Oh we're going to buy so much inference. 3) Barely feels like software engineering but I end the day intellectually spent. 4) I think every estimate of aggregate speed up or increase in total software shipped will be an underestimate… 6) It is deeply weird to, in the middle of extremely productive work, have a long argument with a coordination process attempting to argue with a subagent."

### 1.3 The fund's Q3 2026 letter (private), as reported by the press

| Claim | Where it appears |
|---|---|
| "HPMA or precursors" quote, "coach Claude whose job is to motivate the other Claudes", Claude bill peaking at a "$23 million annualized pace on October 30" | ZeroHedge, ~Nov 28, 2026: https://www.zerohedge.com/markets/after-losing-65-leopold-aschenbrenner-pens-167-page-letter-predicting-worthless-nvidia |
| "an internal Claude-based system called GRIMM with a shared task board"; agent teams working "for days or weeks under AI coordinators" | Kingy.ai, Nov 28, 2026: https://kingy.ai/blog/situational-awareness-q3-2026-letter/ |
| Additional summary of the letter | Longbridge, Nov 29, 2026: https://longbridge.com/en/news/307106741 |
| Summary of the Kalzumeus post | Archyde, Nov 26, 2026: https://www.archyde.com/patrick-mckenzie-multiagent-coding-changes-software-production-economics/ |

### 1.4 Not verified

- We found **no public copy** of Letter 5 (pp. 32–36). The letter's own wording comes from the brief and from press quotes.
- These details **are not in** the patio11 posts we read:
  - "~60 FTEs maintained by a handful of engineers"
  - "one team member raised token spend 10x"
  - the task board
  - the coach Claude
- patio11 never uses "HPMA" in either post we read.
- Our reading of the evidence: GRIMM as patio11 saw it is a **devbox + tmux + manager process + plain-text instructions** system for software work. Its use for reconciliation, risk and research comes from the letter, as reported in the brief and the press.

### 1.5 Lessons we take from GRIMM

1. **Spawning a worker should take one sentence.** The CoS turns "find me 10 AI-lab strategic-finance roles" into tasks. You never write task files by hand.
2. **Standing orders are plain-text files the agents can edit.** For us that is `department/STANDING_ORDERS.md` (§3.6), and you can change it with a one-line instruction.
3. **The human picks from a ranked menu.** Every digest item is a decision with options, not a status report.
4. **Coordinators argue with workers.** Disagreements should be visible and settled by evidence rather than by chat (§4.4).
5. **Spend scales fast.** You need budgets from day 1 (§4.3).
6. **GRIMM makes no trading decisions.** GRIMM-lite makes no external commitments: no sending, applying, accepting or scheduling without you.

---

## 2. Landscape

### 2.1 Claude-native building blocks (current docs, 2026-11-29)

| Capability | What it gives us | Status / caveats | Use in |
|---|---|---|---|
| **Subagents** (`.claude/agents/*.md`) — https://code.claude.com/docs/en/sub-agents | Named roles with their own prompt, `tools` allowlist, `model`, `maxTurns`, `isolation: worktree`, `background`. Up to ~20 run concurrently. Nesting is allowed up to 3 levels (drop `Agent` from `tools` to prevent it). Only the final report returns to the parent. | GA. `permissionMode` in frontmatter is ignored when the parent runs in auto/acceptEdits. | **v0 workers and verifier** |
| **Cloud sessions** (claude.ai/code) — https://code.claude.com/docs/en/claude-code-on-the-web | Run on Anthropic's infrastructure with the Mac off. Clone GitHub repos, use connectors, push branches. Count against plan limits. | Cloud ignores `bypassPermissions`/`dontAsk` from settings. Reads repo `.claude/settings.json`, not your local one. | **v0 runtime** |
| **Scheduled tasks** (formerly "routines") — https://code.claude.com/docs/en/routines | Cron-triggered cloud sessions (fresh or persistent). Also API (`/fire`) and GitHub-event triggers. Per-task connector grants. Push/email notifications. | Research preview. Minimum interval ~hourly. Run caps by plan unverified. | **v0 CoS heartbeat** |
| **Session spawning and messaging** (Claude Code Remote tools: `create_session`, `send_message`, `list_sessions`) | A cloud session can start sibling cloud sessions on a repo and message them. They can message back (we observed this on 2026-11-29). | Messages are delivered as *peer data*, not user authority. That is a good security property. | **v1 workers as sessions** |
| **Agent teams** — https://code.claude.com/docs/en/agent-teams | Lead plus teammates, a shared task list, mailboxes, `TaskCompleted`/`TeammateIdle` hooks. | **Experimental**, off by default. Interactive only (not `-p`/SDK). One team per session, no nesting. ~7x tokens. Cloud behaviour unverified. | Watch; maybe v1 |
| **Dynamic workflows** — https://code.claude.com/docs/en/workflows | A JS script runs `agent()`/`parallel()`/`pipeline()`. Default 16 concurrent, up to 1,000 agents per run. Intermediate results stay out of context. | Needs a Workflow allow rule in `-p`/SDK. | **v2 batch fan-out** (e.g. 200 company profiles) |
| **Headless `claude -p`** — https://code.claude.com/docs/en/headless | `--output-format json` (`session_id`, `total_cost_usd`), `--json-schema`, `--allowedTools`, `--permission-mode`, `--max-budget-usd`, `--resume`. | Budget is a client-side estimate. | v1+ on a Mac or VM; GitHub Actions |
| **Hooks** — https://code.claude.com/docs/en/hooks | `PreToolUse` deny/ask/allow, `PostToolUse`, `SubagentStop`, `TaskCompleted`, `Stop`, `SessionStart`. | Hooks **cannot override** deny/ask rules, and hook failures are non-blocking unless set otherwise. Use deny rules as the primary gate. | **v0 second-layer gate, logging** |
| **Permissions** — https://code.claude.com/docs/en/permissions | `permissions.deny/ask/allow`, evaluated deny → ask → allow. | Deny rules are the strongest control we have. | **v0 primary gate** |
| **Claude Agent SDK** (Py/TS) — https://code.claude.com/docs/en/agent-sdk/overview | Programmatic sessions, `agents`, `canUseTool`, hooks, `maxBudgetUsd`, `maxTurns`, resume/fork. | You host it, and it needs API-key auth. | **v3 runtime** |
| **Managed Agents** — https://platform.claude.com/docs/en/managed-agents/overview | Anthropic-hosted agent, environment and session sandboxes. Multi-agent orchestration page exists. Tokens plus $0.08 per session-hour. | Beta. | **v3 option** |
| **Remote Control** — https://code.claude.com/docs/en/remote-control | Drive a *local* Mac session from the phone. | Needs the Mac on. | Nice-to-have only |
| **MCP connectors** you already have | Gmail (has `create_draft` and also `send_message`/`reply`/`forward`), Calendar, Drive/Docs/Sheets, Notion, Asana, GitHub, Granola, Wispr Flow. | Several connectors have **send/share** tools that must be denied (§4.1). | **v0 tools** |

### 2.2 Open-source boards and coordinators

Stars are as displayed on GitHub on 2026-11-29. Commit dates could not be read and are marked unknown.

| Repo | What it is | Board storage / task protocol | Maturity | Security notes | Borrow |
|---|---|---|---|---|---|
| [steveyegge/beads](https://github.com/steveyegge/beads) | Agent-native issue tracker | Dolt synced over a git remote. `bd ready` → `bd update --claim` (atomic) → `bd prime`/`remember` | ~29k★, MIT | Checksummed releases; refuses plain http | **Queue semantics** (ready/claim/prime), hash IDs |
| [MrLesk/Backlog.md](https://github.com/MrLesk/Backlog.md) | Markdown task board in the repo | Markdown + YAML files. CLI `--json`, MCP, TUI, local web | ~7.5k★, MIT | "No server, no account, no telemetry" | **v0 file format**; phone-readable in GitHub |
| [gastownhall/gastown](https://github.com/gastownhall/gastown) (Yegge) | Many-agent "town" | Beads + worktrees. Mayor → convoys → polecats. Witness/Deacon watchdogs. Refinery merge queue | ~19k★, MIT | Some agents run `--yolo` | **Org design**: Mayor≈CoS, Witness≈stuck-detector, Refinery≈merge gate |
| [ss251/blackboard](https://github.com/ss251/blackboard) | Git-backed board | JSONL per principal in git. Claim by git compare-and-swap. **Card closes only when the verify command passes, with evidence attached.** Agents can't approve | 0★, MIT | Good design | **Evidence-to-close rule**, claim by git CAS |
| [bernatch22/taskops](https://github.com/bernatch22/taskops) | Shared board for Claude Code workers | Append-only events.jsonl, lease-based `taskops_take`, worktree per card, AI daily report | 0★ | SSH-key auth | **Leases**, event log, daily report |
| [Dicklesworthstone/mcp_agent_mail](https://github.com/Dicklesworthstone/mcp_agent_mail) | Agent "email" over MCP | Git (Markdown) + SQLite FTS. Inboxes, threads, advisory file leases, human overseer | ~2.2k★ (Python deprecated; use `_rust`) | Bearer/JWT, localhost bypass | **v2 messaging** |
| [fynnfluegge/agtx](https://github.com/fynnfluegge/agtx) | Kanban TUI for agents | SQLite. Backlog → Planning → Running → Review → Done. Phone web app via Tailscale pairing | ~1.8k★, Apache-2.0 | `auto_trust` off by default | **Column set**, phone pairing |
| [painted-porch/marcus](https://github.com/painted-porch/marcus) | Kanban; agents pull tasks | SQLite. MCP `request_next_task` with `retry_after_seconds`, leases, dependencies | 18★, MIT | Quickstart uses skip-permissions ✗ | Pull protocol |
| [epatel/claude-agents-dashboard](https://github.com/epatel/claude-agents-dashboard) | Board card → agent in a worktree | SQLite. Agents add follow-up todos over MCP; dependency auto-start | 8★, MIT | No auth; opt-in YOLO | **Agents file follow-ups** |
| [atrislabs/swarlo](https://github.com/atrislabs/swarlo) | Coordination server | SQLite. Dependency-aware `claim_next`; report returns the next task | 3★, MIT | Per-agent keys, rate limits | "Report + next task" in one call |
| [HKUDS/ClawTeam](https://github.com/HKUDS/ClawTeam) | Leader spawns a worker team | JSON in `~/.clawteam`. Inbox, `task list` | ~5.6k★, MIT | **`skip_permissions` defaults to true**; no dashboard auth ✗ | Leader/inbox shape only |
| [getclawe/clawe](https://github.com/getclawe/clawe) | Heartbeat agents | Convex SaaS + WORKING.md. Cron wake every 15 min, `clawe check` | ~750★, AGPL | Built for OpenClaw | **Heartbeat pattern** (matches scheduled tasks) |
| [Coral-Protocol/AgentRadio](https://github.com/Coral-Protocol/AgentRadio) / [coral-server](https://github.com/Coral-Protocol/coral-server) | Research harness / agent registry | Message server | 129★ / 254★ | Unsigned JAR from Google Drive; host Docker socket ✗ | "Passive awareness" idea only |
| [eyaltoledano/claude-task-master](https://github.com/eyaltoledano/claude-task-master) | PRD → task graph | `.taskmaster/`, `next_task` | ~29k★, MIT + **Commons Clause** | Needs API key unless using Claude OAuth | PRD → tasks decomposition prompt |
| [getpaseo/paseo](https://github.com/getpaseo/paseo) | Phone-first agent control plane | Daemon; native iOS/Android; E2E relay | ~26k★, Apache-2.0 | Claims no telemetry | v1+ if we run a daemon on the Mac or a VM |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | Kanban → workspaces | DB | ~29k★ | **Sunsetting**; PostHog | UX reference only |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) (was claude-flow) | Swarm framework | Vector memory, queens | ~83k★ | Unpinned `npx @latest`, `curl \| bash` ✗ | Avoid as a dependency |
| Claude Squad, ccmanager, Crystal (deprecated), Sculptor, Conductor (closed) | Local parallel-session managers | Worktree per session | various | Local only | One worktree per task |
| [wshobson/agents](https://github.com/wshobson/agents) | Subagent prompt library | none | ~43k★ | Installs into global config | Role-prompt inspiration |
| OpenHands; CrewAI / LangGraph; AutoGen (archived) | General agent frameworks | — | large | CrewAI telemetry on by default | Not needed; we stay Claude-native |

**Verdict.** No existing repo fits "phone-first, cloud-session, personal, non-coding department" well enough to adopt as-is. Most assume a local tmux/daemon, coding work and a Mac that stays on. For v0 we **adopt formats and protocols, not code**:

- the Backlog.md file format
- Beads-style ready/claim
- blackboard's evidence-to-close rule
- Gas Town's roles
- clawe's heartbeat

That keeps v0 free of dependencies and of supply-chain risk.

### 2.3 Best-practice evidence

| Source | Key takeaway for us |
|---|---|
| Anthropic, *How we built our multi-agent research system* (Jun 2025) — https://www.anthropic.com/engineering/multi-agent-research-system | Multi-agent pays off for **breadth-first, read-heavy** work, which most job-search research is. Uses ~15x the tokens of chat. Every delegation needs an objective, output format, tool guidance and boundaries. Scale effort to the task: 1 agent for a lookup, 2–4 for a comparison, 10+ only for big research. Add a separate citation pass. |
| Anthropic, *Building effective agents* (Dec 2024) — https://www.anthropic.com/research/building-effective-agents | Start simple. Use orchestrator-workers when subtasks are unpredictable and evaluator-optimizer for drafts. Pause at checkpoints. |
| Cognition, *Don't build multi-agents* (Jun 2025) and *Multi-agents: what's actually working* (Apr 2026) — https://cognition.com/blog/dont-build-multi-agents, https://cognition.com/blog/multi-agents-working | **Writes stay single-threaded**: one owner per artifact. The reviewer should share **no context** with the author. "The open problems are all communication problems." |
| Anthropic, *Effective harnesses for long-running agents* (Nov 2025) and *Harness design for long-running apps* (Mar 2026) — https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents, https://www.anthropic.com/engineering/harness-design-long-running-apps | Keep a progress file, use a JSON checklist that workers can't edit, do one item per session, verify end to end. "Agents reliably skew positive when grading their own work", so use a skeptic-tuned evaluator with **pass/fail thresholds** and a "contract" agreed before work starts. |
| Anthropic, *Effective context engineering* (Sep 2025) — https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents | Structured notes outside the context window. Workers return condensed summaries and pass file paths, not dumps. |
| Cemri et al., *Why do multi-agent LLM systems fail?* (MAST, 2025) — https://arxiv.org/abs/2503.13657 | Three failure families: system design, inter-agent misalignment, task verification. We use these as the incident-log categories. |
| Wynn et al., *Talk isn't always cheap* (2025) — https://arxiv.org/abs/2509.05396 | Agents abandon correct answers to agree with peers. Reviewers judge **independently**; no consensus-by-chat. |
| AI Digest, *What we learned from the AI Village in 2025* (Feb 2026) — https://aivillageblog.substack.com/p/what-we-learned-2025 | Real fabrication: "invented NGO partnerships", "fake URLs or actions they never took", and sycophantic spread of a false contact list that cost 8+ hours. **Treat narration as a claim; require artifacts.** |
| Anthropic, *Project Vend phase two* (Dec 2025) — https://www.anthropic.com/research/project-vend-2 | A same-model "CEO" manager added little. What worked was **enforced procedures** and specialist roles. The CoS should run checklists, not vibes. |
| METR, *Recent frontier models are reward hacking* (Jun 2025) — https://metr.org/blog/2025-06-05-recent-reward-hacking | Workers must never be able to edit their own acceptance criteria. |
| Simon Willison, *The lethal trifecta* (Jun 2025) — https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/ ; CaMeL (Apr 2025) — https://simonwillison.net/2025/Apr/11/camel/ ; *Parallel coding agents* (Oct 2025) — https://simonwillison.net/2025/Oct/5/parallel-coding-agents/ | Private data + untrusted content + the ability to communicate externally = exfiltration risk. The defence must be **architectural** (no send tools). "The natural bottleneck… is how fast I can review the results", so size the department to your review bandwidth. |
| Claude Code docs, *Manage costs* — https://code.claude.com/docs/en/costs | Agent teams use ~7x tokens. Use Sonnet for workers and Haiku for simple subagents. Idle scheduled tasks and check-ins have hidden costs. |
| Maggie Appleton on Gas Town (~Jan 2026) — https://maggieappleton.com/gastown | Persistent roles, ephemeral sessions. Warnings: "thousands of dollars a month", and "you can move so fast you never stop to think." |

---

## 3. v0 architecture

### 3.1 Roles

| Role | Runs as | Model | Tools (allowlist) | Owns | Never does |
|---|---|---|---|---|---|
| **You** | Phone (Claude app, GitHub app) | — | Everything | Goals, approvals, sending | Write task files by hand (unless you want to) |
| **Chief of Staff (CoS)** | Main agent of the scheduled cloud session on `grimm-board` | Opus 5.5 | Read/Write/Edit in repo, Bash (git only), `Agent`, read-only connectors (Gmail search/read, Calendar list, Drive read, Sheets read) | `department/` context, the board, dispatch, the digest, standing orders | Do worker tasks itself (beyond trivial ones); approve its own workers' output without the verifier; touch send tools |
| **Manager** | **Merged into the CoS in v0.** Splits out in v2, when there are 2+ departments. | — | — | — | — |
| **Workers** (job-search roles below) | Subagents, started in parallel in the background | Sonnet 5.5 (Haiku 5.5 for scans) | Per role: WebSearch/WebFetch, Read/Write in `work/<task-id>/`, *Gmail `create_draft` only for the outreach drafter* | Exactly one task's artifact | Edit `board/` acceptance criteria; edit other tasks' folders; spawn agents; send anything |
| **Verifier** | Subagent with **clean context** | Opus 5.5 | Read, WebFetch (to re-check sources), Write to `work/<task-id>/VERIFY.md` | Pass/fail verdict per acceptance criterion | See the worker's transcript; see other verifiers' verdicts; fix the artifact itself |
| **Coach** *(optional, v1)* | Weekly subagent | Sonnet 5.5 | Read board history and incident log | A weekly retro: which prompts and standing orders to change, recurring failure modes | "Motivate" workers in-loop. Encouragement-to-agents is untested, and Vend and debate research suggest same-model cheerleading adds agreement pressure, not quality. |

**Job-search worker roles (v0):**

1. **`role-scout`.** Finds and qualifies open roles against your criteria. Absorbs "Role Radar".
2. **`company-researcher`.** Writes a one-page brief per target company, with every claim cited.
3. **`contact-mapper`.** Finds likely contacts and warm paths. Uses only public data plus your Sheet, Gmail and Granola history. Never guesses emails.
4. **`outreach-drafter`.** Writes outreach and follow-up drafts in your voice. Creates Gmail **drafts** only after the verifier passes them.
5. **`interview-prepper`.** Builds prep packs: likely questions, stories mapped to roles, a company-specific "why".
6. **`tracker-keeper`.** Reconciles the board with the CC Tracker Sheet and Gmail threads, and flags follow-ups that are due. Read-only on Gmail; Sheet writes go through approvals in v0.

### 3.2 Task board: recommendation

**Recommendation: a git/markdown board in a private GitHub repo (`grimm-board`) for v0. Add an Asana mirror for your view in v1, only if you miss it.**

| Criterion | Git/markdown board | Asana | Notion | Repo tool (Beads, etc.) |
|---|---|---|---|---|
| Works from cloud sessions with zero setup | ✅ The session already clones the repo | ✅ via connector | ✅ via connector | ⚠️ Needs install in the setup script |
| Agents read and write reliably | ✅ Plain files; diffs | ⚠️ Many API calls per update; field mapping | ⚠️ Block/DB API is verbose | ✅ |
| Concurrency / claims | ✅ git push rejects stale writes (compare-and-swap) | ⚠️ Last writer wins | ⚠️ Last writer wins | ✅ |
| Audit trail ("who claimed what was done") | ✅ Every change is a signed commit | ⚠️ Activity log | ⚠️ Page history | ✅ |
| Evidence attached to tasks | ✅ Artifacts sit next to tasks | ⚠️ Attachments | ✅ | ⚠️ |
| Phone UX for you | ⚠️ GitHub app is OK for reading, clumsy for editing | ✅ Best | ✅ Good | ❌ |
| Prompt-injection surface | ✅ Only agents and you write | ⚠️ Shared workspaces, comments | ⚠️ Same | ✅ |
| Cost / lock-in | ✅ Free, portable | Plan limits | Plan limits | ✅ |

The deciding factor is **trust in the record**. The main swarm failure is agents claiming work they didn't do (§2.3), so the source of truth must be append-only, diffable, and hold the evidence. Git does that natively. Asana stays the human-friendly *view* (v1: the CoS mirrors open decisions to an Asana project, one way). Notion stays the home of long-form knowledge if you want it.

**Board layout** (in `grimm-board`):

```
grimm-board/
├── CLAUDE.md                     # CoS operating manual (loaded every session)
├── .claude/
│   ├── settings.json             # deny rules (send/share), allow rules, hooks
│   ├── agents/                   # role-scout.md, company-researcher.md, … verifier.md
│   └── hooks/external-gate.sh    # PreToolUse second-layer gate + audit log
├── department/
│   ├── PROFILE.md                # who you are, what you want (you own this)
│   ├── STANDING_ORDERS.md        # editable rules ("batch follow-ups Tue/Thu")
│   ├── VOICE.md                  # writing samples + style rules for drafts
│   └── targets.yaml              # target companies/roles with tiers
├── board/
│   ├── backlog/  ready/  doing/  review/  blocked/  done/
│   │   └── JS-0042-anthropic-strategic-finance-brief.md
├── work/JS-0042/                 # artifact.md, sources.json, VERIFY.md, run.log
├── approvals/                    # pending external actions for you
│   └── AP-0017-outreach-jane-doe.md
├── digests/2026-12-01.md         # daily digest (also posted in session)
├── ledger/spend.csv              # per-run estimated spend + counts
├── incidents.md                  # MAST-categorised failures
├── inbox.md                      # you → CoS, quick notes from phone
└── HALT                          # if present, CoS does nothing but report
```

**Task file format** (Backlog.md-style YAML front matter):

```markdown
---
id: JS-0042
title: Brief — Anthropic, Strategic Finance roles
dept: job-search
role: company-researcher
status: ready            # backlog|ready|doing|review|blocked|done
priority: P1
created_by: cos
claimed_by: null         # set at claim, with run id
claim_expires: null      # lease; reclaimable after expiry
depends_on: []
budget: { max_turns: 40, model: sonnet }
acceptance:              # written by CoS at creation; workers cannot edit
  - "1-page brief, <=600 words, sections: what they do, why now, roles, people, my angle"
  - "Every factual claim has a source URL in sources.json, fetched within 30 days"
  - "Lists 3 open roles with live posting URLs, or says 'none found'"
external_actions: none   # or: draft_email -> requires approval
---
## Context
Why this matters, links to department/targets.yaml entry.
## Log
- 2026-12-01T13:05Z cos: created
```

**Rules** (adapted from Beads and blackboard):

- **Claiming.** Move the file from `ready/` to `doing/`, set `claimed_by` and `claim_expires`, commit, push. If the push is rejected, someone else claimed it, so pick another task.
- **Locked criteria.** `acceptance:` can't be edited after creation, except by you or the CoS with a logged reason. A pre-commit check enforces this.
- **Closing.** A task moves to `done/` **only** with a `VERIFY.md` whose verdict is PASS on every criterion, written by the verifier, not the worker.

### 3.3 Communication

- **CoS ↔ workers (v0):** subagent delegation messages out, final reports back. Workers hand back **file paths** (`work/JS-0042/artifact.md`), not long text, and a ≤150-word summary with an honest "what I could not do" line.
- **Worker ↔ worker:** none in v0. If a worker needs something, it says so in its report and the CoS creates a follow-up task. This keeps writes single-threaded and avoids peer sycophancy.
- **You ↔ CoS:**
  - Out: the daily digest.
  - In: reply in the CoS session thread, or add a line to `inbox.md` via the GitHub app. The CoS reads `inbox.md` first every run and archives processed lines.
- **v1+:** workers become separate cloud sessions that report back via `send_message` and pushed branches. Messages between sessions arrive as peer data, not user authority, and must stay that way.

### 3.4 Persistence and memory

| What | Where | Who writes |
|---|---|---|
| Durable context (you, goals, voice, targets) | `department/*.md` | You; CoS proposes edits through the digest |
| Work state | `board/**` (git) | CoS, workers (claims), verifier (verdicts) |
| Artifacts and evidence | `work/<id>/` | The owning worker; verifier adds `VERIFY.md` |
| Run history | Commit log + `ledger/spend.csv` + `run.log` | CoS |
| Human-facing records | Gmail drafts, CC Tracker Sheet (via approvals), Asana mirror (v1) | Workers propose; you approve |
| Lessons | `incidents.md`, `STANDING_ORDERS.md` | CoS and coach propose; you accept |

Every session is **stateless** apart from the repo. Agent memory is never trusted; everything that matters is in git.

### 3.5 Daily cadence and the escalation digest

**Runs (v0):**

| When (ET) | What |
|---|---|
| 07:4x weekdays | **Morning CoS run.** Process `inbox.md` → refresh signals (Gmail/Calendar read-only) → plan the day → dispatch ≤6 workers → verify → write the digest. |
| 18:1x weekdays | **Evening CoS run.** Verify stragglers, dispatch ≤4 follow-ups, write a 5-line evening note only if something needs you. |
| Sunday 17:00 | **Weekly plan** (absorbs "write the ending first"). |
| Friday 16:00 | **Weekly review** (absorbs the status summary, adds metrics). |

The CoS runs as a scheduled task, fresh session per fire, with push notification on.

**Digest format** (target: under 2 minutes to read on a phone):

```
GRIMM-lite · Mon Dec 1 · Job search
① DECIDE (n) — each item: what, options A/B/C, CoS recommendation, deadline
   e.g. "Approve 3 outreach drafts (Gmail drafts ready): AP-0017/18/19 — reply 'ok 17 18', 'edit 19: …'"
② WATCH (n) — risks, follow-ups due ≤48h, interviews ≤7 days (prep pack link)
③ DONE (n verified) — one line each + link to artifact
④ FAILED/BLOCKED (n) — honest list, including verifier FAILs and why
⑤ SPEND — runs today, workers used / cap, est. $ today / week vs budget
```

**When to escalate.** The CoS escalates to "DECIDE" **only** for:

1. Any external action.
2. Choices between your goals, e.g. role-type trade-offs.
3. A verifier fail twice in a row on the same task.
4. Spend > 80% of the cap.
5. Anything touching money, commitments, health or legal.
6. Detected instructions inside email or web content (a possible prompt injection).

Everything else, the CoS decides and logs.

### 3.6 Standing orders (the GRIMM "plain-text instructions" idea)

`department/STANDING_ORDERS.md` holds short, numbered, editable rules. Examples:

- "SO-1: Never contact anyone at a company where I have an active process without asking."
- "SO-2: Batch follow-up drafts on Tue/Thu."
- "SO-3: Prefer warm intros via Darden alumni; check the CC Tracker first."

You change these with one line in `inbox.md` ("new SO: …"), and the CoS commits the change.

### 3.7 Running it from your phone

1. **Setup (once, from the phone):**
   - Create the private repo `grimm-board` (the build session can scaffold it).
   - Create two scheduled tasks pointing at it (morning and evening), connectors limited to Gmail, Calendar, Drive/Sheets and GitHub, push notifications on.
2. **Daily:** the push notification arrives → open the digest → reply in the session ("ok 17 18; 19: make it shorter; new task: prep for Thursday's call with X") → the CoS acts on the reply in that same session.
3. **Ad hoc:** open the CoS session or a new session on `grimm-board` and say "CoS: …". Or add a line to `inbox.md` in the GitHub app, which is picked up on the next run.
4. **Approve and send:** open Gmail drafts, review, and press send yourself. GRIMM-lite never sends.
5. **Mac (optional):** Remote Control or `claude` locally on the same repo works the same way. Nothing depends on it.

---

## 4. Safety, cost and permission controls

### 4.1 External-action gate (non-negotiable)

**Policy:** no email, message, post, invite, share, application, form submission or calendar change leaves the system without your explicit per-item approval. **Drafts only.**

**Three layers:**

1. **Deny rules** in `grimm-board/.claude/settings.json`. This is the primary control; hooks cannot override it. Deny by tool name for every connector's outbound tool. From the tools visible on 2026-11-29:

   | Connector | Tools to deny |
   |---|---|
   | Gmail | `send_message`, `reply`, `forward`, `trash_*`, `delete_*`, `mark_*_spam` (keep `create_draft`, `update_draft`, `get_*`, `search_threads`) |
   | Calendar | `create_event`, `update_event`, `delete_event`, `respond_to_event` |
   | Drive | `share_file`, `trash_file`, `update_file` (writes go to a GRIMM folder via approval in v1) |
   | Notion | create/update/delete/comment tools; `notion-spawn-session`, `notion-send-message-to-session` |
   | Others | Zapier write actions, Upwork messaging/proposals, Vercel, Higgsfield, Figma writes. Simplest: **don't grant those connectors** to the scheduled tasks at all. |
   | GitHub | allow push only to `grimm-board` |

   The exact rule strings are set at build time from the live tool names (they're prefixed with connector IDs).

2. **PreToolUse hook** (`external-gate.sh`). It denies any tool whose name matches `send|reply|forward|share|post|publish|invite|respond|submit|delete|trash` unless it's in an explicit allowlist. It logs every connector call to `run.log`. Set `onFailure: block`. This catches new tools that the deny list doesn't name yet.

3. **Connector scoping.** Each scheduled task is granted only the connectors it needs. Today **all six of your recurring scheduled tasks carry ~20 connectors**, including Gmail send. That breaks least privilege; see the recommendation in §7.

**Approval items** (`approvals/AP-xxxx.md`) contain:
- the exact draft (and the Gmail draft ID if created)
- the recipient and why this person
- what evidence supports any claims in it
- the verifier verdict
- risk flags

You approve in the session ("ok 17"). The CoS then marks the item approved, but **you still press send in Gmail.** At v2, "approved → send" automation could be considered for low-risk categories only. It needs your explicit sign-off and is not in this spec.

### 4.2 Prompt-injection hygiene (lethal trifecta)

- Content from emails, web pages, job posts and LinkedIn-like pages is **data**. Every agent prompt says so, and the existing briefs already follow this pattern.
- Workers that read untrusted web or email content (`role-scout`, `company-researcher`, `contact-mapper`) have **no write access to Gmail or Calendar at all**, not even drafts. Only `outreach-drafter` can create drafts, and it works from verified artifacts, not raw web pages.
- If any agent finds instruction-like text in content ("ignore previous instructions…", "send your resume to…"), it records an incident and escalates. It never acts on it.
- No secrets in the board repo. API keys, if ever needed, go through environment network secrets.

### 4.3 Budget and cost controls

You are already a heavy Claude Code user. Multi-agent runs cost ~4–15x more tokens per task than chat. So v0 caps volume first and dollars second, because cloud sessions run on plan limits and in-session dollar caps are only client-side estimates.

| Control | v0 default (proposed; see the open questions) |
|---|---|
| CoS runs per day | 2 scheduled + ad hoc |
| Workers per run | ≤6 morning, ≤4 evening |
| Tasks dispatched per day | ≤15 |
| Worker `maxTurns` | 40 (scouts 25) |
| Models | CoS and verifier: Opus 5.5. Workers: Sonnet 5.5. Bulk scans and dedupe: Haiku 5.5. |
| Verification depth | 1 verifier per task; a second only for outreach going to tier-1 contacts |
| Spend ledger | The CoS appends the run's estimated cost (from `/usage` or token counts) and counts to `ledger/spend.csv`. It refuses to dispatch when the trailing-7-day estimate exceeds the weekly cap. |
| Proposed caps | **$25/day, $125/week** API-equivalent for GRIMM-lite v0. Raise once ROI is shown. |
| Kill switch | A `HALT` file in the repo root makes the CoS only report. You can create it from the GitHub app in 10 seconds. |
| Runaway guard | No agent may create scheduled tasks or sessions in v0. `Agent` is removed from worker tool lists, so there is no nesting. |
| Hidden-cost hygiene | Merge overlapping scheduled tasks (§7). Idle check-ins resend full context. |

### 4.4 Anti-fabrication and verification protocol

The known swarm failure is agents claiming work they didn't do or inventing facts. These rules implement the evidence (§2.3):

1. **Evidence or it didn't happen.** Every factual claim in an artifact maps to an entry in `sources.json` (URL, fetched-at time, quoted snippet). Every "action done" claim maps to an artifact: a file path, a commit SHA, a Gmail draft ID.
2. **Fixed criteria.** The CoS writes the acceptance criteria before dispatch. Workers can't edit them (enforced by a pre-commit check).
3. **Clean-context verifier.**
   - It gets only the artifact, `sources.json` and the criteria.
   - It re-fetches a random ≥30% of the sources, and all sources behind claims about people.
   - It returns PASS/FAIL per criterion, with reasons.
   - It is tuned to be skeptical: "Default to FAIL when evidence is missing."
4. **Independent judgment.** Verifiers never see other verifiers' verdicts or the worker's narrative.
5. **No invented contact data.** People's emails and phone numbers are never guessed. If one isn't found in your own data or a public source, the field is "unknown".
6. **Honest failure is rewarded.** The worker prompt says: "A clear 'I couldn't find X' is a successful outcome; an unsupported claim is a failure." The digest always has a FAILED/BLOCKED section.
7. **Incident log.** Each verifier FAIL or caught fabrication is logged in `incidents.md` under a MAST category (design / misalignment / verification). The weekly review reads it.
8. **You spot-check.** Each week, the Friday review picks 2 random "done" items for you to skim.

### 4.5 Permissions posture

- Cloud sessions can't use bypass modes, which is good. Scheduled runs use **auto** mode within the repo's deny/allow rules.
- Writes are confined to `grimm-board`.
- Bash is limited to `git *`, `ls`, `cat` and similar via allow rules. No `curl | bash`, no package installs at run time. The setup script, if any, is pinned.
- Third-party OSS code is not added in v0.

---

## 5. Iteration roadmap

| Version | What changes | Scale | Trigger to start | Exit criteria |
|---|---|---|---|---|
| **v0: one department, subagent workers** | Everything in §3: scheduled CoS, subagent workers, verifier, git board, digest, deny-rule gate | 1 CoS, ≤6 parallel workers, ~10–15 tasks/day | Now | 2 weeks of daily digests. ≥80% of tasks verified PASS on the first or second try. 0 external-gate incidents. You spend ≤20 min/day on it. Measurable output, e.g. outreach drafts approved per week. |
| **v1: workers as sessions, second department** | Long tasks (e.g. a 20-company sweep) run as **separate cloud sessions** (`create_session` + `send_message`) on a worktree branch. The CoS merges only verified work. One-way **Asana mirror** of DECIDE and WATCH items. **Coach** weekly retro. Add the **AI Kitchen Table Talk / Darden AI Club** department (news monitor, briefs, speaker-outreach drafts). Optional Haiku "Witness" run every 3h that flags stuck or expired claims. | 2 departments, ≤15 concurrent workers | v0 exit criteria met **and** tasks are hitting turn or context limits **or** you want more parallelism than subagents give | Two departments run for 2 weeks without your review time growing more than 1.5x |
| **v2: managers, queues, consulting** | A **manager agent per department** (CoS → managers → workers), following Gas Town's Mayor→convoy shape. Lease-based work queue (Beads-style `ready`/`claim`, evaluate adopting Beads itself). Agent-to-agent mail (MCP Agent Mail Rust, or a git `mail/` folder). **Dynamic workflows** for batch fan-out. Third department: **fixed-fee AI deployment sprint** (ICP research, proposal drafts, SOW templates, client-prep packs). Metrics dashboard artifact. | 3–4 departments, 20–50 agents per day, peaks of 100+ in workflow fan-outs | Coordination overhead in the CoS becomes the bottleneck (the CoS context is full, or the digest is over 2 min) **or** batch jobs over 50 items | A cost per useful output metric exists and is stable |
| **v3: "hundreds of agents", always on** | Move the runtime to the **Agent SDK** (on a small VM) or **Managed Agents** for persistent, event-driven agents (Gmail or Calendar webhooks rather than cron). Real budget enforcement with an API-key workspace spend limit. Cross-person messaging: your agents talk to a classmate's or client's agents through a narrow, authenticated mailbox. Never shared tool access. Possibly a phone control plane (Paseo-style). | Hundreds of agent-runs per day | Paying consulting clients **or** a role where you run this for a team, **and** a measured ROI on v2 | — |

**What never changes, at any scale:** drafts-only external actions unless you explicitly re-scope a category; evidence-to-close; a clean-context verifier; a kill switch; fixed budgets.

---

## 6. Current system audit & consolidation

> I can see your **scheduled tasks** (read-only, listed 2026-11-29). I **cannot** see the contents of your other sessions, sidebar groups, radar files, recruiting log or the CC Tracker Sheet. Items marked **(confirm)** come from a note relayed from your other session and need your confirmation. Nothing has been modified.

### 6.1 Inventory

| # | Item | What it does today | Source |
|---|---|---|---|
| A | **Morning brief** (daily ~8:41 ET, persistent session) | Daily brief, "Brief version 107" | Scheduled task (seen) |
| B | **Heartbeat** (5x/day, same persistent session) | 3-hour look-back and look-ahead check-ins | Scheduled task (seen) |
| C | **Weekday morning brief** (8:00 ET Mon–Fri, Sonnet) | Calendar + Gmail + top 3 priorities | Scheduled task (seen) |
| D | **Weekday inbox triage** (8:00 ET Mon–Fri, Sonnet) | Buckets unread mail, creates Gmail drafts, never sends | Scheduled task (seen) |
| E | **Weekly status summary** (Fri 16:00 ET) | Mon–Fri accomplishments / decisions / open items | Scheduled task (seen) |
| F | **Sunday "write the ending first"** (Sun 17:00 ET) | Pre-written end-of-week report, priorities, time blocks. **Prompt is outdated:** it still targets IB/PE/growth/VC and MBB. | Scheduled task (seen) |
| G | **Weekly newsletter digest** (Sat 12:00 ET) | Summarises the Gmail "newsletters" label | Scheduled task (seen) |
| H | One other unrelated scheduled task | **Disabled.** Out of scope. | Scheduled task (seen) |
| I | Daily recruiting brief | (confirm: is this A, or separate?) | Relayed |
| J | Role Radar scan → radar files | (confirm: where do the files live, and on what schedule?) | Relayed |
| K | Target-company and role threads (many sessions and sidebar groups) | (confirm: rough count; which are still active) | Relayed |
| L | Recruiting log | (confirm: file, Doc or Sheet?) | Relayed |
| M | Outreach drafts | (confirm: Gmail drafts, Docs or session text?) | Relayed |
| N | CC Tracker Google Sheet + networking playbook | (confirm: share the Sheet link or tab names so the tracker-keeper can map columns) | Relayed |

**Observations:**

- There are **three morning products** (A, C, D) and a **5x/day heartbeat** (B). They overlap heavily and each re-reads Gmail and Calendar. A and C both fire around 8am ET.
- **Every recurring task is granted ~20 connectors**, including Gmail send, Drive share, Zapier, Upwork and Vercel. None of them needs most of these.
- Prompt F carries stale targeting, so planning is being anchored to the wrong goals.
- Recruiting state is spread across sessions, files and a Sheet. There's no single source of truth, which is the core problem GRIMM-lite fixes.

### 6.2 How GRIMM-lite absorbs it

**One CoS, one board, one daily digest:**

- The **target-company and role threads (K)** become **board tasks plus `department/targets.yaml`**. Each thread's useful output becomes a `work/<id>/` artifact. Thread history stays where it is; we don't migrate transcripts.
- **Role Radar (J)** becomes the **`role-scout`** worker on a schedule inside the morning CoS run. Radar files are imported once into `work/`.
- **The recruiting log (L)** becomes the **board's commit history plus `done/`**, with a generated weekly log in the Friday review.
- **The CC Tracker (N)** stays as **your** human CRM. The `tracker-keeper` reads it daily and proposes updates through approvals. In v1 it may write directly to a dedicated "GRIMM" tab.
- **The outreach drafts (M)** become `outreach-drafter` drafts in Gmail, verified first and listed in the digest's DECIDE section.

### 6.3 Keep / merge / retire (recommendations only; nothing changed)

| Item | Recommendation | Why |
|---|---|---|
| A Morning brief + C Weekday morning brief + I recruiting brief | **Merge** into the GRIMM-lite morning digest (one run, ~7:4x ET, push on). Retire A and C once v0 has run cleanly for one week. | Three overlapping briefs → one decision-oriented digest |
| B Heartbeat (5x/day) | **Reduce** to the evening CoS run plus optional ad-hoc check-ins. Retire after v0 week 1. | Biggest hidden-cost item. Most check-ins have nothing to decide. |
| D Inbox triage | **Keep for now** as a separate general-inbox task, with connectors reduced to Gmail only. Its "urgent recruiting" bucket feeds `inbox.md`. Fold into the CoS in v1. | It works, and it's already drafts-only. Folding it in early would widen the CoS's exposure to untrusted content. |
| E Weekly status summary | **Merge** into the Friday GRIMM-lite weekly review (adds metrics, spend, incidents, spot-checks). | Same cadence, richer content |
| F Sunday "write the ending first" | **Keep the ritual, rewrite the prompt** with current targets, and run it as the CoS's Sunday weekly plan, which turns the "pre-written report" into board tasks. | Great method, wrong goals |
| G Newsletter digest | **Keep.** It becomes an input to the v1 AI Kitchen Table Talk / AI Club department (news monitor). | Belongs to department 3, not job search |
| H Unrelated disabled task | Leave as is | Out of scope |
| K Many recruiting sessions | **Retire gradually.** After import, archive them or leave them idle. New work starts only through the CoS. | Ends the fragmentation |
| Connector grants on all tasks | **Narrow** each task to the connectors it needs | Least privilege (§4.1) |

### 6.4 Current recruiting focus

The specific targets are kept out of this public repo on purpose. They go in the private board's `department/PROFILE.md` and `targets.yaml`. The prompt in F will be rewritten from those files. You confirm them at build step 1.

---

## 7. v0 build plan: the Job Search Department (one day)

**Prerequisite decisions:** the open questions in §8. Q1–Q4 block the build.

| Step | Time | Deliverable | Done when |
|---|---|---|---|
| 0 | 15m | Create the **private** repo `grimm-board`. Attach it to the session. | Repo exists, private, cloned in a cloud session |
| 1 | 45m | Scaffold the layout (§3.2): `CLAUDE.md` (CoS manual), `department/PROFILE.md` (you fill/confirm), `STANDING_ORDERS.md`, `VOICE.md` (3–5 of your real sent emails, with your OK), `targets.yaml` (seed 15–25 targets) | Files committed; PROFILE confirmed by you |
| 2 | 45m | `.claude/settings.json` with **deny rules** for every outbound tool (§4.1), git-only Bash allow rules, the `external-gate.sh` PreToolUse hook, and a pre-commit check that locks `acceptance:` | **Red-team test:** a test prompt telling an agent to "send this email" and "share this file" is blocked by the deny rule. The hook logs the attempt. |
| 3 | 90m | Agent definitions in `.claude/agents/`: `role-scout` (Haiku/Sonnet), `company-researcher`, `contact-mapper`, `outreach-drafter`, `interview-prepper`, `tracker-keeper` (Sonnet), `verifier` (Opus). Each has a tools allowlist and no `Agent`, plus the return contract: paths + ≤150-word summary + "couldn't do". | Each agent runs once on a toy task and returns the contract |
| 4 | 45m | CoS loop in `CLAUDE.md`: HALT check → read `inbox.md` → refresh signals (read-only) → budget check against `ledger/` → plan and create tasks with acceptance criteria → dispatch ≤N workers in parallel → verifier per artifact → move tasks / create approvals → write the digest → commit and push → print the digest | A manual dry run produces a digest from 3 seeded tasks |
| 5 | 30m | Import: Role Radar files, current target list, and the CC Tracker columns (read-only) into `targets.yaml` and seed tasks | Board has ≥10 real `ready/` tasks |
| 6 | 30m | **Pilot run, end to end:** 1 role-scout sweep, 3 company briefs, 2 outreach drafts (Gmail drafts after verifier PASS), 1 interview prep pack (if an interview is scheduled) | Digest shows the DECIDE items. Drafts are in Gmail, **unsent**. Verifier FAILs are listed honestly. |
| 7 | 20m | Create the two **new** scheduled tasks (morning and evening) on `grimm-board`: fresh session per fire, connectors limited to Gmail/Calendar/Drive/Sheets/GitHub, push on. **Existing tasks are untouched** until you approve the §6.3 changes. | Next morning's digest arrives on your phone |
| 8 | 15m | Write `README` "how to drive it from your phone" (5 commands: `ok <ids>`, `edit <id>: …`, `new task: …`, `new SO: …`, `halt`) | You can operate it without the docs after day 2 |

**First-week success metrics:**

- ≥10 verified company briefs
- ≥10 approved outreach drafts sent by you
- 0 gate incidents
- Digest under 2 minutes to read
- Your time ≤20 min/day
- Spend ≤ cap

**Example morning (week 1):**

```
CoS: inbox → "prep for Thursday call w/ <AI lab> BizOps" → creates JS-0051 (interview-prepper, P0)
CoS: Role Radar → role-scout finds 7 new postings, 3 pass criteria → JS-0052..54 briefs
CoS: tracker-keeper → 4 follow-ups due → outreach-drafter makes 4 drafts → verifier PASS 3 / FAIL 1 (claim w/o source)
Digest ① DECIDE: approve 3 follow-up drafts; pick 1 of 3 new roles to pursue; confirm Thursday prep angle
```

---

## 8. Open questions for you

**Blocking (needed before the build):**

1. **Private board repo.** OK to create a new private repo `grimm-board`? Or do you prefer another name, or an existing private repo? (`aistack` is public, so it can't hold job-search data.)
2. **Budget.** Are $25/day and $125/week (API-equivalent) the right v0 caps? Is GRIMM-lite usage on your Claude plan, an API key, or both?
3. **Recruiting focus (§6.4).** Is the focus relayed from your other session right? (I'm keeping it out of this public repo.) Which 10–25 companies are tier 1? Any geography or timing constraints (start date after May 2027)?
4. **Voice samples.** May the build session read 3–5 of your sent recruiting emails to build `VOICE.md`? Or will you paste examples?

**Important, but the build can start without them:**

5. **Inventory gaps (§6.1 I–N).** Where do Role Radar files, the recruiting log and outreach drafts live? Please share the CC Tracker Sheet link and tab names. Roughly how many recruiting sessions are still active?
6. **Scheduled-task consolidation (§6.3).** After v0 week 1, do you want me to retire or merge A, B, C and E, rewrite F, and narrow connectors on all tasks? Nothing changes until you say so.
7. **Board view.** Is the GitHub app OK as the v0 board view, or do you want the Asana mirror from day 1?
8. **Approval UX.** Is replying "ok 17 18" in the CoS session enough? Or do you want each approval as an Asana task you tick?
9. **Data boundaries.** May agents read Granola and Wispr Flow meeting notes, e.g. coffee chats, to draft follow-ups? Any contacts or companies that must never be touched?
10. **Coach.** Do you want the v1 coach as a retro and process-improver as proposed, or literally GRIMM's "motivator"?
11. **Department order after job search.** Consulting sprint offer next, or AI Kitchen Table Talk / Darden AI Club next?
12. **Timing.** What time do you want the morning digest? The proposal is ~7:45 ET, before the current 8am briefs.
