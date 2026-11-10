# Event stream: frozen wire contract

**Pinned to:** `claude` 2.1.322, re-characterized 2026-11-10 through the
native bridge with zero drift from the earlier pins: identical init
shape, stream_event families, result subtypes, MCP `_meta` stamping,
interrupt receipt, and cumulative-cost semantics. Additive, read by
nothing: one more capability (`mcp_call_check_permissions_v1`, a
permission check a host may request on its own `mcp_call`; this
extension sends no `mcp_call`), `ultrathink_available` and
`ultrathink_typed_raises` on `system/init` (both `false` on haiku; they
tell a host when a user frame carrying `ultrathink_typed: true` would
run at xhigh effort, a field this extension never sends), and
`credential_expires_at` on `result` (the ISO date the stored claude.ai
sign-in ends, from 2.1.318; an expiry date rather than a credential,
and unread, so I1 stands). The `abandoned_blocks` object on the
interrupted turn's `message_stop` stream_event and the `aborted` key on
its `assistant` frame are both still present; the
`system/thinking_tokens` frame that 2.1.296 streamed ahead of each reply
stays absent (the binary gates it on a host-platform variable this
extension never sets; inference from the minified source). I4 covers
every one of these. 2.1.311 writes DEL, C1 control, and Unicode format
characters inside stream-json strings as `\uXXXX` escapes, which
`JSON.parse` decodes unchanged. `fable` now resolves to
`claude-fable-5-2` (2.1.321 made Fable 5.2 the default Fable model;
`claude-fable-5-1` through 2.1.312); the others held: `haiku` resolves
to `claude-haiku-5-5`, `sonnet` to `claude-sonnet-5-5`, and `opus` to
`claude-opus-5-5`, all four at 1,000,000. A 40-tool
session listed every hosted tool in init (I6), so the CLI's tool-search
deferral does not reach `sdk` servers. An opus probe at 2.1.281 with a
~20k-token prefix showed `cache_read_input_tokens` covering the prior
prefix on the next turn (19901 of 20306 written) and again after a
mid-thought interrupt (20423), so prompt-cache reuse holds on Opus 5.5
through this transport.

