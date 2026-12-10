# selfim-pi-extension: architecture

Diagrams for the [spec](spec.md): how the extension is built inside, which module acts at each Pi event, and where data goes.

## 1. Architecture

```mermaid
flowchart TB
  subgraph PI["Pi runtime"]
    EV["Pi events<br/>session_start · input · before_agent_start<br/>tool_call · tool_result · tool_execution_end<br/>message_update · message_end · turn_end<br/>session_compact · agent_settled · session_shutdown"]
    API["ExtensionAPI<br/>registerTool · registerCommand<br/>sendMessage · getContextUsage · abort"]
  end

  subgraph EXT["selfim-pi-extension"]
    direction TB
    CORE["core<br/>entry point · event router (fixed module order)<br/>fail-open wrapper · timing · env · mode"]

    subgraph POLICY["applies policy"]
      INJ["inject"]
      CTX["context"]
      GATE["gate"]
      GRD["guards"]
      NOTE["notes"]
    end

    subgraph OBSERVE["observes"]
      CAP["capture"]
      INT["interventions"]
    end

    subgraph SHARED["shared services (passed explicitly, no globals)"]
      SLOTS["slots<br/>in-memory policy, reload on hash change"]
      NORM["normalizer<br/>family · area · err_class · sig"]
      RED["redactor"]
      WR["spool writer<br/>buffered async appends"]
      STATE["session state<br/>seq · run · turn · first-touch set<br/>manifest · health counters"]
      HK["housekeeping<br/>heartbeat · sweep · retention"]
    end

    CMD["commands<br/>/selfim · on/off · show · allow · pause"]
  end

  EV --> CORE
  CORE --> POLICY
  CORE --> OBSERVE
  POLICY --> SHARED
  OBSERVE --> SHARED
  CMD --> SHARED
  INJ -- "inject block · hints" --> API
  GATE -- "block / warn" --> CORE
  GRD -- "block · abort · steer" --> API
  NOTE -- "selfim_note tool · prompts" --> API
  CMD -- "registerCommand" --> API
```

| Part | Role | Depends on |
|---|---|---|
| `core` | subscribes to Pi events, calls modules in a fixed order, wraps every call (fail open, `hook_ms`), records `env` and run `mode` | all modules |
| `inject` | session-start block (once), first-touch area hints, re-inject after compaction | slots, state |
| `context` | budget thresholds: save-state steer, compaction | slots, `getContextUsage` |
| `gate` | pitfall triggers: warn or block with teaching text; override and pause (interactive only) | slots, normalizer |
| `guards` | per-model limits: sizes, thinking, loops, output cap | slots, state |
| `notes` | `selfim_note` tool; note prompts (interactive only) | slots, state, writer |
| `capture` | writes every event as a discrete line | normalizer, redactor, writer, state |
| `interventions` | corrections, decisions, rephrasing, denials, interrupts | slots (patterns), normalizer, writer |
| `slots` | loads policy files into memory, precompiles triggers | — |
| `normalizer` | command family, area, error class, issue `sig` | slots (`families`, `area_map`) |
| `redactor` | removes secrets before any write | — |
| `writer` | appends to spool and judgment files | — |
| `state` | per-session counters and sets, manifest | — |
| `housekeeping` | heartbeat, stale-session sweep, retention and size cap | — |

**Module order on shared events:** `tool_call`: gate → guards → capture. `tool_result` / `tool_execution_end`: guards (output cap) → capture → interventions. `input`: interventions → notes → capture.

## 2. Pipeline steps

