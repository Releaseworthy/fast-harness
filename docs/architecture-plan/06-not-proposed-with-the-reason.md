## 6. Not proposed, with the reason

- An async runtime: threads and blocking I/O serve every case above; D5 needs one helper thread per call at most.
- A database for sessions: the JSONL log is the format other tools read; an index file gives the speed.
- Batching GUI deltas: the model side is measured far below a frame; measure the paint first.
- Splitting `fast-harness-core` into several crates: the layering test of phase 30 gives the same guarantee without the build and version cost.
- Rewriting the CLI parser as a table (C8): worth doing only when the next subcommand is added.

