# selfim-pi-extension: spec

Status: draft for approval · 2026-12-10

Statements attributed to the user are theirs. Everything marked **(my call)** was chosen by Claude and is open to correction.

## 1. Purpose

A single Pi extension that is selfim's agent-side engine for a local-LLM setup. It is built **first and on its own**, as the prerequisite for selfim's learning and skills. The user: "Now create a plan for the extension so we can develop it independently as prerequisite before we dive into the selfim skills".

Its main job is **consistent data collection**. The user: "From harness perspective I'd say collecting consistent data is most important so it can be used for skill distillation and improvement. skill rules will always be updated and required backing from collected data to validate it's effectiveness and if possible figure out what rule change were most effective and not".

Its second job is to **apply learned policy** (inject, warn/block, guard, route) from data it reads, so that later selfim learning can steer the agent without touching extension code.

## Overview

```mermaid
flowchart LR
  subgraph START["Who starts Pi"]
    U["you at Pi's terminal<br/>(interactive)"]
    H["any process with a task<br/>(headless, optional ticket id)"]
  end

  subgraph PI["Pi session (local model)"]
    L["agent loop<br/>prompts · tool calls · model requests"]
    subgraph EXT["selfim-pi-extension (one extension)"]
      direction TB
      C["capture · interventions"]
      I["inject · context"]
      G["gate · guards"]
      N["notes · commands"]
    end
    L <-- "Pi events" --> EXT
  end

  subgraph HOME["~/.selfim"]
    S[("slots/*.json<br/>policy: rules, triggers,<br/>limits, budgets, maps")]
    SP[("spool/&lt;sid&gt;.jsonl<br/>discrete events")]
    J[("spool/&lt;sid&gt;.judgment.jsonl<br/>abstract text, by ref")]
    M[("manifest · heartbeat<br/>processed markers")]
  end

  subgraph LATER["Consumers (outside this project)"]
    T["test ingest script (now)"]
    CORE["selfim core (later):<br/>digest · learn · render slots"]
    DB[("SQLite<br/>analysis")]
  end

  U --> PI
  H --> PI
  S -- "read at session start<br/>(in memory, reload on hash change)" --> EXT
  EXT -- "append" --> SP
  EXT -- "append (redacted)" --> J
  EXT <--> M
  SP --> T --> DB
  SP --> CORE --> DB
  CORE -. "renders" .-> S
```

Detailed diagrams of the internals, the pipeline per Pi event and the data flow: [architecture.md](architecture.md).

The extension is the fixed **mechanism**: it observes the agent loop, writes discrete evidence, and applies whatever **policy** the slots contain. Learning happens outside it (the selfim core, later), which renders new slots that the next session reads. Planners and ticketing systems sit outside the picture: they can only start Pi and pass a ticket id.

### One session, step by step

```mermaid
sequenceDiagram
  autonumber
  actor Starter as You / starter
  participant Pi as Pi agent loop
  participant Ext as selfim extension
  participant Home as ~/.selfim

  Starter->>Pi: start session (interactive or headless + ticket)
  Pi->>Ext: session_start
  Ext->>Home: read slots, sweep stale heartbeats, write heartbeat
  Ext->>Home: spool: session_start (env, exposed)
  Starter->>Pi: prompt
  Pi->>Ext: before_agent_start (first run only)
  Ext-->>Pi: inject header + rules + index (within budget)
  Pi->>Ext: input
  Ext->>Home: spool: prompt / intervention (correction, decision, rephrase)
  loop each tool call
    Pi->>Ext: tool_call
    Ext-->>Pi: gate (warn / block) · guards (limits)
    Ext->>Home: spool: tool_call, gate, guard
    Pi->>Ext: tool result
    Ext->>Home: spool: tool_result, fix, rule_check, fact_check
  end
  Pi->>Ext: message_end / turn_end
  Ext->>Home: spool: usage (tokens, latency), turn_end
  Ext-->>Pi: note prompt or budget steer (if needed)
  Pi->>Ext: agent_settled
  Ext->>Home: spool: run_end
  Pi->>Ext: session_shutdown
  Ext->>Home: spool: session_end · remove heartbeat
```

### Data lifecycle

```mermaid
flowchart LR
  E["event in a hook"] --> W["append to spool<br/>(≤300 B, redacted)"]
  W --> R["session ends<br/>(or killed → swept at next start)"]
  R --> I["consumer ingests<br/>→ SQLite"]
  I --> P["writes &lt;sid&gt;.processed"]
  P --> D["deleted after N days"]
  R -. "not ingested" .-> K["kept up to size cap,<br/>oldest first, warning in /selfim"]
```

