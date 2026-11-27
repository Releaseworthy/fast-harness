### Phase 17A: extension files (settings, providers, tools, agents, commands)

- Layers, later wins: built-in defaults, `~/.fast-harness/`, `<project>/.fast-harness/`, environment, command line. A project folder is read only after the user trusts the project once
  (`trusted.json`), because it can name commands.
- `providers/*.json`: `{"id", "api": "anthropic-messages" | "openai-chat", "baseUrl", "keyEnv" or an account, "headers", "models": [{"id", "contextWindow", "maxOutput", "efforts", "price": {"input",
  "output", "cacheRead", "cacheWrite"}, "compaction", "cache": "anthropic" | "implicit" | "none"}]}`. Models are named `<provider id>/<model id>`. `openai-chat` is a new adapter for every
  OpenAI-compatible endpoint (DeepSeek, OpenRouter, a local server). A model entry may also override a built-in model's numbers.
- `tools/*.json`: a command tool `{"name", "description", "schema", "command", "args", "stdin": "json", "timeoutMs", "outputBytes"}`; the arguments go in on stdin, stdout is the result, a non-zero
  exit is an error. A file named after a built-in tool overrides its `description`, `outputBytes` or sets `"disabled": true`.
- `agents/*.md` and `commands/*.md`: front matter (`name`, `description`, `model`, `effort`, `tools`, `maxDepth`) and a prompt body; commands are `/name args` in the TUI, the GUI and `-p`.
- `"tools": {"preload": []}`: names loaded from the start. Empty by default, which keeps D30; a user may set it (decided by the owner 2026-11-12, G1; E3 gives the numbers).
- Index: at session creation the folders are listed and only names and descriptions are read into the tool index, cached in `index.json` by path, size and modified time. Bodies are read on use. No
  folder, no work.
- `fast-harness config path|get|set`, `fast-harness doctor` (what loaded, from where, what was skipped and why). GUI: Settings lists every key with its value and source, and "Open config folder".
- Tests: layering order, an untrusted project loads nothing, a command tool round trip, an override of `read`'s budget, a custom provider against the scripted transport.

