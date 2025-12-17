# Turn-level Telemetry Plan (OTEL + notify)

## Background

Codex currently exposes two observability surfaces with different strengths:

- **OpenTelemetry (OTEL) log events**: good for fine-grained, real-time traces of what’s happening (requests, streaming, tool decisions/results). Current catalog includes `codex.user_prompt`, `codex.sse_event`, `codex.tool_decision`, `codex.tool_result`, etc.
- **`notify` hook**: emits a JSON payload to an external program on `"agent-turn-complete"` that includes high-level summary fields such as `thread-id`, `turn-id`, `input-messages`, and `last-assistant-message`.

Operationally, we want **turn-level monitoring**:

1. A turn starts when the user submits input.
2. During the turn we can observe progress (model streaming, tool calls, approvals).
3. The turn ends with a definitive “completed” signal plus summary details that are easy to index and alert on.

Today we have (2) in OTEL and (3) in `notify`, but OTEL lacks an equivalent “turn complete” summary event. Inferring “turn completion” from `codex.sse_event` `event.kind=completed` is not reliable for multi-call/tool-heavy turns.

This document proposes an **elegant** implementation: add a first-class OTEL event for turn completion, emitted from the same turn-end hook as `agent-turn-complete`, with privacy-safe defaults and strong correlation identifiers.

## Goals

- Provide a **native OTEL turn terminal event** that is semantically equivalent to `"agent-turn-complete"`.
- Ensure every OTEL event emitted during a turn can be **correlated** into a single turn timeline with a stable `turn.id`.
- Preserve existing behavior for `notify` and OTEL event catalog; new functionality should be additive and backward compatible.
- Maintain **privacy-safe defaults**: do not export user prompts or assistant responses unless explicitly enabled.
- Avoid code duplication: generate summary once, export to both surfaces.

## Non-goals

- Replace `notify`. `notify` remains the best UX for local automation and for capturing `last-assistant-message`.
- Use `codex.sse_event` completion as the authoritative turn terminal signal.
- Emit full conversational history or large tool outputs by default.

## Proposed Event Model

### New OTEL event types

Add a new OTEL event:

- **`codex.turn_complete`** (recommended name; alternate: `codex.agent_turn_complete`)

Optional follow-up (nice-to-have, not required for v1):

- `codex.turn_start` (semantic pair with turn completion; avoids overloading `codex.user_prompt`)

### Why `codex.turn_complete` is necessary

- `codex.sse_event` `event.kind=completed` describes the end of **one streaming response** (one model request). A single user turn may include:
  - multiple model calls (tool planning → tool execution → final answer),
  - retries and fallbacks,
  - tool approvals and executions,
  - multiple SSE “completed” signals.
- Therefore “SSE completed” is not equivalent to “turn complete”.

`codex.turn_complete` must be emitted from the **business-level “turn has finalized” hook**.

## Correlation Strategy

### Required identifiers

All telemetry for a turn should carry:

- `conversation.id` (already part of OTEL shared metadata)
- `turn.id` (new, stable per user submission; should match `notify`’s `turn-id`)

Optional but useful:

- `thread.id` (if distinct from `conversation.id` in the product model; should match `notify`’s `thread-id`)

### Turn boundaries

Definition:

- A **turn** is the unit of work kicked off by one user submission (one “user prompt” in the UI), and completed when Codex commits the final assistant message for that submission (or fails/cancels).

Implementation note:

- Generate `turn.id` at turn creation time (near where user input is accepted) and store it in the per-turn context/state so that downstream subsystems can attach it to events.

## Turn Summary Schema (OTEL)

### Minimal schema (safe defaults)

`codex.turn_complete` should include (in addition to OTEL shared metadata):

- `turn.id` (string)
- `status` (enum string): `success` | `error` | `cancelled`
- `duration_ms` (integer)
- `cwd` (string)
- `input_messages_count` (integer)
- `tool_calls.count` (integer)
- `tool_calls.failed_count` (integer)

If `status != success`:

- `error.message` (string, truncated)
- `error.kind` (optional string; only if a stable taxonomy exists)

### Optional content fields (privacy gated)