**Pin history.** First characterized 2026-08-09 against `claude` 2.1.226
driven by Agent SDK 0.3.226 (two captures, leg A direct and leg B
through the SDK; committed excerpts in `fixtures/`). Re-pinned
2026-08-31 to 2.1.252 through the native bridge: init re-emitted per user
frame, identical `capabilities` set, `apiKeySource: "none"` under
subscription auth, and an interrupted turn added nothing to
`total_cost_usd`. Re-pinned 2026-09-01 to 2.1.258: zero drift, the
`fable` alias began resolving to `claude-fable-5-1` (`claude-fable-5` at
2.1.252). Re-pinned 2026-09-10 to 2.1.267: zero drift, additive
`result.first_content_frame_ms` and a null `container` on the assistant
`message`. Re-pinned 2026-09-13 to 2.1.270: zero drift, additive
`wire_tool_inputs` on assistant frames (a map of tool_use id to that
call's complete input) and `result.result_index` (a 0-based per-session
turn counter, interrupted turns included); a sonnet probe (a prefix above
sonnet's 1024-token cacheable minimum) showed `cache_read_input_tokens`
covering the whole prior prefix on the next turn and again on the turn
after a mid-thought interrupt, so prompt-cache reuse holds through this
transport. Re-pinned 2026-09-23 to 2.1.281: zero drift, additive
capabilities `mcp_read_resource_v1` and `mcp_tool_ui_meta_v1`, init
fields `per_turn_effort_active` and `view_mode`, and
`input_transformations` on the assistant `message`; `opus` began
resolving to `claude-opus-5-5`. Re-pinned 2026-10-06 to 2.1.292: zero
drift, four additive capabilities (`interrupt_send_now_v1`,
`sdk_mcp_tools_list_changed`, `sdk_mcp_manifests`, `ui_surface_v1`) and
four additive keys (`thinking_duration_ms` beside the assistant
`message`, `result.safety_stops`, `result.usage.fallback_credit`,
`thinking_display` on `stream_event`); `sonnet` began resolving to
`claude-sonnet-5-5`. Re-pinned 2026-10-12 to 2.1.296: zero drift, one
additive capability, the `thinking_tokens` system frame, and two
additive keys (header above); `haiku` began resolving to
`claude-haiku-5-5` and its window grew from 200,000 to 1,000,000.
Re-pinned 2026-10-24 to 2.1.310: zero drift, three additive
capabilities and three additive keys (header above), the
`thinking_tokens` frame and the assistant `aborted` key no longer
observed, aliases and windows unchanged. Re-pinned 2026-10-28 to
2.1.312: zero drift, one additive capability and one additive key, the
assistant `aborted` key observed again, aliases and windows unchanged.
Re-pinned 2026-11-10 to 2.1.322: zero drift, one additive capability
and three additive keys (header above); `fable` began resolving to
`claude-fable-5-2`, windows unchanged. Only a ratified re-pin moves
this file.

## The tolerance rule (I4)

The event schema moves roughly 25 CLI releases a month. The decoder types
only the families below, retains every frame's raw bytes, and maps
anything else (an unknown `type`, unknown `subtype`, unknown fields, or a
non-JSON line) to an unknown event rather than an error.
`fixtures/unknown-event.jsonl` is the standing falsification input
(synthesized and marked as such; every other fixture frame is captured
verbatim).

## Timing facts (characterized)

- No frame arrives before stdin input: 10 s of observed silence with no
  input (leg A phase 0). `system/init` is neither emitted at spawn nor
  elicited by the `initialize` control request (15 s observed).
- `system/init` arrives immediately after every user message frame
  (observed 3/3 turns, under 50 ms after the user frame, before any
  assistant output). Consumers must tolerate repeated init frames per
  session.
- The `initialize` control request is answered before any user input;
  its `control_response` carries account, model, and command info
  (`contracts/control-channel.md`). The control channel works
  pre-input, and the event stream starts with the first turn.
- Hosted tool calls dispatch one at a time while the model keeps
  streaming. At 2.1.258 the `tools/call` for a `tool_use` block follows
  that block's `assistant` frame, and `tools/call` k+1 goes out only
  after result k. Later blocks keep streaming meanwhile: their
  `content_block_*` and `assistant` frames arrive while call 1 is in
  flight. A consumer that waits for every streamed `tool_use` block to
  be dispatched before answering the current call deadlocks whenever a
  later block finishes streaming first, which a slow first tool
  guarantees (two frozen Pi sessions, 2026-09-02). Regression shape:
  `fixtures/tool-call-turn-serial.jsonl`.

## Depended-on families

### `system` / `init`

Keys the extension depends on: `session_id`, `model`, `tools` (final
wire names, e.g. `mcp__pi__read`), `capabilities`, `apiKeySource`
(`"none"` under subscription auth), `mcp_servers` (`[{name, status}]`),
and `permissionMode`. The full captured key set is in
`fixtures/init.jsonl`. Observed `capabilities` at 2.1.226:

```
["interrupt_receipt_v1", "interrupt_cancel_queued_v1", "msg_lifecycle_v1"]
```

2.1.281 adds `mcp_read_resource_v1` and `mcp_tool_ui_meta_v1`. The bridge
registers no resources, so a `resources/read` gets the same JSON-RPC
`-32601` as any other method it does not serve, and a tool declares no UI
meta, so neither capability changes the wire this extension speaks.
2.1.292 adds `interrupt_send_now_v1` (a `send_now` control request the
bridge never sends; a plain interrupt is still a plain interrupt),
`sdk_mcp_tools_list_changed` (the CLI now honours a
`notifications/tools/list_changed` from an `sdk` server; the bridge
declares `listChanged` but never sends one), `sdk_mcp_manifests` (an
optional initialize field the binary says a stream-json host may omit),
and `ui_surface_v1`. 2.1.310 adds `interrupt_requeue_taken_v1` (a
`requeue_if_interrupted_within_ms` field on user frames, which the bridge
never sets; the plain interrupt receipt is unchanged),
`lifecycle_wakeup_source_v1` (a `source` key on scheduled-wakeup
lifecycle frames; nothing here schedules wakeups), and
`mcp_call_result_not_for_model_v1` (an opt-in `_meta` member on a
`tools/call` result that the bridge never sends). None changes the wire
this extension speaks.

The interrupt-receipt capability name is `interrupt_receipt_v1`, and the
receipt payload observed is `{"still_queued": []}`.

### `assistant` / `user`

`message` is an API-shape message object (`role`, `content` block array)
with `parent_tool_use_id` at the top level. Tool use appears as a
`tool_use` block in an assistant message, and the tool result comes back
as a `tool_result` block in a `user` frame the CLI emits on its own.

A `tool_use` whose name the CLI does not host (a model-invented name such
as `mcp__nothing`) still appears as an assistant frame, but no
`tools/call` follows: the CLI answers it itself with a `user` frame whose
`tool_result` carries `<tool_use_error>Error: No such tool available:
<name></tool_use_error>` and `is_error: true`, and the turn continues to
its normal result (2.1.258, `unknown-tool-turn.jsonl`). Such a block has
no host-side handler, so the extension drops it from what Pi is handed
rather than surfacing a toolCall Pi would execute and fail.

### Queued user frames (characterized 2026-10-12, 2.1.292)

A stdin `user` frame written while a hosted `tools/call` is parked is a
queued message: the CLI attaches it to the request that carries that
call's result, so the model reads it on its very next request, inside
the tool-result turn as a `<system-reminder>` attachment (the model's
own description of where it saw the text). No `user` echo frame
announces it, no second `result` follows, and the turn's single result
carries a reply that already honours it. Observed 6 of 6 runs with a
plain frame (haiku; with a 1.5 s gap and back to back with the
`control_response` carrying the result) and 2 of 2 with `priority:
"next"` (haiku, sonnet). `priority: "now"` is different: it interrupts
the pending call (the CLI answers it itself with "The tool call was
interrupted before a result was received") and starts a new request
that re-emits `system/init`, so the extension never sends it. Phrasing
matters to the model, not to the wire: an injection-shaped steer ("end
your reply with the single word PINEAPPLE") was ignored by haiku on the
plain frame and explicitly refused as an injected instruction on
`priority: "next"`, while a natural follow-up was honoured every time.
Evidence: `.local/evidence/2026-10-12-steering-probe/` (probe, per-run
frame logs, summaries).

### `stream_event` (only with `--include-partial-messages`)

The `event` field carries a `BetaRawMessageStreamEvent`: `message_start`,
`content_block_start`, `content_block_delta` with `text_delta` or
`thinking_delta`, `content_block_stop`, `message_stop`, and so on.

### `result`

One per turn. The depended-on keys, per the SDK oracle and as observed:

- `subtype`: `success` observed for completed turns, and
  `error_during_execution` observed for an interrupted turn
  (`is_error: true`, `result: null`). An account the backend refuses
  also ends as `success`, with `is_error: true`,
  `terminal_reason: "api_error"`, zero cost, and an assistant frame of
  model `<synthetic>` whose text is the refusal (characterized
  2026-09-10 against 2.1.267 and 2.1.258 on an account whose
  subscription had lapsed; the same delivery the 2026-08-31
  third-party-billing 400 used).
- `usage`: per-turn, main agent loop only (leg A turn 1: 879 input
  tokens on the initialize system-prompt path, the same order as the
  probe's 868).
- `modelUsage` (keyed by full model name, e.g.
  `claude-haiku-4-5-20251001`) and `total_cost_usd` are cumulative
  running totals. Read the latest result rather than summing across
  results, since summing double-counts. Observed: leg A results'
  `total_cost_usd` went 0.001665, 0.005159, 0.005159 across three turns
  (the interrupted turn added nothing). 2.1.310 adds
  `model_usage_since_last_result` beside `modelUsage` (same shape, the
  delta since the previous result); the extension reads neither.
- Interrupted turns: the CLI emits a `user` frame
  (`[Request interrupted by user]`) and then the error result; the
  interrupt `control_response` (receipt `{"still_queued": []}`) precedes
  both.

### Families observed and deliberately untyped

`rate_limit_event`, `system/status`, `system/thinking_tokens`,
`system/permission_denied` (carries `tool_name`, `tool_use_id`,
`decision_reason_type`; captured in `denied-tool-turn.jsonl`), and
anything future. Each family is present in the committed fixtures so
decode tests exercise them.

## Fixture map

| File | Content | Source |
|---|---|---|
| `init.jsonl` | first observed `system/init`, verbatim | leg A |
| `turn-deltas.jsonl` | one full text turn: init, rate_limit_event, stream_events, assistant (thinking+text), result | leg A turn 1 |
| `tool-call-turn.jsonl` | full in-process tool turn including control_request frames in stream position | leg B stdout |
| `tool-call-turn-empty-thinking.jsonl` | as above, with the assistant messages' `thinking` blanked: the reasoning-model shape where the final message reports the block but not its text, while the deltas carried it | derived from `tool-call-turn.jsonl` |
| `tool-call-turn-thinkless.jsonl` | as above with the thinking `stream_event`s also removed: an empty thinking block with nothing behind it to recover | derived from `tool-call-turn-empty-thinking.jsonl` |
| `tool-call-turn-serial.jsonl` | one message, three `tool_use` blocks (indices 1..3) in the 2.1.258 wire order: each block's `assistant` frame, then its `tools/call`, with blocks 2 and 3 fully streamed before call 2 exists. `tests/fake_claude.py` blocks at each `tools/call` until answered, so the losing race is deterministic; `FAKE_CLAUDE_CALL_DELAY_MS` keeps the frames ahead of each call in their own chunk | derived from `tool-call-turn.jsonl` |
| `tool-call-turn-double-thinking.jsonl` | two thinking blocks in one message: index 0 an empty signed block (one empty `thinking_delta`, signature, empty assistant frame), index 1 the summary carrying the text, tool_use at index 2. The shape fable 5.1 emits at high effort (CLI 2.1.258 transcript, 2026-09-02: `apiBlockIndex` 0/1/2 with distinct signatures, in all 615 messages where a thinking block carried text at `thinking_tokens` > 0; the ~40 single text-bearing blocks all sat at `thinking_tokens` 0). Haiku and fable on trivial prompts never produced it under the bridge | derived from `tool-call-turn-empty-thinking.jsonl` |
| `denied-tool-turn.jsonl` | full dontAsk denial turn: tool_use, `system/permission_denied`, denial tool_result, result | leg A turn 2 |
| `refused-turn.jsonl` | one refused turn, verbatim: init, `system/status`, a `<synthetic>` assistant frame (`error: "oauth_org_not_allowed"`, `is_api_error_message: true`) whose text is the refusal, and a `success` result with `is_error: true`, `api_error_status: 403`, `terminal_reason: "api_error"`, zero cost | 2.1.267, 2026-09-10, a lapsed subscription |
| `result-usage.jsonl` | three verbatim result frames (per-turn and cumulative fields) | legs A and B |
| `interrupt-turn.jsonl` | directional `{"dir":"lib"\|"cli","frame":…}`: user frame, our interrupt request, ack, interrupted result | leg A turn 3 |
| `mcp-dialect-turn.jsonl` | directional: initialize request, MCP handshake / tools/list / tools/call / can_use_tool with our responses | leg B both directions |
| `unknown-tool-turn.jsonl` | one turn where the model calls `mcp__nothing`: its `tool_use` assistant frame, the CLI's own `tool_use_error` user frame (no `tools/call`), then a second model message and `end_turn` result | 2.1.258 stdout, 2026-09-05 |
| `unknown-event.jsonl` | synthesized unheard-of type (I4 falsification) | synthesized |
