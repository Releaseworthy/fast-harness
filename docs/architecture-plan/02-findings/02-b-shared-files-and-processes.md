### B. Shared files and processes

- # B1; Finding: `accounts.json`: each process keeps its own copy and saves it whole. A refresh in process A spends the token process B still holds; B then gets `Dead` and holds the account. An
  account added in A is deleted by B's next save.; Evidence: **[read]** `accounts/store.rs:208-233`, `accounts/pool/auth.rs:70-88,119-125`, `accounts/pool.rs:133` (per-process mutex). Not reproduced.;
  Sev: H
- # B2; Finding: A failed save after a refresh is dropped (`let _ = self.store.save()`): the new token lives only in memory.; Evidence: **[read]** `accounts/pool/auth.rs:79-81,123`; Sev: H
- # B3; Finding: Nine temp-then-rename writers, no two alike; five use a fixed temp name, so two processes write the same temp file. Only one calls `sync_all`.; Evidence: **[read]** `config.rs:331`,
  `config/trust.rs:75`, `agent/prompt_store.rs:115`, `tools/mcp/cache.rs:72`, `session/lock.rs:171` (fixed); `accounts/store.rs:241`, `accounts/pool/snapshot.rs:92`, `workspaces.rs:139`,
  `app/models.rs:52` (pid); Sev: M
- # B4; Finding: `config.json`, `workspaces.json`, `trusted.json`: read, change, write whole, no lock. `memory/` files are rewritten with plain `fs::write`.; Evidence: **[read]** `config.rs:316-334`,
  `workspaces.rs:128-146`, `agent/memory.rs` (3 `fs::write`); Sev: M
- # B5; Finding: Session lock: the check and the take are two calls and the take renames over any lock; `Drop` reads then removes. Two processes starting a turn on one session at the same moment both
  pass.; Evidence: **[read]** `agent/mod.rs:215-219`, `session/lock.rs:48-56,129-152,178-185`; Sev: M
- # B6; Finding: Off Windows: Linux liveness is `/proc/<pid>` with start time 0 (pid reuse unseen), elsewhere every lock reads stale; no secret store; `kill` reaches the direct child only; no file is
  set to 0600.; Evidence: **[read]** `platform/unsupported/liveness.rs:8-13` and siblings; no `set_permissions` in `crates/`; Sev: M
- # B7; Finding: A `version` is checked for the trace, accounts, workspaces, keys and themes; `config.json`, providers, tools, agents, commands, skills, mcp and panels have none, `hooks.json` skips a
  key named `version`, `trusted.json` writes one and never checks it.; Evidence: **[read]** `tools/hooks.rs:173`, `config/trust.rs`, loaders listed in section 2 E; Sev: M

