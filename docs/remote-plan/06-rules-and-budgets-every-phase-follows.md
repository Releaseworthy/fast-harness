## 6. Rules and budgets every phase follows

- The rules of `docs/architecture-plan.md` section 3 and `AGENTS.md` stay: no async runtime, nothing new blocks a UI thread, no panic on input from the network, home files only through `store`,
  formats change with a version bump.
- The listener binds `127.0.0.1` unless a separate setting names another address.
- Remote off means off: no thread, no socket, no file.
- Implementation chunks run on Opus at high effort, one fresh session per phase, each ending green and committed (owner rule of 2026-11-13).
- Light on RAM, CPU and GPU comes before binary size (owner rule of 2026-11-12). The desktop client keeps the software renderer, so it uses no GPU; the phones run Skia on the GPU **[agent]**, so R0
  and R7 also write down GPU use.
- Users extend it without a rebuild (owner rule): every remote switch is a `config.json` key (`remote.enabled`, `remote.port`, `remote.bind`, the coalescing interval, the page size); the wire format
  is documented in `docs/remote.md` so anyone can write a client; two new hook events, on a device connecting and on a remote command, let a user's hook refuse it or send his own notification (which
  also gives GR12 a path with no relay); the client's themes are the same JSON files and its screens follow `docs/ui-contract.md`, the phone layout included.
- Remote changes nothing the model sees: the system prompt and the tool list stay frozen per session and the session still starts with `find_tools` only.
- Every screen added here takes its colours from `theme` roles and passes the theme tests (WCAG 2.2, APCA, greyscale).
- Budgets are proposals. A phase measures with the method of `docs/perf.md` and writes the numbers there; a budget that proves wrong is changed here with the measurement next to it.

| Measure | Baseline (`docs/perf.md`) | Budget |
|---|---|---|
| Host window, remote off, idle | private working set 18.2 MB; 31.2 ms CPU in 30 s | unchanged within the noise of two runs |
| Host window, remote on, no client | the same | at most 0.5 MB more; CPU unchanged (the accept thread blocks) |
| Host window, one client watching the flood turn | 328 to 688 ms GUI CPU in 35 s | at most 20% above the baseline runs |
| Desktop client, connected, idle | local window: 18.2 MB, 31.2 ms in 30 s | not above the local window |
| Idle traffic | none exists | one line per 25 s, under 100 bytes of our data |
| Streaming traffic | none exists | our bytes at most 1.3 times the UTF-8 bytes of the text shown |
| Opening a session | logs on this machine: median 17 KB, largest 44 KB (62 logs, short sessions) | first page at most 64 KB on the wire; older turns on demand |
| Phone client | none published **[agent]** | set by the spike of GR8 |