These fields are extremely valuable for debugging, but should be off by default:

- `input_messages` (array of strings) or `input_summary` (string)
- `last_assistant_message` (string)

Rules:

- Must be gated behind config flags.
- Must be truncated to a configurable byte limit.
- Must remove/normalize control characters (e.g., ANSI escapes).

### Relationship to existing events

- `codex.user_prompt`: treat as “turn started” signal (v1), but does not replace `codex.turn_complete`.
- `codex.tool_result`: use for progress and per-tool outcomes; roll up counts for `codex.turn_complete`.
- `codex.sse_event`: use for model streaming progress; do not use `completed` as the authoritative turn end.

## Configuration (Privacy + Payload Control)

Add new configuration knobs under `[otel]` (names illustrative; adjust to existing config style):

- `log_turn_complete = true` (default: `true`)
  - If `false`, do not emit `codex.turn_complete` at all.
  - Alternative: always emit but only minimal schema; see below.
- `log_turn_inputs = false` (default: `false`)
  - Controls whether `input_messages` (or a summary) is included.
- `log_turn_output = false` (default: `false`)
  - Controls whether `last_assistant_message` is included.
- `turn_message_max_bytes = 4096` (default: 4096)
  - Hard truncation limit applied to any user/assistant text exported by turn-complete.

Notes:

- Keep existing `log_user_prompt` behavior unchanged; it applies to `codex.user_prompt` specifically.
- Prefer “minimal schema always on” by default; message bodies always opt-in.

## Emission Architecture (Single Source of Truth)

### Principle: build once, export twice

Create an internal turn summary struct (conceptual):

- `TurnCompleteSummary { conversation_id, turn_id, thread_id?, cwd, status, duration_ms, input_messages, last_assistant_message, tool_counts, error }`

At turn end:

1. Construct `TurnCompleteSummary` once.
2. Emit notify payload from it:
   - `notify(type="agent-turn-complete", ...)`
3. Emit OTEL event from it:
   - `codex.turn_complete` with redaction/truncation applied based on `[otel]` config.

This avoids drift between notify and OTEL meanings/fields.

### Where to emit

Emit `codex.turn_complete` from the same business-level hook that currently triggers `agent-turn-complete`.

Do **not** emit from:

- model transport/client code,
- SSE stream completion handlers,
- individual tool completion handlers.

## Monitoring & Alerting Guidance

### Recommended “turn lifecycle” derived signals

From OTEL:

- Turn start: `codex.user_prompt` (or `codex.turn_start` if implemented)
- Turn progress:
  - tool success/failure: `codex.tool_result.success`
  - tool durations: `codex.tool_result.duration_ms`
  - model request errors: `codex.api_request` + `codex.sse_event` failures
- Turn end: `codex.turn_complete.status`

From notify:

- Turn end + human-readable detail: `agent-turn-complete.last-assistant-message`

### Suggested dashboards

- **Turn throughput**: count of `codex.turn_complete` by `status`
- **Turn latency**: p50/p95 of `duration_ms`
- **Tool failure rate**: `tool_calls.failed_count / tool_calls.count`
- **Top failing tools**: join with `codex.tool_result` by `turn.id`

## Backward Compatibility & Rollout

- The new OTEL event is additive; collectors that don’t recognize it will ignore it.
- Keep `notify` behavior unchanged.
- Default privacy posture:
  - Emit `codex.turn_complete` but only minimal schema (no message bodies).
  - Require explicit opt-in to export prompt/assistant text.

## Testing Strategy (Conceptual)

- Unit tests for:
  - redaction/truncation logic (byte limit, control character removal)
  - schema shape stability for `codex.turn_complete`
- Integration-ish tests for:
  - “turn end” emits both notify and OTEL events with matching `turn.id`
  - multi-tool / multi-model-call turn emits exactly one `codex.turn_complete`

## Open Questions

- Exact naming: `codex.turn_complete` vs `codex.agent_turn_complete` (prefer shorter, consistent with existing `codex.*`).
- Whether to add `codex.turn_start` now or rely on `codex.user_prompt` as the start signal for v1.
- Whether `turn.id` already exists in internal state; if not, where best to generate and persist it.




