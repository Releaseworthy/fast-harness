## 5. Owner decisions (2026-11-12)

- Gate G1; Decision: `tools.preload` exists as a setting, empty by default (D30 stays the default); subagents get `tools`; His words: "G1 theo plan"
- Gate G2; Decision: Compact at 50% of the window or at 500,000 tokens, whichever comes first; per provider and model override; His words: "G2 50% windows đi và capped 500000 token (1 trong 2 cái này
  cái nào tới trước thì compact ở đó được không)"
- Gate G3; Decision: `cacheTtl: "auto"` (1 hour for interactive sessions, 5 minutes for print mode and subagents); His words: "G3 theo plan"
- Gate G4; Decision: UI plugins in three levels (phase 21): panels and `.slint` files without a build, native plugins built by a GitHub Action; His words: see phase 21

Still open: whether `slint-interpreter` enters the optional `fast-harness-gui-live` build, after the 21B spike gives its size and start time.

