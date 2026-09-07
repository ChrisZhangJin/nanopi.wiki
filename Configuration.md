**English** · [中文](Configuration-zh)

# Configuration

> **Tracks v0.12.0** (`3a762b1`). Implemented in `src/config.rs` (`load_config` / `merge`).
> The full field list lives in `config.toml.example` at the repo root.

---

## Two config layers

nanopi has had two config layers since **v0.6** (`fd7cdd0`). Both files are optional.

| Layer | Path |
|---|---|
| Global | `~/.nanopi/config.toml` |
| Project | `<cwd>/.nanopi/config.toml` |

`NANOPI_HOME` overrides the root of the **global** layer (mainly for test isolation).

Full precedence, highest first:

```
--flag  >  OPENAI_* env var  >  project config  >  global config  >  default
```

---

## Merge semantics: not simply "project overrides global"

This is the easiest thing to get wrong. `merge()` has **three** behaviours:

### Override (project wins)

```
model, base_url, api_key, api_key_file, api_kind, provider, trust.default
```

`Option` semantics: `None` means "unset" and does not overwrite the lower layer's value.

### Concatenate (both layers additive)

```
[[extensions]]
every [hooks] event
skills.disabled / skills.extra_dirs
```

The source comments say it plainly: *"Extensions concatenate (both additive, never override)"* and *"hooks are policies, not overrides"*.

**Practical consequence: plugins installed globally and per-project both load.** You cannot disable a global plugin from a project config — only add more. If two plugins export the same tool name, the later one is skipped with a warning about the collision.

Same for hooks: a hook added in a project config does not replace a global one; both run.

### Special

`tool_exec_mode`: an explicitly-set (non-default) value wins. The default is `Parallel`; users opt in to `Sequential`.

---

## A common confusion

**If you're testing inside the nanopi repo itself**, note that the repo ships its own `.nanopi/config.toml`. It is a project-layer config and will override your global settings — including `base_url` and `model`.

Symptom: you edit the endpoint in `~/.nanopi/config.toml`, start up, and find it talking to somewhere else entirely.

Either edit the project one, or test from a different working directory.

---

## `~` expansion in plugin paths

```toml
[[extensions]]
path = "~/.nanopi/extensions/my-tool.wasm"
```

**`~` expands to `$HOME` and does not honour `NANOPI_HOME`.**

So even with `NANOPI_HOME=/tmp/test` set — and config.toml genuinely being read from there — the `path` above still resolves under `$HOME/.nanopi/extensions/`, giving you:

```
nanopi: skipping extension (not found): /root/.nanopi/extensions/my-tool.wasm
```

**Use absolute paths for plugins.**

---

## Three ways to supply an API key

```toml
# A. File (recommended) — contains just the token; chmod 600 it
api_key_file = "~/.nanopi/api_key"

# B. Inline (convenient for local dev) — warns at startup so you
#    don't commit it by accident
api_key = "sk-..."
```

```bash
# C. Environment variable, which outranks both config files
export OPENAI_API_KEY=sk-...
```

The inline form warns on every start:

```
⚠ api_key is inline in config.toml — consider api_key_file or OPENAI_API_KEY env var
```

---

## Plugin config fields

```toml
[[extensions]]
path = "/abs/path/plugin.component.wasm"   # file, or a directory
max_files = 64             # cap when path is a directory; default 64
allow_fs = false           # host-fs-read
allow_network = false      # host-http-get
url_allowlist = []         # hosts host-http-get may reach; empty denies everything
allow_store = false        # host-store-get / host-store-set        (v0.12)
allow_context = false      # host-set-context                       (v0.12)
allow_tools = []           # host-call-tool, PER TOOL BY NAME       (v0.12)
allow_send_message = false # host-send-user-message                 (v0.12)
events = []                # lifecycle events this plugin may OBSERVE (v0.12)
```

Every one of those defaults is the closed position. `false` for the four booleans, and `[]` — which **denies everything, not "allows everything"** — for the three lists.

| Field | Default | Grants |
|---|---|---|
| `allow_fs` | `false` | read files under the working directory |
| `allow_network` + `url_allowlist` | `false`, `[]` | HTTP(S) GET to allowlisted hosts only |
| `allow_store` | `false` | a keyed JSON store that survives a restart |
| `allow_context` | `false` | text folded into the model's system prompt each turn |
| `allow_tools` | `[]` | calling the **named** built-in tools (`bash`, `edit`, `find`, `grep`, `ls`, `read`, `write`) |
| `allow_send_message` | `false` | starting or steering a turn — **this one costs money** |
| `events` | `[]` | observing lifecycle events, by PI name |

`allow_tools` is a list rather than a boolean on purpose: `allow_tools = ["bash"]` is arbitrary command execution and makes every other grant on that plugin decorative, while `allow_tools = ["find", "read"]` says "may walk and read, may not write or exec". No per-plugin flag can express that difference. A name in the list that is not a built-in is a **load error for that plugin**, naming the valid ones.

Full capability semantics: [[Plugin-Capabilities]]. Event subscriptions: [[Plugin-Events]].

When `path` points at a directory it is scanned **one level deep, non-recursively**, and every `.wasm` found is loaded.

### A misspelled grant is a load error, not a silent no-op (v0.12)

`[[extensions]]` carries `#[serde(deny_unknown_fields)]`. So this does not start:

```toml
[[extensions]]
path = "/abs/path/plugin.wasm"
allow_stroe = true          # ← config fails to load, naming the field
```

The failure it prevents is the one you cannot see: before v0.12 that typo parsed fine, granted nothing, and left the user believing their plugin had a store. A grant that was asked for and not received has to be loud, because the symptom otherwise shows up as an unexplained `error: store access denied` from inside a plugin — which reads like the plugin's bug.

Note the asymmetry. An unknown key is a hard config error; an unknown *event name* inside `events` is only a warning at plugin load, naming the valid names. That is deliberate: `[[extensions]]` as a whole must stay ignorable-with-a-warning in the stock (non-`wasm`) binary, so nothing inside `events` can be allowed to abort a config load.

---

## Related

- Every `[hooks.*]` event in detail → [[Hooks]]
- Writing a plugin → [[Plugin-Development]]
- Capability gates → [[Plugin-Capabilities]]
- Letting a plugin observe lifecycle events → [[Plugin-Events]]
