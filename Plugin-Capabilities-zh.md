[English](Plugin-Capabilities) · **中文**

# 插件能力门

> **对应 v0.11.0**（`f76e5af`）。实现在 `src/wasm/loader.rs`，语义由
> `tests/wasm_plugin_integration.rs` 和 `url_allowed` 的单元测试固定。
> 重新验证：`cargo test --features wasm -- --test-threads=1`

---

## 总原则

**默认全关。** 一个插件装上去之后，不显式打开开关，它读不了任何文件、连不上任何网络。

**拒绝是带内的，不是 trap。** 所有拒绝和失败都以 `error: ` 前缀的字符串返回给 guest，而不是让它崩溃。这样插件可以把"没权限"当成普通失败处理，也能把原因转达给模型。

**能力是两层 opt-in。** 网络尤其如此：`allow_network` 只是第一道门，第二道是 host 白名单，空白名单拒绝一切。所以"打开网络开关"本身访问不到任何东西。

---

## `allow_fs` — `host-fs-read`

```toml
[[extensions]]
path = "/abs/path/plugin.component.wasm"
allow_fs = true
```

| | |
|---|---|
| 默认 | `false` |
| 作用范围 | 只读；没有写入能力 |
| 路径限制 | 必须落在会话工作目录内 |

**路径先 canonicalize 再检查**，所以 `../` 和指向外部的符号链接都会被拒。这一点很关键：直接对未 canonicalize 的路径做 `starts_with` 前缀比较是不够的——`<cwd>/../../etc/passwd` 字面上确实以 cwd 开头。

---

## `allow_network` + `url_allowlist` — `host-http-get`

```toml
[[extensions]]
path = "/abs/path/plugin.component.wasm"
allow_network = true
url_allowlist = ["api.github.com", "127.0.0.1"]
```

### 判定顺序

顺序是刻意的，为了给出有用的错误：

1. **`allow_network` 为 false** → `error: network access denied (set allow_network = true ...)`，**不发任何请求**
2. **host 不在 `url_allowlist`** → `error: url_allowlist does not permit <url> ...`，**不发任何请求**
3. 以上都过了才真正发请求

先查白名单会在能力本身就是关着的时候，告诉插件作者"你白名单写错了"——而真正的问题是开关没开。

### 空白名单拒绝一切

```toml
allow_network = true
url_allowlist = []        # ← 什么都访问不到
```

这是**文档承诺的契约**，不是疏漏。`allow_network` 单独打开等于没打开。

### 匹配规则：比对 host，不是子串

这是最容易写错的地方。**不能用 `url.contains(entry)`**——URL 是插件提供的，也就是完全受攻击者控制的。以下三个 URL 都能骗过 `contains("api.github.com")`：

| URL | 实际会访问 | 判定 |
|---|---|---|
| `https://evil.com/?x=api.github.com` | evil.com | **拒绝**（在 query 里） |
| `https://api.github.com@evil.com/` | evil.com | **拒绝**（userinfo 段） |
| `https://api.github.com.evil.com/` | 攻击者的子域 | **拒绝**（entry 是前缀不是后缀） |

实际的解析步骤：

1. 空白名单 → 直接拒绝
2. scheme 必须是 `http://` 或 `https://`（大小写不敏感）。**没有 scheme 也拒绝**。这一条挡的是 `file://` ——否则网络能力就变成了文件读取，绕过独立的 `allow_fs` 门
3. **authority** = scheme 之后到第一个 `/`、`?` 或 `#` 为止
4. **host** = authority 剥掉 userinfo（到**最后一个** `@` 为止）和 `:port` 后缀。以 `[` 开头的是 IPv6 字面量，host 取到匹配的 `]`，端口从 `]` 之后找
5. 两边都转 ASCII 小写后比较。**匹配条件：`host == entry` 或 `host.ends_with(".{entry}")`**

第 5 条里那个**前导点**是全部的诀窍：

| 白名单 entry | host | 结果 |
|---|---|---|
| `github.com` | `github.com` | 允许（相等） |
| `github.com` | `api.github.com` | 允许（`.github.com` 后缀） |
| `github.com` | `evilgithub.com` | **拒绝**（没有点边界） |
| `github.com` | `github.com.evil.com` | **拒绝**（entry 是前缀） |

**端口不参与比较**（host 里已经剥掉了），所以 `127.0.0.1` 这一条能匹配任意端口——这正是本地测试能在不知道临时端口的情况下写白名单的原因。

配置里的 entry 会用同样的方式归一化，所以本想写主机名却写成 `https://api.github.com/` 的人也能得到预期行为。

### 重定向不跟随

`redirect::Policy::none()`。一个 3xx 会变成 `error: HTTP 30x`，而不是跟过去。

**原因**：白名单只在请求前**检查一次**，比对的是插件给的那个 URL；没有任何逻辑会去复查 `Location` 头。所以只要跟随重定向，一个白名单内的 host 就能用 `302` 把这次抓取带到任何地方去——云元数据端点、RFC1918 内网、loopback。**不跟随本身就是那道控制。**

这条由 `http_get_does_not_follow_redirect_off_the_allowlist` 固定。该测试做过变异验证：把策略换成 `Policy::limited(10)` 会让它在 0.72 秒内失败。

### 其他限制

| 限制 | 值 | 原因 |
|---|---|---|
| 超时 | 10 秒 | 插件不能把一轮对话挂死 |
| 响应体上限 | 1 MiB | 对齐 guest 侧 arena 尺寸 |
| scheme | 仅 `http` / `https` | 挡 `file://` 绕过 `allow_fs` |
| 非 2xx | `error: HTTP <status>` | — |

---

## 没有做的事

**没有 SSRF 专门防护**——不拦 loopback、RFC1918、`169.254.169.254`。

这是**明确接受的风险**，理由是白名单本身就是那道控制，且默认拒绝：要访问到云元数据端点，用户得自己把它写进 `url_allowlist`。如果你的部署环境里这个假设不成立（比如白名单由不可信来源生成），需要在配置层面额外把关。

---

## 插件侧怎么处理拒绝

透传，不要吞：

```rust
let body = unsafe { host_http_get(url) };
if body.starts_with("error: ") {
    return err(body);   // 让模型看到是权限问题
}
```

宿主的错误消息会点名具体该改哪个配置项（`allow_network` 还是 `url_allowlist`），所以原样透传对使用者最有用。

---

## 怎么自己验证这些

不需要 LLM，见 [[Debugging-Plugins-zh]]：

```bash
# 门关着
PLUGIN=... TOOL=fetch_head ARGS='{"url":"http://127.0.0.1:8899/x"}' \
  cargo test --features wasm --test manual_plugin_probe -- --ignored --nocapture call_tool
# → error: network access denied (set allow_network = true ...)

# 门开但白名单空
... ALLOW_NET=1 ...
# → error: url_allowlist does not permit ... (an empty allowlist denies everything)

# 门开且 host 在白名单
... ALLOW_NET=1 ALLOWLIST=127.0.0.1 ...
# → 正常返回响应体
```
