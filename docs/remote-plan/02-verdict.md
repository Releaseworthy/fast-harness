## 2. Verdict

It can be built, and the core is already shaped for it: every front end drives one `service::Service`, and the transcript both UIs draw is a UI-independent model fed by events. Four things are
missing: a way for several viewers to follow one session, a network listener with a wire format the client can turn back into the same events, login and pairing, and platform backends for every OS but
Windows.

The design below sends events, never pixels. The client keeps its own native window and applies the same reducer (`view::Transcript`) the local UI uses, so what it shows is equal to the host by
construction, and the traffic is text.

One fact decides how careful the login must be: a remote user can make the agent run shell commands on the host. Remote access is remote code execution on PC1, by design.

