# selfim-task-extension: spec

Status: draft for approval · 2026-12-10

Statements attributed to the user are theirs. Everything marked **(my call)** was chosen by Claude and is open to correction.

## 1. Purpose

A Pi extension that tracks **tasks** so work can continue in a fresh session instead of being compacted. The user: "selfim-task-extension is something we can consider to track only tasks so it can be resumed without compaction", and "if we track what have been done, what is left compaction in my view is always incremental and tracked so new session can just start from what were left off".

It replaces Pi's **automatic** compaction with a checkpoint and an automatic restart. The user: "If extension is used it should override normal compaction so we avoid unnecessary compaction time waste", and "what i want is to interviene with the auto compaction so it pick selfim-task compaction over the default and auto start a new session with everything wired".

Steps (subtasks) are the main unit. The user: "We need to treat the subtasks and management of subtask first citizen backed by its recorded data and report to the user concisely without puluting the context".

### 1.1 Scope

The user: "task should be minimal execution layer if we need parallelision it will be on task level not subtasks".

| In scope | Out of scope |
|---|---|
| executing **one task** in one worktree, across a few sessions | planning which tasks exist, prioritising them, assigning them (the planner or ticketing system) |
| the task's goals and steps, run **sequentially**: one step `doing` at a time, one session holding the task, one writer | parallel work inside a task; several agents or workers on one task's steps |
| the step-level context the agent works with, and its gates | long-lived, versioned or shared tracking; history across tasks; team visibility (the ticketing layer) |
| restarting instead of compacting | syncing tasks between machines or people |
| short-lived local state: one file per task, deleted when the task is finalized | learning from tasks (the selfim extension and core, via the bus) |
| reporting the task's progress to the user and, headless, to whatever started Pi | deciding what happens after a task (the supervisor) |

**Parallelism is at task level:** separate tasks run in separate sessions (or worktrees), each with its own file and holder. Nothing inside a task is designed for concurrent writers, and nothing needs to be.

## 2. Relationship to other pieces

- **Independent of the selfim extension.** Either works alone. They connect only through Pi's inter-extension event bus (`pi.events`): this extension announces what happens to tasks, and the selfim extension records discrete facts about it if installed ([selfim-pi-extension spec](../../selfim-pi-extension/docs/spec.md)).
- **Independent of planners and ticketing systems.** A task can start from a ticket id passed in (headless) or from the user's prompt (interactive). Long-lived, versioned and shared tracking belongs to the ticketing layer (a candidate: [Beads](https://github.com/steveyegge/beads), a Dolt-backed tracker built for agents), not here.
- **Git is complementary.** Git holds the work and its "what and why" (commit messages); the task file holds execution state. Git is evidence, never state.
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
      STORE["task store<br/>apply · check invariants · save"]
      CTX["Build model context<br/>frame · outline · step context"]
      UI["widget · footer · notify<br/>/selfim-task report"]
      CK["checkpoint + restart<br/>(replaces auto-compaction)"]
    end
    A <--> TOOLS
    CTX --> A
    UI --> U
  end

  F[(".pi-tasks/&lt;task&gt;.json<br/>one file per task<br/>(working dir, git-excluded)")]
  G[("git<br/>commits: what, why, diff<br/>Task/Step trailers")]
  BUS(["pi.events"])
  SELFIM["selfim extension<br/>(optional)"]

  TOOLS --> STORE
  CK --> STORE
  STORE <--> F
  STORE --> CTX
  STORE --> UI
  G --> STORE
  CK -- "new session, activated" --> PI
  STORE --> BUS --> SELFIM