```mermaid
flowchart TB
  S0(["Pi starts (interactive or headless)"]) --> S1

  S1["session_start"]:::ev --> M1["core: enabled? mode? env<br/>housekeeping: sweep stale heartbeats, write heartbeat<br/>slots: load into memory<br/>inject: prepare block<br/>capture: session_start (env, exposed)"]

  M1 --> S2["input (each prompt)"]:::ev
  S2 --> M2["interventions: correction / decision / rephrase?<br/>notes: prompt for a note? (interactive)<br/>capture: prompt, intervention"]

  M2 --> S3["before_agent_start (each run)"]:::ev
  S3 --> M3["inject: first run only → header + rules + index within budget<br/>state: manifest of injected record ids"]

  M3 --> LOOP

  subgraph LOOP["turns (repeat)"]
    direction TB
    T1["message_update (streaming)"]:::ev --> MT1["guards: thinking over limit → abort + steer retry"]
    MT1 --> T2["message_end"]:::ev --> MT2["capture: usage (tokens, ttft, decode speed, ctx %)"]
    MT2 --> T3["tool_call (each)"]:::ev --> MT3["normalizer: family, area<br/>inject: first touch of area → one-line hint<br/>gate: trigger match → warn or block<br/>guards: size limits → block<br/>capture: tool_call, gate, guard"]
    MT3 --> T4["tool_result → tool_execution_end"]:::ev --> MT4["guards: output over cap → replace with summary<br/>capture: tool_result (outcome, err_class, sig, ms)<br/>capture: fix (failure→fix pair), rule_check, fact_check<br/>interventions: denial (blocked by user)"]
    MT4 --> T5["turn_end"]:::ev --> MT5["context: ctx % over threshold → save-state steer / compact<br/>guards: loop detected → steer<br/>notes: prompt at a recorded moment (interactive)<br/>capture: turn_end, checkpoint"]
  end

  LOOP --> S4["session_compact (if any)"]:::ev
  S4 --> M4["inject: re-inject records from manifest<br/>capture: compact"]
  M4 --> S5["agent_settled (each run)"]:::ev
  S5 --> M5["capture: run_end (turns, aborted)<br/>interventions: interrupt if aborted"]
  M5 --> S2
  M5 --> S6["session_shutdown"]:::ev
  S6 --> M6["capture: session_end (reason, measured)<br/>writer: flush<br/>housekeeping: remove heartbeat"]

  classDef ev fill:#eef,stroke:#88a
```

**In headless mode:** note prompts and interventions from typing are skipped, and blocks are final (no `/selfim allow`). Everything else runs the same.

## 3. Data flow

```mermaid
flowchart LR
  subgraph IN["Inputs"]
    PE["Pi event payloads<br/>(prompt text, tool args,<br/>results, usage)"]
    SL[("slots/*.json<br/>rules · index · budgets · triggers<br/>rule_checks · facts · limits<br/>area_map · families · patterns<br/>note_moments · templates")]
    CFG[("pi-extension.json<br/>enabled projects · modules<br/>locations · dev overrides")]
  end

  subgraph X["Inside the extension (memory)"]
    N["normalize<br/>family · area · err_class · sig"]
    D["decide<br/>inject · warn/block · limit · steer"]
    V["verdicts<br/>rule_check · fact_check<br/>(content inspected, not kept)"]
    R["redact + truncate"]
    ST["session state<br/>seq · counters · manifest"]
  end

  subgraph OUT["Outputs"]
    TOAGENT["to the agent<br/>inject block · hints · warnings<br/>block reasons · steers · note prompts"]
    SP[("spool/&lt;sid&gt;.jsonl<br/>discrete events ≤300 B")]
    JD[("spool/&lt;sid&gt;.judgment.jsonl<br/>excerpts ≤80 · error lines ≤160<br/>note fields ≤400")]
    MF[("manifest/&lt;sid&gt;.json<br/>injected record ids")]
    HB[("heartbeat/&lt;sid&gt;<br/>pid · last_ts")]
    ER[("errors.jsonl")]
  end

  subgraph CONS["Consumers (outside)"]
    TI["test ingest (now)<br/>selfim core (later)"]
    DB[("SQLite")]
    PM[("&lt;sid&gt;.processed")]
  end

  PE --> N --> D
  PE --> V
  SL --> D
  SL --> N
  SL --> V
  CFG --> D
  D --> TOAGENT
  D --> ST
  N --> R
  V --> R
  ST --> R
  R --> SP
  R --> JD
  ST --> MF
  ST --> HB
  D -. "errors" .-> ER
  SP --> TI
  JD -. "only for optimization" .-> TI
  TI --> DB
  TI --> PM
  TI -. "renders new slots (later)" .-> SL
```

| Data | Direction | Content | Kept |
|---|---|---|---|
| Pi event payloads | in | full prompts, tool args and results, usage | **never stored**; normalized, checked, then dropped |
| slots | in | learned policy (fixtures in this phase) | read only; rendered by the core later |
| config | in | enabled projects, module switches, locations | read only |
| to the agent | out | inject block, hints, warnings, block reasons, steers, note prompts | in Pi's own session, not by the extension |
| spool | out | discrete events (§5 of the spec) | until processed + N days, or size cap |
| judgment | out | short redacted excerpts, by `ref` | same as its spool file |
| manifest | out | record ids injected this session | same as its spool file |
| heartbeat | out | pid, last timestamp | removed at session end; swept if stale |
| errors | out | extension failures | rotated by size |
