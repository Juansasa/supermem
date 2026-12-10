# selfim-task-extension: architecture

Diagrams for the [spec](spec.md): how the extension is built inside, which part acts at each Pi event, and where data goes.

## 1. Architecture

```mermaid
flowchart TB
  subgraph PI["Pi runtime"]
    EV["Pi events<br/>session_start · input · before_agent_start<br/>tool_call · tool_execution_end · turn_end<br/>session_before_compact · agent_settled · session_shutdown"]
    API["ExtensionAPI<br/>registerTool · registerCommand · sendMessage<br/>sendUserMessage · getContextUsage · newSession (commands only)"]
  end

  subgraph TX["selfim-task-extension"]
    direction TB
    CORE["core<br/>event router · fail-open wrapper · mode<br/>(interactive · RPC · print/JSON)"]

    subgraph LLM["LLM-facing"]
      TOOLS["tools<br/>task_plan · task_update · task_step<br/>task_note · task_view"]
      VIEW["plan view<br/>compact, refreshed on change"]
      STEER["steer line<br/>on each user prompt mid-task"]
    end

    subgraph CONT["continuity"]
      RST["restart controller<br/>threshold check · plan-current check<br/>checkpoint · resume"]
      RB["resume block builder<br/>plan + git log + git status<br/>decisions + last failure"]
      CMD["/selfim-task<br/>list · resume · new · done · drop"]
    end

    subgraph SVC["services"]
      STORE["task store<br/>append + replay JSONL"]
      GIT["git reader<br/>HEAD · status · diff --stat · log<br/>commit exists"]
      TRL["trailer injector<br/>rewrites git commit commands"]
      EVD["evidence checker<br/>commit · files · tool exit 0"]
      BUS["bus publisher<br/>pi.events"]
    end
  end

  EV --> CORE
  CORE --> LLM
  CORE --> CONT
  LLM --> SVC
  CONT --> SVC
  TOOLS -- "registerTool" --> API
  VIEW -- "in context" --> API
  CMD -- "registerCommand · newSession" --> API
  RST -- "sendUserMessage(/selfim-task resume)" --> API
```

| Part | Role | Depends on |
|---|---|---|
| `core` | subscribes to Pi events, routes them, wraps every call (fail open), knows the run mode | all parts |
| `tools` | the LLM's way to plan, change the plan, set step status, record notes, view history | store, evidence checker, bus |
| `plan view` | the compact plan in context, refreshed after each change | store, git reader |
| `steer line` | on each user prompt during an active task: "update the plan if needed; if unsure, ask the user" | store, bus |
| `restart controller` | early-restart threshold at turn boundaries; cancels auto-compaction at threshold; checkpoint; triggers resume | store, git reader, bus |
| `resume block builder` | the context a new session starts with | store, git reader |
| `/selfim-task` | list, resume, new, done, drop; runs `newSession` for restarts | store, resume block builder |
| `task store` | appends events, replays them into current state | — |
| `git reader` | read-only git queries | — |
| `trailer injector` | adds `Task:` / `Step:` trailers to `git commit` commands it can parse safely | store |
| `evidence checker` | verifies "done" evidence | git reader, store |
| `bus publisher` | announces task facts and `context_owner: task` | — |

## 2. Pipeline steps

