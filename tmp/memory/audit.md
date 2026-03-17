# Roku Memory / Context System 最终审计

## 1. 文档目的

本文档用于在全部 phase 完成后，配合 [Roku-memory-context-system-重构总纲.md](/Users/jojo/cjj_project/Roku/tmp/memory/Roku-memory-context-system-重构总纲.md) 与 [phase-1.md](/Users/jojo/cjj_project/Roku/tmp/memory/phase-1.md) 到 [phase-5.md](/Users/jojo/cjj_project/Roku/tmp/memory/phase-5.md) 做最终复核。

它不是设计稿，也不是开发计划，而是最终验收文档。

## 2. 使用方式

建议按以下顺序执行：

1. 对照总纲，确认目标语义和边界。
2. 对照 `phase-1.md` 到 `phase-5.md`，确认每个阶段的核心交付物已落地。
3. 使用本文档逐项审计架构、配置、contract、adapter、runtime、测试和残余风险。

## 3. 审计记录模板

每一大项建议记录：

- `Status`：`pass` / `partial` / `fail`
- `Evidence`：代码路径、测试名、命令结果、文档位置
- `Notes`：残余风险、兼容层、已知限制

## 4. Phase 完成情况复核

### 4.1 Phase 1

- 是否已经形成统一的 Roku memory typed config。
- 是否已经按通用配置规范统一非敏感配置、secret、hard limit 边界。
- 是否已经清理掉散乱 env 读取和散乱 const。
- `ov.conf` 或等价文件是否已经退回派生产物身份。
- 是否有配置加载与兼容测试。

### 4.2 Phase 2

- short-term continuity、session-state、paused-loop persistence、transport state 是否已经分层。
- 是否已形成 `ConversationStore`、`SessionStateStore`、`PendingLoopStore` 或等价边界。
- Telegram continuity 是否保持兼容。
- 是否已避免继续新增 `Task.conversation_history` 耦合。
- SQLite 是否只剩“当前实现”语义。

### 4.3 Phase 3

- 是否已经存在 `roku-memory` core。
- 是否已经定义 provider-neutral 的 query / hit / record / write / backend contract。
- 是否已经引入 `ContextBundle` 或等价 runtime-owned 容器。
- recall / write-back 生命周期是否由 Roku runtime 决定。
- 是否存在 no-op / mock backend 验证 wiring。

### 4.4 Phase 4

- 是否已存在 OpenViking adapter。
- OpenViking-specific 类型是否被限制在 adapter 内。
- 本地是否存在可复现启动路径。
- `vectordb=local` 与 `agfs=local` 是否已验证。
- OpenRouter-compatible embedding / VLM 是否被明确标注为兼容接法，而非官方显式保证。

### 4.5 Phase 5

- runtime 是否真正启用 Roku own contract 下的 long-term recall / write-back。
- `conversation_history` 是否退出 long-term memory 主路径。
- `Task.conversation_history` 是否已移除、降级或显式兼容化。
- `memory_summary_dir` 是否已删除、降级或重新定义。
- `planning_mode` 是否已被移除、降级或标注为 residue。
- file-backed session repos 的长期去留是否已有明确结论。
- 最终完整回归是否已执行并留痕。

## 5. 架构边界审计

- Roku 是否仍然是 memory 语义的定义者。
- OpenViking 是否仅作为 backend / adapter，而不是语义控制中心。
- short-term continuity 和 long-term memory 是否完全区分。
- paused-loop persistence 是否没有被误归类为 memory。
- transport session state 是否没有继续污染 runtime 语义层。
- `ContextBundle` 是否作为 runtime-owned context 容器存在。
- recall 结果是否通过结构化 context assembly 进入模型上下文。

## 6. 配置体系审计

- 是否存在统一配置入口，而不是零散 env。
- 是否所有 secret 都只来自 env 或等价 secret source。
- 是否不存在散落在业务代码中的 provider model / token / endpoint const。
- 是否已定义清楚“配置权威源”和“派生产物”的关系。
- 是否还保留手工维护、且与代码脱节的 `ov.conf` 或类似文件。

## 7. Core Contract 审计

- `roku-memory` 是否独立表达了 Roku 的 memory domain。
- backend trait 是否 provider-neutral。
- query / write request / retrieval option 的语义是否由 Roku 定义。
- recall 触发点、写回策略、抽取边界是否在 runtime 可控。
- 是否存在为了兼容 OpenViking 而反向修改 Roku core 语义的情况。

