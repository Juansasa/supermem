# selfim-task-extension: spec

Status: draft for approval · 2026-12-10

Statements attributed to the user are theirs. Everything marked **(my call)** was chosen by Claude and is open to correction.

## 1. Purpose

A Pi extension that tracks **tasks** so work can continue in a fresh session instead of being compacted. The user: "selfim-task-extension is something we can consider to track only tasks so it can be resumed without compaction", and "if we track what have been done, what is left compaction in my view is always incremental and tracked so new session can just start from what were left off".

It replaces Pi's **automatic** compaction with a checkpoint and an automatic restart. The user: "If extension is used it should override normal compaction so we avoid unnecessary compaction time waste", and "what i want is to interviene with the auto compaction so it pick selfim-task compaction over the default and auto start a new session with everything wired".

## 2. Relationship to other pieces

- **Independent of the selfim extension.** Either works alone. They connect only through Pi's inter-extension event bus (`pi.events`): this extension announces what happens to tasks, and the selfim extension records discrete facts about it if installed ([selfim-pi-extension spec](../../selfim-pi-extension/docs/spec.md)).
- **Independent of planners and ticketing systems.** A task can start from a ticket id passed in (headless) or from the user's prompt (interactive).
- **Different data rules from selfim:** this extension stores task **content** (goals, step titles, decisions), because resuming needs it. It keeps that content small and short-lived.

## 3. Overview

Detailed diagrams of the internals, the pipeline per Pi event and the data flow: [architecture.md](architecture.md).

```mermaid
flowchart LR
  subgraph PI["Pi session"]
    A["agent (LLM)"]
    subgraph TX["selfim-task-extension"]
      TOOLS["tools: task_plan · task_update<br/>task_step · task_note · task_view"]
      VIEW["plan view in context"]
      CK["checkpoint + restart<br/>(replaces auto-compaction)"]
      CMD["/selfim-task"]
    end
    A <--> TOOLS
    VIEW --> A
  end

  J[(".pi-tasks/&lt;task&gt;.jsonl<br/>plan + status events<br/>(working dir, git-excluded)")]
  G[("git<br/>commits with Task/Step trailers<br/>live status for uncommitted work")]
  BUS(["pi.events"])
  SELFIM["selfim extension<br/>(optional)"]

  TOOLS --> J
  CK --> J
  CK -- "new session + resume block" --> PI
  G --> CK
  J --> VIEW
  TX --> BUS --> SELFIM
```

## 4. Model

A **task** has one or more **goals**; a goal has **steps**. The LLM plans them and changes them as work goes. The user: "a task can have multiple steps and goals which llm can decide and plan so we can tick off".

| Element | Fields |
|---|---|
| task | `id` (ticket id when given, else generated, e.g. `T-7c2e`), `title`, `acceptance` (optional short list), `created_at`, `status` ∈ {open, done, dropped} |
| goal | `id` (`G1`…), `title`, `status` ∈ {open, done, dropped} |
| step | `id` (`S1`…), `goal`, `title`, `status` ∈ {left, doing, done, blocked, parked, dropped}, `order` |

## 5. Storage

### Where

`.pi-tasks/<task-id>.jsonl` in the **working directory** (the worktree root). The user: "it's best in the working directory". Added to `.git/info/exclude`, so it never shows in `git status`, diffs or PRs. Each worktree has its own tasks. The user: "task is short lived and the goal is to complete it within max several sessions".

### What: plan and status events only

The file is an append-only event log; current state is the replay. Git holds the work itself; nothing git knows is stored twice. The user: "with support for git and local jsonl so it can track both commited and uncommited tasks to minimize data it need to store and collect".

```json
{"t":"task","id":"T-142","title":"Add PDB to api chart","acceptance":["helm lint clean","PDB renders"],"ts":1765360800000,"sid":"s_7f3a91"}
{"t":"plan","goals":[{"id":"G1","title":"PDB renders and lints"},{"id":"G2","title":"docs updated"}],"by":"agent"}
{"t":"update","op":"add_step","goal":"G1","step":"S1","title":"add templates/pdb.yaml","by":"agent"}
{"t":"step","step":"S1","status":"doing","sid":"s_7f3a91"}
{"t":"step","step":"S1","status":"done","evidence":{"commit":"3f2a1c"}}
{"t":"step","step":"S2","status":"done","evidence":{"files":["values.yaml"]}}
{"t":"update","op":"park","step":"S5","by":"user","reason":"HPA later, PDB first"}
{"t":"note","kind":"decision","q":"where do chart defaults live","choice":"values.yaml"}
{"t":"checkpoint","reason":"auto_compaction","ctx_pct":0.78,"head":"3f2a1c","dirty":["values.yaml"],"next":"S3","sid":"s_7f3a91"}
{"t":"resume","sid":"s_8b20e4","from":"checkpoint"}
{"t":"done","sid":"s_8b20e4"}
```

