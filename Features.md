**English** · [中文](Features-zh)

# Feature overview

> **Tracks v0.12.0** (`3a762b1`). A map of what nanopi actually does, by area.
> For install steps and the full CLI flag table, see the [README](https://github.com/ChrisZhangJin/nanopi#readme).

nanopi is a minimal [Pi](https://github.com/badlogic/pi-mono) port in Rust — a coding agent that ships as a single static musl binary with no runtime dependencies.

---

## Model access

**Two protocols.** A native Anthropic adapter and any OpenAI-compatible endpoint. The provider abstraction landed in v0.6.

**Vendor dispatch.** Base URL and model id are sniffed to pick vendor-specific behaviour across `anthropic`, `openai`, `deepseek`, `minimax`, `qwen`, `xiaomi`, `zai`, plus a generic fallback. Setting `api_kind` explicitly beats the sniff when you're behind a gateway that looks like something it isn't.

**Streaming.** A hand-written SSE parser rather than `reqwest-eventsource` — keeps the dependency tree small.

**Retry envelope.** Exponential backoff with jitter on 5xx, 429, and transient errors, unified across providers.

**Thinking levels.** Extended-thinking budget is configurable where the model supports it.

---

## Sessions

Sessions are **JSONL, append-only** — chosen so a file survives a crash mid-write, which a single JSON document does not.

| Capability | How |
|---|---|
| Resume the last session | `--continue` |
| Resume a specific one | `--session <id>` |
| Caller-chosen ids | `--session-id` |
| Branch from a point | `--fork <id>`, or Esc-Esc in the TUI to pick a past user message |
| Replay a transcript | `/resume` renders the whole session back into scrollback |
| Export | `/export` writes full HTML (or JSONL by extension) |
| Import | `/import` reads a JSONL session back |

**Compaction.** Token-based auto-compaction summarizes older context via the LLM when a threshold is crossed; `/compact` triggers it manually. Both paths emit `session_before_compact` and `session_compact` hooks with a `matcher` on the reason (`threshold` or `manual`).

The fork picker walks the parent chain, so branches created earlier stay reachable rather than disappearing behind the latest one.

---

## Built-in tools

Seven, all local: **`read`, `write`, `edit`, `bash`, `grep`, `find`, `ls`**.

Tool calls run in parallel by default; `tool_exec_mode = "sequential"` opts into serial execution.

The tool registry normalizes mangled tool names, which some gateways produce.

---

## Interaction

**TUI** (default when stdin is a TTY) built on ratatui, with an inline viewport that preserves terminal scrollback rather than taking over the screen.

- Multi-line editor with Emacs keybindings; `Ctrl+J` for a newline
- Fish-style word-coalesced undo
- Markdown rendering; `Ctrl+O` expands the last tool output
- Unified tool cards — command, output, and timing in one block
- 3-line status footer with context ratio
- Tool-specific spinner labels and a live in-flight tool strip
- `Esc` cancels a running tool; `Esc Esc` opens the fork picker
- Input history persists across sessions
- **Mid-stream steering** — typing while a turn is running injects into it rather than queuing behind it (v0.11.0)

**Slash commands:** `/model` `/settings` `/keybindings` `/skills` `/tools` `/session` `/name` `/compact` `/fork` `/new` `/resume` `/export` `/import` `/copy` `/reload` `/hotkeys` `/quit` `/exit`

Loaded skills join the same palette as `/skill:<name>`, and so do plugin-registered commands, with the plugin's name attached. Plugin commands are interactive-mode only — `nanopi -p` has no palette, though that plugin's tools still work there.

`/tools` is the inventory page: callable tools tagged `[builtin]` or `[plugin:<name>]`, then a `Plugin grants` row per plugin, then a `Watching events` section. It reads the live registry, not a startup snapshot, so it stays right after `/new` or `/resume`.

`/reload` hot-reloads skills, config, settings, and context files without restarting. It deliberately does **not** re-read `[[extensions]]`, and says so.

**Non-interactive** `-p` mode follows Claude Code semantics, with `--output json` for scripting and prompt-on-stdin support.

---

## Extensibility

Five separate mechanisms, in rough order of power:

**Context files.** `AGENTS.md` / `CLAUDE.md` discovery, Pi-parity. Disable with `-C`.

**Skills.** Implements the [Agent Skills spec](https://agentskills.io/specification). Drop a `SKILL.md` into `~/.nanopi/skills/<name>/`, invoke as `/skill:<name>`, or let the model find it via the auto-appended `<available_skills>` block. Project-local skills require trust.

**Hooks.** Shell commands fired at lifecycle points, `snake_case` keys under `[hooks.*]` in `config.toml` (`settings.toml` still works, and is legacy).

| Family | Events |
|---|---|
| Tool calls | `tool_execution_start`, `tool_execution_end` |
| Prompt | `before_agent_start`, `input` |
| Turn / message | `turn_start`, `turn_end`, `message_end` |
| Session | `session_start`, `session_shutdown` |
| Compaction | `session_before_compact`, `session_compact` |

Eleven events, all carrying **PI's names**. v0.12 renamed the four that used to borrow Claude Code's — `pre_tool_use` → `tool_execution_start`, `post_tool_use` → `tool_execution_end`, `user_prompt_submit` → `input`, `session_end` → `session_shutdown` — with no alias and no deprecation period. An old key is a **config load error** that names its replacement, because a silently-ignored `[[hooks.pre_tool_use]]` block means the user believes they have a guard on `bash` and has nothing.

`tool_execution_start` can block a call or rewrite its arguments; `tool_execution_end` can *transform* the result content. `before_agent_start` and `input` can abort the turn or rewrite the prompt. The rest are advisory — a block from them is reported and then discarded. Details in [[Hooks]].

**WASM plugins** (v0.11.0, widened in v0.12.0). Sandboxed components under wasmtime with per-capability opt-in. As of v0.12 a plugin can also **observe** all eleven lifecycle events — the same payloads a shell hook gets, but observe-only: `handle-event`'s return value is discarded. In one sentence: plugins observe, hooks can refuse. See [[Plugin-Development]], [[Plugin-Capabilities]] and [[Plugin-Events]].

**Custom system prompt.** `--system-prompt` replaces the built-in identity/guidelines block; `--append-system-prompt` adds to it. Both take literal text or a file path. Without flags, nanopi discovers `.nanopi/SYSTEM.md` and `.nanopi/APPEND_SYSTEM.md` (project, then global).

---

## Trust and safety

**Project trust.** Project-local resources — skills, `SYSTEM.md`, project config — are gated on a trust decision, since a cloned repo is untrusted input. `-a` trusts for one run, `-N` distrusts, and a persisted decision covers future runs. The global equivalents need no gate: that's your own machine.

**Plugin capabilities.** WASM plugins get nothing by default. v0.12 grew the host surface from three imports to **nine**, six of them behind a grant:

| Import | Gate |
|---|---|
| `host-log`, `host-notify` | none — output is not access. Bounded by a rate limit (10 notify lines per plugin per turn) rather than a grant |
| `host-fs-read` | `allow_fs`, and the canonicalized path must stay inside the working directory |
| `host-http-get` | `allow_network` **plus** `url_allowlist`; an empty allowlist denies everything |
| `host-store-get` / `host-store-set` | `allow_store` — a keyed store the host maps to a file, so the plugin never names a path |
| `host-set-context` | `allow_context` — text the *model reads as instruction*; every change is announced in your scrollback |
| `host-call-tool` | `allow_tools`, **per tool name**; `[]` denies everything, and your hooks still fire on the call |
| `host-send-user-message` | `allow_send_message` — the only capability that spends money, so it warns on its own |

Lifecycle observation is the seventh grant, `events`, with its own page: [[Plugin-Events]]. Sharp combinations warn at startup — `events` + `allow_network`, `allow_store` + `allow_network`, `allow_context` + `allow_network`, `bash` in `allow_tools`, and `allow_send_message` at all. Details in [[Plugin-Capabilities]].

**`--no-hooks`** is an emergency switch that disables every hook.

This is a deliberate divergence from upstream Pi, whose extensions run unsandboxed in-process with full Node globals and no URL allowlist.

---

## Configuration

Two layers — global `~/.nanopi/config.toml` and project `<cwd>/.nanopi/config.toml` — with three different merge behaviours depending on the field. See [[Configuration]]; the concatenate-vs-override distinction catches people out.

Settings and keybindings live separately in `settings.toml`, editable through `/settings` and `/keybindings` pickers with a `toml_edit` round-trip that preserves comments.

**First-run wizard** (`nanopi init`, or automatic when no credentials are found): provider pick-list, probe-before-write validation, and an API key written to `~/.nanopi/api_key` at mode 0600.

---

## Version history

| Version | Notes |
|---|---|
| **v0.12.0** | One event vocabulary — four hook keys renamed to PI's names, old keys a hard config error; plugin lifecycle events (`world extension-events`, observe-only, granted by `events`); six new host imports (`host-store-*`, `host-notify`, `host-set-context`, `host-call-tool`, `host-send-user-message`) with their gates; `/tools` grows `Plugin grants` and `Watching events` sections |
| v0.11.0 | WASM extensions with gated `host-fs-read` / `host-http-get` and plugin-registered slash commands; Pi lifecycle hooks; mid-stream steering; configurable tool exec mode |
| v0.10.0 | Custom system prompt; explicit `api_kind` beats vendor sniff; readable tool failures in `-p`; UPX-packed release (1.6 MB) |
| v0.9.x | First-run wizard; `/settings` + `/keybindings`; 8-vendor dispatch; retry envelope |
| v0.9.0 | Skills (Pi parity); `--skill` / `--no-skills`; `user_prompt_submit` hook |
| v0.8.x | Full ratatui TUI; `/fork`; `--continue` / `--session`; JSONL sessions |
| v0.6 | Provider abstraction; Anthropic adapter; auto-compaction; `grep`/`find`/`ls`; unified config |
| v0.5 | Tools (`read`/`write`/`edit`/`bash`); `-p` mode; JSON output; hooks |
| v0.1 | Single-file OpenAI streaming demo |

> The README's version table stops at v0.11.0, and on the v0.12.0 branch `VERSION` and `Cargo.toml` still read `0.11.0` — the bump lands with the release tag. Treat `VERSION` and `Cargo.toml` as authoritative for what a *build* is, and this table for what has *shipped in the tree*.

---

## Design choices worth knowing

- **musl + LTO + `panic=abort` + strip** for a small static binary; rustls avoids an OpenSSL dependency
- **Hand-written SSE parser** to keep the dependency tree lean
- **JSONL over JSON** so append-only session files survive a crash mid-write
- **WASM plugins over in-process extensions** — the whole reason capabilities can be gated at all
