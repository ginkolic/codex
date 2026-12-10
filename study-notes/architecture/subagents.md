# Codex 子智能体（Sub-agent）系统架构

> 基于仓库快照 `3436831`（"Expose subagent activity in thread turn metadata"）阅读整理。路径均相对于 `codex-rs/`。

## 1. 一句话概括

Codex 里确实有明确的"子智能体"概念，代码中叫 **multi-agent / collab**。它的本质是：

> **父线程（thread）里的模型调用 `spawn_agent` 工具 → Core 在同一个 `ThreadManager` 里再起一个完整的 Codex 线程（child thread）→ 子线程独立跑自己的对话循环 → 结束时把结果作为一条"智能体间消息"投递回父线程。**

所以子智能体不是一个轻量函数调用，而是一个**完整的、独立的会话线程**（有自己的历史、rollout 文件、模型配置、工具集），只是带着"我是谁派生的"这层身份（`SessionSource::SubAgent`）。同一个用户会话里所有线程组成一棵**智能体树（agent tree）**。

```mermaid
flowchart TB
    subgraph Tree["一个用户会话 = 一棵智能体树（共享 LocalAgentRuntime）"]
        Root["根线程 /root<br/>depth 0<br/>用户直接对话"]
        A["子智能体 /root/research<br/>depth 1, role=explorer"]
        B["子智能体 /root/tests<br/>depth 1, role=default"]
        C["孙智能体 /root/research/deep<br/>depth 2<br/>需要调大 agent_max_depth"]
        Root -->|spawn_agent| A
        Root -->|spawn_agent| B
        A -.->|spawn_agent| C
    end
    Shared[("树级共享：<br/>AgentRegistry 注册表<br/>Mailboxes 邮箱<br/>执行槽 / 线程上限<br/>token 预算 / service tier")]
    Tree --- Shared
```

## 2. 两代协议：V1 与 V2/V3

`protocol/src/protocol.rs` 里的 `MultiAgentVersion` 枚举：`Disabled / V1 / V2 / V3`，`uses_v2_runtime()` 对 V2、V3 返回 true。

| | V1（旧版，`multi_agent` 特性，默认开启但已标记 Deprecated） | V2/V3（`multi_agent_v2` 特性，默认关闭） |
|---|---|---|
| 寻址方式 | 用线程 ID（`agent_id`）寻址 | 用**路径**寻址：`/root/research/sub1` 这样的 `AgentPath`，由 `task_name` 拼接 |
| 工具（模型可见） | 命名空间 `multi_agent_v1`：`spawn_agent`、`send_input`、`resume_agent`、`wait_agent`、`close_agent` | `spawn_agent`、`send_message`、`followup_task`、`wait_agent`、`list_agents`、`interrupt_agent`、`stop_agent` |
| 结果回传 | 每个子线程有一个**完成监视器**（completion watcher）盯着状态，结束时通知父线程 | 子线程回合结束时由控制器的 `turn_finished` 路由结果；V3 下成功结果需要子智能体自己显式发消息汇报 |
| 并发控制 | 总线程数上限（默认 6） | 每回合的执行槽 + "常驻（residency）"上限，空闲子线程可被卸载、按需重新加载 |
| 工具实现 | `core/src/tools/handlers/multi_agents/` | `core/src/tools/handlers/multi_agents_v2/` + `core/src/thread_spawn.rs` |

（来源：`features/src/lib.rs` 中 `Feature::Collab` / `Feature::MultiAgentV2` 的 `FeatureSpec`。）

## 3. 核心组件分层

```mermaid
flowchart TB
    LLM["模型 LLM<br/>调用 spawn_agent / send_message / wait_agent ..."]
    subgraph L1["工具层 core/src/tools/handlers/"]
        V1["multi_agents/<br/>V1 工具"]
        V2["multi_agents_v2/ + thread_spawn.rs<br/>V2/V3 工具"]
    end
    subgraph L2["配置层"]
        CC["agent/child_config.rs<br/>prepare_agent_spawn_config"]
        Role["agent/role.rs<br/>角色 TOML 覆盖"]
    end
    subgraph L3["控制层 trait AgentControl（agent/api.rs）"]
        Local["LocalAgentControl<br/>agent/control.rs + control/*"]
        Host["Host 实现<br/>agent/host/*"]
        Reg["AgentRegistry"]
        Mail["Mailboxes"]
    end
    subgraph L4["线程层"]
        TM["ThreadManager::spawn_child_thread"]
        Child["子 CodexThread / Session"]
    end
    UI["前端 TUI / app-server<br/>CollabAgentToolCall / SubAgentActivity 事件"]

    LLM --> V1 & V2
    V1 & V2 --> CC
    CC --> Role
    V1 & V2 -->|"spawn / send / interrupt"| Local
    V1 & V2 -.->|宿主托管时| Host
    Local --> Reg & Mail
    Local --> TM --> Child
    V1 & V2 -->|事件| UI
```

### 3.1 `AgentControl` trait —— 智能体树的"控制面"

文件：`core/src/agent/api.rs`。注释说得很清楚："Coordination of one agent tree, independent of where its threads run." 关键方法：

