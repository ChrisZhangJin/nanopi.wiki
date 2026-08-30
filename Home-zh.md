[English](Home) · **中文**

# nanopi Wiki

一个用 Rust 写的 minimal Pi port。这里是面向使用者和插件作者的文档。

> **本 wiki 对应 nanopi v0.11.0**（`f76e5af`）。
>
> Wiki 是独立仓库，不随代码走 PR，所以**它会漂移**。每页顶部都标了对应版本和重新验证的命令——发现对不上时，以仓库里的 `wit/nanopi-extension.wit` 和 `src/config.rs` 为准。

---

## 从这里开始

| 你想做什么 | 去哪页 |
|---|---|
| 先看看 nanopi 到底实现了什么 | [[Features-zh]] |
| 配置模型 / API key / 两级配置的优先级 | [[Configuration-zh]] |
| 写一个自己的 WASM 插件 | [[Plugin-Development-zh]] |
| 搞清楚插件能访问什么（文件、网络） | [[Plugin-Capabilities-zh]] |
| 插件写完了不知道对不对 | [[Debugging-Plugins-zh]] |

---

## 插件系统一句话概览

nanopi 的插件是**独立的 WASM component**，不 link nanopi、不跑在同一个进程的信任域里。它跟宿主只约定两个导出、三个导入：

```wit
export list-tools:   func() -> string
export execute-tool: func(name: string, args-json: string) -> string

import host-log:      func(level: u8, message: string)
import host-fs-read:  func(path: string) -> string    // 需 allow_fs
import host-http-get: func(url: string) -> string     // 需 allow_network + url_allowlist
```

结构化数据一律以 **JSON 字符串**过边界——这让整个 ABI 只有一个 primitive 类型，宿主因此可以用 `Instance::get_typed_func` 手工绑定，不必引入 wit-bindgen 构建步骤。

**能力是默认关闭的。** 一个插件装上去之后，如果你不显式打开 `allow_fs` / `allow_network`，它读不了任何文件、连不上任何网络。网络还要再过一道 host 白名单，空白名单拒绝一切。详见 [[Plugin-Capabilities-zh]]。

---

## 和上游 Pi 的一个重要差异

上游 Pi 的 extension 是 `jiti.import()` 进主进程的 TypeScript，拿到完整 Node 全局——`fetch`、`node:net`、`child_process` 全都能用，没有沙箱，也没有任何 URL 白名单。Pi 的 `SECURITY.md` 把这个写成了明确设计：*"the Pi coding agent intentionally does not have a sandbox"*。

nanopi 走了相反的路：插件跑在 wasmtime 里，能力逐项 opt-in。所以**移植 Pi 插件时不能假设同样的权限**，Pi 那边随手一个 `fetch()` 在这边需要用户在 `config.toml` 里同时打开 `allow_network` 并把 host 写进 `url_allowlist`。

---

## 构建注意

宿主必须带 `--features wasm` 编译才有 WASM 运行时：

```bash
cargo build --features wasm
```

发行版的静态 musl 二进制**不含** WASM 运行时。装了插件却看不到 `registered extension tool` 日志时，先确认这一条。
