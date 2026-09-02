[English](Hooks) · **中文**

# 生命周期 hooks

> **对应 v0.11.0**（`dc75d46`）。运行时在 `src/agent/hook.rs`，十一个触发点在
> `src/agent/loop_.rs`，配置加载在 `src/settings.rs` 和 `src/config.rs`。
> 本页若与这些文件不符，以仓库为准。
> 重新验证：`cargo test hook`

---

## 心智模型

hook 是**一条 shell 命令**，不是插件。nanopi 起一个 `bash -c <command>`，往它 stdin 写一行 JSON，然后读退出码和 stdout。全部约定就这些——任何能读 stdin、能设退出码的语言都可以写。

由此有两个推论：

**hook 是策略，不是代码。** 它住在配置文件里，多处配置是累加而不是覆盖，`--no-hooks` 一把全关。

**hook 和 WASM 插件是两套彼此独立的机制。** 插件**收不到任何 hook 事件**。`wit/nanopi-extension.wit` 里的 world 只导出 `list-tools`、`execute-tool`、`list-commands`、`execute-command`——既没有 hook 相关的 export，也没有 import。想观察或否决 agent 的生命周期，写 hook；想**新增工具或斜杠命令**，写插件。见 [[写插件|Plugin-Development-zh]]。

---

## 十一个事件

| 事件 | 配置键 | 触发点 | `matcher` 匹配什么 | 能否 Block | 能否 Transform |
|---|---|---|---|---|---|
| `SessionStart` | `session_start` | Agent 构造完成后、第一个 turn 之前，一次 | session id | 咨询性 | 否 |
| `SessionEnd` | `session_end` | 进程退出前，一次 | session id | 咨询性 | 否 |
| `BeforeAgentStart` | `before_agent_start` | 每个 turn 开头，用户消息**进入上下文之前** | turn 计数 | **能** | **能**（`prompt`） |
| `UserPromptSubmit` | `user_prompt_submit` | 紧接 `BeforeAgentStart` 之后、`/skill:` 展开之前 | 空字符串 | **能** | **能**（`prompt`） |
| `TurnStart` | `turn_start` | agent 循环每轮迭代开头 | turn 计数 | 被忽略 | 被忽略 |
| `PreToolUse` | `pre_tool_use` | 每次工具调用执行前 | 工具名 | **能** | **能**（整个参数对象） |
| `PostToolUse` | `post_tool_use` | 工具返回后、结果**被渲染和被模型看到之前** | 工具名 | 被忽略 | **能**（`content` / `is_error`） |
| `TurnEnd` | `turn_end` | agent 循环每轮迭代结尾 | turn 计数 | 被忽略 | 被忽略 |
| `MessageEnd` | `message_end` | 循环结束后、turn 后压缩之前，一次 | turn 计数 | 被忽略 | 被忽略 |
| `SessionBeforeCompact` | `session_before_compact` | `compact_now` 内部，压缩执行前 | 压缩原因 | 咨询性 | 否 |
| `SessionCompact` | `session_compact` | 压缩成功之后 | 压缩原因 | 咨询性 | 否 |

**"咨询性"**指结果按设计就被丢弃——会话总要开始、结束、压缩。**"被忽略"**说的是同一件事，只不过发生在一个*本可以*执行否决的调用点上：`TurnStart`、`TurnEnd`、`MessageEnd` 和 `PostToolUse` 直接把 `run_hooks` 的返回值整个丢掉。从这些事件返回 `{"decision":"block"}` 既不报错也不告警，纯粹没有任何效果。**不要**在它上面建策略。

真正能拦住东西的只有三个事件：`BeforeAgentStart` 和 `UserPromptSubmit`（中断这个 turn）以及 `PreToolUse`（拒绝这次调用）。

### 两个 prompt hook 是串联的

`BeforeAgentStart` 先跑，它改写后的 `prompt` 会成为 `UserPromptSubmit` 的**输入**，后者的输出才是最终进入上下文的内容。两者都在 `/skill:name` 展开之前跑，所以 hook 可以把一段 prompt 改写*成*一条斜杠命令，展开照样生效。

拦下其中任何一个，这个 turn 都会以一条用户可见的合成标记结束：

```
[BeforeAgentStart hook blocked the turn: <reason>]
[UserPromptSubmit hook blocked the prompt: <reason>]
```

### 非工具事件上的 `matcher`

除 `PreToolUse` / `PostToolUse` 外都没有工具名，于是 matcher 被拿去匹配该事件手头有的别的东西——而这**并不总是**符合直觉：

- 会话事件 → session id（配前缀正则有用）
- 压缩事件 → 原因字符串，只可能是 `threshold` 或 `manual`
- `BeforeAgentStart` / `TurnStart` / `TurnEnd` / `MessageEnd` → **turn 计数渲染成的字符串**，所以 `matcher = "^1$"` 可以把 hook 限定在第一个 turn
- `UserPromptSubmit` → **空字符串**。只有 `*` 或省略 matcher 才可能匹配上；写任何真正的正则都会静默地永不触发