- `spawn(SpawnRequest)`：启动子线程并接受它的初始输入，返回 `(LiveAgent, ThreadConfigSnapshot)`。
- `send(SendRequest)`：给某个智能体投递输入（必要时先重新加载它）。
- `take_mailbox` / `watch_mailbox`：读取/监听"只排队、不唤醒"的邮件。
- `interrupt`、`list`、`resolve`（把名字/路径解析成线程 ID）、`child_agent_paths`。
- `check_turn_admission` / `admit_turn`：并发容量的检查与占用（返回 `AgentExecutionGuard`，析构即释放）。
- `record_usage`：整棵树共享的 token 预算记账。
- `turn_finished`：子线程回合结束时调用，负责把结果路由回父线程。
- `propagate_config_update`：把根线程的共享设置（如 service tier）同步到整棵树。

有两种实现：本地的 `LocalAgentControl` 和宿主托管（`agent/host/`，由外部 embedding 负责容量、计费、结果投递）。

### 3.2 `LocalAgentControl` + `LocalAgentRuntime`

文件：`core/src/agent/control.rs`、`agent/control/runtime.rs`。

- `LocalAgentControl` 是"每个会话一个"的句柄，`session_id` 等于**根线程 ID**；克隆它会共享同一个 `LocalAgentRuntime`。
- 子线程创建时会拿到同一个 control 的克隆，所以**整棵树共享一个运行时**：注册表、邮箱、执行限流器、预算、关闭信号都在这里。
- `agent/control/` 下按职责拆分：`spawn.rs`（派生）、`completion.rs`（结果回传）、`delivery.rs`（消息投递）、`mailbox.rs`（邮箱）、`residency.rs`（V2 常驻/卸载）、`resume.rs`（恢复）、`interrupt.rs`、`execution.rs`（执行槽）、`budget.rs`（预算）、`service_tier.rs`、`watch.rs`（状态订阅）等。

### 3.3 `AgentRegistry` —— 树内身份与上限

文件：`core/src/agent/registry.rs`。

- 记录每个子智能体的 `AgentMetadata`：`agent_id`（线程 ID）、`agent_path`、`agent_nickname`、`agent_role`。
- 分配昵称（默认从 `core/assets/agent/agent_names.txt` 里随机挑，role 可自定义候选）、占用路径，防止重名。
- `reserve_spawn_slot(max_threads)` 实现总数上限；返回的 reservation 在 `commit` 之前被 drop 会自动回滚。
- 深度：`next_thread_spawn_depth` = 父深度 + 1；`exceeds_thread_spawn_depth_limit(depth, max)`。

默认值（`core/src/config/mod.rs`）：`DEFAULT_AGENT_MAX_THREADS = Some(6)`、`DEFAULT_AGENT_MAX_DEPTH = 1`。也就是说**默认只允许一层子智能体**，子智能体再派生会收到 "Agent depth limit reached. Solve the task yourself."。V2 的线程上限改由 `multi_agent_v2.max_concurrent_threads_per_session - 1` 决定。

### 3.4 角色（Role）

文件：`core/src/agent/role.rs`、`agent-roles/` crate、内置角色 `core/assets/agent/builtins/`（`awaiter.toml`、`explorer.toml`）。

- 模型调用 `spawn_agent` 时可传 `agent_type`，不传就是 `default`。
- 角色本质是一个**配置层（TOML）**，能覆盖的字段是白名单：`developer_instructions`、`model`、`model_reasoning_effort`、`reasoning_summary`、`verbosity`、`personality`、`service_tier`、`features`、`skills`。
- 文件头注释的核心原则："Roles may customize the child or reduce its capabilities, but never replace the parent session's authority." —— **角色只能定制或收窄能力，不能扩权**。
- 例：`awaiter` 角色把推理强度设为 low，指令是"只负责等待某个命令/任务完成并汇报"。

## 4. 生命周期（以 V1 `spawn_agent` 为例）

入口：`core/src/tools/handlers/multi_agents/spawn.rs` 的 `handle_spawn_agent`。

1. **解析参数**：`message` 或 `items`（任务内容）、`agent_type`、`model`、`reasoning_effort`、`service_tier`、`fork_context`（是否复制完整历史）。
2. **深度检查**：根据当前回合的 `session_source` 算出子深度，超限直接把错误返回给模型。
3. **准备子配置**：`prepare_agent_spawn_config`（见第 6 节）。
4. **发出 UI 事件**：`CollabAgentToolCall { tool: SpawnAgent, status: InProgress }`，前端（TUI / app-server）据此显示"正在派生子智能体"。
5. **调用控制面**：`agent_control.spawn(SpawnRequest { caller, config, input, source, options })`。
   - `source` 是 `SessionSource::SubAgent(SubAgentSource::ThreadSpawn { parent_thread_id, depth, agent_path, agent_nickname, agent_role })` —— 这就是子线程的"出身证明"，之后路由结果、算深度、找父亲都靠它。
   - `options`（`SpawnAgentOptions`）带上父线程/父回合 ID、根回合 ID、客户端元数据、环境快照、禁用插件列表等。
