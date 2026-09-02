**English** · [中文](Hooks-zh)

# Lifecycle hooks

> **Tracks v0.11.0** (`dc75d46`). Runtime in `src/agent/hook.rs`; the eleven call sites are in
> `src/agent/loop_.rs`; config loading in `src/settings.rs` and `src/config.rs`.
> If this page disagrees with those files, the repo wins.
> Re-verify with: `cargo test hook`

---

## Mental model

A hook is **a shell command**, not a plugin. nanopi spawns `bash -c <command>`, writes one line of JSON to its stdin, and reads back an exit code plus stdout. That is the entire contract — any language that can read stdin and exit works.

Two things follow from that:

**Hooks are policy, not code.** They live in config files, they concatenate rather than override, and `--no-hooks` turns all of them off at once.

**Hooks and WASM plugins are two separate mechanisms.** A plugin **never receives a hook event**. The `wit/nanopi-extension.wit` world exports exactly `list-tools`, `execute-tool`, `list-commands`, `execute-command` — there is no hook export and no hook import. If you want to observe or veto the agent's lifecycle, write a hook; if you want to *add a tool or a slash command*, write a plugin. See [[Plugin-Development]].

---

## The eleven events

| Event | Config key | Fires | `matcher` matched against | Block | Transform |
|---|---|---|---|---|---|
| `SessionStart` | `session_start` | once, after the agent is constructed, before the first turn | session id | advisory | no |
| `SessionEnd` | `session_end` | once, before the process exits | session id | advisory | no |
| `BeforeAgentStart` | `before_agent_start` | top of each turn, **before** the user message enters context | turn count | **yes** | **yes** (`prompt`) |
| `UserPromptSubmit` | `user_prompt_submit` | right after `BeforeAgentStart`, before `/skill:` expansion | the empty string | **yes** | **yes** (`prompt`) |
| `TurnStart` | `turn_start` | top of every agent-loop iteration | turn count | ignored | ignored |
| `PreToolUse` | `pre_tool_use` | before each tool call executes | tool name | **yes** | **yes** (whole arg object) |
| `PostToolUse` | `post_tool_use` | after the tool returns, **before** the result is rendered or seen by the model | tool name | ignored | **yes** (`content` / `is_error`) |
| `TurnEnd` | `turn_end` | bottom of every agent-loop iteration | turn count | ignored | ignored |
| `MessageEnd` | `message_end` | once, after the loop ends, before post-turn compaction | turn count | ignored | ignored |
| `SessionBeforeCompact` | `session_before_compact` | inside `compact_now`, before compaction runs | compaction reason | advisory | no |
| `SessionCompact` | `session_compact` | after compaction succeeds | compaction reason | advisory | no |

**"advisory"** means the outcome is discarded by design — a session always starts, ends, and compacts. **"ignored"** means the same thing at a call site that *could* have enforced it: `TurnStart`, `TurnEnd`, `MessageEnd` and `PostToolUse` throw away the return value of `run_hooks` entirely. A `{"decision":"block"}` from one of those is not an error and not a warning; it simply has no effect. Do not build a policy on it.

Only three events can actually stop something: `BeforeAgentStart` and `UserPromptSubmit` (abort the turn) and `PreToolUse` (refuse the call).

### The two prompt hooks chain

`BeforeAgentStart` runs first and its rewritten `prompt` becomes the **input** to `UserPromptSubmit`, whose output is what finally enters context. Both run before `/skill:name` expansion, so a hook may rewrite a prompt *into* a slash command and it will still expand.

Blocking either one ends the turn with a synthetic marker the user sees:

```
[BeforeAgentStart hook blocked the turn: <reason>]
[UserPromptSubmit hook blocked the prompt: <reason>]
```

### `matcher` on non-tool events

There is no tool name outside `PreToolUse` / `PostToolUse`, so the matcher is applied to whatever that event has instead — and that is **not** always obvious:

- session events → the session id (useful with a prefix regex)
- compaction events → the reason string, either `threshold` or `manual`
- `BeforeAgentStart` / `TurnStart` / `TurnEnd` / `MessageEnd` → the **turn count rendered as a string**, so `matcher = "^1$"` scopes a hook to the first turn only
- `UserPromptSubmit` → **the empty string**. Only `*` or an omitted matcher will ever match; any real regex silently never fires.

---

