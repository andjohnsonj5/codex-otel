# Turn 遥测（v0.73.0-otel）交接文档

本分支：`v0.73.0-otel`（仓库 `andjohnsonj5/codex-otel`）

目标：基于 `TURN_TELEMETRY_PLAN.md` 在 `rust-v0.73.0` 代码基础上实现 turn 级遥测能力：

- 新增 OTEL 终止事件：`codex.turn_complete`
- 为 turn 内所有 OTEL 事件补齐关联字段：`turn.id`
- turn 完成时同时保留原有 `notify` 的 `"agent-turn-complete"` 行为（不替代）

## 变更摘要

### 1) 新 OTEL 事件：`codex.turn_complete`

位置：`codex-rs/otel/src/otel_manager.rs`

事件字段（最小默认，隐私安全）：

- `turn.id`（与前端/notify 的 turn-id 对齐）
- `thread.id`（当前实现与 `conversation.id` 相同）
- `status`: `success` | `error` | `cancelled`
- `duration_ms`
- `cwd`
- `input_messages_count`
- `tool_calls.count`
- `tool_calls.failed_count`
- `error.message`（非 success 时）

可选字段（默认关闭）：

- `input_messages`（JSON 字符串形式，受 `turn_message_max_bytes` 限制，且做 ANSI/控制字符清洗）
- `last_assistant_message`（同上）

### 2) turn 关联字段：`turn.id`

位置：`codex-rs/core/src/codex.rs`

- 在 `Session::make_turn_context` 创建 per-turn `OtelManager` 时调用 `with_turn_id(sub_id.clone())`
- review 子线程同样设置 `turn_id`（避免 review turn 失去关联）

### 3) tool 调用聚合计数

位置：

- `codex-rs/core/src/codex.rs`：新增 `TurnTelemetry`（计数器）
- `codex-rs/core/src/tools/registry.rs`：在 tool dispatch 时累计 `count` / `failed_count`

注意：当前统计口径为“发生了多少次 tool dispatch”；成功/失败按 tool result 的 success 判定。

### 4) 配置项（默认隐私安全）

位置：

- `codex-rs/core/src/config/types.rs`
- `codex-rs/core/src/config/mod.rs`
- 文档：`docs/config.md`、`docs/example-config.md`

新增 `[otel]` 配置：

```toml
[otel]
log_turn_complete = true
log_turn_inputs = false
log_turn_output = false
turn_message_max_bytes = 4096
```

## 关键实现点（对应 TURN_TELEMETRY_PLAN.md）

- `codex.turn_complete` 由 turn 业务完成路径发射（`run_task` 结束处），而不是依赖 SSE 的 `response.completed`
- turn 内所有 OTEL 事件都带 `turn.id`，便于在采集端做 turn timeline 聚合
- 文本字段默认不出，仅在显式开启后输出，且做：
  - ANSI escape 清理（CSI/OSC best-effort）
  - 控制字符归一化（`\r`→`\n`，其余控制字符→空格）
  - 字节上限截断（char boundary + 省略号）

## 验证/命令

在 `codex-rs/` 目录：

- 编译（可运行产物，Rust CLI）：`CARGO_BUILD_JOBS=$(nproc) cargo build -p codex-cli --release`
  - 产物路径：`codex-rs/target/release/codex`
- 格式化：`just fmt`
- Clippy 自动修复：
  - `just fix -p codex-otel`
  - `just fix -p codex-core`
- 单测（已跑通）：`cargo test -p codex-otel`
- core 关键用例（推荐，覆盖本分支在 VM 环境遇到过的两个失败点）：
  - `cargo test -p codex-core unified_exec::tests::reusing_completed_session_returns_unknown_session -- --test-threads=1`
  - `cargo test -p codex-core shell_snapshot::tests::timed_out_snapshot_shell_is_terminated -- --test-threads=1`

备注：

- `cargo test -p codex-core` 用例数量较多，建议在资源充足的环境（如 VM）按需跑，优先跑上述关键用例 + 你改到的模块相关测试。
- 之前在容器环境里，`codex-core` 可能会因系统能力差异触发既有集成用例失败（例如 sandbox/keyring/DBus 等）；本分支没有以“修复整套 core 测试环境”为目标。

## 代码定位速查

- OTEL 新事件与清洗/截断：`codex-rs/otel/src/otel_manager.rs`
- turn_id 注入：`codex-rs/core/src/codex.rs`（`Session::make_turn_context`、review turn）
- turn complete 发射点：`codex-rs/core/src/codex.rs`（`run_task` 结束/错误/取消路径）
- tool 计数：`codex-rs/core/src/tools/registry.rs`
- 配置与文档：`codex-rs/core/src/config/types.rs`、`docs/config.md`