6. **`spawn_agent_internal`**（`agent/control/spawn.rs`）内部按顺序：
   1. `admit_start` 取得树成员资格；确定生效的 multi-agent 版本；检查执行容量。
   2. 生成子线程 ID；V2 下预留常驻槽位；在注册表里 `reserve_spawn_slot`。
   3. 计算继承：环境（`inherited_environments`）、禁用插件（不传就跟父亲一致）、exec policy。
   4. `prepare_thread_spawn` 分配昵称 / 路径，生成最终 `SessionSource`。
   5. 构造 `StartThreadOptions`（`thread_source = Subagent`）。
   6. **历史**：`fork_mode` 有值时走 `prepare_forked_history` 复制父历史（会做清洗，见第 6.3 节）；否则走 `fresh_child_history_and_tools`，新开干净上下文，仅继承动态工具。
   7. 先异步持久化"父→子"边（`persist_thread_spawn_edge_for_source`，用于恢复/删除时知道树结构），再 `ThreadManager::spawn_child_thread` 真正创建线程。
   8. 发送初始输入（`send_input` 或 V2 的 `send_inter_agent_communication_after_capacity_check`），子线程开始跑第一个回合。
   9. `reservation.commit`、`pending_spawn.disarm()` —— 到这一步才算"子线程已被接受"；在此之前任何失败，`PendingSpawn` / reservation 的析构都会自动清理。
   10. `notify_thread_created` 通知客户端有新线程可订阅；V1 下启动 **completion watcher**。
7. **工具返回**：`{ agent_id, nickname }`（V2 返回 `task_name` 路径，可配置隐藏昵称），并发出 `CollabAgentToolCall { status: Completed }`。

### 派生时序图

```mermaid
sequenceDiagram
    autonumber
    participant M as 父线程模型
    participant H as spawn_agent 工具<br/>(handlers/multi_agents/spawn.rs)
    participant CC as child_config.rs
    participant AC as LocalAgentControl<br/>(control/spawn.rs)
    participant R as AgentRegistry
    participant TM as ThreadManager
    participant C as 子线程
    participant UI as 前端

    M->>H: spawn_agent(message, agent_type, model, fork_context)
    H->>H: 深度检查 next_thread_spawn_depth
    H->>CC: prepare_agent_spawn_config
    CC-->>H: 子 Config（已回填审批/沙箱/cwd）
    H->>UI: CollabAgentToolCall InProgress
    H->>AC: spawn(SpawnRequest)
    AC->>AC: admit_start + 检查执行容量
    AC->>R: reserve_spawn_slot + 分配昵称/路径
    AC->>AC: 继承环境/插件/exec policy<br/>fork 时复制并清洗父历史
    AC->>AC: 持久化 父→子 边
    AC->>TM: spawn_child_thread(StartThreadOptions)
    TM-->>AC: NewThread
    AC->>C: send_input 初始任务
    activate C
    AC->>R: reservation.commit
    AC->>UI: notify_thread_created
    AC->>AC: V1 启动 completion watcher
    AC-->>H: (LiveAgent, ThreadConfigSnapshot)
    H->>UI: CollabAgentToolCall Completed
    H-->>M: {agent_id, nickname}
    Note over C: 子线程独立运行模型/工具回合
    deactivate C
```

### 子智能体状态

```mermaid
stateDiagram-v2
    [*] --> Reserved: reserve_spawn_slot
    Reserved --> [*]: 中途失败，析构自动回滚
    Reserved --> Running: commit + 初始输入
    Running --> Idle: 回合结束（结果进父邮箱）
    Idle --> Running: followup_task / send_input
    Idle --> Unloaded: V2 residency 卸载
    Unloaded --> Idle: ensure_v2_agent_loaded 重新加载
    Running --> Interrupted: interrupt_agent
    Interrupted --> Idle
    Running --> Errored
    Idle --> Shutdown: close_agent / stop_agent
    Errored --> [*]
    Shutdown --> [*]
```

> 状态图是按代码行为画的示意图，不是一一对应的枚举。真实的 `AgentStatus` 定义在 `protocol` crate。

之后的阶段：

- **运行**：子线程是独立 `CodexThread`，自己调模型、调工具、可能请求审批。
- **交互**：父线程用 `send_input`（V1）或 `send_message` / `followup_task`（V2）继续给它派活；用 `wait_agent` 等它。
- **完成**：状态变为终态（`Completed` / `Errored` / `Shutdown` 等），结果投递回父线程（第 5 节）。
- **关闭 / 卸载 / 恢复**：V1 用 `close_agent`；V2 的空闲子线程可被 `residency` 卸载（邮件和环境会先转存），之后有人给它发消息时 `ensure_v2_agent_loaded` 从 rollout 重新加载（`agent/control/resume.rs`）。会话恢复时 `resume_agent_tree_from_rollout` 会把整棵树重建出来。

## 5. 父子通信

### 5.1 父 → 子

- 初始任务：`AgentInput::UserInput`（V1，作为普通用户输入）或 `AgentInput::Message`（V2，一条 `InterAgentCommunication`）。
- 后续消息（V2，`tools/handlers/multi_agents_v2/message_tool.rs`）：
  - `send_message` → `MessageDeliveryMode::QueueOnly`：**只放进邮箱，不唤醒**空闲的子智能体。
  - `followup_task` → 唤醒并触发新回合（不能对 root 使用）。
- 三种投递模式定义在 `agent/types.rs` 的 `MessageDeliveryMode`：`QueueOnly`、`WakeWorker`、`TriggerTurn`。
- 消息内容区分 `AgentMessage::Plaintext` 与 `AgentMessage::Encrypted`：模型产出的参数可能是加密内容，直接透传，不在 Core 里解密。

### 5.2 子 → 父