```mermaid
flowchart TB
  S0(["Pi starts (interactive · RPC · print/JSON)"]) --> S1

  S1["session_start"]:::ev --> M1["core: mode; open tasks in this worktree?<br/>resume pending (task id from command, env or marker)?<br/>→ yes: resume block into context, plan view on<br/>bus: context_owner: task (if a task is active)<br/>flag abandoned tasks (untouched N days)"]

  M1 --> S2["input (each prompt)"]:::ev
  S2 --> M2["steer line (task active, not the starting prompt):<br/>'update the plan if needed; if unsure, ask the user'"]

  M2 --> S3["before_agent_start"]:::ev
  S3 --> M3["plan view: current goal and steps in context"]

  M3 --> LOOP

  subgraph LOOP["turns (repeat)"]
    direction TB
    T1["tool call: task_* tools"]:::ev --> MT1["store: append plan / step / note events<br/>evidence checker: verify 'done'<br/>plan view: refresh · bus: plan_changed, step_done"]
    MT1 --> T2["tool_call: git commit"]:::ev --> MT2["trailer injector: add Task / Step trailers if missing"]
    MT2 --> T3["tool_execution_end"]:::ev --> MT3["evidence checker: remember exit codes for checks"]
    MT3 --> T4["turn_end"]:::ev --> MT4["restart controller: context over early-restart threshold?<br/>→ plan current? if not, ask agent once to update<br/>→ end the run at this boundary"]
  end

  LOOP --> S4["session_before_compact"]:::ev
  S4 --> M4["reason threshold → cancel; restart at run end<br/>reason overflow → allow (safety net)<br/>reason manual → allow"]

  M4 --> S5["agent_settled"]:::ev
  S5 --> M5["restart pending?<br/>→ write checkpoint (git HEAD, dirty files, next step)<br/>→ RPC / interactive: sendUserMessage('/selfim-task resume &lt;id&gt;')<br/>→ print / JSON: write .restart marker, let Pi exit"]

  M5 --> S6["/selfim-task resume (command)"]:::ev
  S6 --> M6["newSession(parentSession, setup: resume block)<br/>→ new session starts at session_start"]
  M6 --> S1

  M5 --> S7["session_shutdown"]:::ev
  S7 --> M7["nothing to save: every change was already appended"]

  classDef ev fill:#eef,stroke:#88a
```

**No active task:** only `/selfim-task` and the abandoned-task check run; Pi's auto-compaction works as usual.

## 3. Data flow

```mermaid
flowchart LR
  subgraph IN["Inputs"]
    LLMIN["LLM tool calls<br/>task_plan · task_update<br/>task_step · task_note"]
    PROMPT["user prompts<br/>(trigger the steer line)"]
    CTXU["context usage<br/>getContextUsage()"]
    GITIN[("git<br/>HEAD · status · diff --stat<br/>log since task start · commits")]
    START["task id from ticket<br/>env SELFIM_TASK · flag · command"]
  end

  subgraph X["Inside the extension"]
    REPLAY["replay → current plan state"]
    CHECK["checks<br/>evidence · plan current · threshold"]
    BUILD["build plan view<br/>build resume block"]
  end

  subgraph OUT["Outputs"]
    J[(".pi-tasks/&lt;id&gt;.jsonl<br/>task · plan · update · step<br/>note · checkpoint · resume · done")]
    MK[(".pi-tasks/&lt;id&gt;.restart<br/>(print/JSON only)")]
    TOAGENT["to the agent<br/>plan view · resume block<br/>steer line · 'update the plan' ask"]
    CMT["git commit trailers<br/>Task: · Step:"]
    BUSOUT(["pi.events<br/>task_started · plan_changed · step_done<br/>steer · checkpoint · restarted · resumed<br/>task_done · context_owner"])
  end

  subgraph CONS["Consumers"]
    STARTER["whatever started Pi<br/>(headless: reads marker, restarts)"]
    SELFIM["selfim extension<br/>(optional: records discrete facts)"]
    SUMMARY["last commit message / PR<br/>(optional summary at done)"]
  end

  LLMIN --> CHECK --> J
  START --> REPLAY
  J --> REPLAY --> BUILD --> TOAGENT
  PROMPT --> CHECK
  CTXU --> CHECK
  GITIN --> CHECK
  GITIN --> BUILD
  CHECK --> MK --> STARTER
  LLMIN --> CMT
  CHECK --> BUSOUT --> SELFIM
  J -. "at done" .-> SUMMARY
```

| Data | Direction | Content | Kept |
|---|---|---|---|
| task JSONL | out, then replayed in | plan, step status, plan changes with `by`/`reason`, notes, checkpoints, resumes | until the task is done or dropped, then deleted (optional summary to the last commit or PR) |
| restart marker | out | task id to resume | removed when the starter restarts Pi |
| git state | in | HEAD, dirty files, diff stats, log, commit existence | never copied; read live |
| commit trailers | out (into git) | `Task:`, `Step:` | in git history |
| plan view, resume block | out (to the agent) | built fresh from replay + git | in Pi's own session, not stored by the extension |
| bus events | out | discrete facts only | not stored by this extension |
| user prompts | in | trigger the steer line; content not read | never stored |
