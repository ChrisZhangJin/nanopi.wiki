[English](Configuration) · **中文**

# 配置

> **对应 v0.11.0**（`f76e5af`）。实现在 `src/config.rs`（`load_config` / `merge`）。
> 完整字段列表见仓库根的 `config.toml.example`。

---

## 两级配置

nanopi 从 **v0.6**（`fd7cdd0`）起就是两级配置，两个文件都是可选的。

| 层级 | 路径 |
|---|---|
| 全局 | `~/.nanopi/config.toml` |
| 项目 | `<cwd>/.nanopi/config.toml` |

`NANOPI_HOME` 环境变量可以改变**全局**那一层的根目录（主要用于测试隔离）。

完整优先级，从高到低：

```
命令行 --flag  >  OPENAI_* 环境变量  >  项目配置  >  全局配置  >  默认值
```

---

## 合并语义：不是简单的"项目覆盖全局"

这是最容易踩的地方。`merge()` 里有**三类**行为：

### 覆盖（项目赢）

```
model, base_url, api_key, api_key_file, api_kind, provider, trust.default
```

`Option` 语义：`None` 表示"未设置"，不会覆盖下层的值。

### 拼接（两侧叠加）

```
[[extensions]]
[hooks] 的所有事件
skills.disabled / skills.extra_dirs
```

源码注释说得很直白：*"Extensions concatenate (both additive, never override)"*、*"hooks are policies, not overrides"*。

**实际影响：全局装的插件和项目装的插件会同时加载。** 你没办法在项目配置里"关掉"某个全局插件，只能再加。两个插件若导出同名工具，后者会因工具名冲突被跳过并告警。

hooks 同理——项目里加的 hook 不会替换全局 hook，两边都会跑。

### 特殊

`tool_exec_mode`：显式设置的（非默认值）赢；默认是 `Parallel`，用户 opt-in 到 `Sequential`。

---

## 一个常见的困惑

**如果你在 nanopi 仓库自己的目录下测试**，注意仓库里有一个 `.nanopi/config.toml`。它是项目级配置，会覆盖你的全局设置——包括 `base_url` 和 `model`。

症状：你在 `~/.nanopi/config.toml` 里改了 endpoint，启动却发现连的是别的地址。

要么改项目那份，要么换个工作目录测试。

---

## 插件路径的 `~` 展开

```toml
[[extensions]]
path = "~/.nanopi/extensions/my-tool.wasm"
```

**`~` 展开的是 `$HOME`，不认 `NANOPI_HOME`。**

也就是说，即使你设了 `NANOPI_HOME=/tmp/test`（config.toml 确实会从那里读），上面这个 `path` 仍然解析到 `$HOME/.nanopi/extensions/`，于是：

```
nanopi: skipping extension (not found): /root/.nanopi/extensions/my-tool.wasm
```

**插件路径建议一律写绝对路径。**

---

## API key 的三种给法

```toml
# A. 文件（推荐）—— 内容就是 token，建议 chmod 600
api_key_file = "~/.nanopi/api_key"

# B. 内联（本地开发方便）—— 启动会打印 stderr 警告，防止误提交
api_key = "sk-..."
```

```bash
# C. 环境变量，优先级高于配置文件
export OPENAI_API_KEY=sk-...
```

内联那种会在每次启动时告警：

```
⚠ api_key is inline in config.toml — consider api_key_file or OPENAI_API_KEY env var
```

---

## 插件配置字段

```toml
[[extensions]]
path = "/abs/path/plugin.component.wasm"   # 或目录，向下扫一层
max_files = 64            # path 是目录时的上限，默认 64
allow_fs = false          # host-fs-read，默认关
allow_network = false     # host-http-get，默认关
url_allowlist = []        # 空 = 拒绝一切
```

能力门的完整语义见 [[Plugin-Capabilities-zh]]。

`path` 指向目录时会**非递归**扫描一层，把其中的 `.wasm` 都装上。

---

## 相关

- `[hooks.*]` 每个事件的细节 → [[生命周期 hooks|Hooks-zh]]
- 写插件 → [[Plugin-Development-zh]]
- 能力门 → [[Plugin-Capabilities-zh]]