## 2. Context

- **Pi:** the open-source coding agent `earendil-works/pi` (MIT), npm `@earendil-works/pi-coding-agent`, docs at pi.dev. Extensions are in-process TypeScript modules receiving `pi: ExtensionAPI`; distributed as Pi packages (npm or git).
- **Setup it serves:** Pi with local models, working **independently**. The user: "Pi will take a ticket with tasks defined [...] there will be the mediator between planner and Pi so i want to avoid coupling here Pi just work by itself or with a ticket [...] The point here is Pi + selfim can work independently". A planner (e.g. Claude) and a ticketing system may exist around it, but the extension knows nothing about them.
- **Not a fork.** Pi exposes every hook needed through its extension API, and releases weekly with frequent breaking changes; a fork would be costly to keep in sync. The extension pins an exact Pi version and is tested against each release's breaking-changes list before bumping **(my call, from research)**.
- **Inspiration:** Kodrack/Pi-forge (ideas only; no code is copied). The user: "We can borrow ideas but build our own".

### Run modes

| Mode | Started by | Differences |
|---|---|---|
| **interactive** | the user at Pi's terminal, general task | overrides (`/selfim allow`, `/selfim pause`) and note prompts as designed; the user's corrections, denials, interrupts and rephrasing are the interventions |
| **headless** | any process starting Pi with a task (print/JSON/RPC mode), e.g. a mediator reading a ticket | records `ticket` if passed in (`SELFIM_TICKET` env var or a flag); never waits for a person: blocks are final, the block message carries the alternative, note prompts are skipped; outcome and blocks are recorded for whoever reads the result |

The mode is detected from how Pi was started and recorded in `env.mode`. Feedback from a ticketing system (rejected, reopened) never flows through Pi; the selfim core may import it later by ticket id.

## 3. Principles

