# Execution Loops Matrix

Companion to `mode-selection-guide.md`. That doc answers **"which loop should I pick?"**; this one answers **"how do the loops differ mechanically?"** so once you've picked one you know what it actually does.

Scope: the five end-to-end execution loops — `autopilot`, `ralph`, `team`, `ultrawork`, `ultragoal` — plus the two adjacent QA/research loops (`ultraqa`, `autoresearch`) that share plumbing.

## At a glance

| Skill        | Execution model                | Parallelism         | Persistence model                              | Verification gate                       | Artifacts on disk                       | Stops when                                                            |
| ------------ | ------------------------------ | ------------------- | ---------------------------------------------- | --------------------------------------- | --------------------------------------- | --------------------------------------------------------------------- |
| `autopilot`  | Sequential pipeline, phases    | None (single agent) | Conversation-scoped unless transitions to ralph| Architect/Critic at end of phase        | `.omc/plans/`, `.omc/specs/`            | All phases complete AND reviewer approves                              |
| `ralph`      | Self-referential retry loop    | Optional via ultrawork | Session-scoped state file + `progress.txt`     | Mandatory reviewer pass + deslop + re-test | `.omc/state/`, `.omc/prd.json`, `progress.txt` | All PRD stories `passes: true` AND reviewer approves                  |
| `team`       | N agents on shared task list   | Native Claude Code teams API (in-process) | Team task list shared across agents    | Per-task verification by team members   | `.omc/teams/<team>/`                    | All tasks claimed & completed                                         |
| `ultrawork`  | Parallel dispatch fan-out      | Multi-agent concurrent | Turn-scoped                                    | Caller-supplied (ralph/autopilot wrap it) | None by default                         | All parallel items return                                              |
| `ultragoal`  | Goal-ledger + checkpoints      | Single agent (artifact mode) or wraps ralph/team | `.omc/ultragoal/` durable across sessions | Goal evaluator (Claude `/goal` or custom) | `.omc/ultragoal/{goals,ledger,checkpoints,evidence}.md` | Goal condition evaluates true                                          |
| `ultraqa`    | Test → fix → repeat            | Single agent        | Turn-scoped                                    | Test/build/lint/typecheck pass          | None                                    | All selected checks pass (or user stops)                              |
| `autoresearch` | Evaluator-driven improvement | Single agent        | Run-dir scoped, resumable via `--resume <run-id>` | Strict evaluator contract               | `.omc/autoresearch/<mission>/<run-id>/` | Evaluator passes OR `--max-runtime` hit                                |

## Execution model detail

### `autopilot` — sequential phased pipeline
- Single Claude session walking idea → spec → plan → code → verify.
- Phases are deterministic; each phase can delegate to specialists.
- Will transition to `ralph` for guaranteed-completion stories.
- **Use when**: you want one agent owning the whole arc with phase-gated verification.

### `ralph` — self-referential retry loop
- Wraps `ultrawork` for parallel execution but adds: PRD-driven story tracking, `progress.txt` learnings, mandatory reviewer pass, mandatory deslop pass, post-deslop regression re-run.
- Session-scoped state survives compaction.
- **Use when**: task must complete with verified evidence; partial-credit "looks done" is unacceptable.

### `team` — N coordinated agents on shared task list
- Uses Claude Code's native teams API (in-process agents, shared task list).
- Each agent claims tasks, works in parallel, marks complete.
- **Use when**: task decomposes into 3+ independent units of work (e.g. "fix 47 lint errors", "implement 5 endpoints in parallel").

### `ultrawork` — parallel dispatch fan-out
- Pure execution engine. No PRD tracking, no reviewer gate.
- Fires N agent calls simultaneously; collects results.
- **Use when**: caller (ralph/autopilot/yourself) supplies verification; you just want parallel speed.

### `ultragoal` — durable goal ledger
- Persists `.omc/ultragoal/{goals,ledger,checkpoints,evidence}.md`.
- Two modes: artifact-only (no active loop) or wraps ralph/team.
- Designed to coexist with Claude Code's native `/goal`.
- **Use when**: work spans multiple sessions or you need checkpointed evidence of progress.

## Decision table by signal

| Signal                                                  | Pick                                                      |
| ------------------------------------------------------- | --------------------------------------------------------- |
| "Don't stop until it's actually done, with proof"       | `ralph`                                                   |
| "I have a vague product idea, build it end-to-end"      | `autopilot`                                               |
| "47 similar independent fixes"                          | `team N:executor`                                         |
| "Parallel speed, I'll verify myself"                    | `ultrawork`                                               |
| "Goal must persist across sessions with evidence trail" | `ultragoal`                                               |
| "Just keep running tests until they're green"           | `ultraqa`                                                 |
| "Improve this repo against an evaluator, bounded time"  | `autoresearch`                                            |

## Common confusions

### `autopilot` vs `ralph`
`autopilot` is the **breadth** pipeline (full arc, may end before final verification if reviewer defers). `ralph` is the **depth** loop (will not stop until every PRD story has `passes: true` and reviewer approves). `autopilot` internally transitions to `ralph` for guaranteed-completion work.

### `team` vs `ultrawork`
Both run things in parallel. Difference:
- `team` = agents share a task list and self-coordinate (native Claude Code teams API).
- `ultrawork` = caller pre-fans-out work items, no shared state between agents.

Use `team` when work is **similar but numerous** (each agent picks the next task off the list). Use `ultrawork` when work is **dissimilar and pre-decomposed** (each agent gets a specific assignment).

### `team` (native API) vs `omc-teams` (tmux)
- `team` runs agents in-process via Claude Code's teams API — lower overhead, no shell.
- `omc-teams` runs CLI workers (`claude`/`codex`/`gemini`) in tmux panes — process-isolated, visible, can mix providers.

Use `team` by default. Use `omc-teams` only when you specifically need process-level isolation or to mix Claude + Codex + Gemini in one team.

### `ultragoal` vs Claude Code `/goal`
`/goal` is Claude Code's native cross-turn loop with a single completion condition. `ultragoal` is the OMC wrapper that persists artifacts and can wrap ralph/team. Conflict policy when both are active: `refuse`, `adopt_existing`, or `artifact_only` — see `mode-selection-guide.md#goal-oriented-workflow-selection`.

## Anti-patterns

- **Don't** run `ralph` and `team` simultaneously on the same task — they'll fight over state files and the stop hook will get confused.
- **Don't** wrap `ultrawork` in `ralph` if the work is sequential — `ralph`'s own executor handles sequential work; adding `ultrawork` adds parallel overhead with no benefit.
- **Don't** use `ultragoal` as the only loop if you need verified completion — pair it with `ralph` or `team` for the execution layer.
- **Don't** use `autopilot` for "fix this one bug" — that's `ralph` with a single-story PRD, or just direct `executor` delegation.

## See also

- `mode-selection-guide.md` — which loop to pick
- `agent-tiers.md` — which agent tier to use inside a loop
- `verification-tiers.md` — how hard to verify
