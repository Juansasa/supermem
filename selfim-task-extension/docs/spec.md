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
      VIEW["task frame · plan outline<br/>step brief (small)"]
      UI["widget · footer · notify<br/>/selfim-task report"]
      CK["checkpoint + restart<br/>(replaces auto-compaction)"]
    end
    A <--> TOOLS
    VIEW --> A
    UI --> U
  end

  J[(".pi-tasks/&lt;task&gt;/<br/>log.jsonl · task.json · steps/*.json<br/>(working dir, git-excluded)")]
  G[("git<br/>commits with Task/Step trailers<br/>live status for uncommitted work")]
  BUS(["pi.events"])
  SELFIM["selfim extension<br/>(optional)"]

  TOOLS --> J
  REC --> J
  CK --> J
  CK -- "new session, activated" --> PI
  G --> REC
  G --> CK
  J --> VIEW
  J --> UI
  TX --> BUS --> SELFIM
```


### 3.1 Hook points

Six Pi events and one internal rule. Each does one job on data the store already has; merged where two points used the same data at the same moment.

| Name | Pi event | Job |
|---|---|---|
| **Activate task** | `session_start` | pick the task (§4.5), mark it active, check it against git; no rendering |
| **Build model context** | `context` (before each LLM call) | everything the model sees (§6.5): task frame, plan outline, step context, collapsed done steps, the activation note on the first call, the steer line on a new user message (§6.3). Rendered from the store, cached by `seq`; lives only in the request, never in the stored session |
| **Check tool call** | `tool_call` | `task_*` calls go through the gates (§4.4); `git commit` gets its trailers; a done gate over `step_restart_pct` signals a restart |
| **Record turn** | `turn_end` | the turn's assistant message and tool results → the doing step's record (§4.2); over `early_restart_pct` signals a restart |
| **Intercept compaction** | `session_before_compact` | threshold compaction is cancelled and signals a restart; overflow and manual are allowed |
| **Finish run** | `agent_settled` | steer outcome, step records flushed, a pending restart carried out (§9) |
| **Save on exit** | `session_shutdown` | safety flush for a session that ends mid-run |
| **Publish change** (internal) | every appended event | updates `task.json` and the step files, the UI (§7) and the bus (§12). No hook point does UI or bus work itself; the run summary is the events since the run started |

## 4. Model

A **task** has one or more **goals**; a goal has **steps** (subtasks). The LLM plans them and changes them as work goes. The user: "a task can have multiple steps and goals which llm can decide and plan so we can tick off".

**Stored vs. derived:** events in the log are the truth; the task and step files are views written from them (§5). Every state below is either set by an event or derived from events and live git; derived states are never written to the log.

| Element | Set by events | Derived |
|---|---|---|
| task | `id`, `title`, `purpose` (one line: why), `head` (git commit at start), `ticket?`, `status` ∈ {open, dropped}, task-scoped decisions | `concluded` (every step closed), `active` (bound to a live session), `abandoned` (last event older than `abandoned_days`), progress counts |
| goal | `id` (`G1`…), `title`, dropped or not | `done`: every step of the goal is `done` or `dropped` (a `parked` step keeps it open) |
| step | `id` (`S1`…), `goal`, `title`, `done_when`, `needs` (step ids), `order`, `status`, `evidence`, `result`, step-scoped notes | `current`, `verified`, its record (§4.2) |

**A step is a self-contained unit.** Everything needed to work on it, report it or hand it over is in its step file: what it is, what it needs, how it's judged done, what happened, and what it produced. The user: "perhaps it's best to store subtasks in a way that execution of task kept organized and is easy to send and manage".

| Field | Set by | Used for |
|---|---|---|
| `needs` | the agent, when planning | the step brief includes the `result` of each step it needs, and nothing else from those steps |
| `result` | the agent, at the done gate: one line on what the step produced (e.g. "PDB at templates/pdb.yaml; minAvailable from values.pdb.minAvailable") | the collapsed line in context, briefs of later steps, activation, report |

### 4.1 Step states

| From | To | By |
|---|---|---|
| left | doing | `task_step doing`; at most one `doing` per task: setting another moves the previous one back to `left`, recorded |
| doing | done | `task_step done` with evidence; verified or not (§6.4) |
| doing | blocked | `task_step blocked` with a reason |
| blocked | doing | `task_step doing` |
| left, doing, blocked | parked | `task_update park` |
| parked | left | `task_update unpark` |
| any but done | dropped | `task_update drop_step`, or the cascade below |
| done | doing | `task_step doing` again: counted as **redone** |

**Closed** = `done` or `dropped`. While the task is open, a done step can be reopened (redone); a dropped step can't (add a new step instead). Once the task closes, every step is final.

**Cascades:** dropping a goal drops its open steps (`reason: goal_dropped`); dropping the task drops every step that isn't closed (`reason: task_dropped`). Each is an explicit `step` event, so reports and statistics always end with every step done or dropped.

**Stuck** (derived, not a state): the task is open and every remaining step is `blocked`. In headless mode the run ends with the task open; the report and the bus list the blocks, and whatever started Pi decides.

**Current step:** the `doing` step; otherwise the first `left` step of the focused goal, by order. It's used by the plan outline, steers, checkpoints and activation.

**`done_when`**: what will count as evidence for this step, set when it's planned: `commit`, `files`, or `check:<command family>` (e.g. `check:helm.lint`). Task-level acceptance is replaced by this per-step field **(my call)**.

### 4.2 Step record (backed by recorded data)

While a step is `doing`, the extension attributes activity to it by itself, without the agent reporting anything:

| Recorded per step | Source |
|---|---|
| sessions, turns | Activate task and Record turn while `doing` |
| tool calls, failures (by error class) | Record turn: the turn's tool results |
| files touched (names only) | write/edit tool calls; files in bash commands it can parse |
| commits | `Step:` trailers (§5.3) |
| checks run: command family + exit code | Record turn: bash tool results |
| tokens in/out; assistant text chars | Record turn: the turn's assistant message (usage, length) |
| redone count, blocked time | step events |

Activity while no step is `doing` goes to an **unassigned** counter. Unassigned file changes mean the plan isn't current (§9).

The record is kept in memory and written as one `record` line (and into the step file) when the step changes status, at each checkpoint, and at session end, never per tool call. It holds counts, file names, commit shas and check results only.

### 4.3 Task states

| From | To | By |
|---|---|---|
| — | open | a ticket id passed in, `/selfim-task new`, or the agent's first `task_plan` |
| open | **concluded** (derived) | every step is closed: done or dropped. No call needed |
| concluded | open | the agent adds a step (`add_step`, `add_goal`, a re-plan), usually after the user asks for more |
| open, concluded | dropped | the agent's `task_update drop` with a reason |
| concluded, dropped | finalized | the folder is deleted (§11) |

**A task concludes by itself when all its steps are done.** The user: "the extension can conclude when all it's subtasks are done, if user want to continues it will start new subtasks until no more is needed from the supervision". There is no `complete` call: the task follows its steps. Unverified steps don't hold it open; they're listed in the run summary and the report.

**Dropping is the agent's decision.** The user: "selfim-task done or drop shouldnt be a command this is something llm have to decide or prompt user to decide". There is no close command and no confirmation dialog: the agent drops the task itself, or asks the user in the conversation first when that isn't clear from the work (the tool description says so).

**After conclusion:** the task stays active in the session. A follow-up prompt gets the steer line as usual: the agent adds steps to this task when the request continues it, or opens a new task when it's unrelated. In later sessions a concluded task isn't activated automatically; `/selfim-task resume <id>` reopens it. On done or drop, the summary and bus statistics are computed first, then the task folder is deleted.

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
| **open** | whether the work needs a task (tool description says when) | id, `head`; warns if an open task has a similar title; then activates it (`from: new`) | — |
| **plan** (`task_plan`) | purpose, goals, steps, order, `done_when`, `needs` | every step has a checkable `done_when`; `needs` point to existing steps without cycles; step count within `plan_steps_max` (else "group into goals"); rejects once if malformed | — |
| **left → doing** | which step | one `doing`; the steps it `needs` are done (else rejected once); starts the step record; git status as baseline | `step_brief`: the step, its `done_when`, the `result` lines of the steps it needs, its own notes (last failure, block reason) |
| **doing → done** | that it's done, the evidence, and the `result` line | verifies (§6.4); **unverified: rejected once** with the exact gap, then accepted with `verified: false`; a missing `result` is rejected once | next step and its `done_when` (one line) |
| **doing → blocked** | why, and `kind` ∈ {needs_user, external, unknown} | `needs_user`: user notified (interactive) or question noted (headless) | — |
| **plan change** (`task_update`) | what changes, and why | sets `by`; a `done` step can't be dropped; weakening a `done_when` after a failed check is flagged and shown to the user | — |
| **steer** | whether and how the plan changes | trigger, attribution, outcome | steer line |
| **restart** | only updates the plan when asked | thresholds, timing, checkpoint, new session | `plan_current_ask` only with unassigned file changes |
| **activate** (§4.5) | continues from the current step, or plans if there is no plan | renders whatever exists; checks it against git: HEAD moved, or a done step's files changed outside the task, gets a one-line note | `activation` |
| **conclude** (derived) | nothing: it follows from the last step closing | all steps closed → concluded; unverified steps listed | `concluded` line: what's done, what's unverified |
| **drop** | drops the task with a reason, or asks the user first | the reason is required; open steps are dropped by cascade; takes another task's id for an abandoned task | — |

**Rules for every gate:**
- **No LLM inside the extension.** Checks are scripts over recorded data and git: deterministic, cheap, measurable.
- **Reject once, then flag.** One cheap self-correction per gate; an override is accepted, flagged, and visible to the user. Never a deadlock.
- **Brief at the gate, not all the time.** Guidance for a step appears when the step starts, not in the standing context.
- **Every rejection and override is recorded** (a `gate` line and bus event), so templates and thresholds can be tuned per gate.

### 4.5 Activation: one state, entered one way

The user: "the difference in my mind is just what data/states exists in advance but they seems like same state".

Starting a new task, opening a session on an open task, and continuing after a restart are the same thing: a task becomes **active** in a session. There is one path, at `session_start` (or at the open gate for a new task), and it renders whatever data already exists; missing parts are left out.

| Data | New task | Startup, open task | After a restart |
|---|---|---|---|
| title, purpose, task decisions (task frame) | title only; purpose comes with the plan | ✔ | ✔ |
| plan and step files (plan outline) | none: the agent is asked to plan | ✔ | ✔ |
| current step and its brief | — | derived | the checkpoint's `next` |
| last checkpoint (dirty files, HEAD) | — | if one exists | ✔ |
| git check (`git_note`) | — | ✔ | ✔ |

**Which task:** the id carried over by a restart or `/selfim-task resume <id>`; the id from `SELFIM_TASK` or the flag (headless); at a normal startup the only open task in the worktree, or the list when there are several. A task whose last `activate` belongs to another session whose Pi process is still alive isn't taken over; the extension warns instead.

Each activation writes one `activate` event with `from` ∈ {new, startup, checkpoint, command, env}. A task is active in a session only after that event.

## 5. Storage

### 5.1 Where and layout

One folder per task in the **working directory** (the worktree root). The user: "it's best in the working directory". `.pi-tasks/` is added to `.git/info/exclude`, so it never shows in `git status`, diffs or PRs. Each worktree has its own tasks. The user: "task is short lived and the goal is to complete it within max several sessions".

```
.pi-tasks/T-142/
  log.jsonl        # append-only events: the source of truth and audit
  task.json        # view: header, purpose, task decisions, goals, step order, focus, status
  steps/S1.json    # view: one self-contained step
  steps/S3.json
  report.json      # headless only
  restart          # headless restart marker
