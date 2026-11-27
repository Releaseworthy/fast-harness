# Efficiency and extensibility plan (phases 10 to 21)

Written 2026-11-12 from a review of the code at commit `e80be14` and of the provider documents read that day. This file is the brief for the sessions that implement it. `PLAN.md` stays the home of
decisions and formats: each phase adds its decision rows and format changes there in the same commit.

Owner's goal (2026-11-12): the smallest, lightest, fastest harness; context and caching first; everything that can load lazily loads lazily; and "tao muốn mọi thứ đều custom và chỉnh sửa được" (users
extend it themselves, as in DSH, without rebuilding).

- State: phases 10 to 21 done (as `docs/architecture-plan.md` records); the next phases are 22 to 31 there.

<!-- md-split:begin -->
- [1. Verdict on the current code](efficiency-plan/01-verdict-on-the-current-code.md) (33 lines): Note (2026-11-12, PLAN.md D53): Google Antigravity left main for branch `antigravity` (commit
  a143cfa)....
- [2. Facts from the provider documents (read 2026-11-12)](efficiency-plan/02-facts-from-the-provider-documents-read-2026-11-1.md) (32 lines): Preserved thinking (Opus 5.5, Sonnet 5.5, Haiku 5.5,
  Fable and Mythos 5.x): a thinking block stays valid...
- [3. Rules every phase follows](efficiency-plan/03-rules-every-phase-follows.md) (17 lines): Frozen prefix: `system` and the tool list are rendered once per session, saved, and replayed.
  `messages`...
- [4. Phases](efficiency-plan/04-phases.md) (22 lines): `Usage` gains `cache_write_1h` (from `cache_creation.ephemeral_1h_input_tokens`); `StepEnd` and the...
- [5. Owner decisions (2026-11-12)](efficiency-plan/05-owner-decisions-2026-11-12.md) (10 lines): Still open: whether `slint-interpreter` enters the optional `fast-harness-gui-live` build, after the
  21B...
- [6. Not planned, with the reason](efficiency-plan/06-not-planned-with-the-reason.md) (8 lines): Clearing or shortening old tool results on the client: a prefix edit (section 2); phase 12 and 13
  replace it.
<!-- md-split:end -->