| Event `t` | Fields |
|---|---|
| `task` | `id`, `title`, `acceptance?`, `ticket?`, `ts`, `sid` |
| `plan` | `goals[]` (initial plan), `by` |
| `update` | `op` (§6), target ids, new values, `by` ∈ {user, agent}, `reason?` |
| `step` | `step`, `status`, `evidence?` (`commit` or `files` or `check`), `sid` |
| `note` | `kind` ∈ {decision, blocker, question, failure}, short fields |
| `checkpoint` | `reason` ∈ {auto_compaction, early_restart, manual}, `ctx_pct`, `head`, `dirty[]`, `next`, `sid` |
| `resume` | `sid`, `from` ∈ {checkpoint, command, startup} |
| `done` / `drop` | `sid`, `reason?` |

Every line carries `ts` and `v` (format version). Field values are short (titles ≤ 120 chars, notes ≤ 300) **(my call)**.

### Git

- **Committed work:** commits made for a step carry trailers `Task: T-142` and `Step: S1`. The agent is told to include them (in the plan view), and a `tool_call` hook on `git commit` appends them when missing (Pi lets the hook rewrite the bash command before it runs). Commits it can't parse safely (`--amend`, editor commits, unusual quoting) are left alone. No `.git/hooks` are installed, so nothing clashes with husky or a custom hooks path **(my call)**.
- **Uncommitted work:** read live with `git status --porcelain` and `git diff --stat` at checkpoint and resume time; only file names are stored in the checkpoint event.
- **Nothing else** from git is copied; the resume block reads `git log` since the task started when needed.

## 6. What the LLM sees and does

### Plan view (always in context)

A compact view, refreshed after each change, capped at about 20 lines **(my call)**:

```
Task T-142 · goal G1 (1 of 2) · step S3 of 4
✔ S1 add templates/pdb.yaml (3f2a1c)   ✔ S2 minAvailable (uncommitted)
◐ S3 helm lint + template clean        ○ S4 README section   ⏸ S5 HPA (parked)
```

### Tools

| Tool | Does |
|---|---|
| `task_plan` | create the task's goals and steps (first plan, or a full re-plan) |
| `task_update` | change the plan, one operation per call: `add_step`, `edit_step`, `reorder`, `drop_step`, `park`, `unpark`, `split`, `merge`, `add_goal`, `edit_goal`, `drop_goal`, `switch_focus`; with `by` and `reason` |
| `task_step` | set a step's status: `doing`, `done` (with evidence), `blocked` (with reason) |
| `task_note` | record a decision, blocker, question or failure |
| `task_view` | full plan and history on demand |

The user: "this should be exposed to llm so it can decide how to update each if the user steer away from intended plan which is a common occurence".

### Steers

The user: "an injected command when sterring message arrive + 'update plans if needed, if not prompt user for decision' would be enough".

Every user prompt while a task is active counts as a possible steer; there is no detector to tune. The prompt that starts the task, and prompts with no active task, are left alone. The extension adds one line with the prompt:

> User input during task `<id>`: update the plan with `task_update` if this changes it; if unsure, ask the user before continuing.

- **The agent decides.** Nothing is blocked and no reply is forced.
- **Headless:** no user to ask, so the agent records the question with `task_note` and follows its best reading **(my call)**.
- **Measured, not enforced:** a `steer` bus event says whether the prompt was followed by a `by: user` plan change before the run ended. If agents turn out to ignore the line, the fallback is to enforce it (block the first non-`task_*` tool call once) **(my call)**.

Every plan change records `by: user | agent`; nothing is deleted, so parked and dropped steps stay visible.

### Done needs evidence

`task_step done` requires evidence: a commit, changed files, or a passing check. The extension **verifies** it with cheap script checks: the commit exists (`git cat-file`), the files really changed (`git status`/`diff`), or the check maps to a recorded tool result with exit code 0 in this task's sessions. Otherwise the step is marked done but flagged `unverified` in the plan view **(my call)**.

### Injections and settings (configurable without a release)