```

A step file:

```json
{
  "id": "S3", "goal": "G1", "title": "helm lint + template clean",
  "done_when": "check:helm.lint", "needs": ["S1", "S2"],
  "status": "doing", "verified": null, "evidence": null, "result": null,
  "notes": [{"kind": "failure", "text": "lint: missing selector labels"}],
  "record": {"sessions": 1, "turns": 4, "tools": 6, "fail": {"syntax": 1},
             "files": ["templates/pdb.yaml"], "commits": [], "checks": [{"f": "helm.lint", "exit": 1}],
             "tok_in": 18200, "tok_out": 1400, "text_chars": 900},
  "seq": 41
}
```

- **The log is the truth:** append-only, safe against crashes. `task.json` and the step files are views, replaced atomically (write, then rename) after each change and stamped with the last applied `seq`. Missing or behind views are rebuilt from the log.
- **One owner:** changes go through the tools and commands only; hand edits to views are overwritten at the next rebuild.
- **Sending a step = rendering its file** through a template: the step brief, the collapsed line, a report row, or (headless) the file itself for a mediator or another worker. Parallel workers each owning one step file are out of scope now, but the layout doesn't block it.

### 5.2 What: events

Git holds the work itself; nothing git knows is stored twice. The user: "with support for git and local jsonl so it can track both commited and uncommited tasks to minimize data it need to store and collect".

```json
{"t":"task","id":"T-142","title":"Add PDB to api chart","purpose":"keep api available during node drains","head":"9e01b7","ts":1765360800000,"sid":"s_7f3a91","v":1}
{"t":"activate","from":"startup","ts":1765360800100,"sid":"s_7f3a91","v":1}
{"t":"plan","goals":[{"id":"G1","title":"PDB renders and lints","steps":[{"id":"S1","title":"add templates/pdb.yaml","done_when":"commit"},{"id":"S3","title":"helm lint + template clean","done_when":"check:helm.lint","needs":["S1","S2"]}]}],"by":"agent","ts":1765360801000,"sid":"s_7f3a91","v":1}
{"t":"step","step":"S1","status":"doing","ts":1765360802000,"sid":"s_7f3a91","v":1}
{"t":"step","step":"S1","status":"done","evidence":{"commit":"3f2a1c"},"verified":true,"result":"PDB at templates/pdb.yaml; minAvailable from values.pdb.minAvailable","ts":1765361400000,"sid":"s_7f3a91","v":1}
{"t":"record","step":"S1","turns":9,"tools":14,"fail":{"syntax":1},"files":["templates/pdb.yaml"],"commits":["3f2a1c"],"checks":[{"f":"helm.template","exit":0}],"tok_in":41200,"tok_out":3900,"ts":1765361400001,"sid":"s_7f3a91","v":1}
{"t":"steer","outcome":"plan_changed","ts":1765361500000,"sid":"s_7f3a91","v":1}
{"t":"update","op":"park","step":"S5","by":"user","reason":"HPA later, PDB first","ts":1765361501000,"sid":"s_7f3a91","v":1}
{"t":"note","kind":"decision","scope":"task","q":"where do chart defaults live","choice":"values.yaml","ts":1765361600000,"sid":"s_7f3a91","v":1}
{"t":"checkpoint","reason":"early_restart","ctx_pct":0.71,"head":"3f2a1c","dirty":["values.yaml"],"next":"S3","unassigned":{"files":0},"ts":1765362000000,"sid":"s_7f3a91","v":1}
{"t":"activate","from":"checkpoint","ts":1765362005000,"sid":"s_8b20e4","v":1}
```

Every line carries `ts`, `sid` and `v`:

| Event `t` | Fields |
|---|---|
| `task` | `id`, `title`, `purpose`, `head`, `ticket?` (only when `id` was generated) |
| `plan` | `purpose?`, `goals[]` with their steps (`id`, `title`, `done_when`, `needs?`), `by` |
| `update` | `op` (§6.2), target ids, new values, `by` ∈ {user, agent} (set by the extension, §6.3), `reason?` |
| `step` | `step`, `status`, `evidence?` (`commit`, `files` or `check`), `verified?`, `result?` (done), `reason?` and `kind?` (blocked) |
| `gate` | `gate`, `step?`, `result` ∈ {rejected, overridden, flagged}, `why` (short) |
| `record` | `step` (or `unassigned`), the counts and lists of §4.2 since the previous `record` line for that step |
| `steer` | `outcome` ∈ {plan_changed, question_noted, none} |
| `note` | `kind` ∈ {decision, blocker, question, failure}, `scope` ∈ {task, step} (decisions; chosen by the agent), `step?`, short fields |
| `checkpoint` | `reason` ∈ {step_boundary, early_restart, threshold_cancelled, user_resume}, `ctx_pct`, `head`, `dirty[]`, `next`, `unassigned` |
| `activate` | `from` ∈ {new, startup, checkpoint, command, env} |
| `drop` | `by`, `reason` |

Field values are short (titles ≤ 120 chars, notes ≤ 300, file lists ≤ 50 names) **(my call)**.

### 5.3 Git

- **Committed work:** commits made for a step carry trailers `Task: T-142` and `Step: S1`. The agent is told to include them, and a `tool_call` hook on `git commit` appends them when missing (Pi lets the hook rewrite the bash command before it runs). Commits it can't parse safely (`--amend`, editor commits, unusual quoting) are left alone. No `.git/hooks` are installed, so nothing clashes with husky or a custom hooks path **(my call)**.
- **Uncommitted work:** read live with `git status --porcelain` and `git diff --stat` at checkpoint and activation; only file names are stored.
- **Nothing else** from git is copied; activation and reports read `git log <task head>..HEAD` when needed.

## 6. What the agent sees and does

### 6.1 Task frame and plan outline (small, in context)

The first two layers of the agent's context (§6.5). Each is re-sent only when it changed since the agent last saw it **(my call)**.

```
T-142 Add PDB to api chart: keep api available during node drains
decided: chart defaults live in values.yaml · HPA later, PDB first
Work only on the current step. Record progress, results, decisions, failures and questions with task_* tools; keep prose to what the next action needs. No recaps.

