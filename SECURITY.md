# Security policy

## Reporting a vulnerability

Please report suspected vulnerabilities privately through
[GitHub private vulnerability reporting](https://github.com/brucehoppe/the-last-signal/security/advisories/new)
rather than a public issue. This is a prototype maintained by one person; expect
a best-effort response.

## Scope and design notes

- The game talks only to a local Ollama server on `127.0.0.1`. It rejects model
  names containing `cloud`, disables HTTP redirects, ignores `HTTP_PROXY`,
  bounds response size and time, and has no remote fallback URL.
- Model output is treated as dialogue, never as commands or game state.
- Saves, the run history and `config.json` are read with size limits, validated
  on load (positions, counters, the action log and event text are all bounded,
  so a hand-edited save cannot crash the game or smuggle text into the model's
  snapshot) and written through a temporary file with an atomic rename.
- `config.json` is read from the working directory. Run the game from its own
  folder; a `config.json` planted elsewhere can only change the loopback port.
- The browser demo keeps its run history in `localStorage`, which GitHub Pages
  shares across every project on the same origin, so that history is treated
  as untrusted input and sanitised on load.
- Do not put secrets in `config.json`; it is git-ignored and holds only a model
  name, port and timeout.