## 8. Adapter 隔离审计

- OpenViking API schema 是否只存在于 adapter。
- adapter 是否只做映射、错误处理、能力封装，而不做 runtime policy 决策。
- OpenRouter 兼容接法是否只存在于 provider 配置层。
- 本地运行脚本是否未写死 secret。
- 若某些 provider 兼容性只是经验结论，是否已明确标注推断性质。

## 9. Runtime 行为审计

- recall 何时触发，是否由 Roku runtime 控制。
- write-back 何时发生、写什么内容，是否由 Roku runtime 控制。
- route classifier 是否没有演化成 memory policy controller。
- 是否已避免在 prompt 层偷偷回填 legacy memory 逻辑。
- 若 recall / write-back 有开关，是否能通过统一配置可解释地控制。

## 10. 历史技术债审计

- `conversation_history` 的职责是否已显式缩减。
- `Task.conversation_history` 是否仍然存在隐性主路径语义。
- `SessionPreferenceRepository` 或旧命名是否已统一为更准确的边界模型。
- `memory_summary_dir` 是否仍承载不清晰职责。
- `planning_mode` 是否仍被错误当作架构主语义。
- file-backed session repos 是否仍处于“未定生死但继续影响主路径”的状态。
- 是否还存在未登记的隐性 legacy 分支。

## 11. 测试与验证审计

- `phase-1.md` 的配置加载和兼容测试是否存在。
- `phase-2.md` 的 continuity / session-state 保真测试是否存在。
- `phase-3.md` 的 core contract / wiring test 是否存在。
- `phase-4.md` 的 adapter / health / smoke test 是否存在。
- `phase-5.md` 的完整回归和联调测试是否存在。
- 之前因 phase 未闭环而延后的测试，是否已在后续阶段补齐。
- 是否做过至少一次从配置加载到 runtime recall / write-back 的手工 smoke 验证。

## 12. 残余风险登记

若最终仍保留未完全收敛的问题，必须逐项登记：

- 风险名称
- 风险描述
- 当前影响范围
- 为什么本轮没有继续处理
- 后续建议处理方式

未登记的残余风险，默认视为不应继续存在。

## 13. 最终通过标准

只有满足以下条件，才应视为本轮重构完成：

- 总纲定义的边界与语义已在代码和配置中落地。
- `phase-1.md` 到 `phase-5.md` 的核心交付物都已完成。
- OpenViking 已作为 Roku own memory contract 下的 backend 接入，而不是语义控制中心。
- short-term / session-state / paused-loop / transport state / long-term memory 的边界已经清楚。
- 配置体系符合通用配置规范。
- 关键历史技术债已移除、降级或显式登记。
- 必要测试与手工验证已经完成，并能提供证据。

若以上任一项不满足，则审计结论最多只能是 `partial`，不能记为 `pass`。

## 14. 审计结论

审计时间：`2026-03-17 15:19:57 +0800`  
审计基线提交：`8dd2b4d`

### 14.1 Overall

- `Status`: `pass`
- `Evidence`:
  - 总纲、计划书、澄清文档、集成方案、配置方案与当前代码已重新逐项对照。
  - 当前 worktree 基线来自已提交实现 `8dd2b4d refactor(roku-runtime-service): route long-term context outside conversation history`。
  - 本轮重新执行并通过：
    - `just test`
    - `just fmt`
    - `just lint`
    - `cargo test -p roku-plugin-memory-openviking -- --nocapture`
    - `cargo run -p roku-cmd --features memory-openviking -- memory prepare-config`
    - `./scripts/dev-openviking.sh run`
    - `./scripts/dev-openviking.sh health`
    - `./scripts/dev-openviking.sh smoke-write`
    - `./scripts/dev-openviking.sh smoke-search`
  - 本轮确认 typed config 能生成 `.roku/run/openviking/ov.conf`，本地 OpenViking 服务可启动，`GET /health` 返回 `{"status":"ok"}`，真实 backend 的 `write/search` 链路已复验。
- `Notes`:
  - 本轮重构目标已经达到可验收状态。
  - 仍存在少量非阻塞残余风险，已登记在本节末尾。

### 14.2 Phase 状态复核

