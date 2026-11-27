### Phase 10: measure

- `Usage` gains `cache_write_1h` (from `cache_creation.ephemeral_1h_input_tokens`); `StepEnd` and the `assistant/message` event gain `context` (the prompt size plus output) and `window` (the model's
  context window).
- `message_start.input_transformations` is read and traced as `request/transformations`; a `prefix_binding_mismatch` entry is a bug counter.
- `fast-harness stats [ID|latest|--all] [--json]`: steps, prompt tokens, cache hit rate (`cache_read / prompt`), cache rewrites after an idle gap, bytes of tool results per tool, the five largest
  results, clipped results, steps spent on `find_tools`, compactions, transformations. Prices come from the model entries of phase 17A; without a price no cost is shown.
- TUI and GUI status: `context 41% of 1M`, cache hit rate of the turn.
- Test `prefix_guard`: for scripted sessions on both providers, request N+1 equals request N in `tools`, `system` and the first messages once `cache_control` is removed. It fails today when the date
  or an AGENTS.md changes between turns; phase 11 makes it pass.
- `examples/step_bench` adds request-build time at 200 and 1000 messages.
- Experiments, results into `docs/perf.md`: E1 Antigravity `cachedContentTokenCount` on a session above 8K prompt tokens, with a static tool list, after a find, and with a `sessionId` per
  conversation; E2 which betas a subscription account accepts; E3 steps and tokens of ten equal tasks with and without preloaded tools; E4 `shell` time for `echo 1` (513 ms was seen once); E5 GUI time
  per text delta at 500 transcript items (`sync_rows` runs on every event, `fast-harness-gui/src/turn.rs:118-122`).

