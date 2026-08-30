**English** · [中文](Features-zh)

# Feature overview

> **Tracks v0.11.0** (`f76e5af`). A map of what nanopi actually does, by area.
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

**Slash commands:** `/model` `/settings` `/keybindings` `/skills` `/session` `/name` `/compact` `/fork` `/new` `/resume` `/export` `/import` `/copy` `/reload` `/hotkeys` `/exit`

`/reload` hot-reloads skills, config, settings, and context files without restarting.

**Non-interactive** `-p` mode follows Claude Code semantics, with `--output json` for scripting and prompt-on-stdin support.

---

## Extensibility

Four separate mechanisms, in rough order of power:

**Context files.** `AGENTS.md` / `CLAUDE.md` discovery, Pi-parity. Disable with `-C`.

**Skills.** Implements the [Agent Skills spec](https://agentskills.io/specification). Drop a `SKILL.md` into `~/.nanopi/skills/<name>/`, invoke as `/skill:<name>`, or let the model find it via the auto-appended `<available_skills>` block. Project-local skills require trust.

**Hooks.** Shell commands fired at lifecycle points, `snake_case` keys in `~/.nanopi/settings.toml`.

| Family | Events |
|---|---|
| Claude Code parity | `pre_tool_use`, `post_tool_use`, `user_prompt_submit` |
| Pi lifecycle (v0.11.0) | `before_agent_start`, `turn_start`, `turn_end`, `message_end` |
| Compaction | `session_before_compact`, `session_compact` |

`pre_tool_use` can block a call; `post_tool_use` can *transform* the result content. `before_agent_start` can return early with a synthetic message. The rest are advisory.

**WASM plugins** (v0.11.0). Sandboxed components under wasmtime with per-capability opt-in — see [[Plugin-Development]] and [[Plugin-Capabilities]].

**Custom system prompt.** `--system-prompt` replaces the built-in identity/guidelines block; `--append-system-prompt` adds to it. Both take literal text or a file path. Without flags, nanopi discovers `.nanopi/SYSTEM.md` and `.nanopi/APPEND_SYSTEM.md` (project, then global).

---

## Trust and safety

**Project trust.** Project-local resources — skills, `SYSTEM.md`, project config — are gated on a trust decision, since a cloned repo is untrusted input. `-a` trusts for one run, `-N` distrusts, and a persisted decision covers future runs. The global equivalents need no gate: that's your own machine.

**Plugin capabilities.** WASM plugins get nothing by default. Filesystem reads are gated on `allow_fs` and confined to the working directory with canonicalized paths. Network is gated twice — `allow_network`, then a host allowlist that denies everything when empty. Details in [[Plugin-Capabilities]].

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
| **v0.11.0** | WASM extensions with gated `host-fs-read` / `host-http-get`; Pi lifecycle hooks; mid-stream steering; configurable tool exec mode |
| v0.10.0 | Custom system prompt; explicit `api_kind` beats vendor sniff; readable tool failures in `-p`; UPX-packed release (1.6 MB) |
| v0.9.x | First-run wizard; `/settings` + `/keybindings`; 8-vendor dispatch; retry envelope |
| v0.9.0 | Skills (Pi parity); `--skill` / `--no-skills`; `user_prompt_submit` hook |
| v0.8.x | Full ratatui TUI; `/fork`; `--continue` / `--session`; JSONL sessions |
| v0.6 | Provider abstraction; Anthropic adapter; auto-compaction; `grep`/`find`/`ls`; unified config |
| v0.5 | Tools (`read`/`write`/`edit`/`bash`); `-p` mode; JSON output; hooks |
| v0.1 | Single-file OpenAI streaming demo |

> The README's version table currently stops at v0.10.0 while the tree is on 0.11.0 — treat `VERSION` and `Cargo.toml` as authoritative.

---

## Design choices worth knowing

- **musl + LTO + `panic=abort` + strip** for a small static binary; rustls avoids an OpenSSL dependency
- **Hand-written SSE parser** to keep the dependency tree lean
- **JSONL over JSON** so append-only session files survive a crash mid-write
- **WASM plugins over in-process extensions** — the whole reason capabilities can be gated at all
