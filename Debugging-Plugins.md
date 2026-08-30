**English** · [中文](Debugging-Plugins-zh)

# Debugging plugins without an LLM

> **Tracks v0.11.0** (`f76e5af`).

The slowest loop when writing a plugin is: edit → rebuild → start the agent → coax the model into calling your tool → read the result. The middle steps are slow *and* nondeterministic — the model may simply not call your tool.

The driver below invokes a plugin directly. **No API key, no network, no cooperation from a model.**

---

## Install the driver

Drop this into `tests/manual_plugin_probe.rs` in the nanopi repo. Every test is `#[ignore]`d, so a normal `cargo test` skips them and **suite counts are unaffected**.

```rust
//! Drive any nanopi plugin directly, without an LLM or an API key.
#![cfg(feature = "wasm")]

use nanopi::wasm::loader::PluginEngine;

fn plugin_path() -> std::path::PathBuf {
    let p = std::env::var("PLUGIN")
        .expect("set PLUGIN=/path/to/your.component.wasm");
    let p = std::path::PathBuf::from(p);
    assert!(p.exists(), "PLUGIN does not exist: {}", p.display());
    p
}

fn gates() -> (Vec<String>, bool, bool, std::path::PathBuf) {
    let allowlist: Vec<String> = std::env::var("ALLOWLIST")
        .unwrap_or_default()
        .split(',')
        .map(|s| s.trim().to_string())
        .filter(|s| !s.is_empty())
        .collect();
    let allow_net = std::env::var("ALLOW_NET").as_deref() == Ok("1");
    let allow_fs = std::env::var("ALLOW_FS").as_deref() == Ok("1");
    let cwd = std::env::var("CWD")
        .map(std::path::PathBuf::from)
        .unwrap_or_else(|_| std::env::temp_dir());
    (allowlist, allow_net, allow_fs, cwd)
}

/// List the tools a plugin exports, with full schema — i.e. exactly
/// what the model will be shown.
#[test]
#[ignore = "manual; run with --ignored"]
fn list_tools() {
    let path = plugin_path();
    let (allowlist, allow_net, allow_fs, cwd) = gates();

    let engine = PluginEngine::new().expect("engine");
    let (_bridge, tools) = engine
        .load(&path, allowlist, cwd, allow_fs, allow_net)
        .expect("load failed — is this a component built with the nanopi world?");

    println!("\n{} exports {} tool(s):\n", path.display(), tools.len());
    for t in &tools {
        println!("{}", serde_json::to_string_pretty(t).unwrap_or_default());
        println!();
    }
}

/// Invoke one tool and print the raw result.
#[test]
#[ignore = "manual; run with --ignored"]
fn call_tool() {
    let path = plugin_path();
    let tool = std::env::var("TOOL").expect("set TOOL=<tool name>");
    let args = std::env::var("ARGS").unwrap_or_else(|_| "{}".to_string());
    let (allowlist, allow_net, allow_fs, cwd) = gates();

    println!("\nplugin        {}", path.display());
    println!("tool          {tool}");
    println!("args          {args}");
    println!("allow_network {allow_net}");
    println!("url_allowlist {allowlist:?}");
    println!("allow_fs      {allow_fs}");
    println!("cwd           {}", cwd.display());
    println!("{}", "-".repeat(70));

    let engine = PluginEngine::new().expect("engine");
    let (bridge, _) = engine
        .load(&path, allowlist, cwd, allow_fs, allow_net)
        .expect("load failed");

    let out = bridge
        .execute_tool(&tool, &args)
        .expect("the plugin trapped — a panic in guest code shows up here");

    println!("is_error      {}", out.is_error);
    println!("{}", "-".repeat(70));
    println!("{}", out.content);
    println!();
}
```

---

## Environment knobs

