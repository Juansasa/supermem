# selfim-task-extension: architecture

Diagrams for the [spec](spec.md): how the extension is built inside, which part acts at each Pi event, and where data goes.

## 1. Architecture

Organised by the spec's hook points (spec §3.1): six Pi events and one internal rule, each with one job.

```mermaid
flowchart TB
  subgraph PI["Pi runtime"]
    EV["Pi events<br/>session_start · context · tool_call · turn_end<br/>session_before_compact · agent_settled · session_shutdown"]
    API["ExtensionAPI<br/>registerTool · registerCommand · sendUserMessage<br/>getContextUsage · newSession (commands only)<br/>ui: setWidget · setStatus · notify · appendEntry"]
  end

  subgraph TX["selfim-task-extension"]
    direction TB
    CORE["core<br/>event router · fail-open wrapper · mode · templates"]

    subgraph HOOKS["hook points"]
      ACT["Activate task<br/>session_start"]
      BMC["Build model context<br/>context"]
      CTC["Check tool call<br/>tool_call"]
      RT["Record turn<br/>turn_end"]
      IC["Intercept compaction<br/>session_before_compact"]
      FR["Finish run<br/>agent_settled"]
      SOE["Save on exit<br/>session_shutdown"]
    end

    subgraph SHARED["shared parts"]
      STORE["task store<br/>apply · invariants · atomic save<br/>derive states"]
      PUB["Publish change<br/>UI · bus"]
      GATE["gates + evidence verifier"]
      REC["step recorder"]
      RR["restart rule<br/>three signals → restart pending"]
      REN["renderer (S-1, S-2)<br/>templates, cached by rev"]
      GIT["git reader"]
    end

    TOOLS["task_* tools"]
    CMD["/selfim-task<br/>list · resume · new · report<br/>done · drop · preview"]
  end

  EV --> CORE --> HOOKS
  HOOKS --> SHARED
  TOOLS --> CTC
  STORE --> PUB
  CMD --> STORE
  TOOLS -- "registerTool" --> API
  BMC -- "request messages" --> API
  PUB -- "ui.* · appendEntry · pi.events" --> API
  CMD -- "registerCommand · newSession" --> API
  FR -- "sendUserMessage(/selfim-task resume)" --> API
```

| Part | Role | Depends on |
|---|---|---|
| **Activate task** | picks the task (carried-over id, env id, the only open task, or the list), marks it active, checks it against git; flags abandoned tasks; announces `context_owner` | store, git reader |
| **Build model context** | before each LLM call: task frame, plan outline, step context with done steps collapsed, activation note on the first call, steer line on a new user message (marks a steer pending). Request only, never stored | store, renderer |
| **Check tool call** | `task_*` calls through the gates (one-line replies, step brief at doing); trailers on `git commit`; done gate over `step_restart_pct` signals a restart | gates, store, restart rule |
| **Record turn** | the turn's assistant message and tool results → the doing step's record, or unassigned; over `early_restart_pct` signals a restart | step recorder, restart rule |
| **Intercept compaction** | threshold → cancel and signal a restart; overflow and manual allowed | restart rule |
| **Finish run** | steer outcome; step records flushed; a pending restart carried out: unassigned check, checkpoint, `/selfim-task resume` or the headless marker | store, restart rule, git reader |
| **Save on exit** | flushes open step records when a session ends mid-run | step recorder |
| **Publish change** | after every saved change: updates widget, footer, notifications and session entries, publishes bus events; the run summary is the events since the run started | store |
| task store | the single writer: `apply(state, op)`, invariant check, atomic save (temp, fsync, rename, `.bak`), `rev` + 1; loads with schema check and migration; derives states (active, abandoned, concluded, goal done, current step) (spec §5.2) | — |
| gates + evidence verifier | spec §4.4 and §6.4: checks against step records and git; reject once, then flag | step recorder, git reader |
| step recorder | per-step counts, files, commits, checks, tokens, text (in memory until flushed) | — |
| restart rule | one state, restart pending, set by three signals; the signal picks the checkpoint `reason` | — |
| renderer | renders templates (standards S-1 and S-2: plain labelled lines for the model, never raw data); output cached by the file's `rev`, so unchanged context keeps the prompt cache | store |
| git reader | read-only git queries | — |
| `/selfim-task` | list, resume, new, report, done, drop, preview; runs `newSession` for restarts | store |

## 2. Pipeline steps

