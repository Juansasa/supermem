# selfim-task-extension: spec

Status: draft for approval · 2026-12-10

Statements attributed to the user are theirs. Everything marked **(my call)** was chosen by Claude and is open to correction.

## 1. Purpose

A Pi extension that tracks **tasks** so work can continue in a fresh session instead of being compacted. The user: "selfim-task-extension is something we can consider to track only tasks so it can be resumed without compaction", and "if we track what have been done, what is left compaction in my view is always incremental and tracked so new session can just start from what were left off".

It replaces Pi's **automatic** compaction with a checkpoint and an automatic restart. The user: "If extension is used it should override normal compaction so we avoid unnecessary compaction time waste", and "what i want is to interviene with the auto compaction so it pick selfim-task compaction over the default and auto start a new session with everything wired".

Steps (subtasks) are the main unit. The user: "We need to treat the subtasks and management of subtask first citizen backed by its recorded data and report to the user concisely without puluting the context".

## 2. Relationship to other pieces

- **Independent of the selfim extension.** Either works alone. They connect only through Pi's inter-extension event bus (`pi.events`): this extension announces what happens to tasks, and the selfim extension records discrete facts about it if installed ([selfim-pi-extension spec](../../selfim-pi-extension/docs/spec.md)).
- **Independent of planners and ticketing systems.** A task can start from a ticket id passed in (headless) or from the user's prompt (interactive).
- **Different data rules from selfim:** this extension stores task **content** (goals, step titles, decisions, file names), because resuming needs it. It keeps that content small and short-lived.

## 3. Overview

Detailed diagrams of the internals, the pipeline per Pi event and the data flow: [architecture.md](architecture.md).

```mermaid
flowchart LR
  subgraph PI["Pi session"]
    A["agent (LLM)"]
    U["user (TUI)"]
    subgraph TX["selfim-task-extension"]
      TOOLS["tools: task_plan · task_update<br/>task_step · task_note · task_view"]
      REC["step recorder<br/>activity → current step"]
      VIEW["plan view (small)"]
      UI["widget · footer · notify<br/>/selfim-task report"]
      CK["checkpoint + restart<br/>(replaces auto-compaction)"]
    end
    A <--> TOOLS
    VIEW --> A
    UI --> U
  end

  J[(".pi-tasks/&lt;task&gt;.jsonl<br/>plan, step and record events<br/>(working dir, git-excluded)")]
  G[("git<br/>commits with Task/Step trailers<br/>live status for uncommitted work")]
  BUS(["pi.events"])
  SELFIM["selfim extension<br/>(optional)"]

  TOOLS --> J
  REC --> J
  CK --> J
  CK -- "new session + resume block" --> PI
  G --> REC
  G --> CK
  J --> VIEW
  J --> UI
  TX --> BUS --> SELFIM
```

## 4. Model

A **task** has one or more **goals**; a goal has **steps** (subtasks). The LLM plans them and changes them as work goes. The user: "a task can have multiple steps and goals which llm can decide and plan so we can tick off".

**Stored vs. derived:** only events are stored. Every state below is either set by an event or derived from events and live git; derived states are never written.

| Element | Stored fields | Derived |
|---|---|---|
| task | `id`, `title`, `head` (git commit at start), `ticket?`, `status` ∈ {open, done, dropped} | `active` (bound to a live session), `abandoned` (last event older than `abandoned_days`), progress counts |
| goal | `id` (`G1`…), `title`, dropped or not | `done`: every step of the goal is `done` or `dropped` (a `parked` step keeps it open) |
| step | `id` (`S1`…), `goal`, `title`, `done_when`, `order`, `status` | `current`, `verified`, its record (§4.2) |

### 4.1 Step states

| From | To | By |
|---|---|---|
| left | doing | `task_step doing`; at most one `doing` per task: setting another moves the previous one back to `left`, recorded |
| doing | done | `task_step done` with evidence; verified or not (§6.4) |
| doing | blocked | `task_step blocked` with a reason |
| blocked | doing | `task_step doing` |
| left, doing, blocked | parked | `task_update park` |
| parked | left | `task_update unpark` |
| any but done | dropped | `task_update drop_step` |
| done | doing | `task_step doing` again: counted as **redone** |

