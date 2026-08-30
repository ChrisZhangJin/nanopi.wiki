[English](Debugging-Plugins) · **中文**

# 调试插件（不启动 LLM）

> **对应 v0.11.0**（`f76e5af`）。

写插件时最耗时的循环是"改代码 → 重新构建 → 启动 agent → 想办法让模型调用你的工具 → 看结果"。中间那几步既慢又不确定——模型可能根本不调你的工具。

下面这个驱动器直接调用插件，**不需要 API key、不需要网络、不需要模型配合**。

---

## 安装驱动器

把下面的文件放到 nanopi 仓库的 `tests/manual_plugin_probe.rs`。所有测试都标了 `#[ignore]`，正常的 `cargo test` 会跳过，**不影响套件计数**。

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

/// 列出插件导出的工具及完整 schema —— 也就是模型会看到的东西。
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

/// 调用一个工具并打印原始结果。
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

## 环境变量

| 变量 | 含义 | 默认 |
|---|---|---|
| `PLUGIN` | `.component.wasm` 路径 | **必填** |
| `TOOL` | 要调用的工具名 | `call_tool` 必填 |
| `ARGS` | JSON 参数对象 | `{}` |
| `ALLOW_NET` | `1` 打开 `allow_network` | 关 |
| `ALLOWLIST` | 逗号分隔的 host | 空（拒绝一切） |
| `ALLOW_FS` | `1` 打开 `allow_fs` | 关 |
| `CWD` | `host-fs-read` 的工作目录 | 临时目录 |

---

## 用法

### 看模型会看到什么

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

**这一步比看起来重要。** `description` 就是模型选工具的依据，在这里通读一遍相当于替模型预演。工具"从来不被调用"的问题，多半在这页就能看出来。

### 调用工具

```bash
PLUGIN=/tmp/my-plugin/my-plugin.component.wasm TOOL=greet ARGS='{"name":"世界"}' \
  cargo test --features wasm --test manual_plugin_probe -- --ignored --nocapture call_tool
```

```
tool          greet
args          {"name":"世界"}
allow_network false
----------------------------------------------------------------------
is_error      false
----------------------------------------------------------------------
Hello, 世界!
```

### 验证能力门

起一个本地靶子，**不要打外网**——在受限网络里失败会表现为挂起而非快速报错，你会分不清是门拦的还是网断的：

```bash
python3 -m http.server 8899 --bind 127.0.0.1 --directory /tmp/my-plugin &
echo "PAYLOAD-42" > /tmp/my-plugin/probe.txt

P=/tmp/my-plugin/my-plugin.component.wasm
A='{"url":"http://127.0.0.1:8899/probe.txt"}'

# 门关着（默认）
PLUGIN=$P TOOL=fetch_head ARGS=$A cargo test ... call_tool
# 门开但白名单空
PLUGIN=$P TOOL=fetch_head ARGS=$A ALLOW_NET=1 cargo test ... call_tool
# 门开且 host 在白名单
PLUGIN=$P TOOL=fetch_head ARGS=$A ALLOW_NET=1 ALLOWLIST=127.0.0.1 cargo test ... call_tool
```

三种状态的实际输出：

| 配置 | 结果 |
|---|---|
| 默认 | `error: network access denied (set allow_network = true on this plugin's [[extensions]] entry)` |
| `ALLOW_NET=1` | `error: url_allowlist does not permit http://127.0.0.1:8899/probe.txt (... an empty allowlist denies everything)` |
| `ALLOW_NET=1 ALLOWLIST=127.0.0.1` | `29 bytes; first 200 chars:` + 内容 |

---

## 常见故障对照

| 现象 | 原因 |
|---|---|
| `load failed` / "不是 nanopi extension" | 漏了 `wasm-tools component embed` 那一步，world 是空的 |
| `component new` 报类型不匹配 | import 的 `ret_area` 出参写反了，见 [[Plugin-Development-zh]] 的 ABI 陷阱 |
| 新加的 import 不出现在 world 里 | 没实际调用它，被 LTO 消掉了（预期行为）；或者构建时 `cd` 进了插件目录导致嵌了旧 module |
| `the plugin trapped` | guest 里 panic 了。改成返回 `is_error: true` |
| 工具注册了但模型从不调用 | `description` 太含糊，用 `list_tools` 通读一遍 |
| 分配失败 / 结果被截断 | 单次调用超了 1 MiB arena |

---

## 顺带一提：套件不稳定

验证时如果看到一批**无关的** lib 测试红了，大概率不是你弄坏的。有若干测试会改进程级全局环境变量（`HOME`、`NANOPI_HOME`），在默认线程池上互相竞争，约 1/3 的运行会挂掉不同的子集。

```bash
cargo test --features wasm -- --test-threads=1
```

加上 `--test-threads=1` 就是确定性的。
