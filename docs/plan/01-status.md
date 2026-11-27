## Status

- Phase 0; Content: Spike: Slint window, ratatui screen, one Claude call; size, start time, idle RAM; State: done (`docs/perf.md`)
- Phase 1A; Content: Claude adapter: SSE, request body, streaming assembly, OAuth identity, errors, models; State: done
- Phase 1B; Content: Tools: read, write, edit, shell, grep, glob; State: done
- Phase 1C; Content: Trace, wire capture, sessions, `fast-harness trace`; State: done
- Phase 1D; Content: Accounts core: encrypted store, usage, switch order (the claude-switch import was removed 2026-11-11); State: done
- Phase 2A; Content: Agent loop, subagents, config, CLI print mode; State: done
- Phase 2B; Content: Accounts online: OAuth sign-in, refresh, usage polling, account pool; State: done
- Phase 2C; Content: `fast-harness accounts`, the pool as default credential, shared `app::Runtime`; live call checked; State: done
- Phase 3V; Content: Shared transcript model (`view`) for the TUI and the GUI; State: done
- Phase 3A; Content: TUI (ratatui); State: done
- Phase 3B; Content: GUI (Slint); State: done
- Phase 4; Content: Live checks, performance report (`docs/perf.md`); State: done
- Phase 5; Content: Model and effort pickers at the chat box (TUI, GUI), readable trace timeline (TUI, GUI, `fast-harness trace`), themes with WCAG and APCA tests, wire capture off by default; State:
  done
- Phase 6; Content: Fast Harness: live model and effort catalog (pickers refetch on open, `fast-harness models`), short system prompt, claude-switch import removed, frameless GUI with a DSH-style
  title bar, Chat and Trace tabs, Nerd Font icons (GUI and TUI), lightning-bolt app icon; State: done
- Phase 7; Content: Rename to fast-harness (D22), Google Antigravity accounts and provider (D23 to D26), title bar without the account pill (D27), workspaces in the sidebar (D28), robot-and-bolt app
  icon (D29); live check 2026-11-12 on a real account: Gemini 3.8 Flash and Claude Sonnet 4.6 through Antigravity, text and a tool round trip; State: done
- Phase 8; Content: Chat scroll and long trace text fixes, find tool (D30), system prompt editing (D31), Accounts provider cards (D32), extensible themes with a greyscale setting and a vibrant
  redesign (D33); live check 2026-11-12: Gemini 3.8 Flash through Antigravity declared only `find_tools`, found grep, then called it; real-window checks with `scripts/window.ps1`; State: done
- Phase 9; Content: Trace rows no longer overlap (workaround for a Slint 1.18.1 layout regression), tool cards with the facts of every tool call in Chat and Trace (D34); State: done

