# multiagent-kit — design notes & development history (handoff doc)

> This file explains, in one place, "why the framework looks the way it does, how it got here, and what to do next", so that any later Claude CLI session can read it inside `multiagent-kit/` and **keep developing/improving it**.
> It's a structured distillation of a round of conversation between me (Claude) and the user — not a verbatim transcript, but the **intent, decisions, rationale, current state, and roadmap** relevant to this framework. Companion reading: root [`CLAUDE.md`](../CLAUDE.md) (development constraints), [`README.md`](../README.md) (usage).

---

## 1. Origin & goal (the user's original request)

The user wanted a **portable multi-agent collaboration framework**:
- A **folder** that can be dropped into any project directory, read by the Claude CLI, and drive **long-thread iterative development**.
- A **Lead agent** that orchestrates, with a few specialist subagents underneath dividing the work: planning, development, testing, etc.
- The user's mental model: "later, when I use the claude cli, flip on something like a `--multiagent` switch, and it goes into the project and uses this collaboration toolkit to do the work, without me babysitting each step".
- **Must be generic**: not tied to the original host project (a private application), so it works when copied under a different project.
- The user asked me to "think deeply + research existing approaches on the web" before building.

---

## 2. Key research conclusions (the real capability boundary of Claude Code)

Before building, two read-only research tracks were run in parallel (one looking at the then-current project's `.claude/` state, one researching Claude Code's official mechanisms + community practice). Key points:

- **There is no `--multiagent` CLI flag**. The portable, declarative way to trigger this is:
  **a custom slash command** (`.claude/commands/*.md`) + **a set of subagent definitions** (`.claude/agents/*.md`).
  "One-line startup" = type `/team <task>`, and **the main session itself** enters Lead mode, then uses the **Agent tool** to orchestrate subagents.
- **Subagents**: `.claude/agents/<name>.md`, stable frontmatter fields `name`/`description`/`tools` (optional `model`).
  `description` decides when it's delegated; `tools` is a whitelist; **subagents don't share context** — each runs its own and only hands back a **result summary**. Nesting has a depth limit.
- **Slash commands**: `.claude/commands/<name>.md`, frontmatter `description`/`argument-hint`/`allowed-tools`, body takes args via `$ARGUMENTS`.
  The command body runs in the **main session** (i.e. it makes the main model follow the playbook). **New commands/subagents are only scanned at session startup** — after install you must restart the session for them to be recognized.
- **Plugins**: `.claude-plugin/plugin.json` can package agents+commands+skills+hooks into one installable bundle, best for cross-project distribution; but installed as a plugin, subagent names may be namespaced (e.g. `multiagent-kit:planner`).
- **Portability landing spots**: project-level `.claude/` vs user-level `~/.claude/` vs plugin — all three work.
- **The key to long threads / compaction resilience**: because subagents don't share context and the main session's context may be compacted, there must be an **on-disk ledger** as the single source of truth, which the Lead reads before acting each round.
- **Community paradigms**: orchestrator-workers (coordinator + workers, low cost, mostly serial), Agent Teams (experimental, parallel, higher cost), git worktree isolation (parallel development without conflicts), skill chains. This framework takes orchestrator-workers as the backbone, with worktree/Agent Teams as optional, non-required enhancements.

---

## 3. Confirmed design decisions (user picked one of three)

| Dimension | Choice | Rationale |
|---|---|---|
| **Packaging** | Drop-in kit + optional plugin | One folder, copy into `.claude/`, zero-install and ready; ships `plugin.json` for `/plugin install` too. One artifact, two ways to use it. |
| **Roster** | Core 5: planner / explorer / developer / tester / reviewer | Covers the full "explore → plan → write → test → review" loop without bloat. |
| **Default autonomy** | Auto-loop to completion | Matches the user's "just do it, ask me less" preference; only stops at key moments. `--checkpoints` temporarily switches to stage-by-stage confirmation. |

---

## 4. What was delivered