- **V1**：`maybe_start_completion_watcher`（`agent/control.rs`）为每个子线程开一个 tokio 任务，订阅它的状态流，直到终态，再把结果包装成消息投递给父线程。
- **V2/V3**：子线程回合结束时调用 `AgentControl::turn_finished` → `notify_parent_of_terminal_turn`（`agent/control/completion.rs`）：
  - 用 `agent_path` 去掉最后一段得到父路径；
  - 给发起方线程发一条 `SubAgentActivity { kind: Completed }` 事件（UI 用）；
  - 用 `format_inter_agent_completion_message` 生成结果文本，构造 `InterAgentCommunication { from: 子路径, to: 父路径, trigger_turn: false }`，类型为 `AgentCommunicationKind::Result`，投递到父线程。
  - V3 的成功结果**不会**自动转发（"V3 workers report successful results themselves"），子智能体要自己发消息汇报；失败（如被 Guardian 拒绝太多次 `TooManyDenials`）仍会通知。
- 注意 `trigger_turn: false`：结果进入父亲的**邮箱**，不会强行打断父亲；父亲在下一回合开始时或通过 `wait_agent` 拿到它。

### 5.3 通信流程图

```mermaid
flowchart LR
    subgraph Parent["父线程"]
        PM["模型"]
        PBox[("父邮箱")]
    end
    subgraph Child["子线程"]
        CM["模型"]
        CBox[("子邮箱")]
    end
    PM -->|"send_message<br/>QueueOnly，不唤醒"| CBox
    PM -->|"followup_task / send_input<br/>TriggerTurn，唤醒新回合"| CM
    CBox -->|下一回合读入历史| CM
    CM -->|"回合结束 turn_finished<br/>或 V1 completion watcher"| Res["InterAgentCommunication<br/>kind=Result, trigger_turn=false"]
    Res --> PBox
    PBox -->|"wait_agent 被唤醒<br/>或下一回合读入"| PM
```

### 5.4 邮箱与等待

- `agent/control/mailbox.rs`：每个线程一个 `Mailbox { pending, state: watch::Sender<bool> }`。线程被卸载时邮件保留在这里，重新加载后再交付。
- `agent_communication.rs`：只有"写入历史"才算消费了邮件；`AgentCommunicationKind` 区分 `Spawn / Message / ParentMessage / Followup / Result / CompletionWatcher`，用于诊断和遥测。
- `wait_agent`：
  - V1：传入 `targets`（agent id 列表）和 `timeout_ms`，等这些子智能体到终态。
  - V2：只传 `timeout_ms`（有最小/最大/默认值，来自 `multi_agent_v2` 配置），等待**任意**邮箱活动、用户插话（steer）或超时，返回 `MailboxActivity / Steered / TimedOut`。

## 6. 上下文与权限传递

### 6.1 配置怎么来：`prepare_agent_spawn_config`

文件：`core/src/agent/child_config.rs`。顺序很重要：

1. `build_agent_spawn_config`：从**父回合的生效 Config** 克隆起步，再用当前 step 的模型、推理强度、推理摘要、base instructions 刷新；developer instructions 继承父回合（V2 可用 `multi_agent_v2.subagent_developer_instructions` 替换）。开启 `SubagentDefaultContextLimits` 时会清掉父亲的上下文窗口/自动压缩阈值，让子智能体用模型默认值。
2. 应用模型覆盖：`spawn_agent` 的 `model` / `reasoning_effort` 参数，或配置里的 `agent_default_subagent_model` / `agent_default_subagent_reasoning_effort`，并校验模型存在、推理强度受支持。
3. service tier：默认继承父线程的偏好。
4. 应用角色（`apply_spawn_agent_role`）。V1 的完整历史 fork 不允许指定 `agent_type`（"Full-history forked agents inherit the parent agent type"）。
5. **最后**调用 `apply_spawn_agent_runtime_overrides`，把**父回合的运行时状态**强制写回：
   - `approval_policy`（审批策略）
   - `approvals_reviewer`
   - `cwd`（工作目录）
   - `permission_profile`（沙箱/权限配置）
   - `spawn_environment_ids`

   注释解释了原因：这些值由"活着的回合"决定而不是持久化配置，不回填的话子智能体会和父亲在审批、cwd、沙箱上不一致。因为它在角色之后执行，**角色无法放宽审批和沙箱**。

```mermaid
flowchart TB
    P["父回合生效 Config<br/>turn.config"] --> S1["1 build_agent_spawn_config<br/>克隆 + 刷新模型/推理/指令"]
    S1 --> S2["2 模型覆盖<br/>spawn_agent 参数 或 agent_default_subagent_*"]
    S2 --> S3["3 service tier<br/>默认继承父线程"]
    S3 --> S4["4 角色 TOML 覆盖<br/>只能定制或收窄"]
    S4 --> S5["5 apply_spawn_agent_runtime_overrides<br/>强制回填父回合：<br/>approval_policy / approvals_reviewer<br/>cwd / permission_profile / environment_ids"]
    S5 --> E["环境继承<br/>权限取父子交集 intersect_effective_permission_profiles"]
    E --> T["spawn_child_thread<br/>继承鉴权 / MCP 扩展 / exec policy"]
    T --> Child["子线程最终配置"]
    style S5 fill:#ffe9a8,stroke:#c90
```

第 5 步放在角色之后，这就是"角色无法放宽审批和沙箱"的原因。

### 6.2 运行时继承：`ThreadManager::spawn_child_thread`

`core/src/thread_manager.rs`：子线程继承父线程的 MCP 客户端扩展、prompt cache key、鉴权管理器（`inherited_child_auth`）、exec policy（如果父子配置兼容，直接共享父亲的 `ExecPolicyManager`，见 `agent/control.rs` 的 `inherited_exec_policy_for_parent`）。

### 6.3 环境与权限求交

