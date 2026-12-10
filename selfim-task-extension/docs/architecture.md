# selfim-task-extension: architecture

Diagrams for the [spec](spec.md): how the extension is built inside, which part acts at each Pi event, and where data goes.

## 1. Architecture

```mermaid
flowchart TB
  subgraph PI["Pi runtime"]
    EV["Pi events<br/>session_start · input · before_agent_start · context<br/>tool_call · tool_execution_end · message_end · turn_end<br/>session_before_compact · agent_settled · session_shutdown"]
    API["ExtensionAPI<br/>registerTool · registerCommand · sendMessage<br/>sendUserMessage · getContextUsage · newSession (commands only)<br/>ui: setWidget · setStatus · notify · appendEntry"]
  end

  subgraph TX["selfim-task-extension"]
    direction TB
    CORE["core<br/>event router · fail-open wrapper · mode<br/>(interactive · RPC · print/JSON) · templates"]

    subgraph AGENT["to the agent (small)"]
      TOOLS["tools<br/>task_plan · task_update<br/>task_step · task_note · task_view"]
      VIEW["task frame · plan outline<br/>re-sent only when changed"]
      STEER["steer line<br/>on each user prompt mid-task"]
      SHAPE["context shaper<br/>done steps → one line each<br/>(sent context only)"]
    end

    subgraph USER["to the user (not in context)"]
      UIR["UI reporter<br/>widget · footer · notify<br/>run summary · session entries"]
      REP["report builder<br/>/selfim-task report · report file (headless)"]
    end

    subgraph STEPS["steps"]
      REC["step recorder<br/>activity → doing step or unassigned"]
      EVD["evidence verifier<br/>against the step record + git"]
      GATE["gate checker<br/>reject once, then flag<br/>step brief at doing"]
    end

    subgraph CONT["continuity"]
      RST["restart controller<br/>threshold · unassigned check<br/>checkpoint · restart"]
      RB["activation builder<br/>renders whatever exists"]
      CMD["/selfim-task<br/>list · resume · new · report<br/>done · drop · preview"]
    end

    subgraph SVC["services"]
      STORE["task store<br/>append + replay JSONL<br/>derive states"]
      GIT["git reader<br/>HEAD · status · diff · log"]
      TRL["trailer injector"]
      BUS["bus publisher"]
    end
  end

  EV --> CORE
  CORE --> AGENT
  CORE --> USER
  CORE --> STEPS
  CORE --> CONT
  AGENT --> SVC
  USER --> SVC
  STEPS --> SVC
  CONT --> SVC
  TOOLS -- "registerTool" --> API
  VIEW -- "in context" --> API
  UIR -- "ui.* · appendEntry" --> API
  CMD -- "registerCommand · newSession" --> API
  RST -- "sendUserMessage(/selfim-task resume)" --> API
```

| Part | Role | Depends on |
|---|---|---|
| `core` | subscribes to Pi events, routes them, wraps every call (fail open), knows the run mode, loads templates (standard S-1) | all parts |
| `tools` | the agent's way to plan, change the plan, set step status, record notes, view history; one-line replies | store, verifier, bus |
| `task frame · plan outline` | layers 1–2 of the agent's context: title, purpose, task decisions, response rule; step titles with status; re-sent only when changed | store |
| `steer line` | on each user prompt during an active task; marks a steer pending so plan changes are attributed `by: user` | store |
| `context shaper` | at Pi's `context` event: replaces each done step's messages with its one-line summary in the request; keeps user prompts and decisions; changes only at done gates, so the prompt cache holds between them | store, step recorder |
| `gate checker` | checks each transition against recorded data and git (spec §4.4); rejects once, then accepts with a flag; renders the step brief at doing; writes `gate` lines | store, verifier, git reader |
| `step recorder` | attributes tool calls, failures, files, commits, checks, turns and tokens to the `doing` step, else to unassigned; writes `record` lines on status change, checkpoint and session end | store, git reader |
| `evidence verifier` | checks "done" evidence against the step record and git; sets `verified` | step recorder, git reader |
| `UI reporter` | widget, footer status, notifications, the end-of-run summary rendered from records, session entries; nothing reaches the LLM | store |
| `report builder` | per-step report for `/selfim-task report`; report file in headless mode | store, git reader |
| `restart controller` | early-restart threshold at turn boundaries; unassigned check; cancels threshold compaction; checkpoint; triggers resume | store, recorder, git reader, bus |
| `activation builder` | one path for new task, startup and restart: renders the task frame, plan outline, step brief and git check from whatever data exists (spec §4.5) | store, git reader |
| `/selfim-task` | list, resume, new, report, done, drop, preview; runs `newSession` for restarts | store, builders |
| `task store` | appends events, replays them, derives states (active, abandoned, goal done, current step) | — |
| `git reader` | read-only git queries | — |
| `trailer injector` | adds `Task:` / `Step:` trailers to `git commit` commands it can parse safely | store |
| `bus publisher` | announces task facts and `context_owner: task` | — |

## 2. Pipeline steps