```
multiagent-kit/
├─ CLAUDE.md                  # top-level context for developing the framework (constraints/structure/verification)
├─ README.md                  # user's view: three install methods + usage + ledger mechanism + FAQ
├─ LICENSE                    # MIT
├─ docs/DESIGN-AND-HISTORY.md # this file
├─ .claude-plugin/plugin.json # plugin metadata (name/description/version/author/license)
├─ agents/
│  ├─ planner.md    break a task down → an ordered, verifiable plan (read-only)
│  ├─ explorer.md   read-only exploration of code/conventions/reuse points + on-demand web research
│  ├─ developer.md  implement "one given step", self-run the build to self-check
│  ├─ tester.md     run build+tests, drive the feature for real where possible, report only, no code changes
│  └─ reviewer.md   adversarial review of this step's diff, returned ranked by severity
├─ commands/team.md            entry /team = the Lead's orchestration playbook
└─ templates/{MISSION,BACKLOG,JOURNAL,DECISIONS}.md   ledger reference templates
```

**Each subagent's `tools` (least privilege, and none include `Agent`)**:
- planner: `Read, Grep, Glob`
- explorer: `Read, Grep, Glob, WebSearch, WebFetch`
- developer: `Read, Edit, Write, Grep, Glob, Bash, PowerShell`
- tester: `Read, Grep, Glob, Bash, PowerShell`
- reviewer: `Read, Grep, Glob, Bash, PowerShell`

