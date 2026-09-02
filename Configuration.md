**English** · [中文](Configuration-zh)

# Configuration

> **Tracks v0.11.0** (`f76e5af`). Implemented in `src/config.rs` (`load_config` / `merge`).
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
max_files = 64            # cap when path is a directory; default 64
allow_fs = false          # host-fs-read; default off
allow_network = false     # host-http-get; default off
url_allowlist = []        # empty denies everything
```

Full capability semantics: [[Plugin-Capabilities]].

When `path` points at a directory it is scanned **one level deep, non-recursively**, and every `.wasm` found is loaded.

---

## Related

- Every `[hooks.*]` event in detail → [[Hooks]]
- Writing a plugin → [[Plugin-Development]]
- Capability gates → [[Plugin-Capabilities]]