```mermaid
flowchart TB
  S0(["Pi starts (interactive · RPC · print/JSON)"]) --> S1

  S1["session_start"]:::ev --> M1["store: replay tasks in this worktree, derive states<br/>activate (one path): carried-over id, env id, or the only open task<br/>(held by another live session → warn, don't take over)<br/>→ activate event; activation from existing data; widget + footer<br/>bus: context_owner: task · flag abandoned tasks to the user"]

  M1 --> S2["input (each prompt)"]:::ev
  S2 --> M2["steer line (task active, not the starting prompt)<br/>mark steer pending"]

  M2 --> S3["before_agent_start"]:::ev
  S3 --> M3["task frame + plan outline, only if changed since last seen"]

  M3 --> LOOP

  subgraph LOOP["turns (repeat)"]
    direction TB
    T0["context (before each LLM call)"]:::ev --> MT0["context shaper: done steps → one line each<br/>(sent request only; session untouched)"]
    MT0 --> T1["tool call: task_* tools"]:::ev
    T1 --> MT1["gate checker: check the transition → reject once, then flag<br/>store: plan / update / step / note / gate events<br/>by: user if steer pending, else agent<br/>doing → step brief · done → mark step for collapse;<br/>over step_restart_pct → restart at this boundary<br/>UI: widget, notify · bus: plan_changed, step_status, gate<br/>one-line reply to the agent"]
    MT1 --> T2["tool_call: git commit"]:::ev --> MT2["trailer injector: add Task / Step trailers if missing"]
    MT2 --> T3["tool_execution_end · message_end"]:::ev --> MT3["recorder: attribute tool, failure, files,<br/>check exit code, tokens → doing step or unassigned"]
    MT3 --> T4["turn_end"]:::ev --> MT4["recorder: turn count · UI: footer<br/>restart controller: over early_restart_pct?<br/>→ unassigned file changes? ask agent once<br/>→ end the run at this boundary"]
  end

  LOOP --> S4["session_before_compact"]:::ev
  S4 --> M4["reason threshold → cancel; restart at run end<br/>reason overflow → allow (safety net)<br/>reason manual → allow"]

  M4 --> S5["agent_settled"]:::ev
  S5 --> M5["steer pending? → steer line (outcome)<br/>restart pending?<br/>→ record lines + checkpoint (HEAD, dirty, next, unassigned)<br/>→ RPC / interactive: sendUserMessage('/selfim-task resume &lt;id&gt;')<br/>→ print / JSON: report file + .restart marker, let Pi exit"]

  M5 --> S6["/selfim-task resume (command)"]:::ev
  S6 --> M6["newSession(parentSession, task id)<br/>→ session_start activates (from: checkpoint / command)"]
  M6 --> S1

  M5 --> S7["session_shutdown"]:::ev
  S7 --> M7["recorder: write open step records"]

  classDef ev fill:#eef,stroke:#88a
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
    REPLAY["replay → stored states<br/>derive: active · abandoned<br/>goal done · current step"]
    RECD["step records<br/>(memory, flushed on change)"]
    CHECK["checks<br/>evidence · unassigned · threshold"]
    BUILD["render templates<br/>task frame · outline · step brief<br/>replies · activation · UI · report"]
  end

  subgraph OUT["Outputs"]
    J[(".pi-tasks/&lt;id&gt;/log.jsonl (truth)<br/>task.json · steps/*.json (views)<br/>task · plan · update · step · record · gate<br/>steer · note · checkpoint · activate · done")]
    RF[(".pi-tasks/&lt;id&gt;/report.json<br/>.pi-tasks/&lt;id&gt;/restart<br/>(headless only)")]
    TOAGENT["to the agent (small)<br/>task frame · plan outline · step brief<br/>one-line replies · steer line · activation<br/>done steps collapsed to one line"]
    TOUSER["to the user (not in context)<br/>widget · footer · notify<br/>session entries · report"]
    CMT["git commit trailers<br/>Task: · Step:"]
    BUSOUT(["pi.events<br/>task_started · plan_changed · step_status<br/>steer · checkpoint · restarted · activated<br/>task_done (per-step stats) · context_owner"])
  end

  subgraph CONS["Consumers"]
    STARTER["whatever started Pi<br/>(headless: report, marker)"]
    SELFIM["selfim extension<br/>(optional: records discrete facts)"]
    SUMMARY["last commit message / PR<br/>(optional summary at done)"]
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
  J -. "at done" .-> SUMMARY
```

| Data | Direction | Content | Kept |
|---|---|---|---|
| task JSONL | out, then replayed in | plan, step status with evidence and `verified`, step records (counts, file names, commits, check results), steers, plan changes with `by`/`reason`, notes, checkpoints, activations | until the task is done or dropped, then deleted after the report and bus statistics |
| step records in memory | internal | activity since the last `record` line | flushed on status change, checkpoint, session end |
| report file, restart marker | out (headless) | per-step report; task id to resume | deleted at done/drop; marker removed when the starter restarts Pi |
| git state | in | HEAD, dirty files, diffs, log, trailers | never copied beyond file names and shas |
| commit trailers | out (into git) | `Task:`, `Step:` | in git history |
| to the agent | out | task frame, plan outline, one-line replies, step brief, steer line, activation; done steps collapsed in the sent request | in Pi's session context; kept to the current step's working set |
| to the user | out | widget, footer, notifications, session entries, report | in Pi's UI and session entries, never in the LLM context |
| templates | in | wording, channels, settings | read only; reloaded when the hash changes |
| bus events | out | discrete facts only | not stored by this extension |
| user prompts | in | trigger the steer line; content not read | never stored |