Every subagent body consistently states: on start, read `.claude/team-state/MISSION.md` for context → do only its own job → **return a structured summary** (don't write the ledger).

---

## 5. How the `/team` command (Lead's orchestration playbook) works

Command frontmatter: `description` / `argument-hint: <task description> | continue [--checkpoints] [--report] [--plan-only]` / `allowed-tools: Read, Write, Edit, Grep, Glob, Bash, PowerShell, TodoWrite, Agent`.

The body makes the main model act as the Lead, parse arguments from `$ARGUMENTS`, and execute:
- **Arguments**: `continue` = resume from the ledger; `--checkpoints` = pause for confirmation at each stage; `--report` = a one-line note after each delegation; `--plan-only` = stop after planning + plan review; default = auto-loop to completion.
- **S0 Ready**: ensure `.claude/team-state/` exists (if not, create per the "Ledger initial structure" built into the end of the command, **no external template path needed**); for `continue`, read the whole ledger first.
- **S1 Charter**: write `MISSION.md` (goal/hard constraints/DoD/out-of-scope); **auto-read the target project root's `CLAUDE.md`/`AGENTS.md` and excerpt project constraints in**.
- **S2 Research**: delegate `explorer`, conclusions land in `JOURNAL.md`.
- **S3 Planning**: delegate `planner`, ordered steps written to `BACKLOG.md`.
- **S3.5 Plan review (gate)**: for medium/large tasks, before implementing, delegate `reviewer` in plan-review mode over `BACKLOG.md` (missing steps / wrongly-split tightly-coupled changes / reuse pointers that don't exist / constraint violations); blocking-level → back to the planner to re-plan. `--plan-only` stops here. (Also: right after S1, **task sizing** routes trivial tasks down a fast path that skips explorer/planner and S3.5.)
- **S4 Main loop**: for each unfinished item → `developer` implements → `tester` verifies (on failure, hand back the evidence to fix, **at most 3 retries per step**, still failing → stop and ask the user) → `reviewer` reviews the diff (blocking-level → fix) → Lead records `JOURNAL`/`DECISIONS`, marks done.
- **S5 Wrap-up**: summarize to the user, leave the ledger in its latest state for resumption; **no auto-commit/deploy by default**.
- **Must-stop-and-ask situations** (even in auto mode): ambiguous requirement / destructive or irreversible operation / repeated failures / needing to expand scope or add a dependency / touching secrets, privacy, or spending money.

**The 4 ledger files** (under the target project's `.claude/team-state/`, only the Lead writes):
`MISSION.md` (constitution) · `BACKLOG.md` (ordered tasks + status todo/doing/done/blocked) · `JOURNAL.md` (append-only per-round log) · `DECISIONS.md` (ADR-lite decisions + rationale).

---

## 6. Current status & git situation (at handoff)

- The framework is a **standalone repo** (moved out of its original host project), being published as a **public GitHub repo named `multiagent-kit`** so others can use it. The whole framework was rewritten into English for this release.
- **Genericity verified**: grepped the whole framework for business terms / URLs / secrets — **zero hits**. The framework contains nothing tied to any specific project.
- A **local install copy** may remain inside the original host project (`.claude/agents/*` + `.claude/commands/team.md`), only for trying `/team` there. That's a separate copy from this standalone repo — the two are independent and don't affect each other.

> Publishing: run `git init && git add . && git commit` in the repo, then create the remote and push (e.g. `gh repo create <name> --public --source . --push`). **Don't commit/push without the user's say-so.**

---

## 7. Known limitations / open questions

1. **`/team` is "model-driven", not "script-driven"**: the Lead follows the playbook, so reliability depends on how well the model follows the protocol. For heavy / very-large-fanout tasks, a **deterministic** orchestration variant based on a Workflow script could be built to coexist in the future.
2. **New commands/subagents require a session restart** to be scanned — this is a Claude Code mechanism, documented and warned about, but still a common first-use confusion.
3. **Plugin-install namespacing**: installed as a plugin, subagent names may become `multiagent-kit:planner`; `/team` currently uses bare names, so project-level / user-level install is the least fuss.
4. **Ledger in git**: `.claude/team-state/` is tracked by the target project's git by default (good for cross-machine resumption); to keep it out of the repo, add it to `.gitignore` yourself.
5. **No parallelism**: the backlog is advanced serially by default; parallel development (worktree isolation) is not built in yet.
6. **Conservative frontmatter fields**: research surfaced stronger fields (permissionMode, maxTurns, hooks, skills, isolation, etc.) with version uncertainty; the framework **deliberately uses only stable fields** for now; it can be enhanced once they're confirmed stable.
7. **Language**: the framework prompts are now in English. (They used to be Chinese; the English release makes it usable in international/English-speaking projects.)

---

## 8. Roadmap (future work — pick up from here)

> Before doing any item, read the hard constraints in `CLAUDE.md`; confirm structural changes with the user; when done, update `README.md` and this roadmap.

**A. Role / capability extensions**
- [ ] Optional roles `scribe` (dedicated to maintaining the ledger/docs/project memory), `integrator` (build gate + commit/deploy per project convention), `architect` (produce a design before big changes). Make them pluggable, without changing the core-5 default.
- [ ] Allow **per-role `model`/`effort`** (e.g. planner/reviewer on a higher reasoning tier, developer on the normal tier) — needs confirming these fields are stable in the target CC version first.

**B. Orchestration enhancements**
- [ ] **Parallel mode**: independent backlog items developed in parallel with git worktree isolation, then merged; `/team <task> --parallel`.
- [ ] **Deterministic variant**: for large-fanout tasks (bulk migration/audit/multi-point fixes), provide a Workflow-script orchestrator coexisting with the model-driven `/team`, choosing one by task size.
- [x] **`--plan-only` / dry-run**: produce only the `BACKLOG` + plan review, no implementation, for the user to review first. **(Done, see §10)**
- [ ] **`/team status`**: print the current ledger summary (progress, blockers, next step) for a quick overview anytime.

**C. Robustness**
- [ ] **Structured handoff between subagents** (an agreed JSON schema for returns) to reduce the Lead's parsing ambiguity.
- [ ] Optional **hooks**: `SubagentStop` auto-appends the log, `PreToolUse` intercepts destructive commands, upgrading "must stop and ask" from a prompt constraint to a hard constraint.
- [ ] Configurable **retry limit**, failure **escalation policy** (back to planner to re-plan rather than only back to developer to fix).

**D. Distribution / engineering**
- [ ] Flesh out the plugin path: end-to-end verification of `/plugin` install + namespacing notes.
- [x] Add `LICENSE`; consider `CHANGELOG.md`, version management; possibly a plugin-marketplace entry.
- [ ] Add an **example project + smoke-test script**, running "install → restart → `/team` → `continue`" end-to-end and leaving a trace.
- [x] i18n: an English version of the agents/commands. (Done — this release.) Future: make prompts adapt to the target project's language.

**E. Documentation**
- [ ] Add a GIF / example session record to the README so people can see at a glance what a `/team` run looks like.

---

## 9. How to continue (action guide for the next session)

1. First read `CLAUDE.md` (constraints) + this file (state and roadmap) + `README.md` (user's view), and if needed the actual contents of `commands/team.md` and each `agents/*.md`.
2. Confirm with the user "which roadmap item to advance this time / or a new request".
3. Respect the hard constraints (generic, no heavy dependencies, cross-OS, stable fields only, Lead-exclusive ledger, subagents without Agent, no auto-commit by default).
4. When done, update the README + this roadmap; **don't commit/push without the user's consent.**

---

## 10. This round's improvements (2026-07 — landed after a research + adversarial-review round)

A round of multi-agent research (Anthropic/Cognition/SWE-bench/METR + a "fixed tools, vary only the decomposition" fair comparison, arXiv 2511.04064) + skeptic/advocate/red-team passes led to landing the "evidence-supported and not-constraint-violating" improvements into the framework. Four items:

1. **S3.5 plan-review gate** — the highest-leverage one. Evidence: in 2511.04064, single agent 45.7% → adding a lightweight test loop 49.5% (+3.8pp) → **adding an upstream planning blueprint 27.7% (−18pp, nearly halved)**, the failure stemming from "a flawed blueprint propagating downstream"; Cognition likewise blames "context fragmentation + scattered implicit decisions". The framework originally spent its whole adversarial budget on line-by-line diffs, leaving "the decomposition that decides what code to write" undefended — and once the decomposition is wrong, it gets faithfully executed step by step, each step even "passes" locally, and the whole thing ends up wrong. Now medium/large tasks, before implementation, have `reviewer` adversarially pass over the BACKLOG in **plan-review mode** (missing steps / wrongly-split tightly-coupled changes / unreal reuse pointers / constraint violations); blocking-level → back to planner to re-plan. See `commands/team.md` S3.5, `agents/reviewer.md`.
2. **Task sizing / fast path (adaptive)** — Evidence: a fixed five-role pipeline is net overhead on small tasks and even harmful on tightly-coupled atomic changes (step isolation fights atomicity → false FAIL + retry deadlock). Now, after chartering, judge the size first: trivial/single-point takes the fast path (skip explorer/planner), tightly-coupled atomic changes are planned as "one atomic step", and only medium/large runs the full loop. See `commands/team.md` "Task sizing".
3. **Anti-reward-hacking hardening** — Evidence: reward hacking measured ≥30% in METR evaluations (faking tests, editing the scorer). Now the developer **must not delete/weaken existing tests** to pass; the tester must **confirm the tests actually ran** (command + real output + case count), marking skipped/emptied/weakened tests PARTIAL, not PASS. See `agents/developer.md`, `agents/tester.md`, `commands/team.md` S4.
4. **`--plan-only`** — go only through planning + plan review to produce the BACKLOG, then stop for the user to review.

**Deliberately still untouched**: no automatic "loop driver" was introduced (letting `/team` run round after round unattended) — that belongs to the "external harness" category, different from this framework's "model-driven, user gatekeeping at key points" positioning; if built, it should be an optional external orchestration layer, not baked into the core playbook (Claude Code's native `/goal`, `/loop`, and Stop hooks can already carry part of this).

> All changes used only Markdown, added no dependencies, are expressed cross-OS, keep the Lead exclusive over the ledger, keep subagents without Agent, and keep no-auto-commit by default — the hard constraints hold.
