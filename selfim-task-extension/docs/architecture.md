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
    CMD["/selfim-task<br/>list · resume · new<br/>report · preview"]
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
| `/selfim-task` | list, resume, new, report, preview; runs `newSession` for restarts | store |

## 2. Workflow: how the hook points are wired

### 2.1 Wiring

Each hook point reads and writes through the task store; nothing else touches the task file. Publish change is the only path to the UI and the bus; Build model context is the only path into the model's request.

```mermaid
flowchart LR
  subgraph PIE["Pi events"]
    E1(["session_start"])
    E2(["context<br/>(before each LLM call)"])
    E3(["tool_call"])
    E4(["turn_end"])
    E5(["session_before_compact"])
    E6(["agent_settled"])
    E7(["session_shutdown"])
    E8(["/selfim-task resume"])
  end

  subgraph HP["Hook points"]
    H1["Activate task"]
    H2["Build model context"]
    H3["Check tool call"]
    H4["Record turn"]
    H5["Intercept compaction"]
    H6["Finish run"]
    H7["Save on exit"]
  end

  subgraph CORE["Shared state"]
    ST["task store<br/>apply · invariants · atomic save"]
    F[(".pi-tasks/&lt;id&gt;.json")]
    MEM["in memory<br/>step record · steer pending<br/>restart pending · run start rev"]
    RR{"restart rule"}
    PUB["Publish change"]
  end

  subgraph OUT["Outputs"]
    REQ["model request<br/>frame · outline · step context<br/>collapsed steps · steer line"]
    TR["tool replies<br/>one line · step brief · gate reject"]
    GITW["git commit command<br/>+ Task/Step trailers"]
    UI["user UI<br/>widget · footer · notify · run summary"]
    BUS(["pi.events → selfim"])
    NS["new session<br/>(or headless marker)"]
  end

  GIT[("git<br/>HEAD · status · log · trailers")]

  E1 --> H1
  E2 --> H2
  E3 --> H3
  E4 --> H4
  E5 --> H5
  E6 --> H6
  E7 --> H7
  E8 --> NS

  H1 -- "activate op (holder, from)" --> ST
  H1 -- "check" --> GIT
  H2 -- "read (cached by rev)" --> ST
  H2 -- "new user message → set" --> MEM
  H2 --> REQ
  H3 -- "task_* ops" --> ST
  H3 -- "evidence" --> GIT
  H3 -- "read steer pending → by" --> MEM
  H3 --> TR
  H3 --> GITW
  H3 -- "done gate > 50%" --> RR
  H4 -- "attribute activity" --> MEM
  H4 -- "> 70%" --> RR
  H5 -- "threshold" --> RR
  RR -- "restart pending" --> MEM
  H6 -- "flush record · steer outcome<br/>checkpoint ops" --> ST
  H6 -- "read" --> MEM
  H6 -- "HEAD · dirty" --> GIT
  H6 -- "restart pending" --> NS
  H7 -- "flush record" --> ST

  ST <--> F
  ST --> PUB
  PUB --> UI
  PUB --> BUS
  NS -. "next session" .-> E1
```

| Hook point | Reads | Writes (through the store unless noted) | Signals |
|---|---|---|---|
| **Activate task** | task files in the worktree, git | holder and `from`; flags abandoned tasks | `context_owner` on the bus |
| **Build model context** | task file (cached by `rev`), the request's messages | nothing to the file; the model request; steer pending (memory) | — |
| **Check tool call** | task file, step record, git, steer pending | plan, step, note and drop ops; trailers into the commit command; tool replies | restart (done gate over `step_restart_pct`) |
| **Record turn** | the turn's message and tool results | step record and unassigned counter (memory) | restart (over `early_restart_pct`) |
| **Intercept compaction** | compaction reason | — | restart (threshold) |
| **Finish run** | memory, git | record flush, steer outcome, checkpoint; run summary via Publish change | carries out a pending restart |
| **Save on exit** | memory | record flush | — |
| **Publish change** | the saved change, the `rev` at run start | UI, bus | — |

### 2.2 One session, start to restart

```mermaid
sequenceDiagram
  autonumber
  participant Pi
  participant H as Hook points
  participant S as Task store + file
  participant G as git
  participant M as Model
  participant U as User UI / bus

  Pi->>H: session_start → Activate task
  H->>S: activate (holder, from)
  H->>G: HEAD moved? files changed outside the task?
  S-->>U: Publish change: widget, footer, context_owner

  loop each LLM call
    Pi->>H: context → Build model context
    H->>S: read state (cached by rev)
    H->>M: frame · outline · step context · collapsed steps · steer line
    M->>Pi: tool calls
    Pi->>H: tool_call → Check tool call
    alt task_* call
      H->>S: apply op (gate: reject once, then flag)
      H->>G: verify evidence (done)
      S-->>U: Publish change: widget, notify, bus
      H->>M: one-line reply or step brief
    else git commit
      H->>Pi: command with Task/Step trailers
    end
    Pi->>H: turn_end → Record turn
    H->>H: activity → doing step's record; check 70%
  end

  opt Pi threshold compaction
    Pi->>H: session_before_compact → Intercept compaction (cancel)
  end

  Pi->>H: agent_settled → Finish run
  H->>S: flush record, steer outcome
  S-->>U: run summary
  opt restart pending (done gate > 50%, > 70%, or threshold)
    H->>G: HEAD, dirty files
    H->>S: checkpoint
    H->>Pi: sendUserMessage("/selfim-task resume <id>")
    Pi->>Pi: newSession(parentSession, task id)
    Note over Pi: the new session starts again at Activate task
  end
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