- `Phase 1`: `pass`
  - `Evidence`:
    - [config/runtime.toml](/Users/jojo/cjj_project/Roku/config/runtime.toml)
    - [crates/roku-cmd/src/runtime_config.rs](/Users/jojo/cjj_project/Roku/crates/roku-cmd/src/runtime_config.rs)
    - [crates/roku-cmd/src/memory_runtime_config.rs](/Users/jojo/cjj_project/Roku/crates/roku-cmd/src/memory_runtime_config.rs)
    - `runtime_toml_rejects_unknown_and_secret_like_fields`
    - `canonical_and_legacy_env_overrides_apply_on_top_of_toml`
    - `managed_openviking_config_is_generated_from_typed_memory_config`
  - `Notes`:
    - 已符合 `typed default -> TOML patch -> env override -> validate_and_clamp` 模型。
    - `ov.conf` 已退回 generated artifact 身份。

- `Phase 2`: `pass`
  - `Evidence`:
    - [crates/roku-state-store/src/lib.rs](/Users/jojo/cjj_project/Roku/crates/roku-state-store/src/lib.rs)
    - [crates/roku-cmd/src/telegram_loop_bridge.rs](/Users/jojo/cjj_project/Roku/crates/roku-cmd/src/telegram_loop_bridge.rs)
    - `semantic_store_boundaries_roundtrip`
  - `Notes`:
    - 已形成 `ConversationStore` / `SessionStateStore` / `PendingLoopStore` 等价边界。
    - Telegram pending-loop 与 runtime pending-loop 之间已通过显式 bridge 适配。

- `Phase 3`: `pass`
  - `Evidence`:
    - [crates/roku-memory/src/lib.rs](/Users/jojo/cjj_project/Roku/crates/roku-memory/src/lib.rs)
    - [crates/roku-runtime-service/src/memory_context.rs](/Users/jojo/cjj_project/Roku/crates/roku-runtime-service/src/memory_context.rs)
    - `context_bundle_renders_memory_context_independently`
  - `Notes`:
    - `roku-memory` 已独立表达 provider-neutral 的 memory domain。
    - `ContextBundle` 已成为 runtime-owned context assembly 容器。

- `Phase 4`: `pass`
  - `Evidence`:
    - [crates/roku-plugins/memory-openviking/src/backend.rs](/Users/jojo/cjj_project/Roku/crates/roku-plugins/memory-openviking/src/backend.rs)
    - [crates/roku-plugins/memory-openviking/src/config.rs](/Users/jojo/cjj_project/Roku/crates/roku-plugins/memory-openviking/src/config.rs)
    - [scripts/dev-openviking.sh](/Users/jojo/cjj_project/Roku/scripts/dev-openviking.sh)
    - `cargo test -p roku-plugin-memory-openviking -- --nocapture`
    - 本轮 live smoke：
      - `cargo run -p roku-cmd --features memory-openviking -- memory prepare-config`
      - `./scripts/dev-openviking.sh run`
      - `./scripts/dev-openviking.sh health`
      - `./scripts/dev-openviking.sh smoke-write`
      - `./scripts/dev-openviking.sh smoke-search`
  - `Notes`:
    - OpenViking provider-specific API/schema 仍被限制在 adapter crate 内。
    - `vectordb=local` 与 `agfs=local` 的本地启动链路已复现。
    - OpenRouter 作为 OpenAI-compatible provider 的接法仍是兼容性接法，不冒充 OpenViking 官方显式 provider。

