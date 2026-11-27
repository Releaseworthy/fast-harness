**GR7. The desktop client.**
- a. The same `fast-harness-gui` binary gets a backend seam: local (`Service`) or remote (a host). Hosts appear in the sidebar next to the local workspaces. The TUI can take the same seam later.
- b. A separate thin binary without agent and tool code.
- Recommended: **a**, measured against the budget of section 6; b only if remote mode idles above the local window.

**GR8. The phone UI.**
- a. Slint for Android and iOS with one phone layout. One language, and the view code is shared. Facts to weigh: on Android Skia is the only renderer, so the software renderer of the desktop does not
  carry over and no memory number is published **[agent]**; Android text input has composition, selection handles and the clipboard through a Java helper, with input bugs fixed as late as 2026-11-04
  **[agent]**; iOS runs on the winit backend with Skia **[web]** and has open input and scroll issues from October and November 2026 **[agent]**; Vietnamese Telex is documented nowhere
  **[unverified]**.
- b. Native UI per platform (Jetpack Compose, SwiftUI) over the Rust core through UniFFI **[agent]**. The best keyboard, accessibility and OS integration; two more UI code bases in two more languages.
- c. A web page served by the host, opened in the phone's browser. No install, no store review, login is the browser flow dsh-remote already proves. It is not a native app (R2), and it costs a browser
  tab.
- Recommended: **a, decided by a spike** on a real Android phone with these pass marks: Telex typing works in the composer, a long transcript scrolls smoothly, idle memory and streaming CPU are
  written down and accepted by the owner. If it fails, **b** for phones. c stays available as a stopgap for iOS.

**GR9. iOS distribution.**
- a. TestFlight or internal builds only (100 internal testers, builds last 90 days, Apple Developer Program at 99 USD a year **[agent]**).
- b. The public App Store. Guideline 4.2.7 covers remote clients that mirror specific software: (a) the host must be a user-owned personal computer, (e) "Thin clients for cloud-based apps are not
  appropriate for the App Store" **[web]**; the same rule asks for host and client on a local network **[agent]**. A client that reaches PC1 over the internet may be refused.
- c. No iOS app; GR8 c for iPhones.
- Recommended: **a**.

**GR10. New crates and two standing rules.**
The plan stays inside "no async runtime". It needs the owner's word on:
- new direct dependencies, each named in its phase with its added package count before it lands: `httparse` (host listener, GR3 b), or `tungstenite` (GR3 a); `flate2` if history pages are compressed;
  `jni` (Android) and `objc2` crates (iOS, macOS) for the platform backends; `webpki-roots` on phones if the platform verifier's Kotlin part is not wanted **[agent]**;
- G13 of `docs/architecture-plan.md` ("v0.1 is Windows only, the Unix backend after the first tag"): R5 needs the Unix backend, so it moves before the phone work;
- "no daemon": untouched unless GR1 b is chosen.
- Recommended: allow per phase with the count shown; Unix backend as phase R6.

**GR11. Stored secrets off Windows** (the client's refresh token and device token; `protect` refuses off Windows today, D9).
- a. The `keyring` crate family: Windows, macOS, Linux Secret Service, an Android store crate; iOS not confirmed **[agent]**.
- b. Our own backend per OS in `platform/`, as `windows/secret.rs` does: Keychain, Secret Service, Android Keystore through JNI.
- c. Nothing stored off Windows at first: sign in and pair again at each start.
- Recommended: **c** for the first Linux and macOS build, then **a** after its dependency count is known, **b** where a has no backend.

**GR12. When the phone app is not in front.**
Android suspends network in Doze and its documents point to push messages for this **[agent]**; iOS behaviour under suspension is **[unverified]**.
- a. Nothing: on return the client reconnects and resumes from its sequence number.
- b. Push through a small relay (FCM and APNs keys on a Worker): "approval waiting" and "turn ended".
- c. ntfy or UnifiedPush, Android only.
- Recommended: **a** now, **b** as phase R9.

**GR13. Start.** Recommended: R0, then R1 to R4 (Windows to Windows, the owner's first scene), then R5.