**Current step:** the `doing` step; otherwise the first `left` step of the focused goal, by order. It's used by the plan view, steers, checkpoints and the resume block.

**`done_when`**: what will count as evidence for this step, set when it's planned: `commit`, `files`, or `check:<command family>` (e.g. `check:helm.lint`). Task-level acceptance is replaced by this per-step field **(my call)**.

### 4.2 Step record (backed by recorded data)

While a step is `doing`, the extension attributes activity to it by itself, without the agent reporting anything:

| Recorded per step | Source |
|---|---|
| sessions, turns | session and turn events while `doing` |
| tool calls, failures (by error class) | `tool_execution_end` |
| files touched (names only) | write/edit tool calls; files in bash commands it can parse |
| commits | `Step:` trailers (§5.3) |
| checks run: command family + exit code | `tool_execution_end` for bash commands |
| tokens in/out | `message_end` usage |
| redone count, blocked time | step events |

Activity while no step is `doing` goes to an **unassigned** counter. Unassigned file changes mean the plan isn't current (§9).

The record is kept in memory and written as one `record` line when the step changes status, at each checkpoint, and at session end, never per tool call. It holds counts, file names, commit shas and check results only.

### 4.3 Task states

| From | To | By |
|---|---|---|
| — | open | a ticket id passed in, `/selfim-task new`, or the agent's first `task_plan` |
| open | done | `/selfim-task done`, or the agent's `task_update complete` once all goals are done and no step is unverified (§4.4); in interactive mode the user confirms **(my call)** |
| open | dropped | `/selfim-task drop` |

When all goals are done, the plan view says so and suggests closing. On done or drop, the summary and bus statistics are computed first, then the task file is deleted.

### 4.4 Gates: who decides what

Every transition is a **gate**: a known moment with known data. The agent decides meaning; the extension checks what can be known for certain and briefs the agent just in time. The user: "leveraging the advanctage of each state gate".