```

### 3.1 Hook points

Six Pi events and one internal rule. Each does one job on data the store already has.

| Name | Pi event | Job |
|---|---|---|
| **Activate task** | `session_start` | pick the task (§4.5), mark it held by this session, check it against git; no rendering |
| **Build model context** | `context` (before each LLM call) | everything the model sees (§6.5): task frame, plan outline, step context, collapsed closed steps, the activation note on the first call, the steer line on a new user message (§6.3). Rendered from the task file, cached by its `rev`; lives only in the request, never in the stored session |
| **Check tool call** | `tool_call` | `task_*` calls go through the gates (§4.4); `git commit` gets its trailers; a done gate over `step_restart_pct` signals a restart |
| **Record turn** | `turn_end` | the turn's assistant message and tool results → the doing step's record (§4.2); over `early_restart_pct` signals a restart |
| **Intercept compaction** | `session_before_compact` | threshold compaction is cancelled and signals a restart; overflow and manual are allowed |
| **Finish run** | `agent_settled` | steer outcome, the record flushed, a pending restart carried out (§9) |
| **Save on exit** | `session_shutdown` | safety flush for a session that ends mid-run |
| **Publish change** (internal) | every saved change | updates the UI (§7) and sends the bus events (§12). No hook point does UI or bus work itself; the run summary is the changes since the run started |

## 4. Model

A **task** has one or more **goals**; a goal has **steps** (subtasks). The LLM plans them and changes them as work goes. The user: "a task can have multiple steps and goals which llm can decide and plan so we can tick off".

**Stored vs. derived:** the task file holds the current state (§5). Everything else is derived from it and live git, and never stored.

| Element | Stored | Derived |
|---|---|---|
| task | `id`, `title`, `purpose` (one line: why), `head` (git commit at start), `ticket?`, `status` ∈ {open, dropped}, task-scoped decisions, holder, counters, last checkpoint | `concluded` (every step closed), `active` (held by a live session), `abandoned` (untouched for `abandoned_days`), progress counts |
| goal | `id` (`G1`…), `title`, dropped or not | `done`: every step of the goal is closed (a `parked` step keeps it open) |
| step | `id` (`S1`…), `goal`, `title`, `done_when`, `needs` (step ids), `order`, `status`, `verified`, commits, step-scoped notes, the record (open) or stats (closed) | `current` |

**A step is a self-contained unit.** Everything needed to work on it, report it or hand it over is in its entry in the task file: what it is, what it needs, how it's judged done, what happened. The user: "perhaps it's best to store subtasks in a way that execution of task kept organized and is easy to send and manage".

**What a step produced lives where it naturally belongs** (§5.3):

| Step kind (`done_when`) | Its outcome lives in | Read back as |
|---|---|---|
| code change (`commit`) | the commit: subject = what, body = why, diff = the change | the commit subject, found by its `Step:` trailer |
| verification (`check:<family>`) | the verified check (and the commit that fixed things, if files changed) | "check passed" |
| investigation (`decision`) | a decision note linked to the step | the decision line |

### 4.1 Step states

| From | To | By |
|---|---|---|
| left | doing | `task_step doing`; at most one `doing` per task: setting another moves the previous one back to `left` |
| doing | done | `task_step done` with evidence; verified or not (§6.4) |
| doing | blocked | `task_step blocked` with a reason and kind |
| blocked | doing | `task_step doing` |
| left, doing, blocked | parked | `task_update park` |
| parked | left | `task_update unpark` |
| any but done | dropped | `task_update drop_step`, or a cascade |
| done | doing | `task_step doing` again: counted as **redone** |

**Closed** = `done` or `dropped`. While the task is open, a done step can be reopened (redone); a dropped step can't (add a new step instead).

**Cascades:** dropping a goal drops its open steps (`reason: goal_dropped`); dropping the task drops every open step (`reason: task_dropped`). A cascade is part of the same change, so it applies fully or not at all.

**Stuck** (derived, not a state): the task is open and every remaining step is `blocked`. In headless mode the run ends with the task open; the report and the bus list the blocks, and whatever started Pi decides.

**Current step:** the `doing` step; otherwise the first `left` step of the focused goal, by order.

**`done_when`**: set when the step is planned: `commit`, `check:<command family>` (e.g. `check:helm.lint`), or `decision`. Task-level acceptance is replaced by this per-step field **(my call)**.

### 4.2 Step record (backed by recorded data)

While a step is `doing`, the extension attributes activity to it by itself, without the agent reporting anything:

| Recorded per step | Source |
|---|---|
| sessions, turns | Activate task and Record turn while `doing` |
| tool calls, failures (by error class) | Record turn: the turn's tool results |
| files touched (names only) | write/edit tool calls; files in bash commands it can parse |
| commits | `Step:` trailers (§5.3) |
| checks run: command family + exit code | Record turn: bash tool results |
| tokens in/out; assistant text chars | Record turn: the turn's assistant message |
| redone count | step transitions |

Activity while no step is `doing` goes to an **unassigned** counter. Unassigned file changes mean the plan isn't current (§9).

The record is kept in memory and saved into the step's entry at each `task_*` call, each restart checkpoint, the end of each run, and session end; never per tool call. When the step closes, its record shrinks to **stats** (turns, tools, failures, tokens, text chars, redone) and its notes and file lists are dropped (§5.1).

### 4.3 Task states

| From | To | By |
|---|---|---|
| — | open | a ticket id passed in, `/selfim-task new`, or the agent's first `task_plan` |
| open | **concluded** (derived) | every step is closed. No call needed |
| concluded | open | the agent adds a step (`add_step`, `add_goal`, a re-plan), usually after the user asks for more |
| open, concluded | dropped | the agent's `task_update drop` with a reason |
| concluded, dropped | finalized | the file is deleted (§11) |

**A task concludes by itself when all its steps are done.** The user: "the extension can conclude when all it's subtasks are done, if user want to continues it will start new subtasks until no more is needed from the supervision". There is no `complete` call. Unverified steps don't hold it open; they're listed in the run summary and the report.

**Dropping is the agent's decision.** The user: "selfim-task done or drop shouldnt be a command this is something llm have to decide or prompt user to decide". There is no close command and no confirmation dialog: the agent drops the task itself, or asks the user in the conversation first when that isn't clear from the work (the tool description says so).

**After conclusion:** the task stays active in the session. A follow-up prompt gets the steer line as usual: the agent adds steps to this task when the request continues it, or opens a new task when it's unrelated. In later sessions a concluded task isn't activated automatically; `/selfim-task resume <id>` reopens it.

### 4.4 Gates: who decides what

Every transition is a **gate**: a known moment with known data. The agent decides meaning; the extension checks what can be known for certain and briefs the agent just in time. The user: "leveraging the advanctage of each state gate".

| LLM decides | Extension owns |
|---|---|
| whether work needs a task; goals, steps, order, `done_when`, `needs` | memory across sessions, counting, timing |
| that a step is done, and its evidence | verifying evidence against the step record and git |
| what a steer means for the plan | attribution (`by`), recording, persistence |
| why a step is blocked; whether to drop the task | when to restart (the agent can't judge its own context) |
| commit messages (what and why) | what is in the agent's context (§6.5), reporting to the user |

| Gate | LLM decides | Extension checks / derives | Brief at the gate |
|---|---|---|---|
| **open** | whether the work needs a task (tool description says when) | id, `head`; warns if an open task has a similar title; then activates it (`from: new`) | — |
| **plan** (`task_plan`) | purpose, goals, steps, order, `done_when`, `needs` | every step has a valid `done_when`; `needs` point to existing steps without cycles; step count within `plan_steps_max` (else "group into goals"); rejects once if malformed | — |
| **left → doing** | which step | one `doing`; the steps it `needs` are done (else rejected once); starts the record; git status as baseline | `step_brief`: the step, `done when`, what the steps it needs produced, its own notes (last failure, block reason) |
| **doing → done** | that it's done, and the evidence | verifies (§6.4); **unverified: rejected once** with the exact gap, then accepted with `verified: false` | the next step and its `done when` (one line) |
| **doing → blocked** | why, and `kind` ∈ {needs_user, external, unknown} | `needs_user`: user notified (interactive) or question noted (headless) | — |
| **plan change** (`task_update`) | what changes, and why | sets `by`; a done step can't be dropped; weakening a `done_when` after a failed check is flagged and shown to the user | — |
| **steer** | whether and how the plan changes | trigger, attribution, outcome | steer line |
| **restart** | only updates the plan when asked | thresholds, timing, checkpoint, new session | `plan_current_ask` only with unassigned file changes |
| **activate** (§4.5) | continues from the current step, or plans if there is no plan | renders whatever exists; checks it against git: HEAD moved, or a done step's files changed outside the task, gets a one-line note | `activation` |
| **conclude** (derived) | nothing: it follows from the last step closing | all steps closed → concluded; unverified steps listed | `concluded` line |
| **drop** | drops the task with a reason, or asks the user first | the reason is required; open steps dropped by cascade; takes another task's id for an abandoned task | — |

**Rules for every gate:**
- **No LLM inside the extension.** Checks are scripts over recorded data and git: deterministic, cheap, measurable.
- **Reject once, then flag.** One cheap self-correction per gate; an override is accepted, flagged, and visible to the user. Never a deadlock.
- **Brief at the gate, not all the time.** Guidance for a step appears when the step starts, not in the standing context.
- **Every rejection and override is counted** in the task file and sent on the bus, so templates and thresholds can be tuned per gate.

### 4.5 Activation: one state, entered one way

The user: "the difference in my mind is just what data/states exists in advance but they seems like same state".

Starting a new task, opening a session on an open task, and continuing after a restart are the same thing: a task becomes **active** in a session. There is one path, at `session_start` (or at the open gate for a new task), and it renders whatever data already exists; missing parts are left out.

| Data | New task | Startup, open task | After a restart |
|---|---|---|---|
| title, purpose, task decisions (task frame) | title only; purpose comes with the plan | ✔ | ✔ |
| plan (plan outline) | none: the agent is asked to plan | ✔ | ✔ |
| current step and its brief | — | derived | the checkpoint's `next` |
| last checkpoint (dirty files, HEAD) | — | if one exists | ✔ |
| git check | — | ✔ | ✔ |

**Which task:** the id carried over by a restart or `/selfim-task resume <id>`; the id from `SELFIM_TASK` or the flag (headless); at a normal startup the only open task in the worktree, or the list when there are several. A task held by another session whose Pi process is still alive isn't taken over; the extension warns instead. Activation records the holder (`sid`, `pid`) and `from` ∈ {new, startup, checkpoint, command, env}.

## 5. Storage

### 5.1 One file per task

`.pi-tasks/<task-id>.json` in the **working directory** (the worktree root). The user: "it's best in the working directory". `.pi-tasks/` is added to `.git/info/exclude`, so it never shows in `git status`, diffs or PRs. The user: "task is short lived and the goal is to complete it within max several sessions".

No log, no database: for something this short-lived, one JSON document holding the current state is enough. The user: "storing things in db is also a bit strange for something shortlived like this case". Detail that only matters as history (plan changes with `by` and reason, gate outcomes, steers) goes to the **bus** when it happens; the file keeps counters.

```json
{
  "v": 1, "rev": 57, "id": "T-142", "title": "Add PDB to api chart",
  "purpose": "keep api available during node drains",
  "head": "9e01b7", "status": "open",
  "holder": {"sid": "s_8b20e4", "pid": 41822, "from": "checkpoint"},
  "decisions": [
    {"scope": "task", "q": "where do chart defaults live", "choice": "values.yaml", "by": "agent"},
    {"scope": "task", "choice": "HPA later, PDB first", "by": "user"}
  ],
  "goals": [{"id": "G1", "title": "PDB renders and lints"}],
  "focus": "G1",
  "steps": [
    {"id": "S1", "goal": "G1", "title": "add templates/pdb.yaml", "done_when": "commit",
     "status": "done", "verified": true, "commits": ["3f2a1c"],
     "stats": {"turns": 9, "tools": 14, "fail": 1, "tok": 45100, "redone": 0}},
    {"id": "S3", "goal": "G1", "title": "helm lint + template clean",
     "done_when": "check:helm.lint", "needs": ["S1", "S2"], "status": "doing",
     "notes": [{"kind": "failure", "text": "lint: missing selector labels"}],
     "record": {"turns": 4, "tools": 6, "fail": {"syntax": 1}, "files": ["templates/pdb.yaml"],
                "checks": [{"f": "helm.lint", "exit": 1}], "tok_in": 18200, "tok_out": 1400, "text_chars": 900}}
  ],
  "counters": {"replans": 1, "user_steers": 1, "sessions": 2, "unassigned_files": 0,
               "gate_rejected": 1, "gate_overridden": 0},
  "checkpoint": {"reason": "step_boundary", "head": "3f2a1c", "dirty": [], "next": "S3"},
  "last_at": 1765362005000
}
```

- **Open steps** carry their working detail: `done_when`, `needs`, notes, the live record.
- **Closed steps** shrink to status, `verified`, commits and stats. A non-code step's outcome survives as its decision (§4).
- Field values are short (titles ≤ 120 chars, notes ≤ 300, file lists ≤ 50 names) **(my call)**.

### 5.2 Consistency

The user: "writing and updating files like this requires code to ensure data consistency". Every change goes through one path:

```
op (tool call, turn flush, activation, checkpoint, cascade…)
  → apply(state, op): new state or rejection      pure function, no I/O
  → check invariants: violation rejects the op     state unchanged
  → save atomically, rev + 1
  → Publish change (UI, bus)