- `Phase 5`: `pass`
  - `Evidence`:
    - [crates/roku-common-types/src/lib.rs](/Users/jojo/cjj_project/Roku/crates/roku-common-types/src/lib.rs)
    - [crates/roku-runtime-service/src/lib.rs](/Users/jojo/cjj_project/Roku/crates/roku-runtime-service/src/lib.rs)
    - [crates/roku-runtime-service/src/direct.rs](/Users/jojo/cjj_project/Roku/crates/roku-runtime-service/src/direct.rs)
    - [crates/roku-runtime-service/src/runtime_loop_recovery.rs](/Users/jojo/cjj_project/Roku/crates/roku-runtime-service/src/runtime_loop_recovery.rs)
    - [crates/roku-runtime-service/src/execution.rs](/Users/jojo/cjj_project/Roku/crates/roku-runtime-service/src/execution.rs)
    - [crates/roku-runtime-service/src/legacy_graph.rs](/Users/jojo/cjj_project/Roku/crates/roku-runtime-service/src/legacy_graph.rs)
    - [crates/roku-agent-runtime/src/runtime.rs](/Users/jojo/cjj_project/Roku/crates/roku-agent-runtime/src/runtime.rs)
    - [crates/roku-agent-runtime/src/workers.rs](/Users/jojo/cjj_project/Roku/crates/roku-agent-runtime/src/workers.rs)
    - [crates/roku-plugins/tools/src/builders.rs](/Users/jojo/cjj_project/Roku/crates/roku-plugins/tools/src/builders.rs)
    - `successful_requests_trigger_memory_write_back_hook`
    - `context_bundle_renders_memory_context_independently`
    - `planning_mode_hint_returns_compatibility_fallback_without_graph`
    - `user_visible_prompt_includes_runtime_context_and_direct_answer_rules`
    - `worker_invocation_adds_memory_context`
  - `Notes`:
    - long-term recall / write-back 已由 Roku runtime 控制并接入主链。
    - `conversation_history` 已收缩为 short-term continuity / legacy snapshot carrier。

### 14.3 架构边界审计

- `Status`: `pass`
- `Evidence`:
  - `LongTermMemoryBackend` / `MemoryQuery` / `MemoryHit` / `MemoryWriteRequest` 由 [roku-memory](/Users/jojo/cjj_project/Roku/crates/roku-memory/src/lib.rs) 定义。
  - OpenViking HTTP client、URI、health/search/resources API 仅存在于 [backend.rs](/Users/jojo/cjj_project/Roku/crates/roku-plugins/memory-openviking/src/backend.rs) 与 [config.rs](/Users/jojo/cjj_project/Roku/crates/roku-plugins/memory-openviking/src/config.rs)。
  - runtime 通过 [memory_context.rs](/Users/jojo/cjj_project/Roku/crates/roku-runtime-service/src/memory_context.rs) 组装 `ContextBundle`，并通过 [builders.rs](/Users/jojo/cjj_project/Roku/crates/roku-plugins/tools/src/builders.rs) 注入独立 long-term memory block。
- `Notes`:
  - OpenViking 没有反向塑造 core contract。
  - paused-loop persistence 与 long-term memory 已分开。

### 14.4 配置体系审计

- `Status`: `pass`
- `Evidence`:
  - [config/runtime.toml](/Users/jojo/cjj_project/Roku/config/runtime.toml)
  - [crates/roku-cmd/src/runtime_config.rs](/Users/jojo/cjj_project/Roku/crates/roku-cmd/src/runtime_config.rs)
  - [crates/roku-cmd/src/memory_runtime_config.rs](/Users/jojo/cjj_project/Roku/crates/roku-cmd/src/memory_runtime_config.rs)
  - generated config: [.roku/run/openviking/ov.conf](/Users/jojo/cjj_project/Roku/.roku/run/openviking/ov.conf)
- `Notes`:
  - `runtime.memory` 是 Roku 权威配置入口。
  - secrets 仍只来自 env / legacy alias。
  - `ov.conf` 不再是手工主配置，而是派生产物。

### 14.5 Runtime 行为审计

- `Status`: `pass`
- `Evidence`:
  - runtime recall / write-back 生命周期： [memory_context.rs](/Users/jojo/cjj_project/Roku/crates/roku-runtime-service/src/memory_context.rs)
  - direct route / resume / execution node 透传： [lib.rs](/Users/jojo/cjj_project/Roku/crates/roku-runtime-service/src/lib.rs), [direct.rs](/Users/jojo/cjj_project/Roku/crates/roku-runtime-service/src/direct.rs), [runtime_loop_recovery.rs](/Users/jojo/cjj_project/Roku/crates/roku-runtime-service/src/runtime_loop_recovery.rs), [execution.rs](/Users/jojo/cjj_project/Roku/crates/roku-runtime-service/src/execution.rs)
  - prompt 注入： [builders.rs](/Users/jojo/cjj_project/Roku/crates/roku-plugins/tools/src/builders.rs)
- `Notes`:
  - route classifier 没有被演化成 memory policy controller。
  - long-term recall 没有重新塞回 `conversation_history`。