```mermaid
flowchart TB
  S0(["Pi starts (interactive · RPC · print/JSON)"]) --> S1

  S1["Activate task<br/>session_start"]:::ev --> M1["pick the task · activate event · git check<br/>(held by another live session → warn, don't take over)<br/>flag abandoned tasks"]

  M1 --> LOOP

  subgraph LOOP["each run: turns repeat"]
    direction TB
    T0["Build model context<br/>context, before each LLM call"]:::ev --> MT0["frame · outline · step context<br/>done steps collapsed · activation note (first call)<br/>steer line on a new user message → steer pending"]
    MT0 --> T1["Check tool call<br/>tool_call"]:::ev
    T1 --> MT1["task_*: gate → reject once, then flag; by: user if steer pending<br/>doing → step brief · done → collapse; over 50% → restart signal<br/>git commit → trailers"]
    MT1 --> T2["Record turn<br/>turn_end"]:::ev --> MT2["assistant message + tool results → step record<br/>over 70% → restart signal"]
  end

  LOOP -. "Pi threshold" .-> S4["Intercept compaction<br/>session_before_compact"]:::ev
  S4 --> M4["threshold → cancel + restart signal<br/>overflow / manual → allow"]

  LOOP --> S5["Finish run<br/>agent_settled"]:::ev
  M4 --> S5
  S5 --> M5["steer outcome · flush step records<br/>restart pending?<br/>→ unassigned changes? ask once · checkpoint<br/>→ interactive / RPC: sendUserMessage('/selfim-task resume &lt;id&gt;')<br/>→ print / JSON: report + restart marker, let Pi exit"]

  M5 --> S6["/selfim-task resume (command)"]:::ev
  S6 --> M6["newSession(parentSession, task id)"]
  M6 --> S1

  M5 --> S7["Save on exit<br/>session_shutdown"]:::ev
  S7 --> M7["flush open step records (mid-run exits)"]

  PUBN["Publish change: every saved change →<br/>UI · bus"]:::rule

  classDef ev fill:#eef,stroke:#88a
  classDef rule fill:#efe,stroke:#8a8
```

**No active task:** only `/selfim-task` and the abandoned-task check run; Pi's auto-compaction works as usual.

## 3. Data flow

```mermaid
flowchart LR
  subgraph IN["Inputs"]
    LLMIN["agent tool calls<br/>task_plan · task_update<br/>task_step · task_note"]
    ACT["agent activity<br/>tool calls · exit codes · files<br/>usage · turns"]
    PROMPT["user prompts<br/>(trigger the steer line)"]
    CTXU["context usage<br/>getContextUsage()"]
    GITIN[("git<br/>HEAD · status · diff · log<br/>commits and trailers")]
    START["task id from ticket<br/>env SELFIM_TASK · flag · command"]
    TPL[("templates.json<br/>built-in · user · project")]
  end

  subgraph X["Inside the extension"]
    REPLAY["load → current state<br/>derive: active · abandoned · concluded<br/>goal done · current step"]
    RECD["step record<br/>(memory, saved at task_* calls,<br/>checkpoint, run end, exit)"]
    CHECK["apply + invariants<br/>gates · evidence · unassigned · threshold"]
    BUILD["render templates<br/>task frame · outline · step brief<br/>replies · activation · UI · report"]
  end

  subgraph OUT["Outputs"]
    J[(".pi-tasks/&lt;id&gt;.json<br/>current state: task · decisions · goals<br/>steps (open: detail · closed: stats)<br/>counters · checkpoint · holder · rev")]
    RF[(".pi-tasks/&lt;id&gt;.report.json<br/>.pi-tasks/&lt;id&gt;.restart<br/>(headless only)")]
    TOAGENT["to the agent (small)<br/>task frame · plan outline · step brief<br/>one-line replies · steer line · activation<br/>done steps collapsed to one line"]
    TOUSER["to the user (not in context)<br/>widget · footer · notify<br/>session entries · report"]
    CMT["git commits<br/>what · why · Task/Step trailers"]
    BUSOUT(["pi.events<br/>task_started · plan_changed · step_status<br/>step_closed · steer · gate · checkpoint<br/>restarted · activated · task_concluded<br/>(history lives here) · context_owner"])
  end

  subgraph CONS["Consumers"]
    STARTER["whatever started Pi<br/>(headless: report, marker)"]
    SELFIM["selfim extension<br/>(optional: records discrete facts)"]
    SUMMARY["last commit message / PR<br/>(optional summary at conclusion)"]
  end

  START --> REPLAY
  J --> REPLAY
  LLMIN --> CHECK --> J
  ACT --> RECD --> J
  RECD --> CHECK
  GITIN --> RECD
  GITIN --> CHECK
  PROMPT --> CHECK
  CTXU --> CHECK
  REPLAY --> BUILD
  RECD --> BUILD
  TPL --> BUILD
  BUILD --> TOAGENT
  BUILD --> TOUSER
  BUILD --> RF --> STARTER
  LLMIN --> CMT
  CHECK --> BUSOUT --> SELFIM
  J -. "at conclusion" .-> SUMMARY
```

| Data | Direction | Content | Kept |
|---|---|---|---|
| task file | out, then loaded in | current state only: task, decisions, goals, steps (open steps with detail, closed steps with stats), counters, last checkpoint, holder, `rev` | until the task is finalized, then deleted with its `.bak` |
| step record in memory | internal | activity since the last save | saved at `task_*` calls, checkpoint, run end, session end |
| report file, restart marker | out (headless) | per-step report; task id to resume | deleted at finalization; marker removed when the starter restarts Pi |
| git state | in | HEAD, dirty files, diffs, log, trailers | never copied beyond file names and shas |
| commits | out (into git) | what (subject), why (body), the diff, `Task:` / `Step:` trailers: the outcome of code steps | in git history |
| to the agent | out | task frame, plan outline, one-line replies, step brief, steer line, activation; done steps collapsed in the sent request | in Pi's session context; kept to the current step's working set |
| to the user | out | widget, footer, notifications, session entries, report | in Pi's UI and session entries, never in the LLM context |
| templates | in | wording, channels, settings | read only; reloaded when the hash changes |
| bus events | out | discrete facts, including history (plan changes, gates, steers, closed-step stats) | not stored by this extension; selfim keeps them if installed |
| user prompts | in | trigger the steer line; content not read | never stored |