`agent/control/spawn.rs` 里处理环境继承时，如果子环境请求的权限和父环境不同，会调用 `intersect_effective_permission_profiles(&authority, &requested, &cwd)` 取**交集**；远程执行器上不允许改权限；配置和父亲不一致直接报错。V2 的 `spawn_agent` 还可以传 `environment_ids`，从父亲可继承的环境中挑一个子集（`select_for_child`），只能缩小不能扩大。

### 6.4 历史 fork

`agent/history.rs`：

- 不 fork（默认）：子智能体从干净上下文开始，只看到父亲写给它的任务消息。
- fork（V1 `fork_context: true`，V2 `fork_turns` / `fork_context`）：`prepare_forked_history` 复制父线程历史，并通过 `sanitize_forked_rollout_item` / `keep_forked_rollout_item` 清洗（例如去掉不该给子智能体看的多智能体使用提示、按需保留开发者消息），最后以 `InitialHistory::Forked` 启动子线程。

### 6.5 树级共享资源

- **预算**：`record_usage` 把整棵树的 token 消耗记到同一个账上（`agent/control/budget.rs`），超额后返回 `SessionBudgetExceeded`。
- **service tier**：根用户选择的路由档位共享给整棵树（`agent/control/service_tier.rs`）。
- **Guardian 审查**：子智能体的审批可以由 Guardian（自动审查者）基于"根线程的证据"来判断（`agent/control/guardian_root_evidence.rs`、`user_authorization.rs`），这些证据只用于审查，"Never insert them into the worker's conversation"。

## 7. 和其他"子会话"机制的区别

`SubAgentSource` 除了 `ThreadSpawn`（模型派生的子智能体）外还有：

- `Review`：`/review` 代码审查任务，通过 `core/src/codex_delegate.rs` 的 `run_codex_thread_one_shot` 起一个一次性的 sub-Codex（`core/src/tasks/review.rs`）。注释："Delegates never request approvals"。
- `Compact`：上下文压缩。
- `MemoryConsolidation`：记忆整理。
- `Other(String)`。

它们都复用"再起一个 Codex 会话"的底座，但不进入 multi-agent 的工具体系，也不参与智能体树的寻址和邮箱。

## 8. 前端与协议

- 事件：`protocol/src/items.rs` 中的 `CollabAgentToolCallItem`（工具调用卡片，含 sender/receiver 线程、prompt、模型、各子智能体状态）和 `SubAgentActivityItem`（V2 的 Started / Completed 活动）。
- app-server：`app-server-protocol/src/protocol/v2/item.rs`、`app-server-protocol/src/turn_metadata_extractors/agents.rs` 把这些映射给客户端。
- TUI：`tui/src/multi_agents.rs`（历史行渲染、`/subagents` 选择器、快捷切换）、`tui/src/app/sidebar_subagents.rs`、`agent_status_feed.rs`。每个子智能体是一个可切换查看的线程。
- 给模型的提示词：`prompts/src/multi_agent_instructions.rs`、`prompts/src/model_messages/multi_agent.rs`。

## 9. 关键文件速查

| 关注点 | 路径 |
|---|---|
| 控制面接口 | `core/src/agent/api.rs` |
| 本地控制器 | `core/src/agent/control.rs`、`core/src/agent/control/` |
| 派生主流程 | `core/src/agent/control/spawn.rs`（`spawn_agent_internal`） |
| 结果回传 | `core/src/agent/control/completion.rs`；V1 watcher 在 `control.rs` |
| 邮箱 / 消息 | `core/src/agent/control/mailbox.rs`、`core/src/agent_communication.rs` |
| 子配置与权限 | `core/src/agent/child_config.rs` |
| 角色 | `core/src/agent/role.rs`、`agent-roles/`、`core/assets/agent/builtins/` |
| 注册表 / 深度 / 上限 | `core/src/agent/registry.rs`、`core/src/config/mod.rs` |
| 历史 fork | `core/src/agent/history.rs` |
| V1 工具 | `core/src/tools/handlers/multi_agents/` |
| V2 工具 | `core/src/tools/handlers/multi_agents_v2/`、`core/src/thread_spawn.rs` |
| 工具 schema | `core/src/tools/handlers/multi_agents_spec.rs` |
| 共享类型 | `core/src/agent/types.rs`、`protocol/src/protocol.rs`（`SubAgentSource`、`MultiAgentVersion`） |
| 宿主托管实现 | `core/src/agent/host/` |
| 一次性委托（review） | `core/src/codex_delegate.rs`、`core/src/tasks/review.rs` |
| 智能体路径 | `protocol/src/agent_path.rs`（`AgentPath::join` / `resolve`） |
| 子智能体列表注入上下文 | `core/src/session/world_state.rs`（`child_agent_paths`） |
| 父子关系持久化 | `agent-graph-store/`、`state/src/runtime/threads.rs`（`thread_spawn_edges` 表） |
| 恢复 | `core/src/agent/control/spawn.rs`（`resume_agent_tree_from_rollout`、`restore_v2_agent_metadata`）、`core/src/agent/control/resume.rs` |
| 关闭级联 | `core/src/agent/control/legacy.rs`（`close_agent`、`shutdown_descendants`） |
| 树关闭 / 挂起 | `core/src/agent/control/runtime.rs`（`request_shutdown` / `request_suspension`）、`core/src/thread_manager/shutdown.rs`（`suspend_agent_tree`） |

## 10. 设计要点小结