## Wire protocol

### stdin

One line of JSON, newline-terminated:

```json
{"event":"pre_tool_use","tool_name":"bash","arguments":{"command":"rm -rf /"},"cwd":"/home/u/proj","session_id":"019...","tool_call_id":null}
```

| Field | Notes |
|---|---|
| `event` | snake_case name of the event — `pre_tool_use`, `before_agent_start`, `session_compact`, … |
| `tool_name` | omitted when the event has no tool |
| `tool_call_id` | reserved; **currently never populated** |
| `arguments` | event-specific payload, see below |
| `cwd` | the session's working directory |
| `session_id` | omitted on some paths; present for tool and turn events |

`arguments` by event:

| Event | Payload |
|---|---|
| `PreToolUse` | the tool's argument object, verbatim |
| `PostToolUse` | `{"tool_input":{…},"tool_response":{"content":"…","is_error":false,"duration_ms":123}}` |
| `BeforeAgentStart` | `{"turn_count":N,"prompt":"…"}` |
| `UserPromptSubmit` | `{"prompt":"…"}` |
| `TurnStart` | `{"turn_count":N,"iteration":I}` |
| `TurnEnd` | `{"turn_count":N,"iteration":I,"had_tool_calls":bool}` |
| `MessageEnd` | `{"turn_count":N,"response_length":N}` |
| session / compaction events | `{}` |

### Environment

The hook inherits the full parent environment plus:

| Variable | Set for |
|---|---|
| `NANOPI_EVENT` | always — the CamelCase name (`PreToolUse`, `SessionStart`, …) |
| `NANOPI_CWD` | always |
| `NANOPI_SESSION_ID` | when a session id exists |
| `NANOPI_TOOL_NAME` | non-session events (empty string when there is no tool) |

`NANOPI_EVENT` exists so a single script can be wired to several events and branch on `$NANOPI_EVENT` without parsing stdin at all.

### Talking back

There are exactly two channels, and one shortcut:

**1. Exit code 2 = block.** stderr becomes the reason (`blocked by hook` if stderr is empty).

```bash
echo "refusing: touches production" >&2
exit 2
```

**2. A JSON object on stdout.** The **last non-empty line** is parsed, so log freely above it. Two shapes:

```json
{"decision":"block","reason":"why"}
{"decision":"allow","updated_input":{"command":"ls -la"}}
```

`hookSpecificOutput` is accepted as an alias for `updated_input`, for scripts written against Claude Code.

**3. Anything else = allow.** Exit 0 with no output, exit 1, unparseable stdout — all allow.

Precedence rules worth knowing:

- `decision:"block"` **wins over** a simultaneous `updated_input`. A blocking hook refuses outright; it never silently rewrites and proceeds.
- `updated_input` alone transforms, with or without `"decision":"allow"`.
- A non-object `updated_input` (a string, `null`) is ignored — tool arguments are always objects.

### What a Transform actually replaces

- **`PreToolUse`** — the entire argument object. The tool then runs on the replacement.
- **`BeforeAgentStart` / `UserPromptSubmit`** — only the `prompt` key is honored. `turn_count` is nanopi's, not the hook's, to rewrite.
- **`PostToolUse`** — nanopi reads `content` (string) and `is_error` (bool) **from the top level** of your `updated_input`. This trips people up: the payload you *received* has them nested under `tool_response`, but the object you *return* must not nest them.

```json
{"decision":"allow","updated_input":{"content":"[redacted]","is_error":false}}
```

Because `PostToolUse` fires before the `ToolResult` event is emitted, a rewrite there is what the user sees on screen *and* what the model sees in context.

---

## Ordering, chaining, failure

Hooks for one event run **sequentially, in config order**:

- an entry whose `type` is not `"command"` is skipped
- an entry whose `matcher` does not match is skipped
- a `Transform` feeds the next hook — rewrites chain
- the **first Block stops the chain**; remaining hooks do not run

**Timeout is a Block.** `timeout` defaults to **5000 ms**; on expiry the child is killed and the outcome is a block whose reason names the duration. So a hung `PreToolUse` hook refuses the tool call, while a hung `TurnStart` hook merely costs 5 seconds of wall clock.

**A crash fails open.** If the command cannot be spawned at all, nanopi allows the action and prints to stderr:

```
nanopi: hook errored; failing open (allow) [tool=bash matcher=* error=...]
```

