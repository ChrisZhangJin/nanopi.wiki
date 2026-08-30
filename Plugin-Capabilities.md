**English** · [中文](Plugin-Capabilities-zh)

# Plugin capability gates

> **Tracks v0.11.0** (`f76e5af`). Implemented in `src/wasm/loader.rs`; the semantics are
> pinned by `tests/wasm_plugin_integration.rs` and the `url_allowed` unit tests.
> Re-verify with: `cargo test --features wasm -- --test-threads=1`

---

## Principles

**Everything is off by default.** Install a plugin and, without explicitly opening a gate, it can read no files and reach no network.

**Refusals are in-band, not traps.** Every refusal and failure comes back to the guest as a string prefixed `error: ` rather than killing it. A plugin can treat "no permission" as an ordinary failure and relay the reason to the model.

**Capabilities are opt-in twice over.** Network especially: `allow_network` is only the first gate; the second is a host allowlist, and an empty allowlist denies everything. Turning the switch on by itself reaches nothing.

---

## `allow_fs` — `host-fs-read`

```toml
[[extensions]]
path = "/abs/path/plugin.component.wasm"
allow_fs = true
```

| | |
|---|---|
| Default | `false` |
| Access | read-only; there is no write capability |
| Scope | must resolve inside the session's working directory |

**Paths are canonicalized before the check**, so `../` sequences and symlinks pointing outward are both refused. This matters: a plain `starts_with` prefix comparison on an uncanonicalized path is not enough — `<cwd>/../../etc/passwd` is literally prefixed by cwd.

---

## `allow_network` + `url_allowlist` — `host-http-get`

```toml
[[extensions]]
path = "/abs/path/plugin.component.wasm"
allow_network = true
url_allowlist = ["api.github.com", "127.0.0.1"]
```

### Gate order

The order is deliberate, so the error is useful:

1. **`allow_network` is false** → `error: network access denied (set allow_network = true ...)`, **no request is made**
2. **host not in `url_allowlist`** → `error: url_allowlist does not permit <url> ...`, **no request is made**
3. only then is the request actually sent

Checking the allowlist first would tell a plugin author their allowlist is wrong when the real problem is that the capability is off entirely.

### An empty allowlist denies everything

```toml
allow_network = true
url_allowlist = []        # reaches nothing
```

This is the **documented contract**, not an oversight. `allow_network` on its own is equivalent to off.

### Matching is on the host, never a substring

This is the easiest thing to get wrong. **Do not use `url.contains(entry)`** — the URL is plugin-supplied and therefore fully attacker-controlled. All three of these pass a `contains("api.github.com")` check while pointing elsewhere:

| URL | Actually reaches | Verdict |
|---|---|---|
| `https://evil.com/?x=api.github.com` | evil.com | **refused** (it's in the query) |
| `https://api.github.com@evil.com/` | evil.com | **refused** (userinfo segment) |
| `https://api.github.com.evil.com/` | attacker's subdomain | **refused** (entry is a prefix, not a suffix) |

The actual parse:

1. Empty allowlist → refuse immediately
2. Scheme must be `http://` or `https://` (case-insensitive). **No scheme is also refused.** This is what blocks `file://` — otherwise the network capability becomes a file read, sidestepping the separate `allow_fs` gate
3. **Authority** = everything after the scheme up to the first `/`, `?`, or `#`
4. **Host** = the authority with userinfo stripped (up to and including the **last** `@`) and the `:port` suffix removed. An authority starting with `[` is an IPv6 literal, so the host runs to the matching `]` and the port strip looks after the bracket rather than from the left
5. Both sides lowercased as ASCII, then compared. **Match when `host == entry` or `host.ends_with(".{entry}")`**

That leading dot in rule 5 is the whole trick:

| Allowlist entry | Host | Result |
|---|---|---|
| `github.com` | `github.com` | allowed (equal) |
| `github.com` | `api.github.com` | allowed (`.github.com` suffix) |
| `github.com` | `evilgithub.com` | **refused** (no dot boundary) |
| `github.com` | `github.com.evil.com` | **refused** (entry is a prefix) |

**Ports don't participate** (already stripped from the host), so a bare `127.0.0.1` entry matches any port — which is exactly what lets a local test allowlist loopback without knowing the ephemeral port up front.

Config entries are normalized the same way a host is, so someone who writes `https://api.github.com/` where a hostname was wanted still gets what they meant.

### Redirects are not followed

`redirect::Policy::none()`. A 3xx comes back as `error: HTTP 30x` rather than being followed.

**Why:** the allowlist is checked **once**, before the request, against the URL the plugin supplied. Nothing re-checks the `Location` header. So if redirects were followed, any allowlisted host could `302` the fetch anywhere it liked — cloud metadata endpoints, RFC1918, loopback. **Not following the hop IS the control.**

This is pinned by `http_get_does_not_follow_redirect_off_the_allowlist`, which was mutation-checked: swapping the policy for `Policy::limited(10)` fails it in 0.72s.

### Other limits

| Limit | Value | Why |
|---|---|---|
| Timeout | 10s | a plugin must not hang a turn |
| Body cap | 1 MiB | sized to the guest-side arena |
| Schemes | `http` / `https` only | blocks `file://` bypassing `allow_fs` |
| Non-2xx | `error: HTTP <status>` | — |

---

## What is deliberately not done

**There is no dedicated SSRF guard** — nothing blocks loopback, RFC1918, or `169.254.169.254`.

This is an **accepted risk**, on the grounds that the allowlist is the control and it is deny-by-default: reaching a cloud metadata endpoint requires the user to have written it into `url_allowlist` themselves. If that assumption doesn't hold in your deployment — say the allowlist is generated from an untrusted source — you need an additional check at the config layer.

---

## Handling refusals in a plugin

Pass them through, don't swallow:

```rust
let body = unsafe { host_http_get(url) };
if body.starts_with("error: ") {
    return err(body);   // let the model see it's a permission problem
}
```

The host's messages name the specific config knob to change (`allow_network` vs `url_allowlist`), so relaying them verbatim is the most useful thing for the user.

---

## Verifying this yourself

No LLM required — see [[Debugging-Plugins]]:

```bash
# gate closed
PLUGIN=... TOOL=fetch_head ARGS='{"url":"http://127.0.0.1:8899/x"}' \
  cargo test --features wasm --test manual_plugin_probe -- --ignored --nocapture call_tool
# -> error: network access denied (set allow_network = true ...)

# gate open, allowlist empty
... ALLOW_NET=1 ...
# -> error: url_allowlist does not permit ... (an empty allowlist denies everything)

# gate open, host allowlisted
... ALLOW_NET=1 ALLOWLIST=127.0.0.1 ...
# -> the response body
```