---

## Wire protocol

### stdin

一行 JSON，以换行结尾：

```json
{"event":"pre_tool_use","tool_name":"bash","arguments":{"command":"rm -rf /"},"cwd":"/home/u/proj","session_id":"019...","tool_call_id":null}
```

| 字段 | 说明 |
|---|---|
| `event` | 事件名的 snake_case 形式——`pre_tool_use`、`before_agent_start`、`session_compact`…… |
| `tool_name` | 没有工具的事件里不出现 |
| `tool_call_id` | 预留字段，**目前从不填充** |
| `arguments` | 按事件而定的载荷，见下表 |
| `cwd` | 会话工作目录 |
| `session_id` | 部分路径上不出现；工具类和 turn 类事件里有 |

各事件的 `arguments`：

| 事件 | 载荷 |
|---|---|
| `PreToolUse` | 工具参数对象原样 |
| `PostToolUse` | `{"tool_input":{…},"tool_response":{"content":"…","is_error":false,"duration_ms":123}}` |
| `BeforeAgentStart` | `{"turn_count":N,"prompt":"…"}` |
| `UserPromptSubmit` | `{"prompt":"…"}` |
| `TurnStart` | `{"turn_count":N,"iteration":I}` |
| `TurnEnd` | `{"turn_count":N,"iteration":I,"had_tool_calls":bool}` |
| `MessageEnd` | `{"turn_count":N,"response_length":N}` |
| 会话 / 压缩事件 | `{}` |

### 环境变量

hook 继承父进程的完整环境，外加：

| 变量 | 何时设置 |
|---|---|
| `NANOPI_EVENT` | 总是设置——CamelCase 名字（`PreToolUse`、`SessionStart`……） |
| `NANOPI_CWD` | 总是设置 |
| `NANOPI_SESSION_ID` | 存在 session id 时 |
| `NANOPI_TOOL_NAME` | 非会话事件（没有工具时是空串） |

`NANOPI_EVENT` 的存在意义是：同一个脚本可以挂到多个事件上，靠 `$NANOPI_EVENT` 分支，完全不用解析 stdin。

### 怎么回话

正好两条通道，外加一个默认值：

**1. 退出码 2 = block。** stderr 就是 reason（stderr 为空时用 `blocked by hook`）。

```bash
echo "refusing: touches production" >&2
exit 2
```

**2. stdout 上一个 JSON 对象。** 解析的是**最后一行非空行**，所以上面尽管打日志。两种形状：

```json
{"decision":"block","reason":"why"}
{"decision":"allow","updated_input":{"command":"ls -la"}}
```

`hookSpecificOutput` 作为 `updated_input` 的别名同样被接受，方便照 Claude Code 风格写的脚本直接复用。

**3. 其余一切 = allow。** 退出 0 且无输出、退出 1、stdout 解析不出 JSON——都当放行。

几条值得记住的优先级：

- `decision:"block"` **压过**同时出现的 `updated_input`。拦截型 hook 就该直接拒绝，不能悄悄改写后放行。
- 单独给 `updated_input` 也会触发 Transform，写不写 `"decision":"allow"` 都行。
- `updated_input` 不是对象（字符串、`null`）会被忽略——工具参数在 nanopi 的 schema 里永远是对象。

### Transform 到底替换了什么

- **`PreToolUse`** —— 整个参数对象。工具随后跑在替换后的参数上。
- **`BeforeAgentStart` / `UserPromptSubmit`** —— 只认 `prompt` 一个键。`turn_count` 是 nanopi 的，不归 hook 改。
- **`PostToolUse`** —— nanopi 从你返回的 `updated_input` 的**顶层**读 `content`（字符串）和 `is_error`（布尔）。这里最容易踩坑：你*收到*的载荷里这两个字段嵌在 `tool_response` 下面，但你*返回*的对象里必须放在顶层、不能嵌套。

```json
{"decision":"allow","updated_input":{"content":"[redacted]","is_error":false}}
```

由于 `PostToolUse` 在 `ToolResult` 事件发出之前触发，在这里改写的内容既是用户在屏幕上看到的，也是模型在上下文里看到的。

---

## 顺序、串联与失败

同一事件的多个 hook **按配置顺序串行执行**：

- `type` 不是 `"command"` 的条目跳过
- `matcher` 不匹配的条目跳过
- 一次 `Transform` 的结果会喂给下一个 hook——改写是串联的
- **第一个 Block 就中断整条链**，后面的 hook 不再执行

**超时按 Block 处理。** `timeout` 默认 **5000 ms**；到点后子进程被杀，结果是一个 reason 里带着超时时长的 block。所以卡住的 `PreToolUse` hook 会导致工具调用被拒，而卡住的 `TurnStart` hook 只是白白花掉 5 秒墙钟。

**崩溃则失败放行（fail open）。** 命令根本起不来时 nanopi 放行该动作，并往 stderr 打印：