1. **子智能体 = 完整线程**：复用线程/会话的所有能力（历史、rollout、工具、审批），只多一个 `SessionSource::SubAgent` 身份。
2. **控制面与执行面分离**：`AgentControl` trait 让同一套工具既能在本地跑，也能交给宿主托管。
3. **权限只降不升**：运行时审批、沙箱、cwd 在最后一步从父回合强制回填；角色只能收窄；环境权限取交集。
4. **异步、基于邮箱的通信**：结果默认不打断父亲，而是排进邮箱；`wait_agent` 显式等待。
5. **RAII 式资源管理**：`reservation`、`PendingSpawn`、`AgentExecutionGuard` 都靠析构自动回滚/释放，保证派生中途失败不泄漏槽位。
6. **V2 面向规模**：路径寻址、常驻上限与卸载/重载，让一棵树可以有更多"工人"而不一直占内存。

## 11. 深入专题（问答整理）

> 以下来自阅读源码时的追问。标注"推断"的部分是根据代码结构推出来的，没有实际运行验证。

### 11.1 父子智能体是父子文件夹吗？会不会互相覆盖文件？

**不是文件夹。** `/root/research` 这样的路径只是逻辑名字（`AgentPath`），用来在智能体树里寻址，磁盘上不会因此建目录。

**父子共享同一个工作目录。** 子智能体的 `cwd` 直接继承父回合（`apply_spawn_agent_runtime_overrides`），所有智能体在同一个容器、同一个文件系统、同一个 cwd 里读写，改动立刻互相可见。

**防止互相覆盖靠提示词，不靠代码隔离或加锁：**

- V2 提示词明确告诉模型："All agents share the same directory… edits made by one agent are immediately visible to all other agents"（`prompts/src/multi_agent_instructions.rs`）。
- 派生工具说明要求父智能体拆任务时 "each delegated task has a disjoint write set"（每个子任务改的文件不重叠），子智能体完成后要列出改过的文件（`core/src/tools/handlers/multi_agents_spec.rs` 约 798 行）。
- 内置 `explorer` 角色定位为只读分析。

如果两个智能体真去改同一个文件，后写的覆盖先写的，系统不会拦截。这是一个取舍：用"共享目录、改动立刻可见"换简单，代价是要靠任务拆分避免冲突。

### 11.2 为什么 V2 用路径寻址？

**怎么拼出来的：** 子路径 = 父路径 + 模型派生时自己起的 `task_name`（`AgentPath::join`）。名字只能用小写字母、数字和下划线，`root`、`.`、`..` 是保留字，不能含 `/`。`resolve` 支持绝对路径（以 `/` 开头）和相对路径（相对于调用者自己的路径，例如父亲写 `worker` 就是指自己名下的 `worker`）。注册表维护"路径 → 线程 ID"映射（`agent_id_for_path`），底层运行时仍然按线程 ID 工作。

**一个常见误解：** 模型不需要"记住"名字。V2 每一轮都会由 Core 把当前线程的直接子智能体列表注入模型的环境上下文（`core/src/session/world_state.rs` 约 200 行，`child_agent_paths` → `format_agent_paths`），上下文压缩后下一轮也会重新给出。V1 也会注入一份列表，只是格式不同。

既然两种方式都靠上下文里的列表，路径比 UUID 好在：

1. **有语义**：名字是模型自己起的（如 `research`、`fix_tests`），和任务一一对应；UUID 只说明"有这么个智能体"，它是干什么的还得另外记。
2. **好抄写**：调用工具时要把目标原样写进参数，抄一个短单词比抄 36 位十六进制串可靠得多，抄错一位 UUID 就找不到了。
3. **层级自带**：去掉最后一段就是父路径，V2 结果回传就是这样找父亲的（`completion.rs` 中的 `rsplit_once('/')`）。
4. **天然作用域**：相对名字只在自己子树里解析，不同父亲各有一个 `worker` 也不冲突。
5. **身份稳定**：V2 子智能体会被卸载/重载，路径不随运行时是否在内存而变化。

**关于"批量查询"要说清楚：** 用 UUID 加父子关系表一样能查出整棵子树，路径并没有带来系统做不到的新能力。区别在于：

- 对模型：`list_agents(path_prefix="research")` 一次调用、一个有语义的字符串就够了，不需要先查 ID 再查子孙。
- 对实现：`list_agents`（`core/src/agent/control.rs` 约 420 行）不查数据库，而是遍历内存注册表、按路径排序、用字符串前缀过滤（`agent_matches_prefix`），省掉了沿父子关系逐层递归查找。

一句话：**线程 ID 给机器用，路径给模型和人用。**

### 11.3 子智能体持久化了哪些数据？

每个子智能体都是一个完整线程，持久化内容和普通会话一样，再多几项身份字段：

| 存储 | 内容 | 位置 |
|---|---|---|
| 会话记录文件（rollout，JSONL） | 完整对话历史和工具调用；开头的 `SessionMeta` 记录 `parent_thread_id`、`source`（`SubAgent(ThreadSpawn{…})`）、`agent_path`、`agent_nickname`、`agent_role`、`cwd`、模型提供方、base instructions、动态工具，fork 时还有 `forked_from_id` | `protocol/src/protocol.rs` 的 `SessionMeta` |
| SQLite `state_5.sqlite` 的 `threads` 表 | 每线程一行：`agent_path`、`agent_nickname`、`agent_role`、`model`、`reasoning_effort`、`cwd`、`sandbox_policy`、`approval_mode`、`tokens_used`、rollout 路径等 | `state/src/runtime/threads.rs` |
| 同库的 `thread_spawn_edges` 表 | `parent_thread_id`、`child_thread_id`（主键）、`status`（Open / Closed） | 写入入口 `agent-graph-store`（"Storage-neutral parent/child topology"） |
| **不持久化** | 注册表、邮箱、执行槽、预算计数 | 只在内存里，恢复时重建 |