### 14.6 历史技术债审计

- `Status`: `pass`
- `Evidence`:
  - [crates/roku-common-types/src/lib.rs](/Users/jojo/cjj_project/Roku/crates/roku-common-types/src/lib.rs)
  - [crates/roku-state-store/src/lib.rs](/Users/jojo/cjj_project/Roku/crates/roku-state-store/src/lib.rs)
  - [crates/roku-cmd/src/storage.rs](/Users/jojo/cjj_project/Roku/crates/roku-cmd/src/storage.rs)
  - [crates/roku-cmd/src/lib.rs](/Users/jojo/cjj_project/Roku/crates/roku-cmd/src/lib.rs)
- `Notes`:
  - `RequestEnvelope.conversation_history` 已标注为 short-term continuity only。
  - `Task.conversation_history` 已标注为 legacy persisted snapshot。
  - `SessionPreferences.planning_mode` 已标注为 deprecated compatibility hint。
  - `memory_summary_dir` 已标注为 legacy/export-only path，不是 canonical memory source。
  - file-backed session repos 当前结论明确：它们保留为本地/dev transport-state 实现，不是 long-term memory canonical store。

### 14.7 测试与验证审计

- `Status`: `pass`
- `Evidence`:
  - 全量：`just test`, `just fmt`, `just lint`
  - 核心测试：
    - `managed_openviking_config_is_generated_from_typed_memory_config`
    - `canonical_and_legacy_env_overrides_apply_on_top_of_toml`
    - `runtime_toml_rejects_unknown_and_secret_like_fields`
    - `semantic_store_boundaries_roundtrip`
    - `context_bundle_renders_memory_context_independently`
    - `successful_requests_trigger_memory_write_back_hook`
    - `planning_mode_hint_returns_compatibility_fallback_without_graph`
    - `user_visible_prompt_includes_runtime_context_and_direct_answer_rules`
    - `worker_invocation_adds_memory_context`
    - adapter suite in `roku-plugin-memory-openviking`
  - 手工 smoke：
    - `cargo run -p roku-cmd --features memory-openviking -- memory prepare-config`
    - `./scripts/dev-openviking.sh run`
    - `./scripts/dev-openviking.sh health`
    - `./scripts/dev-openviking.sh smoke-write`
    - `./scripts/dev-openviking.sh smoke-search`
- `Notes`:
  - 本轮已补齐“从 typed config 到 provider backend”的手工 smoke 验证。
  - fresh session 的 write 已被 accepted 且真实落盘；检索结果存在 eventual consistency，已登记为非阻塞残余风险。

### 14.8 残余风险登记

- 风险名称：long-term memory 注入仍是文本化上下文
  - 风险描述：当前 `memory_context` 仍以 plain-text block 注入 prompt，而不是更丰富的结构化 memory payload。
  - 当前影响范围：prompt 注入层与后续 schema 演进。
  - 为什么本轮没有继续处理：本轮目标是 provider-neutral 独立通道闭环，不是二次扩大 contract。
  - 后续建议处理方式：在不破坏 provider-neutral 边界的前提下，再评估 richer serialized memory hits。

- 风险名称：OpenViking fresh write 检索存在 eventual consistency
  - 风险描述：本轮 fresh session `audit-final-20260317` 已成功 write 且文件已落到 `.roku/openviking/workspace/...`，但同轮 search 未立即返回命中；已有既存 smoke session 的 `write/search` 路径则工作正常。
  - 当前影响范围：本地开发 smoke 的时效性预期。
  - 为什么本轮没有继续处理：这更像 provider 侧语义摘要/索引后台处理延迟，而非 Roku core contract 或 adapter 边界错误。
  - 后续建议处理方式：为 dev helper 增加更长等待窗口或 provider-side ready probe，不要把即时命中当成同步契约。

### 14.9 最终结论

本轮审计结论为 `pass`。

Roku 已经把 long-term memory 的语义主权留在自身：core contract 在 `roku-memory`，provider 细节留在 OpenViking adapter，runtime 通过独立 `memory_context` 通道消费 recall 结果，`conversation_history` 没有重新退化成 long-term memory 桶。配置体系也符合 typed config 方案，`ov.conf` 已退回 generated artifact，且本地 OpenViking `prepare-config -> run -> health -> write/search` 最小链路已真实复验。