```

| Part | Does |
|---|---|
| **single writer** | only the task store changes a task file; tools, hook points and commands submit ops to it. One task has one holder (§4.5), so there is one writer per file |
| **`apply`** | one function per op, following the transition tables (§4.1, §4.3); cascades happen inside the same op |
| **invariants** | unique ids; at most one `doing`; `needs` exist and have no cycles; transitions valid; closed steps carry stats, not open detail; no open steps in a dropped goal or task; counters never decrease |
| **atomic save** | write `<id>.json.tmp`, fsync, rename over the file; the previous version kept as `<id>.json.bak`. A crash leaves the old file or the new one, never a torn file |
| **load** | parse, JSON Schema check, migrate from an older `v` if needed. If the file is corrupt, the `.bak` is used and the error logged; if both are bad, the task is reported unreadable, never silently rebuilt |
| **tests** | property tests: random op sequences with the invariants checked after each |

### 5.3 Git

- **Commits carry the outcome of code steps.** The response rule (§6.6) asks the agent to commit at the end of a code step: subject = what was done, body = why. Commits carry trailers `Task: T-142` and `Step: S1`; a `tool_call` hook on `git commit` appends them when missing (Pi lets the hook rewrite the bash command before it runs). Commits it can't parse safely (`--amend`, editor commits, unusual quoting) are left alone. No `.git/hooks` are installed **(my call)**.
- **Looking commits up:** by `Step:` trailer in `git log <task head>..HEAD`; stored commit ids are only hints, since amend, rebase and squash change them. Fallback when a commit has no trailer (made by hand, or not parseable): a step counts as committed when its files appear in commits since `head`.
- **Uncommitted work:** read live with `git status --porcelain` and `git diff --stat` at checkpoint and activation; only file names are stored.

## 6. What the agent sees and does

### 6.1 Rendering for the model

The model never reads the task file. It sees text rendered from it by templates, following [standard S-2](../../pi-extension-standards.md#s-2--render-for-the-model-never-dump-data): plain labelled lines, status as words, short stable ids, only what the step needs, fixed order, caps per layer. The user: "is this structure and format optimal for llm ?"

What the model sees while working on S3 (about 90 tokens):

```
Task T-142: Add PDB to api chart. Purpose: keep api available during node drains.
Decided: chart defaults live in values.yaml. HPA later, PDB first.
Rule: work only on the current step; record progress with task_* tools; commit at step end (subject = what, body = why); no recaps.

