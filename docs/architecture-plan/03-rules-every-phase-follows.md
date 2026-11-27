## 3. Rules every phase follows

- The rules of `docs/efficiency-plan.md` section 3 stay: frozen prefix, append-only messages, results shrink before the first send.
- A bug fix starts from a test that fails first (A1 has one already).
- A contract change lands with every user of it in one commit, and before the first public tag (E1).
- A format change bumps its version and updates the format text in the same commit.
- Nothing new blocks a UI thread: a file read that grows with history runs on a worker.
- No new crate; no async runtime; no daemon.