**An invalid regex fails closed.** `matcher_matches` returns false for an unparseable pattern, so the hook never fires. Matchers are also validated at config-load time, which reports the first bad one by index.

---

## Configuration

Hooks are read from **four** files, and **all four accumulate** — a project hook never replaces a global one, both run:

1. `~/.nanopi/config.toml` — `[hooks.*]` (primary since v0.6)
2. `./.nanopi/config.toml` — `[hooks.*]` (primary)
3. `~/.nanopi/settings.toml` — legacy
4. `./.nanopi/settings.toml` — legacy

The order above is the execution order. `config.toml` is the file to use; `settings.toml` is kept only for backward compatibility.

Each hook is a TOML array-of-tables entry keyed by the **snake_case** event name:

```toml
[[hooks.pre_tool_use]]
matcher = "^bash$"          # regex on the tool name; "*" or omitted = all
type    = "command"         # only "command" exists; default
command = "~/.nanopi/hooks/guard.sh"   # ~, $HOME, ${HOME} expand
timeout = 5000              # ms; default 5000; expiry = block
```

A relative `command` is passed to the shell unchanged and resolves against the process cwd.

> Older drafts and the module doc-comment in `hook.rs` show `[[hooks.PreToolUse]]` in CamelCase. That form does **not** deserialize — the keys are snake_case.

### Turning everything off

```bash
nanopi --no-hooks
```

The emergency switch. It gates every call site including the session lifecycle ones, so nothing fires at all.

---

## Example: refuse dangerous shell commands

`~/.nanopi/hooks/guard.sh`:

```bash
#!/usr/bin/env bash
# PreToolUse guard: refuse `rm -rf` and force-push.
set -euo pipefail

payload=$(cat)
cmd=$(printf '%s' "$payload" | jq -r '.arguments.command // ""')

case "$cmd" in
  *"rm -rf"*|*"push --force"*|*"push -f"*)
    echo "refused by guard.sh: $cmd" >&2
    exit 2
    ;;
esac

exit 0
```

```bash
chmod +x ~/.nanopi/hooks/guard.sh
```

`~/.nanopi/config.toml`:

```toml
[[hooks.pre_tool_use]]
matcher = "^bash$"
command = "~/.nanopi/hooks/guard.sh"
timeout = 3000
```

The model sees `blocked by hook: refused by guard.sh: rm -rf build/` as the tool result, so it can adapt rather than retry blindly.

## Example: redact secrets from tool output

`~/.nanopi/hooks/redact.sh`:

```bash
#!/usr/bin/env bash
# PostToolUse: strip anything that looks like a token before the
# model (or the screen) ever sees it.
set -euo pipefail

payload=$(cat)
content=$(printf '%s' "$payload" | jq -r '.arguments.tool_response.content // ""')
is_err=$(printf '%s' "$payload"  | jq -r '.arguments.tool_response.is_error // false')

clean=$(printf '%s' "$content" | sed -E \
  -e 's/gh[pousr]_[A-Za-z0-9]{20,}/[REDACTED_GITHUB_TOKEN]/g' \
  -e 's/sk-[A-Za-z0-9]{20,}/[REDACTED_API_KEY]/g' \
  -e 's/(AWS_SECRET_ACCESS_KEY=)[^ ]+/\1[REDACTED]/g')

# content and is_error go at the TOP LEVEL of updated_input.
# -c matters: only the last non-empty stdout line is parsed, and
# pretty-printed JSON ends on a bare "}".
jq -cn --arg c "$clean" --argjson e "$is_err" \
  '{decision:"allow", updated_input:{content:$c, is_error:$e}}'
```

```toml
[[hooks.post_tool_use]]
matcher = "*"
command = "~/.nanopi/hooks/redact.sh"
timeout = 4000
```

Both scripts need `jq`. Both are pure stdin→stdout, so you can test them without launching nanopi:

```bash
echo '{"event":"pre_tool_use","tool_name":"bash","arguments":{"command":"rm -rf /tmp/x"}}' \
  | ~/.nanopi/hooks/guard.sh; echo "exit=$?"
```

---

## Related

- Config file layout and merge rules → [[Configuration]]
- Adding tools and slash commands instead → [[Plugin-Development]]
- What a plugin is allowed to touch → [[Plugin-Capabilities]]