数据库默认放在 Codex 主目录（`~/.codex`）下（推断，可通过 `sqlite_home` 配置或环境变量修改）。临时会话（ephemeral）不写 `thread_spawn_edges`。

三样东西各管一件事：**关系表回答"树长什么样"，rollout 回答"每个节点聊到哪了"，`threads` 表回答"每个节点是谁"。**

### 11.4 崩溃重启后子智能体怎么恢复？

**派生时先落盘，保证磁盘状态一致**（`spawn_agent_internal`）：

- 创建子线程**之前**先把"父→子"边以 Open 状态写进 `thread_spawn_edges`，写失败就不创建线程。
- fork 出来的子线程要等 rollout 真正写到磁盘（`ensure_rollout_materialized`）才算派生成功。
- 派生中途失败时，`PendingSpawn` 析构把边改成 Closed，并保证 "A pending Open write must finish before cleanup writes Closed"（`spawn_guard.rs`）。所以库里不会出现"Open 但没有对应线程"的边。

**V1：重启时把整棵树全部拉起**（`resume_agent_tree_from_rollout`）：

1. 先从 rollout 恢复父线程本身。
2. 广度优先遍历：查父线程所有 Open 的子线程，用各自的 rollout 恢复成活线程，再继续往下查；`visited` 集合防重复。
3. 每个子线程从 `threads` 表读回路径、昵称、角色，重新在注册表占位，重新继承父线程环境和 exec policy，重启 completion watcher，补写一次边。
4. `ensure_resume_history_in_session` 校验子线程属于当前会话，否则当作不存在。
5. 某个子线程恢复失败只打 warn，跳过这一支，不影响其他分支。

**V2：只恢复身份，线程按需加载**（`thread_manager.rs` 约 3001 行 → `restore_v2_agent_metadata`）：

- 根线程恢复时查出所有 Open 的子孙，`restore_agent_identities` 按树的顺序读元数据（最多 8 个并发读），**只在注册表里登记身份，不启动线程**。
- 之后有人给某个子智能体发消息时，`ensure_v2_agent_loaded` 才从 rollout 加载它，和平时空闲卸载后再加载是同一条路径。也就是说，V2 崩溃恢复后整棵树都处于"已卸载"状态。
- 好处：树很大时重启快，也不会一下占满并发上限。

**关闭过的子智能体不会被恢复：** `close_agent` 把边改成 Closed，两种恢复方式都只看 Open。

```mermaid
flowchart TB
    Crash["进程重启，恢复根会话"] --> Ver{"multi-agent 版本"}
    Ver -->|V1| BFS["resume_agent_tree_from_rollout<br/>BFS 遍历 Open 边"]
    BFS --> Each["每个子线程：<br/>读 threads 表恢复身份<br/>读 rollout 恢复历史<br/>重建注册表、watcher"]
    Each --> Live["整棵树都是活线程"]
    Ver -->|V2/V3| Meta["restore_v2_agent_metadata<br/>只登记路径/昵称/角色/ID"]
    Meta --> Cold["整棵树处于已卸载状态"]
    Cold -->|"有人 send_message / followup_task"| Load["ensure_v2_agent_loaded<br/>从 rollout 按需加载"]
    DB[("state_5.sqlite<br/>threads + thread_spawn_edges")] -.-> BFS & Meta
    RO[("rollout JSONL")] -.-> Each & Load
```

**局限（推断）：**

- **回合跑到一半崩溃**：子线程只能恢复到最后写盘的位置，停在空闲状态，不会自动把那个回合跑完。`session/daemon_recovery.rs` 处理"被中断的回合"，但看注释是针对守护进程的计划内重启，还有 TODO 未完成。
- **结果可能丢**：邮箱在内存里。子智能体已完成、结果还没写进父线程历史时进程**突然崩溃**，这条结果可能丢失，父智能体恢复后可能要用 `list_agents` / `wait_agent` 重新确认。计划内挂起（见 11.7）不会丢。

### 11.5 父子智能体的生命周期是什么关系？

概括：**创建时从属于父亲，运行时各自独立，关闭时向下级联。**

**创建——从属：**

- 子智能体只能由父亲的某个回合派生，配置、权限、cwd 是派生那一刻的快照。
- 之后父亲再改配置不会同步给子智能体，唯一例外是 service tier（`propagate_config_update` 同步到整棵树）。

**运行——独立：**

- `spawn_agent` 一返回父亲就继续干活，子智能体在后台跑；父亲回合结束，子智能体**不会**跟着结束。
- 子智能体结束只是往父亲邮箱投一条结果，不打断父亲。
- `interrupt_agent` 只中断目标那一个，`interrupt.rs` 里没有连带中断子孙的逻辑。
- V2 空闲子智能体可以单独卸载，父亲不受影响；但重新加载要经过它**仍然活着的直接父亲**（`ensure_child_loaded`），从挂起恢复时会先恢复祖先链。

**关闭——向下级联：**