Follows [standard S-1](../../pi-extension-standards.md#s-1--agent-facing-text-and-tunables-are-data-not-code): the code decides when each injection fires; wording, structure, channel and numbers come from `templates.json`. Built-in defaults ship in the package; overrides in `~/.pi/selfim-task/templates.json` (user) and `.pi/selfim-task/templates.json` (project) **(my call)**.

| Template | Fires | Placeholders | Default channel |
|---|---|---|---|
| `plan_view` | each run while a task is active; refreshed after each change | `task_id`, `goal`, `goal_n`, `goals_total`, `steps`, `current_step`, `parked`, `unverified` | `message` |
| `steer` | user prompt while a task is active (not the starting prompt) | `task_id`, `current_step` | `prompt_suffix` |
| `steer_headless` | same, in headless runs | `task_id`, `current_step` | `prompt_suffix` |
| `resume` | first run of a session started by a restart or `/selfim-task resume` | `task_id`, `goal`, `steps`, `next_step`, `git_log`, `uncommitted`, `decisions`, `last_failure` | `message` |
| `plan_current_ask` | before a restart, when the plan isn't current | `task_id`, `current_step` | `message` |
| `unverified` | `task_step done` whose evidence couldn't be verified | `step`, `evidence` | tool result |
| `abandoned` | session start with a task untouched for `abandoned_days` | `task_id`, `title`, `days` | `message` |

| Setting | Default |
|---|---|
| `early_restart_pct` | 70 |
| `abandoned_days` | 7 |
| `resume_git_log_max` | 20 commits |
| `resume_decisions_max` | 5 |

Every injection's bus event carries `{template, version, hash, channel, chars}`.

## 7. Checkpoint and restart (replaces auto-compaction)

```mermaid
sequenceDiagram
  autonumber
  participant Pi as Pi
  participant TX as task extension
  participant Git as git
  participant New as new Pi session

  Pi->>TX: turn_end (context over early-restart threshold)
  TX->>TX: plan current? if not, ask the agent once to update it
  TX->>Pi: end the run at this boundary
  Note over Pi,TX: if Pi tries to auto-compact first (threshold): cancel.<br/>Overflow: allowed as a safety net.
  Pi->>TX: agent_settled
  TX->>Git: read HEAD, status, diff --stat
  TX->>TX: write checkpoint event
  TX->>Pi: sendUserMessage("/selfim-task resume <id>")
  Pi->>TX: command handler
  TX->>New: newSession(parentSession, setup: resume block)
  New->>TX: session_start
  Note over New: selfim (if installed) adds its rules and index as usual
  New->>New: agent continues with the next step
```

**Mechanism (from Pi's docs):** cancelling a compaction doesn't stop a running agent, and a new session can only be started from a command (`ctx.newSession`), not from an event handler (it can deadlock). So the restart always happens **between runs, at a turn boundary, never mid-turn (my call)**:

1. At `turn_end`, when context use passes the **early-restart threshold** (default 70% **(my call)**), the turn's work is already persisted. If the plan isn't current, the extension asks the agent once to update it (`task_update` / `task_step`), then ends the run.
2. On `agent_settled` (the safe point: messages sent there are deferred until all handlers finish), it writes the checkpoint and sends itself `/selfim-task resume <id>` via `pi.sendUserMessage(..., { expandPromptTemplates: true })`.
3. The command handler calls `ctx.newSession` with `parentSession`, appends the resume block in `setup`, and starts the agent with `withSession`. Only plain data (the task id) crosses over; old `pi`/`ctx` objects are dead after the switch.
4. In the interactive terminal this happens **without asking the user**, as decided ("auto start a new session with everything wired").

| Trigger | Behaviour |
|---|---|
| **early restart** (the real mechanism) | as above. While a task is active, the extension raises Pi's `compaction.reserveTokens` for the session so Pi's own threshold sits above the early-restart threshold and rarely fires **(my call; verify the setting can be adjusted at runtime, else document it as a required setting)** |
| **Pi auto-compaction, threshold** | cancelled; the run is ended at the next turn boundary and the restart happens on `agent_settled` |
| **Pi auto-compaction, overflow** | **not cancelled**: cancelling an overflow compaction drops the failed turn's work with no retry. Pi compacts as a safety net; the next `turn_end` then restarts properly |
| **manual `/compact`** | untouched; Pi compacts as usual. The user: "I think we can leave /compact as is" |
| no step boundary before the threshold | the turn boundary is enough; the checkpoint records the step as `doing` with the files touched |

**Headless contract (my call):**

| Mode | Restart |
|---|---|
| RPC | in-process, the same command route as interactive |
| print / JSON | the extension writes the checkpoint and a marker `.pi-tasks/<id>.restart`, and lets Pi exit normally (it can't set an exit code there). Whatever started Pi checks for the marker and runs Pi again with the same task id (`SELFIM_TASK` env var or flag), then the marker is removed |

**With the selfim extension installed:** while a task is active, this extension owns context limits. It announces `context_owner: task` on the event bus at session start and when a task becomes active; selfim's `context` module backs off for that session **(my call)**.

## 8. `/selfim-task`

The user: "extension need to support /selfim-task to allow user to select task to resume from if it cant be done automatically after compaction".

| Command | Does |
|---|---|
| `/selfim-task` | list this worktree's tasks: current goal and step, done/left counts, last activity, uncommitted files; pick one to resume, or start new, or drop |
| `/selfim-task resume <id>` | resume a task in a new session with the resume block |
| `/selfim-task new [title]` | start a task (the agent plans it on the first prompt) |
| `/selfim-task done` / `drop <id>` | close a task |
| `/selfim-task preview <template>` | render a template against the current task, with channel, size and source layer, without injecting it |

If the automatic resume can't tell which task to continue (several open, or none linked to the session), the new session shows the list instead of guessing.

## 9. Lifecycle

| Stage | What happens |
|---|---|
| created | from a ticket id passed in, `/selfim-task new`, or when the agent starts planning multi-step work and calls `task_plan` (the tool description says when to). No question is asked in every session **(my call)** |
| active | resumed across a few sessions via checkpoints; no compaction |
| done | all goals done or the user closes it. Optional summary (goals, steps, decisions) offered for the last commit message or PR description. Announced on the event bus. Then the JSONL is deleted |
| abandoned | untouched for N days (default 7 **(my call)**): flagged at the next session start in that worktree, to resume or drop |

## 10. Events on the bus (for selfim or anything else)

Discrete facts only: `task_started`, `plan_changed {op, by}`, `step_done {evidence_kind}`, `steer {plan_changed, asked_user}`, `checkpoint {reason, ctx_pct}`, `restarted`, `resumed {from, steps_redone}`, `task_done {goals, steps, replans, user_steers, sessions}`, `task_dropped`. selfim can measure resume quality from these (e.g. steps redone after a resume, time to first progress).

## 11. Robustness

- Fail open: an error never blocks the agent; worst case, Pi's own compaction runs.
- Appends are single small writes; a torn last line is skipped on replay.
- The replay tolerates unknown event types (forward compatibility).
- One active task per session; several open tasks per worktree are allowed.
- **No active task means normal Pi:** auto-compaction works as usual and the extension stays quiet apart from `/selfim-task`.

## 12. Out of scope

Syncing tasks to a ticketing system, team-visible tasks, the selfim extension's learning, any planner.

## 13. To verify at build time

- Whether `compaction.reserveTokens` can be raised per session at runtime, or must be documented as a required setting.
- Whether the new session keeps the same model and settings automatically (not documented for `ctx.newSession`); test it.
- Ending a run cleanly at `turn_end` once the plan is current (abort vs. letting the run finish naturally).
- Parsing `git commit` command lines for trailer injection (`-m`, `-F`, heredocs).
- Which Pi hooks support each template channel (`before_agent_start` for `system` and `message`, `input` for `prompt_suffix`), and whether `.pi/` is safe for project-level extension files.

## 14. Calls made by Claude

1. Task id from ticket or generated (`T-xxxx`).
2. Event formats and field length limits.
3. Git trailers `Task:` / `Step:`, appended by a `tool_call` hook when missing.
4. Plan view capped at about 20 lines (template `max_lines`).
5. Steer line on every user prompt during an active task (no detector); headless records the question as a note; enforcement only as a fallback.
6. Done requires evidence, otherwise flagged unverified.
7. Early restart at 70% context, at a step boundary (setting `early_restart_pct`).
8. Abandoned after 7 days (setting `abandoned_days`).
9. A task starts from a ticket, `/selfim-task new`, or the agent's `task_plan`; no per-session question.
10. Restart only between runs, at a turn boundary, via the command route; automatic in interactive mode.
11. Overflow compactions are not cancelled (safety net).
12. Headless contract: RPC in-process; print/JSON via a restart marker.
13. This extension owns context limits while a task is active; selfim's context module backs off.
14. Evidence for done is verified by script checks.
15. Git trailers only via the `tool_call` hook; no `.git/hooks`.
16. Template and setting paths `~/.pi/selfim-task/` and `.pi/selfim-task/`; the template ids, placeholders and default channels in §6.
