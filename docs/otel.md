# Codex OTEL 使用指引

本文档介绍如何为 Codex CLI 启用 OpenTelemetry（OTEL）**日志事件**导出，并重点说明如何追踪：

- 用户输入后，Codex 开始处理（`codex.user_prompt`）
- 某个 turn 结束（`codex.turn_complete`）

> 说明：Codex 的 OTEL 目前导出的是 **logs**（OTLP Logs）。你需要自备或自建接收端（collector/receiver）。

## 1. 基本概念

- **CODEX_HOME**：Codex 的配置、凭据、历史等默认在 `~/.codex/`。你可以通过设置环境变量 `CODEX_HOME` 指向一个独立目录做隔离测试。
- **OTEL 事件**：Codex 会以 log record 的 attributes 形式写入 `event.name`、`conversation.id`、`turn.id` 等字段。
- **exporter**：默认 `none`，启用后可通过 `otlp-http` 或 `otlp-grpc` 导出。

## 2. 推荐：隔离一个专用 CODEX_HOME

以下示例创建 `~/.otel-codex/`，用于 OTEL 相关测试，避免污染你日常的 `~/.codex/`。

```bash
mkdir -p ~/.otel-codex
```

### 2.1 认证/凭据

不同 model provider 的认证方式不同：

- 如果 provider 设置了 `requires_openai_auth = true`，Codex 会使用 `$CODEX_HOME/auth.json`（通常来自 `codex login` 或你已有的 auth 文件）。
- 不建议在 `config.toml` 里硬编码 Bearer token。优先使用登录态（`auth.json`）或环境变量（例如 `env_key`、`env_http_headers`）。

## 3. 编写 config.toml（最小可用）

将下面内容保存为 `~/.otel-codex/config.toml`（按需替换 provider 配置）：

```toml
model_provider = "paolu"
model = "gpt-5.2"
approval_policy = "never"
sandbox_mode = "danger-full-access"
network_access = "enabled"

[model_providers.paolu]
name = "paolu"
base_url = "https://api.tabcode.cc/openai"
wire_api = "responses"
requires_openai_auth = true

[otel]
environment = "dev"

# 将 OTEL logs 导出到本地 OTLP/HTTP receiver（JSON 协议）
exporter = { otlp-http = { endpoint = "http://127.0.0.1:4318/v1/logs", protocol = "json" } }

# 你关心的“用户输入开始”和“turn 结束”：
log_user_prompt = true        # 控制 codex.user_prompt 是否包含 prompt 明文
log_turn_complete = true      # 发出 codex.turn_complete

# 这些字段默认更隐私安全（关闭）。确实需要才开启：
log_turn_inputs = false       # codex.turn_complete 是否包含 input_messages
log_turn_output = false       # codex.turn_complete 是否包含 last_assistant_message
turn_message_max_bytes = 1024 # 开启上述字段后，单字段截断上限
```

## 4. 运行方式（非交互 exec）

使用你**本地编译**的 `codex` 二进制，并显式指定 `CODEX_HOME`：

```bash
CODEX_HOME=~/.otel-codex /path/to/your/codex exec \
  --dangerously-bypass-approvals-and-sandbox \
  --json \
  -C /path/to/repo \
  "hello"
```

- `--json` 会将 `codex exec` 的线程事件输出为 JSONL（例如 `thread.started`、`turn.started`、`turn.completed`），这与 OTEL 是两条不同的观测通道。
- OTEL 的关键事件（`codex.user_prompt`、`codex.turn_complete`）会被导出到你配置的 OTLP receiver。

## 5. 你要追踪的两个关键 OTEL 事件

### 5.1 用户输入后开始干活：`codex.user_prompt`

- `event.name = "codex.user_prompt"`
- 常用字段：
  - `event.timestamp`
  - `conversation.id`
  - `turn.id`
  - `prompt_length`
  - `prompt`（仅当 `log_user_prompt = true` 才会包含明文）

### 5.2 turn 结束：`codex.turn_complete`

- `event.name = "codex.turn_complete"`
- 常用字段：
  - `event.timestamp`
  - `conversation.id`
  - `thread.id`
  - `turn.id`
  - `status`（`success` / `error` / `cancelled`）
  - `duration_ms`
  - `cwd`
  - `tool_calls.count`
  - `tool_calls.failed_count`
  - `error.message`（当 `status != success`）
  - `input_messages` / `last_assistant_message`（分别受 `log_turn_inputs` / `log_turn_output` 控制）

### 5.3 关联方式（推荐）

用 `(conversation.id, turn.id)` 将一个 turn 内的事件聚合在一起；如果你在接收端做 timeline，也可以用 `event.timestamp` 排序。

## 6. 本地 OTLP/HTTP 接收端（用于测试/抓包）

如果你只想快速验证 OTEL 是否正确发出（而不是部署 collector），可以用一个临时 HTTP server 接收 `POST /v1/logs` 并把 body 落盘。

启动接收端（前台运行，测试完 `Ctrl+C` 结束即可）：

```bash
python3 - <<'PY'
from http.server import BaseHTTPRequestHandler, HTTPServer

class H(BaseHTTPRequestHandler):
    def do_POST(self):
        n = int(self.headers.get("content-length", "0"))
        body = self.rfile.read(n)
        with open("/tmp/otlp_logs.jsonl", "ab") as f:
            f.write(body + b"\\n")
        self.send_response(200)
        self.end_headers()
    def log_message(self, *_):
        pass

s = HTTPServer(("127.0.0.1", 4318), H)
print("listening on http://127.0.0.1:4318 (writes /tmp/otlp_logs.jsonl)")
try:
    s.serve_forever()
except KeyboardInterrupt:
    pass
finally:
    s.server_close()
PY
```

然后运行 `codex exec`，你就能在 `/tmp/otlp_logs.jsonl` 里看到 OTLP/JSON payload（每行一个请求体）。

## 7. 常见注意事项

- exporter 默认是 `none`；必须配置 `otlp-http` 或 `otlp-grpc` 才会真正发出。
- 如果 receiver 不可达，Codex 仍会继续工作；但导出会失败（具体行为取决于 OTEL SDK 的重试/批处理）。
- 出于隐私考虑，建议默认关闭 `log_turn_inputs/log_turn_output`，只在需要时临时打开。