Plan: S1 done | S2 done (unverified) | S3 doing | S4 next | S5 parked

Current step S3: helm lint + template clean
Done when: helm lint passes after your last file change
Needs: S1 added templates/pdb.yaml; S2 set minAvailable in values.yaml
Last failure: lint: missing selector labels
```

- **Task frame** (first block): title, purpose, task-scoped decisions (including what steers decided), the response rule. Capped at `task_frame_max_lines`; over the cap, the agent is asked once to merge decisions.
- **Plan outline** (second): step ids with status words only. It marks the step's boundary: the agent sees that S4 exists, so it doesn't do S4's work inside S3. Dropped steps are left out.
- **Step brief** (third): see the `left → doing` gate (§4.4). `Needs` shows the commit subjects or decisions of the needed steps.

### 6.2 Tools

Flat, typed parameters: short ids, enums for kinds and scope, length caps on text; no nested objects.

| Tool | Does | Reply to the agent |
|---|---|---|
| `task_plan` | create the task's purpose, goals and steps with `done_when` and `needs` (first plan, or a full re-plan) | one line: counts and the current step |
| `task_update` | change the plan, one operation per call: `add_step`, `edit_step`, `reorder`, `drop_step`, `park`, `unpark`, `split`, `merge`, `add_goal`, `edit_goal`, `drop_goal`, `switch_focus`, `drop` (the task); with `reason` | one line: what changed, the current step |
| `task_step` | set a step's status: `doing`, `done` (with evidence: `commit`, `check` or `decision`), `blocked` (with reason and kind) | one line: verified or not, the next step |
| `task_note` | record a decision (with `scope`: task or step), blocker, question or failure | `ok` |
| `task_view` | the full plan, or one step (`task_view S1`), as text, on demand | the view (only when asked) |

The user: "this should be exposed to llm so it can decide how to update each if the user steer away from intended plan which is a common occurence".

### 6.3 Steers

The user: "an injected command when sterring message arrive + 'update plans if needed, if not prompt user for decision' would be enough".

Every user prompt while a task is active counts as a possible steer; there is no detector to tune. **Build model context** sees each new user message since its previous call and adds one line to it (messages the extension sends itself, such as the restart command, are excluded). The prompt that starts the task, and prompts with no active task, are left alone:

> User input during task `<id>`: update the plan with `task_update` if this changes it; if unsure, ask the user before continuing.

- **The agent decides.** Nothing is blocked and no reply is forced.
- **Attribution by the extension:** a plan change made while a steer is pending in the run is recorded `by: user`, otherwise `by: agent`. The agent only gives the reason.
- **Headless:** no user to ask, so the agent records the question with `task_note` and follows its best reading **(my call)**.
- **Recorded:** the outcome (`plan_changed`, `question_noted`, `none`) is counted and sent on the bus by **Finish run**. If agents turn out to ignore the line, the fallback is to enforce it (block the first non-`task_*` tool call once) **(my call)**.

### 6.4 Done needs evidence, verified from recorded data

`task_step done` requires evidence matching the step's `done_when`. The extension **verifies** it against what it recorded, not what the agent claims:

| `done_when` | Verified when |
|---|---|
| `commit` | a commit since `head` carries the step's trailer (or, as fallback, contains the step's files) |
| `check:<family>` | the step's record has that command family with exit code 0 after the step's last file change; if the step changed files, they are committed too |
| `decision` | a decision note linked to the step exists |

Otherwise the first attempt is rejected with the exact gap (e.g. "helm.lint not run since the last file change", "templates/pdb.yaml not committed"). If the agent repeats it, the step is done with `verified: false`, shown as unverified to the agent and the user **(my call)**.

### 6.5 Context at step level

The user: "Ensure we disign so the agent always have just enough information for it's work at the subtask level so we dont polute the context", and "So all subtask have task level context + it's subtask context is a good idea ?"

The extension shapes what is **sent** to the model before each LLM call (Pi's `context` event: it changes the request, never the stored session):

| Layer | Content | Changes | Order |
|---|---|---|---|
| **1. task frame** | title, purpose, task-scoped decisions, response rule | rarely (decision or steer) | first, so the prompt cache keeps it |
| **2. plan outline** | step ids with status | at gates | second |
| **3. step context** | the step brief, then everything since the step became `doing`: user prompts, tool calls, outputs, failed attempts | every turn | last |
| closed steps | each collapsed to one line: `S1 done: add PodDisruptionBudget template (3f2a1c)` | at their done gate | in place |
| before the task | messages from before the task started, including other extensions' injected blocks | — | kept |
| on demand | `task_view`, `task_view S1`, git, files | — | only when the agent asks |
| never | other tasks, other steps' notes, statistics, timestamps, holder data, reports, UI content | — | — |

- **When it collapses:** only at the **doing → done** gate, for that step's messages. Between gates the sent messages don't change, so the prompt cache holds; each step costs one cache break, at its end **(my call)**.
- **Inside a collapsed step:** everything is replaced by its one line (commit subject, check result or decision): assistant text, tool calls and outputs, other extensions' messages, and user prompts. What a user prompt decided survives as a task-scoped decision in layer 1. Step-scoped decisions stay in the task file.
- **Nothing is lost:** the stored session is untouched. If a later step needs a detail, the agent re-reads the file, reads the commit, or asks `task_view S<n>`.
- **Measured:** re-reads of files from collapsed steps are counted. `collapse_done_steps` turns collapsing off.
- **Restart at a step boundary first:** when context passes `step_restart_pct` (default 50% **(my call)**) at a **done** gate, the restart happens there: the new session starts clean on the next step. `early_restart_pct` (70%) at any turn boundary stays as the backstop for a single step that grows too large.

### 6.6 Responses are records

The user: "also keep llm responses focused and relevant for the subtasks so each turn have the necessary info and avoid irrelevant explainations unless absolutely necessary", and "align responses to be compatible with records collection so response answer directly to the collection, I want to avoid verbose replies that have no impact on task execution and progression".

**The response is the record.** Everything the agent would otherwise explain in prose has a place where it's written once and reused:

| Instead of prose about… | The agent writes | Reused by |
|---|---|---|
| progress ("now I'll…", "I've finished…") | `task_step doing` / `done` | plan outline, UI, report |
| what a code step did and why | the commit message (subject = what, body = why) | collapsed line, briefs of steps that need it, report |
| why something was chosen | `task_note decision` with `choice` and short `reason`, scoped task or step | task frame or the step |
| what went wrong | `task_note failure` (short) or `blocked` with `reason` and `kind` | step brief on retry, report |
| a question for the user | `task_note question` (and, interactively, the question itself, one line) | UI, headless report |

- **The rule is in the task frame** (template `response_rule`; `response_rule_headless` is stricter): work only on the current step; record progress, decisions, failures and questions with the `task_*` tools; commit at step end with what and why; keep prose to what the next action needs; no recaps, restated plans or narration. Answer the user directly when they ask something.
- **The user's summary comes from the records, not from the agent:** at the end of each run the extension shows what changed (steps, commits, verified or not, decisions, questions) in the UI (template `run_summary`), so the agent has no reason to write a closing recap.
- **Prose that isn't recorded doesn't last:** it disappears when its step collapses.
- **Not truncated or blocked:** the extension never cuts the agent's output, since that would hurt correctness **(my call)**.
- **Measured:** per step and per `response_rule` version: assistant text chars, records written, and **unrecorded prose** (text in runs that wrote no record), so the wording can be tuned without a release (standard S-1).

## 7. Reporting to the user (outside the agent's context)

Pi's UI calls (`ctx.ui.setWidget`, `setStatus`, `notify`) and `pi.appendEntry` show things to the user **without sending them to the LLM**. All user reporting goes through them; symbols are fine here.

| Where | Shows | When |
|---|---|---|
| widget (above the editor) | goal and step list with status marks, unverified flags | on every plan or step change; cleared when no task is active |
| footer status | `T-142 · 2/4 · ▶ S3 · ctx 54%` | always while a task is active |
| notification | step done (verified or not), step blocked, restart, steer recorded as a plan change | on the change |
| run summary | what the run changed: steps, commits, decisions, questions (§6.6) | end of each run |
| session entry (`appendEntry`, not sent to the LLM) | one line per step done or blocked, so the session history shows progress | on the change |
| `/selfim-task report` | per step: status, verified, commits, turns, failures, tokens; unassigned activity; counters | on request |

**Headless** (`ctx.hasUI` is false): no UI. The same report is written to `.pi-tasks/<id>.report.json` at each checkpoint and at conclusion, and published on the bus, for whatever started Pi (the mediator) to pick up **(my call)**.

## 8. Injections, UI text and settings (configurable without a release)

Follows [standard S-1](../../pi-extension-standards.md#s-1--agent-facing-text-and-tunables-are-data-not-code): the code decides when each injection or report fires; wording, structure, channel and numbers come from `templates.json`. Built-in defaults ship in the package; overrides in `~/.pi/selfim-task/templates.json` (user) and `.pi/selfim-task/templates.json` (project) **(my call)**. Agent-facing templates follow standard S-2.

| Template | Fires | Placeholders | Default channel |
|---|---|---|---|
| `task_frame` | first call with an active task, then only when changed | `task_id`, `title`, `purpose`, `decisions`, `response_rule` | `message` |
| `response_rule`, `response_rule_headless` | rendered into the task frame | — | (inside `task_frame`) |
| `plan_outline` | first call with an active task, then only when changed | `steps` (ids with status words), `unverified` | `message` |
| `tool_reply` | each `task_*` tool result | `what`, `current_step`, `verified`, `next_step` | tool result |
| `steer`, `steer_headless` | new user message while a task is active (not the starting prompt) | `task_id`, `current_step` | `prompt_suffix` |
| `activation` | first call after a task becomes active (§4.5); parts with no data are left out | `task_id`, `from`, `git_log`, `uncommitted`, `git_note`, `plan_needed` | `message` |
| `step_brief` | left → doing gate, and at activation | `step`, `title`, `done_when`, `needs_outcomes`, `notes`, `last_failure`, `block_reason` | tool result |
| `step_collapsed` | one line per closed step in the sent context | `step`, `outcome` (commit subject, check or decision), `commit`, `verified` | replaces the step's messages |
| `gate_reject` | a gate rejects once | `gate`, `step`, `why` | tool result |
| `plan_current_ask` | before a restart, when unassigned file changes exist | `task_id`, `current_step`, `unassigned_files` | `message` |
| `concluded` | the task concludes | `task_id`, `done_n`, `unverified` | `message` (one line) |
| `abandoned` | activation, when another open task is untouched for `abandoned_days` | `task_id`, `title`, `days` | `message` (one line: the agent asks the user whether to continue or drop it) |
| `run_summary` | end of each run | `steps`, `commits`, `verified`, `decisions`, `questions` | `ui` |
| `ui_widget`, `ui_status`, `ui_notify`, `report` | §7 | the step and task fields above, plus stats | `ui` |

| Setting | Default |
|---|---|
| `step_restart_pct` | 50 (at a done gate) |
| `early_restart_pct` | 70 (at any turn boundary) |
| `collapse_done_steps` | on |
| `task_frame_max_lines` | 10 |
| `step_brief_max_lines` | 8 |
| `plan_steps_max` | 12 per goal |
| `abandoned_days` | 7 |
| `activation_git_log_max` | 20 commits |

Every injection's bus event carries `{template, version, hash, channel, chars}`.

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
  TX->>TX: save record + checkpoint into the task file
  TX->>Pi: sendUserMessage("/selfim-task resume <id>")
  Pi->>TX: command handler
  TX->>New: newSession(parentSession, task id)
  New->>TX: session_start → Activate task (from: checkpoint)
  Note over New: selfim (if installed) adds its rules and index as usual
  New->>New: agent continues with the current step
```

