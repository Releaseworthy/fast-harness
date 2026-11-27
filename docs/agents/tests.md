# Test rules

Moved verbatim from `AGENTS.md`, which keeps one line per rule.

- Model calls are tested with `http::ScriptedTransport`, including bodies split into tiny chunks.
- Filesystem tests use a fresh temporary directory under `std::env::temp_dir()` and remove it.
- Every bug fix comes with a test that failed before it.
- An approvals test needs a tool with `Effect::Write` or `Effect::Run`: `approvals::covered` passes `Effect::Read` without asking.
- Tool panics already become error results (`agent/tool_run.rs`): a test of the `service/turn.rs` panic guard needs a panicking transport.
- Before scripting a tool call, read the tool's argument parser (`subagent` takes `description`, not `label`) and reuse a test builder (`hooks_support::bodies`, `approving` in `view_parity.rs`).
- A log line lacking a required key reads as `Record::Raw` and is skipped (D61): fixtures write whole lines.
- Every tool but `find_tools` is deferred (D30): tests that need all tools loaded build `Registry::new()` and add them, while `tools::builtin()` starts with `find_tools`. On Claude the `cache_control`
  breakpoint sits on `find_tools`, the last tool that is not deferred.