| Variable | Meaning | Default |
|---|---|---|
| `PLUGIN` | path to the `.component.wasm` | **required** |
| `TOOL` | tool name to invoke | required for `call_tool` |
| `ARGS` | JSON arguments object | `{}` |
| `ALLOW_NET` | `1` to set `allow_network` | off |
| `ALLOWLIST` | comma-separated hosts | empty (denies all) |
| `ALLOW_FS` | `1` to set `allow_fs` | off |
| `CWD` | working dir for `host-fs-read` | temp dir |

---

## Usage

### See what the model sees

```bash
cd /path/to/nanopi
PLUGIN=/tmp/my-plugin/my-plugin.component.wasm \
  cargo test --features wasm --test manual_plugin_probe -- --ignored --nocapture list_tools
```

```
/tmp/my-plugin/my-plugin.component.wasm exports 2 tool(s):

{
  "name": "greet",
  "description": "Greet someone by name. Use when the user asks for a greeting.",
  "parameters": {
    "properties": {
      "name": { "description": "Who to greet.", "type": "string" }
    },
    "required": ["name"],
    "type": "object"
  }
}
```

**This step matters more than it looks.** The `description` is what the model uses to pick tools, so reading this output is rehearsing the decision on the model's behalf. A tool that "never gets called" usually explains itself here.

### Call a tool

```bash
PLUGIN=/tmp/my-plugin/my-plugin.component.wasm TOOL=greet ARGS='{"name":"world"}' \
  cargo test --features wasm --test manual_plugin_probe -- --ignored --nocapture call_tool
```

```
tool          greet
args          {"name":"world"}
allow_network false
----------------------------------------------------------------------
is_error      false
----------------------------------------------------------------------
Hello, world!
```

### Exercise the capability gates

Stand up a local target rather than hitting a real host — a test that reaches the open internet isn't hermetic, will fail in CI or on an airgapped box, and when it does fail it tends to **hang until the 10s timeout** instead of failing fast:

```bash
python3 -m http.server 8899 --bind 127.0.0.1 --directory /tmp/my-plugin &
echo "PAYLOAD-42" > /tmp/my-plugin/probe.txt

P=/tmp/my-plugin/my-plugin.component.wasm
A='{"url":"http://127.0.0.1:8899/probe.txt"}'

# gate closed (default)
PLUGIN=$P TOOL=fetch_head ARGS=$A cargo test ... call_tool
# gate open, allowlist empty
PLUGIN=$P TOOL=fetch_head ARGS=$A ALLOW_NET=1 cargo test ... call_tool
# gate open, host allowlisted
PLUGIN=$P TOOL=fetch_head ARGS=$A ALLOW_NET=1 ALLOWLIST=127.0.0.1 cargo test ... call_tool
```

Actual output for the three states:

| Config | Result |
|---|---|
| default | `error: network access denied (set allow_network = true on this plugin's [[extensions]] entry)` |
| `ALLOW_NET=1` | `error: url_allowlist does not permit http://127.0.0.1:8899/probe.txt (... an empty allowlist denies everything)` |
| `ALLOW_NET=1 ALLOWLIST=127.0.0.1` | `29 bytes; first 200 chars:` + the body |

---

## Failure lookup

| Symptom | Cause |
|---|---|
| `load failed` / "not a nanopi extension" | skipped `wasm-tools component embed`; the world is empty |
| `component new` reports a type mismatch | the import's trailing `ret_area` out-param is backwards — see the ABI trap in [[Plugin-Development]] |
| a new import doesn't appear in the world | you never call it, so LTO dropped it (expected); or you `cd`'d into the plugin dir and embedded a stale module |
| `the plugin trapped` | guest code panicked. Return `is_error: true` instead |
| tool registers but the model never calls it | the `description` is too vague — read it back with `list_tools` |
| allocation failure / truncated result | one call exceeded the 1 MiB arena |

---

## Aside: the suite is flaky in parallel

While verifying, if you see a batch of **unrelated** lib tests go red, it's probably not you. Several tests mutate process-global environment variables (`HOME`, `NANOPI_HOME`) and race on the default thread pool; roughly 1 run in 3 fails a different subset.

```bash
cargo test --features wasm -- --test-threads=1
```

With `--test-threads=1` it's deterministic.
