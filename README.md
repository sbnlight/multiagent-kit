# multiagent-kit · a portable multi-agent collaboration framework

A small framework you can **drop into any project**: one **Lead agent** inside Claude Code orchestrates a team of specialists — **plan / explore / develop / test / review** — to iterate on a development task automatically, records the whole process as an on-disk ledger, and supports **long-thread resumption** (context survives even when the session is compacted).

> You were probably looking for a `--multiagent` switch that boots the whole pipeline. Claude Code has no such CLI flag; its equivalent is this framework's entry command **`/team <task>`**.
>
> ⚠️ **`/team` is not a built-in Claude Code command** — it's a **custom slash command** defined by this repo, whose "playbook" is the file `commands/team.md`. Once installed and after you restart the session, it's ready to use (see [Usage](#usage)).

---

## What it is (role map)

```
you ──/team <task>──▶  Lead (main session: orchestrate / gatekeep / keep the ledger; doesn't write business code itself)
                        │  delegates via the Agent tool ↓
        ┌───────────┬────────────┬────────────┬────────────┐
     planner     explorer     developer     tester      reviewer
   break down   read-only     write code   build+verify  adversarial
   into a plan   research                                  review
```

- **Lead**: lives in the main session (the very Claude that `/team` triggers). Responsible for breaking work down, delegating, deciding stop/go, and maintaining the ledger.
- **The 5 subagents**: each runs its own independent context and **hands only a summary of its conclusions back to the Lead**. They can't see each other's context — so "memory" lives in the ledger the Lead writes, not in conversation history.

---

## Requirements

- A version of Claude Code that supports **subagents** (`.claude/agents/*.md`) and **custom slash commands** (`.claude/commands/*.md`).
- Nothing else: the framework is pure Markdown + optional shell, works offline, and is cross-OS (PowerShell on Windows, Bash on *nix).

---

## Install

This repo (folder) is itself the **template source**. First get it locally:

```bash
git clone <this-repo-url> multiagent-kit   # or just download / copy the whole folder
```

Then "install" = put `agents/` and `commands/` where Claude Code can discover them — **pick one of three**. All of them need a **restart / new Claude Code session** to take effect (see "Usage · Prerequisite").

**① Project-level (recommended — zero install, travels with the repo)**
Copy `agents/*` and `commands/*` into the target project's `.claude/`:

```bash
# from the target project root
mkdir -p .claude/agents .claude/commands
cp /path/to/multiagent-kit/agents/*.md   .claude/agents/
cp /path/to/multiagent-kit/commands/*.md .claude/commands/
```
```powershell
# Windows PowerShell
New-Item -ItemType Directory -Force .claude\agents, .claude\commands | Out-Null
Copy-Item \path\to\multiagent-kit\agents\*.md   .claude\agents\
Copy-Item \path\to\multiagent-kit\commands\*.md .claude\commands\
```

**② User-level (shared across all projects)**
Copy the same files into `~/.claude/agents/` and `~/.claude/commands/` (Windows: `%USERPROFILE%\.claude\...`). Then `/team` works in any project.

**③ As a plugin**
This folder ships a `.claude-plugin/plugin.json`, so it can be installed as a plugin:
```
/plugin install ./multiagent-kit
```
> Note: installed as a plugin, subagent names may be namespaced (e.g. `multiagent-kit:planner`). If you hand-write a `subagent_type` in a custom command, project-level / user-level install with bare names (`planner`) is the least fuss. In day-to-day use you just run `/team` and the Lead delegates on its own — you don't have to think about naming.

`templates/` are reference ledger templates and **don't need to be copied** — the `/team` command has the same structure built in and will create the files on the fly if no template is found.

---

## Usage

### Prerequisite: make `/team` available
`/team` is a **custom command** defined by this repo (playbook = `commands/team.md`). To use it, two steps:
1. **Install** (see above): `commands/team.md` → `.claude/commands/`, `agents/*.md` → `.claude/agents/` (project-level or user-level both fine).
2. **Restart / open a new Claude Code session** — new commands and subagents are only scanned at session startup; typing `/team` in an **old** session right after install may not recognize it yet.
   - Verify: type `/` and check whether `team` shows up in the list, or just type `/team` and hit enter.

### Basic commands
```
/team <task description>       # default: auto-loop to completion
/team continue                 # resume from the last ledger (after a session break / compaction)
/team <task> --checkpoints     # pause at each stage and wait for your confirmation
/team <task> --report          # give a one-line progress note after each delegation
/team <task> --plan-only       # produce only the plan + plan review (BACKLOG), then stop for you to review
```

Examples:
```
/team add a "dark mode" toggle to the settings page and persist it
/team change the data-fetch polling to exponential backoff with a timeout
/team continue
```

### What a typical run looks like
You type:
```
/team add a dark-mode toggle to the settings page and persist it
```
The **Lead (the current session's Claude)** then automatically, in order:
1. **Charter** — writes the goal, hard constraints (auto-reads your project root's `CLAUDE.md`/`AGENTS.md`), and Definition of Done into `.claude/team-state/MISSION.md`.
2. **Research** — delegates `explorer` to read-only map the relevant files and reusable existing code.
3. **Plan** — delegates `planner` to produce ordered steps, written into `BACKLOG.md`.
3.5. **Plan review (key gate)** — for medium/large tasks, hands the `BACKLOG` to `reviewer` to adversarially review **the decomposition itself** (missing steps, tightly-coupled changes wrongly split into fragments, reuse pointers that don't actually exist), catching the sneakiest failure of all: a bad plan gets faithfully executed step by step, each step even "passes" locally, and the whole thing ends up wrong.
4. **Implement step by step** — for each step: `developer` writes code → `tester` runs build/verify → `reviewer` reviews the diff; on failure it auto-fixes (**at most 3 retries per step**). Verification is a hard gate, and the developer must not weaken tests to sneak through.
5. **Wrap-up** — summarizes for you what was done, the verification results, and which files changed. Closed the window midway? Next time `/team continue` picks up from the ledger.

**Adaptive routing**: trivial / single-point tasks (one line, config, typo) automatically take the "fast path" — skip research/planning, go straight to develop + verify, no full ceremony; tightly-coupled atomic changes that can't be split-and-verified independently aren't force-split into fragments that fail to compile. Only medium/large/unfamiliar tasks run the full loop.

You mostly don't have to do anything. **Autonomous by default, but it stops to ask you** when: the requirement is ambiguous / a destructive or irreversible operation is involved (deleting files, rewriting git history, touching the database or production) / the same step fails repeatedly / scope needs to grow or a new dependency is needed / secrets, privacy, or spending money are involved. Want it more conservative? Add `--checkpoints` so it pauses for your nod at each stage.

### FAQ
- **`/team` does nothing / isn't in the command list** → most likely the session wasn't restarted, or the files aren't in the right place (should be at `.claude/commands/team.md`).
- **The Lead didn't delegate to subagents** → confirm `.claude/agents/` really has the five `.md` files `planner/explorer/developer/tester/reviewer`; then reopen the session.
- **Want a different command name** (say `/multiagent`) → rename `commands/team.md` to `multiagent.md`; the command name = the file name.

---

## The ledger (key to long threads / compaction resilience)

Under the target project's `.claude/team-state/`, the Lead maintains four files (**only the Lead writes them**; subagents are read-only):

| File | Purpose |
|---|---|
| `MISSION.md` | Goal / hard constraints / Definition of Done (DoD) / out-of-scope |
| `BACKLOG.md` | Ordered task list + status (todo/doing/done/blocked) |
| `JOURNAL.md` | Per-round log (append-only): who did what, result, next step |
| `DECISIONS.md` | Key decisions + rationale (to avoid re-litigating) |

**Why it matters**: subagents don't share context, and the Lead's own conversation context may be compacted. The ledger is the **single source of truth** — the Lead reads it before acting each round, so even after a long gap or on a different machine, `/team continue` can resume from it precisely.

> The ledger is tracked by git by default (travels with the repo, good for cross-machine resumption). If you don't want it committed, add `.claude/team-state/` to your project's `.gitignore`.

---

## Customization

- **Change a role's behavior**: edit the prompt body of `.claude/agents/<role>.md`.
- **Add/remove a role**: add a `.claude/agents/<new-role>.md` (follow the existing files' structure: frontmatter + responsibilities + return format), then wire the Lead to delegate it in the `commands/team.md` flow.
- **Change the command name / trigger**: rename `commands/team.md` (e.g. to `multiagent.md` → `/multiagent`).
- **Change the default autonomy**: edit the "Argument parsing" and "When you must stop and ask" sections in `commands/team.md`.

---

## Portability & notes

- **Pure Markdown + optional shell**, no custom binaries, no third-party dependencies, works offline, cross-OS (PowerShell on Windows, Bash on *nix in the commands).
- **Project-agnostic**: the framework itself contains no business code / secrets / URLs. The Lead auto-reads the target project root's `CLAUDE.md` / `AGENTS.md` (if present) and folds those constraints into the MISSION.
- **Requires** a Claude Code version that supports subagents and custom slash commands.
- **Optional enhancements (not required by the framework)**: if your Claude Code supports git worktree isolation or Agent Teams, you can let parallel development run without conflicts — enable it per the official docs; the framework doesn't mandate it.
- Uses only **stable, documented** frontmatter fields (agents: `name`/`description`/`tools`; command: `description`/`argument-hint`/`allowed-tools`), not betting on experimental features.

---

## Directory layout

```
multiagent-kit/
├─ README.md                  # this file
├─ CLAUDE.md                  # top-level context for developing the framework itself
├─ LICENSE                    # MIT
├─ docs/
│  └─ DESIGN-AND-HISTORY.md   # full design notes + development history + roadmap
├─ .claude-plugin/
│  └─ plugin.json             # optional: plugin install metadata
├─ agents/                    # → copy into .claude/agents/
│  ├─ planner.md
│  ├─ explorer.md
│  ├─ developer.md
│  ├─ tester.md
│  └─ reviewer.md
├─ commands/                  # → copy into .claude/commands/
│  └─ team.md                 # entry point: /team
└─ templates/                 # ledger reference templates (optional; same is built into the command)
   ├─ MISSION.md
   ├─ BACKLOG.md
   ├─ JOURNAL.md
   └─ DECISIONS.md
```

---

## License

MIT — see [LICENSE](LICENSE).