**Mechanism (from Pi's docs):** cancelling a compaction doesn't stop a running agent, and a new session can only be started from a command (`ctx.newSession`), not from an event handler (it can deadlock). So the restart always happens **between runs, at a turn boundary, never mid-turn (my call)**.

**One rule, three signals:** Check tool call (done gate over `step_restart_pct`), Record turn (over `early_restart_pct`) and Intercept compaction (Pi's threshold) all set the same state, **restart pending**; the signal only decides the checkpoint `reason`. Then:

1. With a restart pending, if there are unassigned file changes, the extension asks the agent once to update the plan (`task_update` / `task_step`), then ends the run at the next turn boundary.
2. **Finish run** (`agent_settled`, the safe point: messages sent there are deferred until all handlers finish) saves the record and the checkpoint, then sends itself `/selfim-task resume <id>` via `pi.sendUserMessage(..., { expandPromptTemplates: true })`.
3. The command handler calls `ctx.newSession` with `parentSession` and starts the agent with `withSession`. Only plain data (the task id) crosses over; old `pi`/`ctx` objects are dead after the switch. **Activate task** runs in the new session (§4.5).
4. In the interactive terminal this happens **without asking the user**, as decided ("auto start a new session with everything wired"). The user sees a notification.

| Trigger | Behaviour | Checkpoint `reason` |
|---|---|---|
| **step boundary** (preferred) | at a doing → done gate with context over `step_restart_pct`: the run ends after the step is saved; the new session starts clean on the next step | `step_boundary` |
| **early restart** (backstop) | over `early_restart_pct` at a turn boundary. While a task is active, the extension raises Pi's `compaction.reserveTokens` for the session so Pi's own threshold sits above the early-restart threshold and rarely fires **(my call; verify the setting can be adjusted at runtime, else document it as a required setting)** | `early_restart` |
| **Pi auto-compaction, threshold** | cancelled; restart pending, carried out by Finish run | `threshold_cancelled` |
| **Pi auto-compaction, overflow** | **not cancelled**: cancelling an overflow compaction drops the failed turn's work with no retry. Pi compacts as a safety net; the next Record turn signals the restart | `early_restart` |
| **`/selfim-task resume`** by the user | new session; activated `from: command` | `user_resume` |
| **manual `/compact`** | untouched; Pi compacts as usual. The user: "I think we can leave /compact as is" | none |
| **quit without restart** | no checkpoint needed: the record is saved at run end and session end, and the next activation renders from the task file and live git | none |

**Headless contract (my call):**

| Mode | Restart |
|---|---|
| RPC | in-process, the same command route as interactive |
| print / JSON | the extension saves the checkpoint, writes the report and a marker `.pi-tasks/<id>.restart`, and lets Pi exit normally (it can't set an exit code there). Whatever started Pi checks for the marker and runs Pi again with the same task id (`SELFIM_TASK` env var or flag), then the marker is removed |

**With the selfim extension installed:** while a task is active, this extension owns context limits. It announces `context_owner: task` on the event bus at activation; selfim's `context` module backs off for that session **(my call)**.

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
| open | stored (`status`) | created from a ticket id, `/selfim-task new`, or the agent's first `task_plan` (the tool description says when to). No question is asked in every session **(my call)** |
| active | derived (held by a live session) | context layers, steers, step recording, UI and restarts run |
| abandoned | derived (untouched for `abandoned_days`) | one line to the agent at the next activation in that worktree; the agent asks the user whether to continue or drop it |
| concluded | derived (every step closed) | bus `task_concluded` with statistics; run summary; optional summary offered for the last commit message or PR description. Reopens when steps are added |
| dropped | stored, by the agent | open steps dropped by cascade; bus `task_dropped` |
| finalized | — | a concluded or dropped task untouched for `abandoned_days`, or a concluded task when a new task opens in the worktree **(my call)**: final report written (headless), then the task file, its `.bak`, report and marker are deleted |

## 12. Events on the bus (for selfim or anything else)

Discrete facts only, sent by Publish change: `task_started`, `plan_changed {op, by, reason_len}`, `step_status {from, to, verified, evidence_kind}`, `step_closed {stats}`, `steer {outcome}`, `gate {gate, result}`, `collapsed {step, msgs, chars_saved}`, `checkpoint {reason, ctx_pct}`, `restarted`, `activated {from, steps_redone}`, `task_concluded {goals, steps, steps_verified, counters, per_step: [stats]}`, `task_dropped {reason, steps_dropped}`, `task_stuck {blocked_steps}`, `injection {template, version, hash, channel, chars}`. The bus is where history lives: the task file keeps only current state and counters. selfim can measure activation quality (steps redone after a restart, time to first progress) and step cost from these.

## 13. Robustness

- Fail open: an error never blocks the agent; worst case, Pi's own compaction runs.
- Saves are atomic (§5.2); a corrupt file falls back to its `.bak`.
- One task per session, one holder per task; several open tasks per worktree are allowed, each in its own file; a task held by another live session isn't taken over.
- **No active task means normal Pi:** auto-compaction works as usual and the extension stays quiet apart from `/selfim-task`.

## 14. Out of scope

See [§1.1](#11-scope).

## 15. To verify at build time

- Whether `compaction.reserveTokens` can be raised per session at runtime, or must be documented as a required setting.
- Whether the new session keeps the same model and settings automatically (not documented for `ctx.newSession`); test it.
- Ending a run cleanly at a turn boundary once the plan is current (abort vs. letting the run finish naturally).
- That the `context` event can add messages and append to the latest user message, not only filter; that messages the extension sends itself (the restart command) are distinguishable from user messages there.
- That `turn_end`'s tool results include the bash exit code (otherwise the error flag stands in for it).
- Parsing `git commit` command lines for trailer injection (`-m`, `-F`, heredocs), and file names from bash commands for step records; whether squash merges keep trailers in the body.
- Whether `system`-channel templates need `before_agent_start` (the `context` event doesn't own the system prompt; `context_with_system` does), and whether `.pi/` is safe for project-level extension files.
- That `appendEntry` entries and UI calls stay out of the LLM context in the pinned Pi version, and which UI calls are no-ops in RPC mode.
- The `context` event for collapsing: that a changed message list keeps the prompt cache from the first changed message on, how it interacts with Pi's own compaction, and how to map messages to a step span reliably (by tool-call ids between gates).

## 16. Calls made by Claude

1. Task id from ticket or generated (`T-xxxx`).
2. Field length limits; `v` and `rev` in the task file.
3. Git trailers `Task:` / `Step:`, appended by a `tool_call` hook when missing; no `.git/hooks`; commits found by trailer, files as fallback.
4. Task frame and plan outline re-sent only when changed; full view through `task_view`.
5. Steer line on every user prompt during an active task (no detector); `by` set by the extension; headless records the question as a note; enforcement only as a fallback.
6. `done_when` ∈ {commit, check, decision} replaces task-level acceptance; done verified against the step's record and git, otherwise flagged unverified.
7. Step activity attributed by the extension to the `doing` step; one `doing` at a time; unassigned activity counted and used as the "plan not current" signal.
8. The record saved at `task_*` calls, checkpoints, run end and session end, never per tool call; shrinks to stats when the step closes.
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
20. Context at step level: closed steps collapsed in the sent context at their done gate (stored session untouched); restart preferred at a step boundary over 50%, 70% as the backstop.
21. Three context layers (task frame, plan outline, step context); decisions scoped task or step by the agent; task frame capped at 10 lines, step brief at 8.
22. Closed steps keep one line (commit subject, check or decision); user prompts survive as task-scoped decisions, not verbatim.
23. The response is the record; commit messages carry what and why; the user's run summary is rendered from records; output never truncated; unrecorded prose measured per rule version.
24. Six hook points and one Publish change rule; injections assembled per request in Build model context and never stored in the session; one restart rule with three signals.
25. Closed = done or dropped; cascades on goal drop and task drop; stuck derived, not a state.
26. One JSON file per task holding current state; history only on the bus; single writer through `apply` + invariants + atomic save with `.bak`.