G1 1/2 · 2 of 4 done · ⚠ S2 unverified
✔ S1 add templates/pdb.yaml  ✔ S2 minAvailable  ▶ S3 helm lint + template clean  ○ S4 README section  ⏸ S5 HPA
```

- **Task frame:** title, purpose, task-scoped decisions (including what steers decided), and the response rule (§6.6). Capped at `task_frame_max_lines`; over the cap, the agent is asked once to merge decisions with `task_update`.
- **Plan outline:** goal and step titles with status only. It marks the step's boundary: the agent sees that S4 exists, so it doesn't do S4's work inside S3.

### 6.2 Tools

| Tool | Does | Reply to the agent |
|---|---|---|
| `task_plan` | create the task's purpose, goals and steps with `done_when` and `needs` (first plan, or a full re-plan) | one line: counts and the current step |
| `task_update` | change the plan, one operation per call: `add_step`, `edit_step`, `reorder`, `drop_step`, `park`, `unpark`, `split`, `merge`, `add_goal`, `edit_goal`, `drop_goal`, `switch_focus`, `drop` (the task); with `reason` | one line: what changed, the current step |
| `task_step` | set a step's status: `doing`, `done` (with evidence and a one-line `result`), `blocked` (with reason and kind) | one line: verified or not, the next step |
| `task_note` | record a decision (with `scope`: task or step), blocker, question or failure | `ok` |
| `task_view` | full plan and history, or one step's record (`task_view S1`), on demand | the full view (only when asked) |

The user: "this should be exposed to llm so it can decide how to update each if the user steer away from intended plan which is a common occurence".

### 6.3 Steers

The user: "an injected command when sterring message arrive + 'update plans if needed, if not prompt user for decision' would be enough".

Every user prompt while a task is active counts as a possible steer; there is no detector to tune. **Build model context** sees each new user message since its previous call and adds one line to it (messages the extension sends itself, such as the restart command, are excluded). The prompt that starts the task, and prompts with no active task, are left alone:

> User input during task `<id>`: update the plan with `task_update` if this changes it; if unsure, ask the user before continuing.

- **The agent decides.** Nothing is blocked and no reply is forced.
- **Attribution by the extension:** a plan change made while a steer is pending in the run is recorded `by: user`, otherwise `by: agent`. The agent only gives the reason.
- **Headless:** no user to ask, so the agent records the question with `task_note` and follows its best reading **(my call)**.
- **Recorded:** a `steer` line with its outcome (`plan_changed`, `question_noted`, `none`) by **Finish run**. If agents turn out to ignore the line, the fallback is to enforce it (block the first non-`task_*` tool call once) **(my call)**.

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

The user: "So all subtask have task level context + it's subtask context is a good idea ?"

| Layer | Content | Changes | Order |
|---|---|---|---|
| **1. task frame** | title, purpose, task-scoped decisions, response rule | rarely (decision or steer) | first, so the prompt cache keeps it |
| **2. plan outline** | goal and step titles with status | at gates | second |
| **3. step context** | the step brief (title, `done_when`, `result` lines of the steps it `needs`, its own notes), then everything since the step became `doing`: user prompts, tool calls, outputs, failed attempts | every turn | last |
| done steps | each collapsed to its one-line `result`: `✔ S1 PDB at templates/pdb.yaml; minAvailable from values.pdb.minAvailable · 3f2a1c` | at their done gate | in place |
| before the task | messages from before the task started, including other extensions' injected blocks | — | kept |
| on demand | full plan and history (`task_view`), one step's file (`task_view S1`), git, files | — | only when the agent asks |
| never | other tasks, step-scoped notes of other steps, reports, UI content, raw records | — | — |

- **When it collapses:** only at the **doing → done** gate, for that step's messages. Between gates the sent messages don't change, so the prompt cache holds; each step costs one cache break, at its end **(my call)**.
- **Inside a collapsed step:** everything is replaced by the `result` line: assistant text, tool calls and outputs, other extensions' messages (e.g. selfim warnings), and user prompts. What a user prompt decided survives as a task-scoped decision in layer 1, not as the prompt itself. Step-scoped decisions stay in the step file.
- **Nothing is lost:** the stored session is untouched. If a later step needs a detail, the agent re-reads the file or asks `task_view S<n>`.
- **Measured:** re-reads of files from collapsed steps are counted, to see whether collapsing removes something the agent still needs. `collapse_done_steps` turns it off.
- **Restart at a step boundary first:** when context passes `step_restart_pct` (default 50% **(my call)**) at a **done** gate, the restart happens there: the new session starts clean on the next step. `early_restart_pct` (70%) at any turn boundary stays as the backstop for a single step that grows too large.

### 6.6 Responses are records

The user: "also keep llm responses focused and relevant for the subtasks so each turn have the necessary info and avoid irrelevant explainations unless absolutely necessary".

The user: "align responses to be compatible with records collection so response answer directly to the collection, I want to avoid verbose replies that have no impact on task execution and progression".

**The response is the record.** Everything the agent would otherwise explain in prose has a field in a `task_*` call, so it's written once, in the step file, where it's reused:

| Instead of prose about… | The agent writes | Reused by |
|---|---|---|
| progress ("now I'll…", "I've finished…") | `task_step doing` / `done` | plan outline, UI, report |
| what a step produced | `result` (one line, at done) | collapsed line, briefs of steps that need it, activation, report |
| why something was chosen | `task_note decision` with `choice` and short `reason`, scoped task or step | task frame or step file |
| what went wrong | `task_note failure` (short) or `blocked` with `reason` and `kind` | step brief on retry, report |
| a question for the user | `task_note question` (and, interactively, the question itself, one line) | UI, headless report |

- **The rule is in the task frame** (template `response_rule`; `response_rule_headless` is stricter): work only on the current step; record progress, results, decisions, failures and questions with the `task_*` tools; keep prose to what the next action needs; no recaps, restated plans or narration. Answer the user directly when they ask something.
- **The user's summary comes from the records, not from the agent:** at the end of each run the extension shows what changed (steps, results, verified or not, decisions, questions) in the UI (template `run_summary`, channel `ui`), so the agent has no reason to write a closing recap.
- **Tool fields are short and typed** (enums for kinds and scope, length caps on `result`, `reason`, `choice`), so the records stay concise as well.
- **Prose that isn't recorded doesn't last:** it disappears when its step collapses. Only the records carry forward.
- **Not truncated or blocked:** the extension never cuts the agent's output, since that would hurt correctness **(my call)**.
- **Measured:** per step and per `response_rule` version: assistant text chars, `task_*` records written, and **unrecorded prose** (text in runs that wrote no record). These show whether replies actually turn into records, and the wording can be tuned without a release (standard S-1).

## 7. Reporting to the user (outside the agent's context)

Pi's UI calls (`ctx.ui.setWidget`, `setStatus`, `notify`) and `pi.appendEntry` show things to the user **without sending them to the LLM**. All user reporting goes through them.

| Where | Shows | When |
|---|---|---|
| widget (above the editor) | goal and step list with status marks, unverified flags | on every plan or step change; cleared when no task is active |
| footer status | `T-142 · 2/4 · ▶ S3 · ctx 54%` | always while a task is active |
| notification | step done (verified or not), step blocked, restart, steer recorded as a plan change | on the event |
| run summary | what the run's records changed: steps, results, decisions, questions (§6.6) | end of each run |
| session entry (`appendEntry`, not sent to the LLM) | one line per step done or blocked, so the session history shows progress | on the event |
| `/selfim-task report` | per step: status, evidence, verified, sessions, turns, failures, tokens, files; unassigned activity; time per goal | on request |

**Headless** (`ctx.hasUI` is false): no UI. The same report is written to `.pi-tasks/<id>/report.json` at each checkpoint and at conclusion, and published on the bus, for whatever started Pi (the mediator) to pick up **(my call)**.

## 8. Injections, UI text and settings (configurable without a release)

Follows [standard S-1](../../pi-extension-standards.md#s-1--agent-facing-text-and-tunables-are-data-not-code): the code decides when each injection or report fires; wording, structure, channel and numbers come from `templates.json`. Built-in defaults ship in the package; overrides in `~/.pi/selfim-task/templates.json` (user) and `.pi/selfim-task/templates.json` (project) **(my call)**.

| Template | Fires | Placeholders | Default channel |
|---|---|---|---|
| `task_frame` | first run with an active task, then only when changed | `task_id`, `title`, `purpose`, `decisions`, `response_rule` | `message` |
| `response_rule`, `response_rule_headless` | rendered into the task frame | — | (inside `task_frame`) |
| `plan_outline` | first run with an active task, then only when changed | `goal_n`, `goals_total`, `done_n`, `steps_total`, `steps` (titles with status marks), `unverified` | `message` |
| `tool_reply` | each `task_*` tool result | `what`, `current_step`, `verified`, `next_step` | tool result |
| `steer` | user prompt while a task is active (not the starting prompt) | `task_id`, `current_step` | `prompt_suffix` |
| `steer_headless` | same, in headless runs | `task_id`, `current_step` | `prompt_suffix` |
| `activation` | first run after a task becomes active (§4.5), followed by the task frame, plan outline and step brief; parts with no data are left out | `task_id`, `from`, `git_log`, `uncommitted`, `git_note` (HEAD moved, files changed outside the task), `plan_needed` | `message` |
| `step_brief` | left → doing gate, and at activation | `step`, `title`, `done_when`, `needs_results`, `notes`, `last_failure`, `block_reason` | tool result |
| `step_collapsed` | one line per done step in the sent context | `step`, `result`, `commits`, `verified` | replaces the step's messages |
| `gate_reject` | a gate rejects once | `gate`, `step`, `why` | tool result |
| `plan_current_ask` | before a restart, when unassigned file changes exist | `task_id`, `current_step`, `unassigned_files` | `message` |
| `concluded` | the task concludes (last step closed) | `task_id`, `done_n`, `unverified` | `message` (one line) |
| `abandoned` | activation, when another open task is untouched for `abandoned_days` | `task_id`, `title`, `days` | `message` (one line: the agent asks the user whether to continue or drop it) |
| `run_summary` | end of each run: what the records changed | `steps`, `results`, `verified`, `decisions`, `questions` | `ui` |
| `ui_widget`, `ui_status`, `ui_notify`, `report` | §7 | the step and task fields above, plus record counts | `ui` |

| Setting | Default |
|---|---|
| `step_restart_pct` | 50 (at a done gate) |
| `early_restart_pct` | 70 (at any turn boundary) |
| `collapse_done_steps` | on |
| `task_frame_max_lines` | 10 |
| `plan_steps_max` | 12 per goal |
| `abandoned_days` | 7 |
| `activation_git_log_max` | 20 commits |

Every injection's record carries `{template, version, hash, channel, chars}`.

## 9. Checkpoint and restart (replaces auto-compaction)

```mermaid
sequenceDiagram
  autonumber
  participant Pi as Pi
  participant TX as task extension
  participant Git as git
  participant New as new Pi session

  Note over Pi,TX: restart signal from Check tool call (done gate > 50%),<br/>Record turn (> 70%) or Intercept compaction (threshold)
  TX->>TX: restart pending; unassigned file changes? ask the agent once to update the plan
  TX->>Pi: end the run at this boundary
  Pi->>TX: agent_settled (Finish run)
  TX->>Git: read HEAD, status, diff --stat
  TX->>TX: write record lines + checkpoint event
  TX->>Pi: sendUserMessage("/selfim-task resume <id>")
  Pi->>TX: command handler
  TX->>New: newSession(parentSession, task id)
  New->>TX: session_start → activate (from: checkpoint)
  Note over New: selfim (if installed) adds its rules and index as usual
  New->>New: agent continues with the current step
