# Pi extension standards

Standards shared by our Pi extensions ([selfim-pi-extension](selfim-pi-extension/docs/spec.md), [selfim-task-extension](selfim-task-extension/docs/spec.md)). Each spec links here instead of repeating them.

## S-1 · Agent-facing text and tunables are data, not code

The user: "let make this a standard for our extensions so these changes dont require rebuild and redeploy of extensions to take effect". And: "I guess it will take many tries before we find a solid structure of injection".

**Split:**

| In code (needs a release) | In data (takes effect at the next session start) |
|---|---|
| *when* an injection fires (the injection point) | *what* it says: text, sections, order |
| which placeholders exist and how they are filled | *where* it goes: channel |
| validation, fallback, measurement | on/off per injection |
| | size caps (lines, chars) |
| | tunable numbers: thresholds, day counts, caps |

### Template file

One file per extension:

```json
{
  "v": 1,
  "templates": {
    "steer": {
      "version": "s2",
      "enabled": true,
      "channel": "prompt_suffix",
      "max_chars": 200,
      "text": "User input during task {task_id}: update the plan with task_update if this changes it; if unsure, ask the user before continuing."
    },
    "plan_view": {
      "version": "p1",
      "channel": "message",
      "max_lines": 20,
      "sections": ["goal", "current_step", "next_steps", "parked"],
      "text": "Task {task_id}: {goal}\n{steps}"
    }
  },
  "settings": {
    "early_restart_pct": 70
  }
}
```

| Field | Meaning |
|---|---|
| `version` | free label, bumped by whoever edits the text; recorded on every injection |
| `enabled` | `false` skips the injection; the mechanism still runs and records that it would have fired |
| `channel` | to the agent: `system` (appended to the system prompt; every change invalidates the prompt cache), `message` (a separate context message), `prompt_suffix` (attached to the user's prompt), tool result. To the user only: `ui` (widget, footer status, notification or session entry; never sent to the LLM) |
| `text` | wording with `{placeholders}` from the injection point's declared list |
| `sections` | for structured blocks: which parts, in which order |
| `max_lines` / `max_chars` | hard caps; over-cap output is cut, and the cut is recorded |
| `settings` | the extension's tunable numbers, by name |

Each extension's spec lists its injection points, their placeholders, the channels each point supports, and its settings.

### Location and precedence

1. built-in defaults, shipped in the package (always complete, used as fallback)
2. user file
3. project file (optional)

A later layer overrides an earlier one per template and per setting, not per file. Each extension's spec names its paths.

### Reload

Files are read at every `session_start` (any reason, including `/reload`) and reloaded only when their hash changes. Editing a template never needs a rebuild, reinstall or Pi restart; the next session uses it.

### Fail open

A broken file, an unknown placeholder, a channel the injection point doesn't support, or an invalid setting falls back to the **built-in default for that one template or setting**, logs an error, and shows a warning in the extension's status command. The agent is never blocked by a template problem.

### Measurement

- Every injection records `{template, version, hash, channel, chars}` in the extension's event (spool line or bus event), so outcomes can be compared per version.
- The merged templates' hash is recorded at session start (`exposed`), like slots.
- A template or setting edit is a **data change**, not a release; it doesn't need a release kind (selfim-pi-extension §8).

### Preview

Each extension offers `/<command> preview <template id>`: renders the template against the current state, with channel, size and which layer it came from, without injecting it.

### Variants (reserved)

A template may later hold two versions and a selection rule (`fixed`, or alternate per session) for A/B tests. The field is reserved; not built until one version is clearly worth testing against another **(my call)**.

### Later: tuned by selfim

The template format is a slot format: selfim's core can render template and setting files the same way it renders other slots. Rewriting injection text is then "selfim changes data, never extension code".

## S-2 · Render for the model, never dump data

The user: "is this structure and format optimal for llm ?"

Stored data is shaped for code (JSON, typed, validated). What the model sees is rendered from it by templates, shaped for the model:

| Rule | Why |
|---|---|
| **plain labelled lines, one fact per line** (`Done when: …`, `Needs: …`) | quotes, braces and repeated keys cost tokens and carry no meaning; small local models follow labelled lines more reliably than nested structures, and don't echo JSON back |
| **status as words** (`done`, `doing`, `next`, `parked`, `unverified`), not symbols | symbols can cost several tokens each and are ambiguous to small models. Symbols are fine in the user's UI |
| **short stable ids** (`T-142`, `S3`), the same in stored data, rendered text and tool parameters | one name per element, so the model never translates between vocabularies |
| **only what the current work needs**: no statistics, timestamps, hashes, session ids or holder data | those are for the user and selfim |
| **fixed order and wording**: the stable part first; the same state renders the same text | the prompt cache holds |
| **caps per block** (lines or chars, as settings) | context stays bounded however much data exists |
| **tool parameters flat and typed**: ids, enums, length caps, no nested objects; replies one line in the same style | small models fill flat schemas reliably |
| **exports in two renders**: text when another agent reads it, JSON when a program does | each reader gets its format |
