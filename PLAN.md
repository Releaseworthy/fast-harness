# Fast Harness plan

Fast Harness (this repo; binaries `fast-harness` and `fast-harness-gui`) is a barebone coding agent harness in native Rust, in the spirit of DeepSeek Harness (DSH) but written from scratch (no pi-ai):
fast, small, with a trace of every turn and every step. Windows first; the core is portable to Linux, macOS, Android and iOS.

Read [ARCHITECTURE.md](ARCHITECTURE.md) first: it holds the current state. This file keeps the status and the index of decisions; open a decision file when you touch its area.

- State: phases 0 to 9 done ([docs/plan/01-status.md](docs/plan/01-status.md)); phases 10 to 21 in [docs/efficiency-plan.md](docs/efficiency-plan.md); 22 to 31 in
  [docs/architecture-plan.md](docs/architecture-plan.md).
- Next step: the owner picks the gates of the remote proposal ([docs/remote-plan.md](docs/remote-plan.md), section 5).
- Decisions: one file each in [docs/decisions/](docs/decisions/), one line each in the two decision lists below.

<!-- md-split:begin -->
- [Status](docs/plan/01-status.md) (24 lines)
- [Decisions](docs/plan/02-decisions.md) (50 lines): One file per decision in [docs/decisions/](docs/decisions/), moved there unchanged from the table this...
- [Decisions (part 2)](docs/plan/02-decisions-2.md) (58 lines)
- [Architecture](docs/plan/03-architecture.md) (4 lines): Now in [ARCHITECTURE.md](ARCHITECTURE.md).
- [Files on disk](docs/plan/04-files-on-disk.md) (4 lines): Now in [docs/formats.md](docs/formats.md#files-on-disk) (short form in...
- [Trace format](docs/plan/05-trace-format.md) (4 lines): Now in [docs/formats.md](docs/formats.md#trace-format).
- [Claude provider](docs/plan/06-claude-provider.md) (4 lines): Now in [docs/providers.md](docs/providers.md#claude-provider).
- [Antigravity provider](docs/plan/07-antigravity-provider.md) (4 lines): Now in [docs/providers.md](docs/providers.md#antigravity-provider).
- [Accounts](docs/plan/08-accounts.md) (4 lines): Now in [docs/formats.md](docs/formats.md#accounts).
- [Tools](docs/plan/09-tools.md) (4 lines): Now in [docs/formats.md](docs/formats.md#tools).
- [Rules for the code](docs/plan/10-rules-for-the-code.md) (4 lines): See `AGENTS.md`.
<!-- md-split:end -->