1. **The harness is the measuring instrument; keep it stable.** Same schema, enums, error taxonomy, issue signatures and units across models, projects and versions. Any change to how things are measured is flagged ([§8](#8-versioning)).
2. **Mechanism in code, policy in data, knowledge in skills.** The extension contains mechanisms only. What to inject, warn about, block, limit or route comes from **slots** (data files) it reads. How-to knowledge lives in skills.
3. **selfim changes data, never extension code.** A lesson that needs a new kind of mechanism becomes a suggestion for a developer.
4. **Discrete metrics first.** Events hold typed, discrete values (counts, durations, sizes, closed enums, hashes). Abstract text (goals, wording, reasons) goes to a separate *judgment* store, referenced by id, read only during optimization by an LLM plus the user. The user: "prioritize registering and collecting measurable discrete values like latency, frequency of failure etc and leave the not so predictable and non-discrete/abstract information so intelligent LLM + human supervision can be used when we run optimization".
5. **Content-free.** No tool output, file contents, argument values, full prompts or assistant text are stored. The user: "selfim is interested in workflow and processes not specifically what input were used".
6. **One extension, internal modules.** One entry point, explicit ordering on shared events, explicit state passing between modules (no globals), one config, each module switchable.
7. **Fail open.** A failing module logs and gets out of the way; it never breaks the session or blocks a call by accident.

## 4. Modules and pipeline

| Module | Responsibility |
|---|---|
| `core` | entry point, module wiring and ordering, config, `env` record, fail-open wrapper, timing |
| `capture` | events → spool; normalizer; issue signatures; capture health; heartbeat |
| `slots` | load slot files into memory at session start; reload on hash change; stub fixtures |
| `inject` | session-start block within budget; first-touch area hints; manifest; re-inject after compaction |
| `gate` | pitfall triggers: warn or block with a teaching reason citing the record id; override and pause |
| `notes` | `selfim_note` tool; note-prompt moments with caps |
| `interventions` | detect corrections, decisions, denials, interrupts, rephrasing; post-session human fixes are detected later by the core from git |
| `guards` | per-model limits: oversized writes/edits, runaway thinking, loops, oversized output |
| `context` | budget thresholds: save-state steer, compaction trigger, purpose re-anchor |
| `commands` | `/selfim` subcommands available in this phase |

A **session** is a Pi session (`session_start` … `session_shutdown`), one spool file per session. A session contains one or more **runs** (one per prompt: `before_agent_start` … `agent_settled`), each with turns.

Pipeline (Pi events; exact names verified against the pinned Pi version at build time):

| # | Point | Mechanism | Reads (slots) | Writes (spool) |
|---|---|---|---|---|
| 1 | session start (`session_start`, reason startup/new/resume/fork/reload) | enabled check; sweep stale heartbeats; heartbeat; prepare inject block | `rules`, `index`, `budgets`, manifest (resume/fork) | `session_start` + `env` + `exposed` |
| 1b | first run of the session (`before_agent_start`) | inject the block once per session (not on every run) | — | — |
| 2 | user prompt (`input`) | flag corrections, decisions, rephrasing; maybe note prompt | `patterns`, `note_moments` | `prompt`, `intervention` |
| 4 | tool call (`tool_call`) | area detection → first-touch hint; gate; guards; log | `area_map`, `triggers`, `limits` | `tool_call`, `gate`, `guard` |
| 5 | tool result (`tool_execution_end`, `tool_result`) | outcome; failure→fix pairing (same command family); output cap; rule compliance check; fact probe check | `families`, `limits`, `rule_checks`, `facts` | `tool_result`, `fix`, `rule_check`, `fact_check` |
| 6 | streaming / message end (`message_update`, `message_end`) | usage, latency; abort runaway thinking | `limits` | `usage`, `guard` |
| 7 | turn end (`turn_end`) | note prompts; budget steer/compaction; loop detection; checkpoint | `note_moments`, `budgets`, `limits` | `turn_end`, `note`, `guard` |
| 8 | compaction (`session_compact`) | re-inject from manifest at zero LLM cost | manifest | `compact` |
| 9a | run end (`agent_settled`) | close the run; counts per run | — | `run_end` |
| 9b | session end (`session_shutdown`) | end marker; remove heartbeat | — | `session_end` |

Module order on `tool_call`: `gate` → `guards` → `capture` (so capture logs the final decision).

## 5. Data written: event schema v2

All events are JSONL lines in an append-only spool, one file per session: `~/.selfim/spool/<session_id>.jsonl` **(my call; the runtime location follows the selfim design's runtime repo)**. Each line is one atomic append of at most ~300 bytes.

### Envelope (every event)

| Field | Type | Notes |
|---|---|---|
| `v` | int | schema version (2) |
| `sid` | string | Pi session id |
| `seq` | int | per-session sequence |
| `ts_ms` | int | epoch ms |
| `kind` | enum | see below |
| `agent_id` | string? | subagent, if any |
| `hook_ms` | int | sync time spent by the extension on this event |
| `ref` | string? | id into the judgment store |

`kind` ∈ {session_start, prompt, run_end, tool_call, gate, guard, tool_result, fix, rule_check, fact_check, usage, turn_end, compact, note, intervention, session_end}.

### Per-kind fields

| kind | Fields |
|---|---|
| `session_start` | `env` (§8), `exposed` (§8), `source` ∈ {startup, new, resume, fork, reload}, `parent_sid?`, `fork_seq?` (counting starts here, so the parent's history isn't counted twice), `head` (git sha), `ticket?`, `injected_chars`, `manifest` (path; injected record ids live in the manifest file) |
| `prompt` | `chars`, `steer` (bool) |
| `run_end` | `run`, `turns`, `aborted` (bool) |
| `tool_call` | `tool`, `family`, `area`, `in_bytes` |
| `gate` | `record_id`, `action` ∈ {warn, block, allow_override}, `sig` |
| `guard` | `guard` ∈ {write_size, edit_size, bash_size, thinking, loop, malformed_call, output_cap, budget_save, budget_compact}, `action` ∈ {warn, block, abort, steer, cap}, `value`, `limit` |
| `tool_result` | `tool`, `family`, `outcome` ∈ {ok, fail, blocked, aborted, timeout}, `err_class`, `sig`, `tool_ms`, `out_bytes`, `retry_of?` |
| `fix` | `fail_seq`, `fix_seq`, `family`, `sig` |
| `rule_check` | `record_id`, `result` ∈ {compliant, violated} |
| `fact_check` | `record_id`, `result` ∈ {verified, contradicted} |
| `usage` | `model`, `model_family`, `in_tok`, `out_tok`, `cache_r_tok`, `cache_w_tok`, `reason_tok`, `ttft_ms`, `decode_tok_s`, `total_ms`, `ctx_pct`, `stop` |
| `turn_end` | `turn`, `ctx_pct`, `tools`, `fails` |
| `compact` | `trigger` ∈ {manual, auto}, `before_tok`, `after_tok`, `reinjected` (count) |
| `note` | `note_kind` ∈ {correction, decision, pitfall, fact}, `chars` (fields go to judgment) |
| `intervention` | `by` ∈ {user, supervisor}, `type` ∈ {correction, denial, interrupt, rephrase, after_fix, reject, reopen}, `detected` ∈ {pattern, note, hook, git, ticket, command}, `subject_sig`, `area`, `after_seq?`, `related_record?` |
| `session_end` | `reason` ∈ {normal, aborted, off, error, killed}, `runs`, `turns`, `measured` (bool) |

`err_class` ∈ {file_not_found, permission, syntax, timeout, conflict, network, auth, not_found, other}. `family` is a normalized command family (e.g. `helm.template`, `kubectl.apply`, `git.commit`, `edit`, `read`). `area` comes from the area map. `sig` is a stable hash of (area, family, err_class) for failures, or (pattern, subject) for interventions, computed by the normalizer.

### Judgment store

Abstract text goes to `~/.selfim/spool/<session_id>.judgment.jsonl`, keyed by `ref`: flagged prompt excerpts (≤ 80 chars), one-line error text (≤ 160 chars), note fields (≤ 400 chars). Redacted before writing. Not read by the extension.

### Size and safety

- Hard cap per line (~300 bytes); longer values are truncated. `session_start` is exempt (it carries `env` and `exposed`).
- Redaction of known secret patterns and secret-looking env values before any write, in both files.
- Every failure is its own event (needed for failure→fix pairing and crash safety); collapsing repeats is done later, in the core's digest.

## 6. Data read: slots

Slots are JSON files rendered by selfim's core later. For this project they come from **fixtures**, so every mechanism can be built and tested before any learning exists.

**This project owns the slot formats** as a versioned contract (`slot_ver` in each file); the future selfim core must render to them. Exact formats (trigger matcher grammar, `when`/`expect` for rule checks, fact probes) are defined in this project's plan, with JSON Schemas and fixtures.

Location: `~/.selfim/slots/` **(my call)**, one file per slot and scope, e.g. `triggers@p_infra@qwen3.6.json`. Each file carries `{ "slot", "scope", "model_family", "hash", "content" }`.

| Slot | Content |
|---|---|
| `rules` | short always-loaded lines with record ids |
| `index` | project index lines |
| `budgets` | inject max chars, save-state and compact thresholds |
| `triggers` | pitfall matchers (tool, command family, regex in a safe subset, path glob), mode warn/block, teaching message, record id |
| `rule_checks` | `{record_id, when, expect}` for checkable rules |
| `facts` | `{record_id, target, probe_family, expect}` for checkable facts |
| `limits` | per model family: write/edit/bash sizes, thinking chars, output cap, loop sensitivity |
| `area_map` | command families and path globs → area; area → covering skill |
| `families` | command normalization rules |
| `patterns` | correction, decision and rephrase detection patterns |
| `note_moments` | which moments prompt a note; caps |
| `templates` | wording, structure and channel of every injection ([below](#templates-standard-s-1)) |

Scope precedence when several files of the same slot apply: project + model family > project > model family > global; list-type slots (rules, triggers, checks) are merged, with the more specific scope winning on the same record id **(my call)**.

Project identity follows the selfim design: normalized git remote (`host/owner/repo`), falling back to the repo's first-commit sha; folders that aren't git repos are not supported.

Loading: all applicable slots load into memory at session start (trigger patterns precompiled); a slot is reloaded only when its file hash changes. Missing slots mean "no policy" (the mechanism does nothing), never an error.

### Templates (standard S-1)

Follows [standard S-1](../../pi-extension-standards.md#s-1--agent-facing-text-and-tunables-are-data-not-code): the code decides when each injection fires; wording, structure, channel and caps come from the `templates` slot, so changing them needs no rebuild or redeploy. Its tunable numbers already live in data (`budgets`, `limits`, `note_moments`). Built-in defaults ship in the package; the slot's scope precedence above replaces S-1's user/project layering. A missing `templates` slot means the built-in defaults, not "no policy".

| Template | Fires | Placeholders | Default channel |
|---|---|---|---|
| `inject_block` | first run of the session | `project`, `n_items`, `tokens`, `rules`, `index` | `message` |
| `reinject` | after compaction | `rules`, `index`, `purpose` | `message` |
| `area_hint` | first touch of an area | `area`, `skill`, `hint` | tool result |
| `gate_warn` | trigger in warn mode | `record_id`, `message`, `family` | tool result |
| `gate_block` | trigger in block mode | `record_id`, `message`, `override` (interactive only) | block reason |
| `guard_size` | write/edit/bash over size limit | `kind`, `size`, `limit` | block reason |
| `guard_output_cap` | tool output over cap | `size`, `limit`, `head`, `tail` | tool result (replaces output) |
| `guard_thinking_retry` | runaway thinking aborted | `chars`, `limit` | `message` |
| `guard_loop` | loop detected | `family`, `count` | `message` |
| `save_state` | context over the save-state threshold | `ctx_pct` | `message` |
| `note_prompt` | a note moment (interactive) | `moment`, `fields` | `message` |

Agent-facing templates follow [standard S-2](../../pi-extension-standards.md#s-2--render-for-the-model-never-dump-data): plain labelled lines, never raw data. The teaching text of a pitfall stays in the `triggers` slot (it's learned knowledge); the template only frames it. Every injection's spool event carries `{template, version, hash, channel, chars}`, and `exposed` includes `templates@<scope>`.

## 7. Behaviour details

- **Enabled check:** the extension does nothing in projects not enabled. In this phase, enablement is a list in the extension's config **(my call; later it moves to selfim's registry)**.
- **Inject:** a header line (`selfim · <project> · N items · ~X tokens`), then rules and index, cut to the budget by priority. The manifest (record ids injected) is kept per session for re-injection after compaction.
- **Gate:** warn = allow + one injected line; block = deny with the teaching message. In interactive mode a one-shot override exists (`/selfim allow <id>`) and `/selfim pause` disables the gate for the session; in headless mode blocks are final. Trigger regexes are restricted to a safe subset and matched under a time budget.
- **Interventions:** corrections, decisions and rephrasing are detected by patterns and prompt similarity (script only); denials and interrupts from Pi events. Interactive mode only; feedback on headless runs comes from outside Pi, later.
- **Checks on content:** rule compliance and fact probes may inspect arguments or output **in memory** to reach a verdict; only the verdict is stored.
- **Notes:** `selfim_note` takes named fields with length limits; prompts are capped (one per turn, a per-session cap, no repeat when the same note exists).
- **Guards:** all limits from the `limits` slot; the runaway-thinking guard can only end the whole run (Pi has no "stop thinking only"), so it aborts and steers a retry with a shorter answer, and records it; every firing is an event, so each guard's effect and cost can be measured and noisy guards retired.
- **Context:** thresholds from `budgets`; steers to save state, then compaction; purpose and manifest re-injected afterwards. If the selfim-task extension announces `context_owner: task` on the event bus, this module backs off for that session and only captures what happens ([selfim-task-extension](../../selfim-task-extension/docs/spec.md)).
- **Subagents:** Pi has no built-in subagents; `agent_id` is filled only if a subagent package runs this extension in its child sessions (deferred).

## 8. Versioning

Every `session_start` records:

```json
{
  "env": {
    "harness": "pi", "harness_ver": "1.9.0",
    "extension": "selfim-pi-extension", "extension_ver": "0.1.0", "extension_sha": "<git sha>",
    "mode": "interactive",
    "modules": { "capture": "on", "inject": "on", "gate": "on", "notes": "on", "interventions": "on",
                 "guards": "on", "context": "on" },
    "schema_ver": 2, "normalizer_ver": "n1", "config_hash": "<hash>",
    "model": "<model id>", "model_family": "<family>"
  },
  "exposed": { "rules@<scope>": "<hash>", "triggers@<scope>": "<hash>", "limits@<family>": "<hash>",
               "templates@<scope>": "<hash>" }
}
```

Each release declares its change kind **(my call)**:

| Kind | Touches | Effect downstream |
|---|---|---|
| `measurement` | capture fields, normalizer, `sig`, schema | boundary: comparisons across it are flagged; trials restart |
| `behaviour` | inject, gate, guards, budget logic | an experiment with its own verdict; per-module attribution |
| `neutral` | refactor, logging, performance | recorded; hook latency watched |

Undeclared counts as `measurement`. A release doesn't mix kinds. Template and slot edits aren't releases: they're data changes, recorded through `exposed`.

## 9. Configuration

`~/.selfim/pi-extension.json` **(my call)**: enabled projects, module on/off, spool and slots locations, override of limits for development. `config_hash` covers it.

## 10. Robustness

- Every handler wrapped: errors are logged to `~/.selfim/errors.jsonl`, never thrown into Pi.
- Synchronous work on hot events (`tool_call`, streaming) is minimal; writes are buffered and flushed asynchronously; `hook_ms` is recorded per event.
- Heartbeat file per live session (`pid`, `last_ts`).
- Capture health: counts per event kind per session; a session missing expected kinds is marked `measured: false`.

## 11. Cleanup and processing state

The extension ships before the selfim core, so it owns its own housekeeping **(my call)**:

| Item | Rule |
|---|---|
| spool, judgment and manifest files | a consumer (the core later, a test ingest script now) writes a `<sid>.processed` marker after reading a spool; processed files older than N days are deleted; unprocessed files are kept up to a total size cap, then the oldest go first, with a warning in `/selfim` |
| heartbeats | swept at every `session_start`: a heartbeat whose process is gone closes that session (`session_end` with `reason: killed`) |
| error log | rotated by size |
| format changes | every line carries `v`; a format change is a `measurement` release |

**Storage choice:** hooks append JSONL (one append, no locks, no dependencies, a torn last line is skipped); analysis happens in SQLite after ingest (Node's built-in `node:sqlite`, no native dependency). The ingest is the core's job; this project ships only a small test ingest script to prove the contract.

## 12. Commands in this phase

`/selfim` (status: enabled, modules, slot versions, last session counts), `/selfim on` / `off`, `/selfim show` (what is injected and which triggers are active, with sizes), `/selfim allow <id>`, `/selfim pause`, `/selfim preview <template>` (renders a template against the current session, with channel, size and source scope, without injecting it). `learn`, `benchmark`, `settings`, `drop`, `pin` belong to the selfim core and come later.

## 13. Testing

- **Fixtures:** slot fixtures and recorded Pi sessions as test inputs. No recordings exist yet, so the plan starts by recording a small set of real local-model sessions (interactive and headless).
- **Event-level tests:** feed recorded events through the modules; assert the exact spool output (schema-valid, deterministic, content-free).
- **Live smoke tests** against the pinned Pi with a local model.
- **Performance budget:** synchronous hook time p95 under a few ms per event **(my call)**, checked in tests.
- **Schema validation** of every spool line in tests.

## 14. Out of scope

selfim core (digest, learning, lifecycle, rendering slots, benchmark, ledger aggregation), the Claude Code plugin, any planner or ticketing integration (a ticket id is only passed in), the router (dropped from this phase), subagent support, local server discovery, the database (the spool is the contract; ingesting it is the core's job).

## 15. To verify at build time

- Exact event names and payload fields in the pinned Pi version (`input`, `tool_call`, `tool_execution_end`, `message_end`, `agent_settled`, `session_compact`, `before_agent_start`, virtual models).
- Whether local servers (Ollama, llama.cpp, LM Studio, vLLM) report usage for every model; fallback when they don't.
- Whether an extension can control which context files load (Pi-forge needed a patch to drop `CLAUDE.md`).
- Ordering guarantees between async handlers.

## 16. Calls made by Claude

1. Pi package pinned to an exact Pi version, no fork.
2. JSONL spool per session as the write contract (no database inside the extension).
3. Spool, slots and config locations under `~/.selfim/`.
4. Enablement list in the extension config for now.
5. Module order on `tool_call`: gate → guards → capture.
6. Change kinds per release (measurement / behaviour / neutral).
7. Performance budget for synchronous hook work.
8. Safe regex subset and time budget for triggers.
9. Session = Pi session; injection once per session; runs and turns counted inside.
10. This project owns slot formats; scope precedence; identity from normalized remote / first commit.
11. Content may be inspected in memory for checks; only verdicts stored.
12. Every failure its own event; collapsing in the digest. `session_start` exempt from the line cap.
13. Template ids, placeholders and default channels (§6); `templates` as a slot with the usual scope precedence.
13. Headless mode: blocks final, no note prompts; ticket id only passed in.
14. Router and subagents out of this phase.
15. Cleanup: processed markers, retention, size cap, heartbeat sweep; JSONL write path, SQLite after ingest.