- `close_agent(X)` 关掉 X，再关掉内存树里 X 所有活着的子孙（`legacy.rs` 的 `shutdown_descendants`），并把 X 的边标为 Closed。
- 反过来不成立：子智能体结束或被关闭，父亲不受影响。
- **整棵树关闭**（根会话退出）：`request_shutdown` 触发取消信号，树里所有正在跑的回合以 `TurnAborted` 中止（`session/mod.rs` 约 752 行），邮箱关闭。这时子智能体的 Shutdown 不会当作"结果"报给父亲（"Tree shutdown is a lifecycle handoff, not a child result"）。

```mermaid
flowchart LR
    PT["父回合"] -->|spawn_agent| C["子智能体<br/>后台运行"]
    PT -->|继续/结束| PT2["父亲后续回合"]
    C -->|结果投递| MB[("父邮箱")]
    MB -.->|下一回合读入| PT2
    Close["close_agent(父)"] ==>|级联| C
    Close ==>|级联| GC["孙智能体"]
    C -.->|spawn_agent| GC
    Root["根会话退出<br/>request_shutdown"] ==>|全树回合 TurnAborted<br/>邮箱关闭| C & GC & PT2
    Int["interrupt_agent(父)"] -->|只影响父亲| PT2
```

### 11.6 邮箱是什么？

邮箱就是**每个智能体线程在内存里的消息队列**，存"别人发给它、它还没读到"的消息（`core/src/agent/control/mailbox.rs`）。

- **结构**：整棵树共用一个 `Mailboxes`（线程 ID → `Mailbox`）。每个 `Mailbox` 有 `pending`（待读消息）和 `state`（`watch` 通道里的一个布尔值，表示"有没有未读"）。
- **谁放进去**：子智能体完成后的结果；V2 里别人用 `send_message`（`QueueOnly`，不唤醒）发来的消息。消息格式是 `InterAgentCommunication`，带发送方路径、接收方路径和内容。
- **谁取出来**：接收方下一次开始回合时把消息写进自己的历史，模型才"看到"。"Only history commitment consumes mail"——只有写进历史才算读过。
- **`wait_agent` 等的是什么**：V2 的 `wait_agent` 就是盯着"有没有未读"这个信号，一有新邮件就醒，否则超时返回。
- **为什么需要**：没有邮箱就只能把消息硬塞进对方正在跑的回合（打断思路），对方被卸载时消息也没地方放。有了邮箱，发送方投完就走，接收方方便时再读；线程卸载时邮件保留，加载回来后照常交付。
- **比方**：`send_message` 是往信箱塞一封信，`followup_task` 是直接敲门把人叫起来干活。

### 11.7 挂起是什么？什么时候用？

挂起是**把整棵智能体树"冻结并存档"再停掉**，以后能在新进程里按原样接着来。和"关闭"的区别：关闭就是结束，挂起是为了以后恢复。

`ThreadManager::suspend_agent_tree`（`core/src/thread_manager/shutdown.rs` 约 157 行）的步骤：

1. **检查能否挂起**：根线程要有可持久化的记录写入器，当前回合要是普通任务；例如正在做上下文压缩这类特殊任务时返回 `None`，调用方改走普通关闭。
2. **记下未完成的工作**：根线程和 V2 具名子智能体当时正在跑的回合 ID，存进 `SuspendedAgentTree`（`root_turn_id`、`child_turns`、`wake_root_after`）。
3. **结果先落盘**：已完成的子智能体把还没交付的结果写进父亲**持久化的历史**（`save_results_after_eviction`），空闲成员正常关闭，然后关掉所有记录写入器，保证磁盘状态完整。
4. **恢复**：调用方在新的根线程下用 `load_suspended_agent` 按原身份加载子智能体及其祖先链，**不自动开始模型回合**；是否接着跑由调用方根据第 2 步的信息决定。`wake_root_after` 用于：挂起期间有结果落进根线程历史时，唤醒根线程处理。

```mermaid
sequenceDiagram
    participant Host as 宿主程序
    participant TM as ThreadManager
    participant RT as LocalAgentRuntime
    participant Disk as 磁盘（rollout / SQLite）
    Host->>TM: suspend_agent_tree(root)
    TM->>TM: 检查根线程可持久化、当前是普通任务
    TM->>RT: request_suspension(root)
    RT->>RT: 记录进行中的回合 → SuspendedAgentTree
    RT->>Disk: 已完成子智能体的结果写入父亲历史
    RT->>RT: 取消全树回合、关闭写入器和邮箱
    TM-->>Host: SuspendedAgentTree
    Note over Host: 升级 / 迁移 / 回收内存
    Host->>TM: （新进程）恢复根线程
    Host->>TM: load_suspended_agent(root, child)
    TM->>Disk: 按原身份加载子智能体及祖先链
    TM-->>Host: 子线程就绪，不自动开始回合
```

**什么时候用到：** 整个仓库里 `suspend_agent_tree` 只作为 `ThreadManager` 的公开接口暴露，**除测试外没有调用方**，所以它是留给嵌入 Codex 的外部宿主程序用的。按设计**推断**典型场景是：

- 服务端升级或重启：托管 Codex 的进程换新版本，不想丢掉用户的会话和后台子智能体。
- 把会话迁移到另一台机器或另一个进程。
- 资源回收：长时间不活跃的会话先存档、释放内存，用户回来再恢复。

本地 CLI / TUI 正常退出走的是普通关闭，用不到挂起。

一句话：**邮箱解决"消息先放着，对方有空再读"，挂起解决"进程要停，但工作不能丢"。**