```

**Mechanism (from Pi's docs):** cancelling a compaction doesn't stop a running agent, and a new session can only be started from a command (`ctx.newSession`), not from an event handler (it can deadlock). So the restart always happens **between runs, at a turn boundary, never mid-turn (my call)**.

**One rule, three signals:** Check tool call (done gate over `step_restart_pct`), Record turn (over `early_restart_pct`) and Intercept compaction (Pi's threshold) all set the same state, **restart pending**; the signal only decides the checkpoint `reason`. Then:

1. With a restart pending, if there are unassigned file changes, the extension asks the agent once to update the plan (`task_update` / `task_step`), then ends the run at the next turn boundary.
2. **Finish run** (`agent_settled`, the safe point: messages sent there are deferred until all handlers finish), it writes the open step records and the checkpoint, then sends itself `/selfim-task resume <id>` via `pi.sendUserMessage(..., { expandPromptTemplates: true })`.
3. The command handler calls `ctx.newSession` with `parentSession` and starts the agent with `withSession`. Only plain data (the task id) crosses over; old `pi`/`ctx` objects are dead after the switch. **Activate task** runs in the new session (§4.5).
4. In the interactive terminal this happens **without asking the user**, as decided ("auto start a new session with everything wired"). The user sees a notification.

| Trigger | Behaviour | Checkpoint `reason` |
|---|---|---|
| **step boundary** (preferred) | at a doing → done gate with context over `step_restart_pct`: the run ends after the step is recorded; the new session starts clean on the next step | `step_boundary` |
| **early restart** (backstop) | as above. While a task is active, the extension raises Pi's `compaction.reserveTokens` for the session so Pi's own threshold sits above the early-restart threshold and rarely fires **(my call; verify the setting can be adjusted at runtime, else document it as a required setting)** | `early_restart` |
| **Pi auto-compaction, threshold** | cancelled; restart pending, carried out by Finish run | `threshold_cancelled` |
| **Pi auto-compaction, overflow** | **not cancelled**: cancelling an overflow compaction drops the failed turn's work with no retry. Pi compacts as a safety net; the next Record turn signals the restart | `early_restart` |
| **`/selfim-task resume`** by the user | new session; activated `from: command` | `user_resume` |
| **manual `/compact`** | untouched; Pi compacts as usual. The user: "I think we can leave /compact as is" | none |
| **quit without restart** | no checkpoint needed: open step records are written at session end, and the next activation renders from the task folder and live git | none |

**Headless contract (my call):**

| Mode | Restart |
|---|---|
| RPC | in-process, the same command route as interactive |
| print / JSON | the extension writes the checkpoint, the report file and a marker `.pi-tasks/<id>/restart`, and lets Pi exit normally (it can't set an exit code there). Whatever started Pi checks for the marker and runs Pi again with the same task id (`SELFIM_TASK` env var or flag), then the marker is removed |

**With the selfim extension installed:** while a task is active, this extension owns context limits. It announces `context_owner: task` on the event bus at session start and when a task becomes active; selfim's `context` module backs off for that session **(my call)**.

## 10. `/selfim-task`

The user: "extension need to support /selfim-task to allow user to select task to resume from if it cant be done automatically after compaction".

| Command | Does |
|---|---|
| `/selfim-task` | list this worktree's tasks: current goal and step, done/left counts, last activity, uncommitted files; pick one to resume, or start new |
| `/selfim-task resume <id>` | open a task in a new session (activation `from: command`) |
| `/selfim-task new [title]` | start a task (the agent plans it on the first prompt) |
| `/selfim-task report [id]` | the per-step report (§7), shown to the user only |
| `/selfim-task preview <template>` | render a template against the current task, with channel, size and source layer, without injecting it |

If activation can't tell which task to continue (several open, or none linked to the session), the user gets the list instead of a guess.

## 11. Lifecycle summary

| Stage | Stored or derived | What happens |
|---|---|---|
| open | stored (`task` event) | created from a ticket id, `/selfim-task new`, or the agent's first `task_plan` (the tool description says when to). No question is asked in every session **(my call)** |
| active | derived (`activate` with a live session) | context layers, steers, step recording, UI and restarts run |
| abandoned | derived (last event older than `abandoned_days`) | one line to the agent at the next activation in that worktree; the agent asks the user whether to continue or drop it |
| concluded | derived (every step closed) | bus `task_concluded` with statistics; run summary; optional summary offered for the last commit message or PR description. Reopens when steps are added |
| dropped | stored, by the agent | open steps dropped by cascade; bus `task_dropped` |
| finalized | — | a concluded or dropped task untouched for `abandoned_days`, or a concluded task when a new task opens in the worktree **(my call)**: final report written (headless), then the task folder (log, views, report, marker) is deleted |

## 12. Events on the bus (for selfim or anything else)

Discrete facts only: `task_started`, `plan_changed {op, by}`, `step_status {from, to, verified, evidence_kind}`, `steer {outcome}`, `gate {gate, result}`, `collapsed {step, msgs, chars_saved}`, `checkpoint {reason, ctx_pct}`, `restarted`, `activated {from, steps_redone}`, `task_concluded {goals, steps, steps_verified, replans, user_steers, sessions, unassigned_files, per_step: [{turns, tools, fail, tok_in, tok_out, text_chars, redone}]}`, `task_dropped {reason, steps_dropped}`, `task_stuck {blocked_steps}`. selfim can measure activation quality (steps redone after a restart, time to first progress) and step cost from these.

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
- Ending a run cleanly at a turn boundary once the plan is current (abort vs. letting the run finish naturally).
- That the `context` event can add messages and append to the latest user message, not only filter; that messages the extension sends itself (the restart command) are distinguishable from user messages there.
- That `turn_end`'s tool results include the bash exit code (otherwise the error flag stands in for it).
- Parsing `git commit` command lines for trailer injection (`-m`, `-F`, heredocs), and file names from bash commands for step records.
- Whether `system`-channel templates need `before_agent_start` (the `context` event doesn't own the system prompt; `context_with_system` does), and whether `.pi/` is safe for project-level extension files.
- That `appendEntry` entries and UI calls stay out of the LLM context in the pinned Pi version, and which UI calls are no-ops in RPC mode.
- The `context` event for collapsing: that a changed message list keeps the prompt cache from the first changed message on, how it interacts with Pi's own compaction, and how to map messages to a step span reliably (by tool-call ids between gate events).

## 16. Calls made by Claude

1. Task id from ticket or generated (`T-xxxx`).
2. Event formats and field length limits; `ts`, `sid`, `v` on every line.
3. Git trailers `Task:` / `Step:`, appended by a `tool_call` hook when missing; no `.git/hooks`.
4. Plan view small and re-sent only when changed; full view through `task_view`.
5. Steer line on every user prompt during an active task (no detector); `by` set by the extension; headless records the question as a note; enforcement only as a fallback.
6. `done_when` per step replaces task-level acceptance; done verified against the step's recorded data, otherwise flagged unverified; a one-line `result` required at done.
7. Step activity attributed by the extension to the `doing` step; one `doing` at a time; unassigned activity counted and used as the "plan not current" signal.
8. Step records written on status change, checkpoint and session end, never per tool call.
9. Early restart at 70% context, at a turn boundary (setting `early_restart_pct`).
10. Abandoned after 7 days (setting `abandoned_days`), derived, never stored.
11. A task starts from a ticket, `/selfim-task new`, or the agent's `task_plan`; no per-session question.
12. A task concludes by itself when every step is closed and reopens when steps are added; dropping is the agent's (with a reason, asking the user when unsure); no close command or dialog; concluded tasks finalized after `abandoned_days` or when a new task opens.
13. Restart only between runs, at a turn boundary, via the command route; automatic in interactive mode.
14. Overflow compactions are not cancelled (safety net).
15. Headless contract: RPC in-process; print/JSON via a restart marker and a report file.
16. This extension owns context limits while a task is active; selfim's context module backs off.
17. User reporting only through Pi's UI and session entries, never through the agent's context.
18. Template and setting paths `~/.pi/selfim-task/` and `.pi/selfim-task/`; template ids, placeholders and default channels in §8.
19. Gates: reject once, then flag; no LLM inside the extension; brief at the gate; weakening a `done_when` after a failed check is flagged.
20. Context at step level: done steps collapsed in the sent context at their done gate (stored session untouched).
21. Restart preferred at a step boundary over 50% context; 70% at any turn boundary as the backstop.
22. One folder per task: the log is the truth, `task.json` and step files are atomically written views rebuilt from it.
23. Three context layers (task frame, plan outline, step context); decisions scoped task or step by the agent; task frame capped at 10 lines.
24. Collapsed steps keep only their `result` line; user prompts survive as task-scoped decisions, not verbatim.
25. The response is the record: progress, results, decisions, failures and questions go through `task_*` fields; the user's run summary is rendered from records; output never truncated; unrecorded prose measured per rule version.
26. Six hook points and one Publish change rule; injections assembled per request in Build model context and never stored in the session; one restart rule with three signals.
27. Closed = done or dropped; cascades on goal drop and task close; stuck derived, not a state.
