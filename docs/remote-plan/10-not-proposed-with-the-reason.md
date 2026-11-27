## 10. Not proposed, with the reason

- Sending the screen as video (remote desktop): heavy traffic, and a desktop layout on a phone.
- An async runtime, or `iroh`: its whole API is async on tokio **[agent]**.
- A WebView client (Tauri): the memory is the WebView's, against R2.
- Serving accounts or credentials to a client: a client never needs them, the host makes every model call.
- A relay of our own with our own encryption (GR4 c): possible later, wrong as a first step.