| LLM decides | Extension owns |
|---|---|
| whether work needs a task; goals, steps, order, `done_when` | memory across sessions, counting, timing |
| that a step is done, and its evidence | verifying evidence against the step record and git |
| what a steer means for the plan | attribution (`by`), recording, persistence |
| why a step is blocked | when to restart (the agent can't judge its own context) |
| | what is in the agent's context (§6.5), reporting to the user |

| Gate | LLM decides | Extension checks / derives | Brief at the gate |
|---|---|---|---|
| **open** | whether the work needs a task (tool description says when) | id, `head`, activation; warns if an open task has a similar title | — |
| **plan** (`task_plan`) | goals, steps, order, `done_when` | every step has a checkable `done_when`; step count within `plan_steps_max` (else "group into goals"); rejects once if malformed | — |
| **left → doing** | which step | one `doing`; starts the step record; git status as baseline | `step_brief`: the step, its `done_when`, and its last failure or block reason if it was redone or blocked before |
| **doing → done** | that it's done, and the evidence | verifies (§6.4); **unverified: rejected once** with the exact gap, then accepted with `verified: false` | next step and its `done_when` (one line) |
| **doing → blocked** | why, and `kind` ∈ {needs_user, external, unknown} | `needs_user`: user notified (interactive) or question noted (headless) | — |
| **plan change** (`task_update`) | what changes, and why | sets `by`; a `done` step can't be dropped; weakening a `done_when` after a failed check is flagged and shown to the user | — |
| **steer** | whether and how the plan changes | trigger, attribution, outcome | steer line |
| **restart** | only updates the plan when asked | thresholds, timing, checkpoint, new session | `plan_current_ask` only with unassigned file changes |
| **resume** | continues from the current step | builds the resume block; checks it against git: HEAD moved, or a done step's files changed outside the task, gets a one-line note | resume block |
| **complete** | proposes closing | all goals done **and** no unverified steps, else lists what's open; user confirms (interactive) | — |

**Rules for every gate:**
- **No LLM inside the extension.** Checks are scripts over recorded data and git: deterministic, cheap, measurable.
- **Reject once, then flag.** One cheap self-correction per gate; an override is accepted, flagged, and visible to the user. Never a deadlock.
- **Brief at the gate, not all the time.** Guidance for a step appears when the step starts, not in the standing context.
- **Every rejection and override is recorded** (a `gate` line and bus event), so templates and thresholds can be tuned per gate.

**Active:** a task is active in a session only after a `resume` event with that session's id. At a normal startup with exactly one open task in the worktree, it's activated (`from: startup`); with several, the user gets the list; headless runs use the id passed in. If the task's last `resume` belongs to another session whose Pi process is still alive, the extension warns and doesn't take the task over.

## 5. Storage

### 5.1 Where

`.pi-tasks/<task-id>.jsonl` in the **working directory** (the worktree root). The user: "it's best in the working directory". Added to `.git/info/exclude`, so it never shows in `git status`, diffs or PRs. Each worktree has its own tasks. The user: "task is short lived and the goal is to complete it within max several sessions".

### 5.2 What: events only

The file is an append-only event log; current state is the replay. Git holds the work itself; nothing git knows is stored twice. The user: "with support for git and local jsonl so it can track both commited and uncommited tasks to minimize data it need to store and collect".

```json
{"t":"task","id":"T-142","title":"Add PDB to api chart","head":"9e01b7","ts":1765360800000,"sid":"s_7f3a91","v":1}
{"t":"resume","from":"startup","ts":1765360800100,"sid":"s_7f3a91","v":1}
{"t":"plan","goals":[{"id":"G1","title":"PDB renders and lints","steps":[{"id":"S1","title":"add templates/pdb.yaml","done_when":"commit"},{"id":"S3","title":"helm lint + template clean","done_when":"check:helm.lint"}]}],"by":"agent","ts":1765360801000,"sid":"s_7f3a91","v":1}
{"t":"step","step":"S1","status":"doing","ts":1765360802000,"sid":"s_7f3a91","v":1}
{"t":"step","step":"S1","status":"done","evidence":{"commit":"3f2a1c"},"verified":true,"ts":1765361400000,"sid":"s_7f3a91","v":1}
{"t":"record","step":"S1","turns":9,"tools":14,"fail":{"syntax":1},"files":["templates/pdb.yaml"],"commits":["3f2a1c"],"checks":[{"f":"helm.template","exit":0}],"tok_in":41200,"tok_out":3900,"ts":1765361400001,"sid":"s_7f3a91","v":1}
{"t":"steer","outcome":"plan_changed","ts":1765361500000,"sid":"s_7f3a91","v":1}
{"t":"update","op":"park","step":"S5","by":"user","reason":"HPA later, PDB first","ts":1765361501000,"sid":"s_7f3a91","v":1}
{"t":"note","kind":"decision","q":"where do chart defaults live","choice":"values.yaml","ts":1765361600000,"sid":"s_7f3a91","v":1}
{"t":"checkpoint","reason":"early_restart","ctx_pct":0.71,"head":"3f2a1c","dirty":["values.yaml"],"next":"S3","unassigned":{"files":0},"ts":1765362000000,"sid":"s_7f3a91","v":1}
{"t":"resume","from":"checkpoint","ts":1765362005000,"sid":"s_8b20e4","v":1}
{"t":"done","by":"user","ts":1765363000000,"sid":"s_8b20e4","v":1}
```

Every line carries `ts`, `sid` and `v`:

| Event `t` | Fields |
|---|---|
| `task` | `id`, `title`, `head`, `ticket?` (only when `id` was generated) |
| `plan` | `goals[]` with their steps (`id`, `title`, `done_when`), `by` |
| `update` | `op` (§6.2), target ids, new values, `by` ∈ {user, agent} (set by the extension, §6.3), `reason?` |
| `step` | `step`, `status`, `evidence?` (`commit`, `files` or `check`), `verified?`, `reason?` and `kind?` (blocked) |
| `gate` | `gate`, `step?`, `result` ∈ {rejected, overridden, flagged}, `why` (short) |
| `record` | `step` (or `unassigned`), the counts and lists of §4.2 since the previous `record` line for that step |
| `steer` | `outcome` ∈ {plan_changed, question_noted, none} |
| `note` | `kind` ∈ {decision, blocker, question, failure}, short fields |
| `checkpoint` | `reason` ∈ {step_boundary, early_restart, threshold_cancelled, user_resume}, `ctx_pct`, `head`, `dirty[]`, `next`, `unassigned` |
| `resume` | `from` ∈ {checkpoint, command, startup, env} |
| `done` / `drop` | `by`, `reason?` |

Field values are short (titles ≤ 120 chars, notes ≤ 300, file lists ≤ 50 names) **(my call)**.

### 5.3 Git

- **Committed work:** commits made for a step carry trailers `Task: T-142` and `Step: S1`. The agent is told to include them, and a `tool_call` hook on `git commit` appends them when missing (Pi lets the hook rewrite the bash command before it runs). Commits it can't parse safely (`--amend`, editor commits, unusual quoting) are left alone. No `.git/hooks` are installed, so nothing clashes with husky or a custom hooks path **(my call)**.
- **Uncommitted work:** read live with `git status --porcelain` and `git diff --stat` at checkpoint and resume time; only file names are stored.
- **Nothing else** from git is copied; the resume block and reports read `git log <task head>..HEAD` when needed.

## 6. What the agent sees and does

### 6.1 Plan view (small, in context)

The standing layer of the agent's context (§6.5): only what it needs to act: the current step, its `done_when`, the next steps, and counts. Full history comes from `task_view` on demand. The view is re-sent only when it changed since the agent last saw it **(my call)**:

```
T-142 · G1 1/2 · 2 of 4 done · ⚠ S2 unverified
▶ S3 helm lint + template clean (done when: check helm.lint)
next: S4 README section · parked: S5
```

### 6.2 Tools

| Tool | Does | Reply to the agent |
|---|---|---|
| `task_plan` | create the task's goals and steps with `done_when` (first plan, or a full re-plan) | one line: counts and the current step |
| `task_update` | change the plan, one operation per call: `add_step`, `edit_step`, `reorder`, `drop_step`, `park`, `unpark`, `split`, `merge`, `add_goal`, `edit_goal`, `drop_goal`, `switch_focus`, `complete`; with `reason` | one line: what changed, the current step |
| `task_step` | set a step's status: `doing`, `done` (with evidence), `blocked` (with reason) | one line: verified or not, the next step |
| `task_note` | record a decision, blocker, question or failure | `ok` |
| `task_view` | full plan and history, or one step's record (`task_view S1`), on demand | the full view (only when asked) |

The user: "this should be exposed to llm so it can decide how to update each if the user steer away from intended plan which is a common occurence".

### 6.3 Steers

The user: "an injected command when sterring message arrive + 'update plans if needed, if not prompt user for decision' would be enough".

Every user prompt while a task is active counts as a possible steer; there is no detector to tune. The prompt that starts the task, and prompts with no active task, are left alone. The extension adds one line with the prompt:

> User input during task `<id>`: update the plan with `task_update` if this changes it; if unsure, ask the user before continuing.

- **The agent decides.** Nothing is blocked and no reply is forced.
- **Attribution by the extension:** a plan change made while a steer is pending in the run is recorded `by: user`, otherwise `by: agent`. The agent only gives the reason.
- **Headless:** no user to ask, so the agent records the question with `task_note` and follows its best reading **(my call)**.
- **Recorded:** a `steer` line with its outcome (`plan_changed`, `question_noted`, `none`) at the end of the run. If agents turn out to ignore the line, the fallback is to enforce it (block the first non-`task_*` tool call once) **(my call)**.

Nothing is deleted, so parked and dropped steps stay visible.

### 6.4 Done needs evidence, verified from recorded data

`task_step done` requires evidence matching the step's `done_when`. The extension **verifies** it against what it recorded, not what the agent claims:

| Evidence | Verified when |
|---|---|
| `commit` | the commit exists (`git cat-file`) and is in the step's record (trailer or made while `doing`) |
| `files` | the files appear in the step's record and differ from the task's `head` (`git diff <head>`) |
| `check:<family>` | the step's record has that command family with exit code 0, after the step's last file change |

Otherwise the first attempt is rejected with the exact gap (e.g. "helm.lint not run since the last file change"). If the agent repeats it, the step is done with `verified: false`, shown as unverified to the agent and the user **(my call)**.

### 6.5 Context at step level

The user: "Ensure we disign so the agent always have just enough information for it's work at the subtask level so we dont polute the context".

The extension shapes what is **sent** to the model before each LLM call (Pi's `context` event: it changes the request, never the stored session). What the agent sees at any time:

| Layer | Content | In context |
|---|---|---|
| standing | task line, current step, its `done_when`, next steps, counts (the plan view) | always, ~3 lines |
| current step | everything since the step became `doing`: tool calls, outputs, failed attempts, notes | in full |
| done steps | each collapsed to one line from its record: `✔ S1 add templates/pdb.yaml · 3f2a1c · templates/pdb.yaml` | collapsed |
| user words | user prompts (including steers) and decisions (`task_note decision`) | kept verbatim, short |
| before the task | messages from before the task started, including other extensions' injected blocks | kept |
| on demand | full plan and history (`task_view`), a step's record (`task_view S1`), git, files | only when the agent asks |
| never | other tasks, reports, UI content, raw records | — |

- **When it collapses:** only at the **doing → done** gate, for that step's messages. Between gates the sent messages don't change, so the prompt cache holds; each step costs one cache break, at its end **(my call)**.
- **Kept inside a collapsed step:** user prompts and decision notes. Assistant text, tool calls and tool outputs are replaced by the one-line summary. Other extensions' messages inside the step (e.g. selfim warnings) collapse with it.
- **Nothing is lost:** the stored session is untouched. If a later step needs a detail, the agent re-reads the file or asks `task_view S<n>`.
- **Measured:** re-reads of files from collapsed steps are counted, to see whether collapsing removes something the agent still needs. `collapse_done_steps` turns it off.
- **Restart at a step boundary first:** when context passes `step_restart_pct` (default 50% **(my call)**) at a **done** gate, the restart happens there: the new session starts clean on the next step. `early_restart_pct` (70%) at any turn boundary stays as the backstop for a single step that grows too large.

## 7. Reporting to the user (outside the agent's context)

Pi's UI calls (`ctx.ui.setWidget`, `setStatus`, `notify`) and `pi.appendEntry` show things to the user **without sending them to the LLM**. All user reporting goes through them.

| Where | Shows | When |
|---|---|---|
| widget (above the editor) | goal and step list with status marks, unverified flags | on every plan or step change; cleared when no task is active |
| footer status | `T-142 · 2/4 · ▶ S3 · ctx 54%` | always while a task is active |
| notification | step done (verified or not), step blocked, restart, steer recorded as a plan change | on the event |
| session entry (`appendEntry`, not sent to the LLM) | one line per step done or blocked, so the session history shows progress | on the event |
| `/selfim-task report` | per step: status, evidence, verified, sessions, turns, failures, tokens, files; unassigned activity; time per goal | on request |

**Headless** (`ctx.hasUI` is false): no UI. The same report is written to `.pi-tasks/<id>.report.json` at each checkpoint and at done, and published on the bus, for whatever started Pi (the mediator) to pick up **(my call)**.

## 8. Injections, UI text and settings (configurable without a release)

Follows [standard S-1](../../pi-extension-standards.md#s-1--agent-facing-text-and-tunables-are-data-not-code): the code decides when each injection or report fires; wording, structure, channel and numbers come from `templates.json`. Built-in defaults ship in the package; overrides in `~/.pi/selfim-task/templates.json` (user) and `.pi/selfim-task/templates.json` (project) **(my call)**.

| Template | Fires | Placeholders | Default channel |
|---|---|---|---|
| `plan_view` | first run with an active task, then only when changed | `task_id`, `goal`, `goal_n`, `goals_total`, `done_n`, `steps_total`, `current_step`, `done_when`, `next_steps`, `parked`, `unverified` | `message` |
| `tool_reply` | each `task_*` tool result | `what`, `current_step`, `verified`, `next_step` | tool result |
| `steer` | user prompt while a task is active (not the starting prompt) | `task_id`, `current_step` | `prompt_suffix` |
| `steer_headless` | same, in headless runs | `task_id`, `current_step` | `prompt_suffix` |
| `resume` | first run of a session started by a restart or `/selfim-task resume` | `task_id`, `goal`, `steps`, `next_step`, `done_when`, `git_log`, `uncommitted`, `decisions`, `last_failure` | `message` |
| `step_brief` | left → doing gate | `step`, `title`, `done_when`, `last_failure`, `block_reason` | tool result |
| `step_collapsed` | one line per done step in the sent context | `step`, `title`, `commits`, `files`, `verified` | replaces the step's messages |
| `gate_reject` | a gate rejects once | `gate`, `step`, `why` | tool result |
| `plan_current_ask` | before a restart, when unassigned file changes exist | `task_id`, `current_step`, `unassigned_files` | `message` |
| `all_goals_done` | every goal derived done | `task_id` | `message` |
| `abandoned` | session start with a task untouched for `abandoned_days` | `task_id`, `title`, `days` | `ui` |
| `ui_widget`, `ui_status`, `ui_notify`, `report` | §7 | the step and task fields above, plus record counts | `ui` |

| Setting | Default |
|---|---|
| `step_restart_pct` | 50 (at a done gate) |
| `early_restart_pct` | 70 (at any turn boundary) |
| `collapse_done_steps` | on |
| `plan_steps_max` | 12 per goal |
| `abandoned_days` | 7 |
| `resume_git_log_max` | 20 commits |
| `resume_decisions_max` | 5 |
| `plan_view_next_max` | 3 steps |

Every injection's record carries `{template, version, hash, channel, chars}`.

## 9. Checkpoint and restart (replaces auto-compaction)

```mermaid
sequenceDiagram
  autonumber
  participant Pi as Pi
  participant TX as task extension
  participant Git as git
  participant New as new Pi session

  Pi->>TX: turn_end (context over early-restart threshold)
  TX->>TX: unassigned file changes? ask the agent once to update the plan
  TX->>Pi: end the run at this boundary
  Note over Pi,TX: if Pi tries to auto-compact first (threshold): cancel.<br/>Overflow: allowed as a safety net.
  Pi->>TX: agent_settled
  TX->>Git: read HEAD, status, diff --stat
  TX->>TX: write record lines + checkpoint event
  TX->>Pi: sendUserMessage("/selfim-task resume <id>")
  Pi->>TX: command handler
  TX->>New: newSession(parentSession, setup: resume block)
  New->>TX: session_start
  Note over New: selfim (if installed) adds its rules and index as usual
  New->>New: agent continues with the current step
```

**Mechanism (from Pi's docs):** cancelling a compaction doesn't stop a running agent, and a new session can only be started from a command (`ctx.newSession`), not from an event handler (it can deadlock). So the restart always happens **between runs, at a turn boundary, never mid-turn (my call)**:

1. At `turn_end`, when context use passes `early_restart_pct`, the turn's work is already persisted. If there are unassigned file changes, the extension asks the agent once to update the plan (`task_update` / `task_step`), then ends the run.
2. On `agent_settled` (the safe point: messages sent there are deferred until all handlers finish), it writes the open step records and the checkpoint, then sends itself `/selfim-task resume <id>` via `pi.sendUserMessage(..., { expandPromptTemplates: true })`.
3. The command handler calls `ctx.newSession` with `parentSession`, appends the resume block in `setup`, and starts the agent with `withSession`. Only plain data (the task id) crosses over; old `pi`/`ctx` objects are dead after the switch.
4. In the interactive terminal this happens **without asking the user**, as decided ("auto start a new session with everything wired"). The user sees a notification.

| Trigger | Behaviour | Checkpoint `reason` |
|---|---|---|
| **step boundary** (preferred) | at a doing → done gate with context over `step_restart_pct`: the run ends after the step is recorded; the new session starts clean on the next step | `step_boundary` |
| **early restart** (backstop) | as above. While a task is active, the extension raises Pi's `compaction.reserveTokens` for the session so Pi's own threshold sits above the early-restart threshold and rarely fires **(my call; verify the setting can be adjusted at runtime, else document it as a required setting)** | `early_restart` |
| **Pi auto-compaction, threshold** | cancelled; the run is ended at the next turn boundary and the restart happens on `agent_settled` | `threshold_cancelled` |
| **Pi auto-compaction, overflow** | **not cancelled**: cancelling an overflow compaction drops the failed turn's work with no retry. Pi compacts as a safety net; the next `turn_end` then restarts | `early_restart` |
| **`/selfim-task resume`** by the user | new session with the resume block | `user_resume` |
| **manual `/compact`** | untouched; Pi compacts as usual. The user: "I think we can leave /compact as is" | none |
| **quit without restart** | no checkpoint needed: open step records are written at session end, and the next resume rebuilds from the task file and live git | none |

**Headless contract (my call):**

| Mode | Restart |
|---|---|
| RPC | in-process, the same command route as interactive |
| print / JSON | the extension writes the checkpoint, the report file and a marker `.pi-tasks/<id>.restart`, and lets Pi exit normally (it can't set an exit code there). Whatever started Pi checks for the marker and runs Pi again with the same task id (`SELFIM_TASK` env var or flag), then the marker is removed |

**With the selfim extension installed:** while a task is active, this extension owns context limits. It announces `context_owner: task` on the event bus at session start and when a task becomes active; selfim's `context` module backs off for that session **(my call)**.

## 10. `/selfim-task`

The user: "extension need to support /selfim-task to allow user to select task to resume from if it cant be done automatically after compaction".

| Command | Does |
|---|---|
| `/selfim-task` | list this worktree's tasks: current goal and step, done/left counts, last activity, uncommitted files; pick one to resume, or start new, or drop |
| `/selfim-task resume <id>` | resume a task in a new session with the resume block |
| `/selfim-task new [title]` | start a task (the agent plans it on the first prompt) |
| `/selfim-task report [id]` | the per-step report (§7), shown to the user only |
| `/selfim-task done` / `drop <id>` | close a task |
| `/selfim-task preview <template>` | render a template against the current task, with channel, size and source layer, without injecting it |

If the automatic resume can't tell which task to continue (several open, or none linked to the session), the user gets the list instead of a guess.

## 11. Lifecycle summary

| Stage | Stored or derived | What happens |
|---|---|---|
| open | stored (`task` event) | created from a ticket id, `/selfim-task new`, or the agent's first `task_plan` (the tool description says when to). No question is asked in every session **(my call)** |
| active | derived (`resume` with a live session) | plan view, steers, step recording, UI and restarts run |
| abandoned | derived (last event older than `abandoned_days`) | flagged to the user at the next session start in that worktree, to resume or drop |
| done / dropped | stored | report and bus statistics computed, optional summary offered for the last commit message or PR description, then the task file, report file and marker are deleted |

## 12. Events on the bus (for selfim or anything else)

Discrete facts only: `task_started`, `plan_changed {op, by}`, `step_status {from, to, verified, evidence_kind}`, `steer {outcome}`, `gate {gate, result}`, `collapsed {step, msgs, chars_saved}`, `checkpoint {reason, ctx_pct}`, `restarted`, `resumed {from, steps_redone}`, `task_done {goals, steps, steps_verified, replans, user_steers, sessions, unassigned_files, per_step: [{turns, tools, fail, tok_in, tok_out, redone}]}`, `task_dropped`. selfim can measure resume quality (steps redone after a resume, time to first progress) and step cost from these.

## 13. Robustness

- Fail open: an error never blocks the agent; worst case, Pi's own compaction runs.
- Appends are single small writes; a torn last line is skipped on replay.
- The replay tolerates unknown event types (forward compatibility).
- One active task per session; several open tasks per worktree are allowed; a task held by another live session isn't taken over.
- **No active task means normal Pi:** auto-compaction works as usual and the extension stays quiet apart from `/selfim-task`.

## 14. Out of scope

Syncing tasks to a ticketing system, team-visible tasks, the selfim extension's learning, any planner.

## 15. To verify at build time

- Whether `compaction.reserveTokens` can be raised per session at runtime, or must be documented as a required setting.
- Whether the new session keeps the same model and settings automatically (not documented for `ctx.newSession`); test it.
- Ending a run cleanly at `turn_end` once the plan is current (abort vs. letting the run finish naturally).
- Parsing `git commit` command lines for trailer injection (`-m`, `-F`, heredocs), and file names from bash commands for step records.
- Which Pi hooks support each template channel (`before_agent_start` for `system` and `message`, `input` for `prompt_suffix`), and whether `.pi/` is safe for project-level extension files.
- That `appendEntry` entries and UI calls stay out of the LLM context in the pinned Pi version, and which UI calls are no-ops in RPC mode.
- The `context` event for collapsing: that a changed message list keeps the prompt cache from the first changed message on, how it interacts with Pi's own compaction, and how to map messages to a step span reliably (by tool-call ids between gate events).

## 16. Calls made by Claude

1. Task id from ticket or generated (`T-xxxx`).
2. Event formats and field length limits; `ts`, `sid`, `v` on every line.
3. Git trailers `Task:` / `Step:`, appended by a `tool_call` hook when missing; no `.git/hooks`.
4. Plan view small and re-sent only when changed; full view through `task_view`.
5. Steer line on every user prompt during an active task (no detector); `by` set by the extension; headless records the question as a note; enforcement only as a fallback.
6. `done_when` per step replaces task-level acceptance; done verified against the step's recorded data, otherwise flagged unverified.
7. Step activity attributed by the extension to the `doing` step; one `doing` at a time; unassigned activity counted and used as the "plan not current" signal.
8. Step records written on status change, checkpoint and session end, never per tool call.
9. Early restart at 70% context, at a turn boundary (setting `early_restart_pct`).
10. Abandoned after 7 days (setting `abandoned_days`), derived, never stored.
11. A task starts from a ticket, `/selfim-task new`, or the agent's `task_plan`; no per-session question.
12. Agent can complete a task once all goals are done; the user confirms in interactive mode.
13. Restart only between runs, at a turn boundary, via the command route; automatic in interactive mode.
14. Overflow compactions are not cancelled (safety net).
15. Headless contract: RPC in-process; print/JSON via a restart marker and a report file.
16. This extension owns context limits while a task is active; selfim's context module backs off.
17. User reporting only through Pi's UI and session entries, never through the agent's context.
18. Template and setting paths `~/.pi/selfim-task/` and `.pi/selfim-task/`; template ids, placeholders and default channels in §8.
19. Gates: reject once, then flag; no LLM inside the extension; brief at the gate; weakening a `done_when` after a failed check is flagged.
20. Context at step level: done steps collapsed in the sent context at their done gate (stored session untouched); user words and decisions kept verbatim.
21. Restart preferred at a step boundary over 50% context; 70% at any turn boundary as the backstop.
