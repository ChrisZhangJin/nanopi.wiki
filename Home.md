**English** · [中文](Home-zh)

# nanopi Wiki

A minimal Pi port written in Rust. This is the documentation for users and plugin authors.

> **This wiki tracks nanopi v0.11.0** (`f76e5af`).
>
> The wiki is a separate repository — it does not go through PR review with the code, so **it will drift**. Every page states the version it was verified against and the command to re-verify it. When something doesn't match, `wit/nanopi-extension.wit` and `src/config.rs` in the main repo are the source of truth.

---

## Start here

| What you want | Page |
|---|---|
| Get the lay of the land — what nanopi actually does | [[Features]] |
| Configure a model, API key, or understand config precedence | [[Configuration]] |
| Write your own WASM plugin | [[Plugin-Development]] |
| Understand what a plugin can reach (files, network) | [[Plugin-Capabilities]] |
| Figure out why your plugin isn't working | [[Debugging-Plugins]] |

---

## The plugin system in one screen

A nanopi plugin is a **standalone WASM component**. It does not link against nanopi and does not run inside the host's trust boundary. The entire contract is two exports and three imports (`wit/nanopi-extension.wit`):

```wit
export list-tools:   func() -> string
export execute-tool: func(name: string, args-json: string) -> string

import host-log:      func(level: u8, message: string)
import host-fs-read:  func(path: string) -> string    // needs allow_fs
import host-http-get: func(url: string) -> string     // needs allow_network + url_allowlist
```

Structured data crosses the boundary as **JSON strings**. That keeps the ABI down to a single primitive type, which is what lets the host bind these by hand with `Instance::get_typed_func` instead of pulling in a wit-bindgen build step.

**Capabilities are off by default.** Install a plugin and it can read no files and reach no network until you explicitly opt in. Network access is gated twice over — the switch, and then a host allowlist where empty means deny everything. See [[Plugin-Capabilities]].

---

## One important difference from upstream Pi

Upstream Pi loads extensions with `jiti.import()` directly into the main process as TypeScript, giving them the full Node global scope — `fetch`, `node:net`, `child_process`, all of it. There is no sandbox and no URL allowlist anywhere. Pi's `SECURITY.md` states this as deliberate design: *"the Pi coding agent intentionally does not have a sandbox."*

nanopi went the other way: plugins run under wasmtime with per-capability opt-in.

**So porting a Pi extension does not carry its privileges over.** A casual `fetch()` on the Pi side requires the user to both set `allow_network = true` and add the host to `url_allowlist` here.

---

## Build note

The host needs `--features wasm` to have a WASM runtime at all:

```bash
cargo build --features wasm
```

The prebuilt static musl release binary does **not** include it. If you've installed a plugin and see no `registered extension tool` lines at startup, check this first.
