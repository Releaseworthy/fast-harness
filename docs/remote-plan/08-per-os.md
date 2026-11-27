## 8. Per OS

- OS Windows; Role: host, client; UI and renderer: Slint, software renderer (today); TLS: `ureq` + platform verifier (today); Secret store: DPAPI (today); Sign-in return: loopback (pattern exists);
  Built on: this PC; Known risk: none new
- OS Linux; Role: host, client; UI and renderer: Slint winit, software renderer; X11 and Wayland **[web]**; TLS: platform verifier over the system bundle **[agent]**; Secret store: GR11; Sign-in
  return: loopback; Built on: CI `ubuntu-latest` (today a compile and test check); Known risk: no backend yet; headless machines have no Secret Service
- OS macOS; Role: host, client; UI and renderer: the same; TLS: platform verifier **[agent]**; Secret store: Keychain; Sign-in return: loopback; Built on: a Mac or a `macos-latest` runner; Known risk:
  Developer ID and notarization for a download **[agent]**; no Mac was ever used for this repo
- OS Android; Role: client; UI and renderer: Slint android-activity backend, Skia only **[agent]**; TLS: platform verifier needs a Kotlin part and a JVM init call, or `webpki-roots` **[agent]**;
  Secret store: Android Keystore through JNI **[agent]**; Sign-in return: browser plus custom scheme; a small Activity subclass is needed to receive it **[agent]**; Built on: this PC with the NDK,
  `cargo-ndk` and Gradle **[agent]**; Known risk: memory unmeasured; keyboard bugs; Play needs target API 36, 16 KB pages and an app bundle **[agent]**, a sideloaded APK does not
- OS iOS; Role: client; UI and renderer: Slint winit backend, Skia **[web]**; TLS: platform verifier **[agent]**; `ring` on iOS **[unverified]**; Secret store: Keychain; Sign-in return: browser plus
  custom scheme, or `ASWebAuthenticationSession` through `objc2` **[agent]**; Built on: a Mac with Xcode and xcodegen **[web]**; Known risk: review rule 4.2.7; open keyboard and scroll issues
  **[agent]**

The software renderer the desktop uses draws "western scripts" only **[agent]**; that is today's state on Windows, not a change of this plan, and the phones use Skia.