```
nanopi: hook errored; failing open (allow) [tool=bash matcher=* error=...]
```

**非法正则则失败拦截（fail closed）。** `matcher_matches` 对解析不了的模式返回 false，于是该 hook 永不触发。matcher 在配置加载时还会被统一校验，按下标报出第一个非法项。

---

## 配置

hook 从**四个**文件读取，且**四处全部累加**——项目级 hook 不会替换全局 hook，两个都跑：

1. `~/.nanopi/config.toml` —— `[hooks.*]`（v0.6 起为主）
2. `./.nanopi/config.toml` —— `[hooks.*]`（主）
3. `~/.nanopi/settings.toml` —— legacy
4. `./.nanopi/settings.toml` —— legacy

上面的顺序就是执行顺序。该用的是 `config.toml`；`settings.toml` 仅为向后兼容保留。

每个 hook 是一条以 **snake_case** 事件名为键的 TOML array-of-tables：

```toml
[[hooks.pre_tool_use]]
matcher = "^bash$"          # 对工具名做正则；"*" 或省略 = 全匹配
type    = "command"         # 只有 "command" 一种，是默认值
command = "~/.nanopi/hooks/guard.sh"   # ~、$HOME、${HOME} 会展开
timeout = 5000              # 毫秒；默认 5000；超时 = block
```

相对路径的 `command` 原样交给 shell，按进程 cwd 解析。

> 早期草稿和 `hook.rs` 的模块文档注释里写的是 CamelCase 的 `[[hooks.PreToolUse]]`。那种写法**反序列化不出来**——键名是 snake_case。

### 一把全关

```bash
nanopi --no-hooks
```

紧急开关。它覆盖了包括会话生命周期在内的每一个触发点，开了之后什么都不会跑。

---

## 例一：拒绝危险 shell 命令

`~/.nanopi/hooks/guard.sh`：

```bash
#!/usr/bin/env bash
# PreToolUse 守卫：拒绝 rm -rf 和强推。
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

`~/.nanopi/config.toml`：

```toml
[[hooks.pre_tool_use]]
matcher = "^bash$"
command = "~/.nanopi/hooks/guard.sh"
timeout = 3000
```

模型拿到的工具结果是 `blocked by hook: refused by guard.sh: rm -rf build/`，所以它能据此调整，而不是盲目重试。

## 例二：抹掉工具输出里的密钥

`~/.nanopi/hooks/redact.sh`：

```bash
#!/usr/bin/env bash
# PostToolUse：在模型（和屏幕）看到之前抹掉像 token 的东西。
set -euo pipefail

payload=$(cat)
content=$(printf '%s' "$payload" | jq -r '.arguments.tool_response.content // ""')
is_err=$(printf '%s' "$payload"  | jq -r '.arguments.tool_response.is_error // false')

clean=$(printf '%s' "$content" | sed -E \
  -e 's/gh[pousr]_[A-Za-z0-9]{20,}/[REDACTED_GITHUB_TOKEN]/g' \
  -e 's/sk-[A-Za-z0-9]{20,}/[REDACTED_API_KEY]/g' \
  -e 's/(AWS_SECRET_ACCESS_KEY=)[^ ]+/\1[REDACTED]/g')

# content 和 is_error 放在 updated_input 的顶层。
# -c 很关键：只有 stdout 的最后一行非空行会被解析，而
# 美化过的 JSON 最后一行是一个孤零零的 "}"。
jq -cn --arg c "$clean" --argjson e "$is_err" \
  '{decision:"allow", updated_input:{content:$c, is_error:$e}}'
```

```toml
[[hooks.post_tool_use]]
matcher = "*"
command = "~/.nanopi/hooks/redact.sh"
timeout = 4000
```

两个脚本都需要 `jq`。两个都是纯 stdin→stdout，所以不启动 nanopi 也能测：

```bash
echo '{"event":"pre_tool_use","tool_name":"bash","arguments":{"command":"rm -rf /tmp/x"}}' \
  | ~/.nanopi/hooks/guard.sh; echo "exit=$?"
```

### 受限网络下的注意事项

hook 脚本继承 nanopi 进程的完整环境，`http_proxy` / `https_proxy` 也一并继承。所以在 GFW 后面：

- 需要联网的 hook（上报、拉规则表）会自动走已配置的代理，不用在脚本里重复设置；
- 但要留意 `timeout` 默认只有 5 秒，走代理的一次请求很容易超时，而**超时按 block 处理**——挂在 `PreToolUse` 上就会莫名其妙拒掉工具调用。把联网这类 hook 挂到咨询性事件上（`TurnEnd`、`SessionEnd`），或者把 `timeout` 调大；
- 最稳的做法是让 hook 只写本地队列文件，联网上报交给另一个后台进程做。

---

## 相关页面

- 配置文件布局与合并规则 → [[配置|Configuration-zh]]
- 想加工具和斜杠命令而不是 hook → [[写插件|Plugin-Development-zh]]
- 插件能碰什么 → [[能力门|Plugin-Capabilities-zh]]
