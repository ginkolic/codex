# Codex Sub-agent 系统：原理与架构

> 这篇笔记讲原理和架构，正文不放源码细节，术语直接用英文原词。想对照源码时，看文末的"附录：源码索引"。
> 标注"推断"的结论是根据代码结构推出来的，没有实际运行验证。

## 术语速查

| 术语 | 含义 |
|---|---|
| sub-agent | 由另一个 agent spawn 出来、独立运行的 agent。Codex 里这套机制也叫 multi-agent / collab |
| thread | 一次完整的对话，有自己的历史和配置。每个 agent 就是一个 thread |
| turn | agent 处理一次输入、直到给出回应的过程 |
| spawn | 父 agent 创建 sub-agent |
| session source | thread 的来源信息。sub-agent 的 session source 记录了它由哪个父 thread spawn、在第几层、叫什么名字 |
| agent tree | 一个用户 session 里所有 agent 组成的树，root 是用户直接对话的 thread |
| AgentControl | 管理整棵 agent tree 的控制面，负责 spawn、投递消息、interrupt、路由结果等 |
| registry | AgentControl 里登记每个 agent 身份的表 |
| agent path | V2 用来称呼 agent 的名字，如 `/root/research` |
| task name | spawn 时模型给 sub-agent 起的名字，是 agent path 的最后一段 |
| role | 一份配置覆盖，用来定制 sub-agent，如 explorer、awaiter |
| mailbox | 每个 agent 存放未读消息的队列 |
| inter-agent communication | agent 之间传递的消息 |
| completion watcher | V1 里盯着 sub-agent 直到结束、再通知父 agent 的后台任务 |
| fork | spawn 时让 sub-agent 复制父 agent 的对话历史 |
| evict / residency | V2 把空闲 sub-agent 移出内存，需要时再 load 回来；residency 管理同时留在内存里的 sub-agent |
| rollout | 每个 thread 的对话存档（JSONL 文件） |
| approval policy | 执行命令前是否、何时需要用户确认 |
| sandbox / permission profile | agent 能读写哪些文件、能否联网等限制 |
| Guardian | 代替用户自动判断 approval 请求的审查模型 |
| budget | 整棵 agent tree 共享的 token 用量上限 |
| service tier | 请求模型时选择的服务档位 |
| host | 把 Codex 嵌入自身、并托管其运行的外部程序 |
| suspend | 冻结并存档整棵 agent tree 后停止，以后可恢复 |

## 1. 核心思想

Codex 的 sub-agent 可以用一句话概括：

> **父 agent 在对话中决定"把一部分活儿交出去"，系统就为它另开一个完整的 Codex thread 去干；干完以后，把结果作为一条 inter-agent communication 送回父 agent 的 mailbox。**

这里有三个关键点：

1. **sub-agent 是一个完整的 thread**，不是一次函数调用。它有自己的对话历史、自己的模型和工具，也会被单独存成 rollout。它和普通 thread 唯一的区别，是 session source 里记着：谁 spawn 了我、我在第几层、我叫什么名字。
2. **所有 thread 组成一棵 agent tree。** 用户直接对话的是 root，root 可以 spawn sub-agent，sub-agent 在允许的情况下还能继续 spawn。整棵树共享一套公共设施：registry、mailbox、并发 slot 和 budget。
3. **父子之间异步协作。** 父 agent spawn 完可以继续干自己的事，sub-agent 在后台跑；结果先放进父 agent 的 mailbox，不会硬生生打断父 agent。

```mermaid
flowchart TB
    subgraph Tree["一个用户 session = 一棵 agent tree"]
        Root["root agent<br/>用户直接对话"]
        A["sub-agent: research"]
        B["sub-agent: tests"]
        C["孙级 sub-agent<br/>默认不允许，需调大 max depth"]
        Root -->|spawn| A
        Root -->|spawn| B
        A -.->|spawn| C
    end
    Shared[("整棵树共享：<br/>registry / mailbox<br/>并发 slot / budget")]
    Tree --- Shared
```

## 2. 为什么要这样设计

一个 agent 一次只能专注一件事，context window 也有限。把任务拆给 sub-agent 有几个好处：

- **并行**：调研、跑测试、改代码可以同时进行。
- **context 隔离**：sub-agent 从干净的 context 开始，只看到交给它的任务，不会被父 agent 冗长的历史干扰；父 agent 也只收到结论，不用装下子任务的全部过程。
- **专业分工**：可以给 sub-agent 指定 role，用不同的指令、模型和 reasoning effort。

而把 sub-agent 做成完整 thread，是为了**复用**：thread 已有的能力，比如 tool call、approval、rollout 存档、resume，sub-agent 全部直接继承，不用另写一套。

## 3. 两代设计：V1 与 V2

Codex 目前并存两代 multi-agent 机制，代码里叫 **V1** 和 **V2**（V2 还有一个变体 V3）：

| | V1 | V2 / V3 |
|---|---|---|
| 状态 | 默认开启，已标记为 deprecated | 默认关闭，需手动开启 |
| 怎么称呼 sub-agent | 用系统分配的 thread ID（随机 UUID） | 用有语义的 agent path，如 `/root/research/deep` |
| 怎么拿到结果 | 每个 sub-agent 配一个 completion watcher，盯到它结束就通知父 agent | sub-agent 每个 turn 结束时，由 AgentControl 把结果投进父 agent 的 mailbox |
| 模型可调用的工具 | `spawn_agent`、`send_input`、`resume_agent`、`wait_agent`、`close_agent` | `spawn_agent`、`send_message`、`followup_task`、`wait_agent`、`list_agents`、`interrupt_agent`、`stop_agent` |
| 规模 | 有总数上限，sub-agent 一直驻留内存 | 空闲的 sub-agent 可以被 evict 出内存，需要时再 load 回来 |

V2 的方向很明确：**agent path 对模型更友好，按需 load 更适合规模化。**

## 4. 架构分层

```mermaid
flowchart TB
    LLM["模型<br/>决定 spawn、发消息、wait"]
    L1["① Tool 层<br/>把 tool call 翻译成系统操作<br/>检查 depth，向 UI 汇报进度"]
    L2["② Config 准备层<br/>以父 agent 当前 config 为底<br/>叠加 role 和模型选择<br/>最后强制套回父 agent 的权限"]
    L3["③ AgentControl<br/>管理整棵树：registry、mailbox<br/>并发 slot、budget、结果路由"]
    L4["④ Thread 运行层<br/>真正创建并运行子 thread<br/>继承 auth、MCP 连接、exec policy"]
    UI["UI<br/>TUI / app-server"]

    LLM --> L1 --> L2 --> L3 --> L4
    L1 -.->|进度事件| UI
```

各层的职责：

- **Tool 层**：模型看到的是一组 tool，如 `spawn_agent`、`send_message`、`wait_agent`。这一层负责解析参数、做基本检查（比如 depth 是否超限），并把"正在 spawn""spawn 完成"之类的进度事件发给 UI。
- **Config 准备层**：决定 sub-agent 用什么 config。核心原则是"以父 agent 为底、只能收窄"，详见第 7 节。
- **AgentControl**：整棵树的控制面，负责 spawn、投递消息、interrupt、列出成员、并发控制、用量记账，以及把 sub-agent 的结果路由回父 agent。它是一个抽象接口，有两种实现：一种在本地进程里运行；另一种交给 host 托管，由 host 负责容量、计费和结果投递。
- **Thread 运行层**：真正"再开一个 Codex thread"的地方。

### Registry 与上限

AgentControl 里有一个 **registry**，记录每个 sub-agent 的 thread ID、agent path、nickname 和 role，负责两件事：

- **防重名**：分配 nickname 和 agent path 时保证不冲突。
- **限数量**：默认最多 6 个 sub-agent，**max depth 默认只有 1**，也就是 sub-agent 默认不能再 spawn。超限时，系统会直接告诉模型"已达 depth 上限，请自己完成"。

### Role

Role（spawn 时通过 `agent_type` 参数指定）本质上是一份**配置覆盖**，能改的内容是一个固定清单：developer instructions、模型、reasoning effort、verbosity、personality、features、skills 等。设计原则是：

> **role 可以定制 sub-agent，也可以削减它的能力，但永远不能超出父 agent 的权限。**

系统内置了两个 role：**explorer** 负责只读分析；**awaiter** 只负责盯着某个命令或任务直到完成，reasoning effort 设得很低以节省开销。

## 5. Sub-agent 的生命周期

### 5.1 Spawn 过程

```mermaid
sequenceDiagram
    autonumber
    participant M as 父 agent（模型）
    participant T as Tool 层
    participant P as Config 准备层
    participant H as AgentControl
    participant S as Thread 运行层
    participant C as sub-agent
    participant UI as UI

    M->>T: spawn_agent（任务、role、模型、是否 fork）
    T->>T: 检查 depth 上限
    T->>P: 准备子 config
    P-->>T: 子 config（权限已对齐父 agent）
    T->>UI: spawn 进行中
    T->>H: 请求 spawn
    H->>H: 占用并发 slot，在 registry 预订名字
    H->>H: 决定继承什么：environment、plugin、exec policy<br/>如果 fork，复制并清洗父 agent 的历史
    H->>H: 先把"父→子"关系写入数据库
    H->>S: 创建子 thread
    S-->>H: 子 thread 就绪
    H->>C: 送入初始任务
    activate C
    H->>H: commit registry 登记
    H-->>T: spawn 成功
    T->>UI: spawn 完成
    T-->>M: 返回 sub-agent 的名字
    Note over C: sub-agent 在后台独立运行
    deactivate C
```

几个值得注意的设计：

- **先 reserve，后 commit。** slot 和名字先预订，等子 thread 真正创建成功、初始任务也送进去以后才 commit。中途任何一步失败，预订会自动撤销（RAII 风格），不会泄漏 slot。
- **先记关系，再建 thread。** "谁是谁的父 agent"先写进数据库，然后才创建子 thread，这样崩溃后也能知道树的结构（见第 10 节）。
- **两种起步方式**：默认从**空白 context** 开始，sub-agent 只看到交给它的任务；也可以选择 **fork**，先把父 agent 的历史复制一份并清洗，去掉不该给 sub-agent 看的内容。

### 5.2 状态流转

```mermaid
stateDiagram-v2
    [*] --> Reserved: 申请 slot 和名字
    Reserved --> [*]: 中途失败，自动撤销
    Reserved --> Running: commit，送入任务
    Running --> Idle: turn 结束，结果进父 mailbox
    Idle --> Running: 收到 followup
    Idle --> Evicted: V2：长时间空闲，腾出内存
    Evicted --> Idle: 有人找它时 load 回来
    Running --> Interrupted: 被 interrupt
    Interrupted --> Idle
    Running --> Errored
    Idle --> Shutdown: 被 close 或 stop
    Errored --> [*]
    Shutdown --> [*]
```

> 这张图是按系统行为画的示意图，并不和代码里的状态一一对应。

## 6. 父子通信：Mailbox 模型

### 6.1 Mailbox 是什么

每个 agent 都有一个 **mailbox**，就是一个内存里的消息队列，存放"别人发给它、它还没读到"的 inter-agent communication。每条消息带有发送方 agent path、接收方 agent path 和内容。

- **谁往里放**：sub-agent 完成后的结果；V2 里，别的 agent 用 `send_message` 发来的不唤醒消息。
- **怎么读**：接收方下一个 turn 开始时，把 mailbox 里的消息写进自己的对话历史，模型这才"看到"。**只有写进历史才算读过。**
- **`wait_agent` 在等什么**：V2 的 `wait_agent` 其实就是盯着自己的 mailbox，有新消息就醒来，否则到 timeout 就返回。
- **evict 不丢消息**：sub-agent 被 evict 时，mailbox 里的消息会保留，load 回来以后照常交付。

### 6.2 为什么要用 mailbox

如果没有 mailbox，消息只能硬塞进对方正在进行的 turn，会打断对方的思路；对方被 evict 了，消息也无处可放。有了 mailbox：

- 发送方投递完就可以走，**双方解耦**；
- 接收方方便时再读，**不被打断**；
- 对方暂时不在内存里，消息也能**先存着**。

打个比方：**`send_message` 是往对方 mailbox 里塞一封信；`followup_task` 是直接敲门把人叫起来干活。**

### 6.3 消息怎么流动

```mermaid
flowchart LR
    subgraph Parent["父 agent"]
        PM["模型"]
        PBox[("父 mailbox")]
    end
    subgraph Child["sub-agent"]
        CM["模型"]
        CBox[("子 mailbox")]
    end
    PM -->|"send_message<br/>只投 mailbox，不唤醒"| CBox
    PM -->|"followup_task<br/>唤醒并开始新 turn"| CM
    CBox -->|下一个 turn 读入| CM
    CM -->|turn 结束，汇报结果| PBox
    PBox -->|"wait_agent 被唤醒<br/>或下一个 turn 读入"| PM
```

结果回传的细节：

- **V1**：每个 sub-agent 配一个 completion watcher，盯着它的状态，一到终态（completed、errored、shutdown）就把结果投给父 agent。
- **V2**：sub-agent 每个 turn 结束时，AgentControl 根据它的 agent path 找到父 agent（去掉最后一段就是父 agent），把结果投进父 mailbox，同时通知 UI "sub-agent 已完成"。V3 的成功结果需要 sub-agent 自己显式发消息汇报。
- 结果投递**默认不唤醒**父 agent，只是放进 mailbox。
- sub-agent 如果因为 approval 被 Guardian 拒绝太多次而中止，父 agent 会收到一条专门的说明。

## 7. Context 与权限：只降不升

### 7.1 Sub-agent 的 config 怎么来

```mermaid
flowchart TB
    P["父 agent 当前 turn 的 config"] --> S1["① 复制一份作为底<br/>沿用父 agent 的模型、reasoning 设置、instructions"]
    S1 --> S2["② 按要求换模型或 reasoning effort"]
    S2 --> S3["③ service tier 默认跟父 agent 一致"]
    S3 --> S4["④ 叠加 role<br/>只能定制或收窄"]
    S4 --> S5["⑤ 强制套回父 agent 的运行时设置：<br/>approval policy、sandbox、cwd"]
    S5 --> E["⑥ environment 权限<br/>取父子交集"]
    E --> T["⑦ 创建 thread<br/>继承 auth、MCP 连接、exec policy"]
    style S5 fill:#ffe9a8,stroke:#c90
```

关键在第 ⑤ 步：**父 agent 的 approval policy、sandbox（permission profile）和 cwd，是在 role 之后才强制套回去的。** 所以无论 role 怎么写，都放宽不了这几项。第 ⑥ 步对 environment 也一样：sub-agent 申请的权限和父 agent 的权限取交集，只能缩小，不能扩大。

### 7.2 继承什么、不继承什么

| 类别 | sub-agent 得到的 |
|---|---|
| 权限 | approval policy、sandbox、cwd 与父 agent 完全一致，environment 权限取交集 |
| 模型 | 默认跟父 agent 一样，可以按要求或按 role 更换 |
| instructions | 默认沿用父 agent 的 developer instructions，V2 可以为 sub-agent 单独配置 |
| 对话历史 | 默认不继承，从空白开始；fork 时复制并清洗后继承 |
| auth 与连接 | auth、MCP 连接、exec policy 直接复用父 agent 的 |
| spawn 之后的变化 | 父 agent 再改 config **不会**同步过来，service tier 例外 |

### 7.3 整棵树共享的东西

- **budget**：所有成员的 token 消耗记在同一本账上，超了大家一起停。
- **service tier**：root 用户选的 service tier 在整棵树里同步。
- **Guardian 的依据**：sub-agent 请求 approval 时，Guardian 可以参考 root thread 里用户的原始意图来判断。这些依据只用于审查，不会放进 sub-agent 的对话里。

## 8. 共享 cwd：靠约定而不是隔离

一个容易误解的地方：**agent path 不是文件夹。** `/root/research` 只是一个逻辑名字，磁盘上不会为它建目录。

实际上，**所有 agent 在同一个 cwd 里读写**，一个 agent 改了文件，其他 agent 马上就能看到。系统**没有**在底层做隔离或加锁，防止互相覆盖靠的是给模型的约定：

- system prompt 明确告诉模型：所有 agent 共享同一个目录，改动对彼此立刻可见。
- 要求父 agent 拆任务时，**让每个子任务的 write set 不重叠**；sub-agent 完成后要列出自己改了哪些文件。
- 内置的 explorer role 只做只读分析。

如果两个 agent 真去改同一个文件，后写的覆盖先写的，系统不会拦截。这是一个有意的取舍：**用"共享目录、改动立刻可见"换来简单直接，代价是要靠任务拆分来避免冲突。**

## 9. 寻址：为什么 V2 用 agent path

### 9.1 Agent path 是怎么来的

agent path = 父 agent 的 agent path + spawn 时模型自己起的 task name。比如 root 是 `/root`，spawn 一个 task name 为 `research` 的 sub-agent，它的 agent path 就是 `/root/research`。

- task name 只能用小写字母、数字和下划线，有几个保留字不能用。
- 可以写绝对路径，也可以写相对路径。相对路径按发送方自己的位置来解析，父 agent 直接写 `worker`，就是指自己名下的 `worker`。
- registry 维护一张"agent path → thread ID"的映射，底层运行仍然用 thread ID。

### 9.2 模型需要"记住"名字吗？

不需要。每个 turn 开始时，系统都会**主动把当前 agent 的直接 sub-agent 列表放进它的 context**，context 被 compact 了，下一个 turn 也会重新给出来。所以无论用 thread ID 还是 agent path，模型都是从这份列表里"看到"sub-agent 的。

### 9.3 那 agent path 好在哪

| 优势 | 说明 |
|---|---|
| 有语义 | task name 是模型自己起的，和任务一一对应。看到 `research` 就知道它是干什么的，UUID 做不到 |
| 好抄写 | tool call 时要把目标原样写进参数。抄一个短单词比抄 36 位的 UUID 可靠得多，抄错一位就找不到了 |
| 层级自带 | 去掉最后一段就是父 agent，结果回传就是这么找父 agent 的 |
| 天然作用域 | 相对路径只在自己的子树里解析，不同的父 agent 各有一个 `worker` 也互不冲突 |
| 身份稳定 | V2 的 sub-agent 会被 evict 和 load，agent path 不随它是否在内存里而变化 |

关于"批量查询"要说清楚：用 thread ID 加数据库里的父子关系，**一样能查出整棵子树**，agent path 并没有带来系统做不到的新能力。区别在于：对模型来说，`list_agents` 传一个前缀就够了；对实现来说，直接在内存的 registry 里按前缀过滤，不用一层层递归查找。

一句话：**thread ID 给机器用，agent path 给模型和人用。**

## 10. 持久化与恢复

### 10.1 存了什么

每个 sub-agent 是一个完整 thread，存档方式和普通 thread 一样，只是多了几项身份信息：

| 存档 | 回答的问题 | 内容 |
|---|---|---|
| rollout 文件 | 这个节点聊到哪了 | 完整的对话和 tool call；开头的 session meta 记着父 thread、agent path、nickname、role、cwd、模型等 |
| SQLite：threads 表 | 这个节点是谁 | 每个 thread 一行：agent path、nickname、role、模型、权限设置、token 用量等 |
| SQLite：thread spawn edges 表 | 这棵树长什么样 | 每条记录是"父 → 子"，带一个状态：**Open** 或 **Closed** |
| **不存档** | — | registry、mailbox、并发 slot、budget 计数只在内存里，恢复时重建 |

SQLite 数据库默认放在 Codex 的 home 目录下（推断）。ephemeral thread 不写 spawn edge。

### 10.2 Spawn 时就为恢复做准备

- **先写 spawn edge，再建 thread。** spawn edge 写入失败，就不会创建子 thread。
- fork 出来的 sub-agent，要等它的 rollout 真正写到磁盘，才算 spawn 成功。
- spawn 中途失败时，spawn edge 会被标为 Closed，而且系统保证顺序：一定等 Open 写完才写 Closed。所以数据库里不会出现"edge 是 Open，thread 却不存在"的情况。

### 10.3 重启后怎么恢复

```mermaid
flowchart TB
    Crash["进程重启，resume root thread"] --> Ver{"V1 还是 V2"}
    Ver -->|V1| BFS["沿 spawn edge 逐层往下找<br/>所有 Open 的 sub-agent"]
    BFS --> Each["每个 sub-agent：<br/>从 threads 表恢复身份<br/>从 rollout 恢复对话<br/>重新登记 registry、配 completion watcher"]
    Each --> Live["整棵树全部恢复运行"]
    Ver -->|V2| Meta["只把所有子孙的身份<br/>登记回 registry"]
    Meta --> Cold["整棵树处于 evicted 状态"]
    Cold -->|有人给某个 sub-agent 发消息| Load["这时才从 rollout<br/>把它 load 回来"]
    DB[("SQLite<br/>threads + spawn edges")] -.-> BFS & Meta
    RO[("rollout")] -.-> Each & Load
```

- **V1：一次性全部拉起。** 从 root 出发 BFS，找出所有 Open 的 sub-agent，把它们一个个 resume 成运行中的 thread。恢复时会校验它确实属于当前 session，防止把别人的 thread 挂到自己树上。某一支恢复失败只记日志，不影响其他分支。
- **V2：只恢复身份，lazy load。** 重启时只把子孙的身份登记回 registry，不启动它们；等有人给某个 sub-agent 发消息时，才把它 load 回来。这和平时"空闲 evict、需要时 load"走的是同一条路。好处是树很大时重启也快，也不会一下子占满并发 slot。
- **Closed 的不会复活。** close 操作会把 spawn edge 标为 Closed，两种恢复方式都只看 Open。

### 10.4 局限（推断）

- **turn 跑到一半时崩溃**：sub-agent 只能恢复到最后写盘的位置，停在 idle 状态，不会自动把那个 turn 跑完。
- **结果可能丢失**：mailbox 在内存里。sub-agent 已经完成、结果还没写进父 agent 历史时进程**突然崩溃**，这条结果可能就没了，父 agent 恢复后可能要用 `list_agents` 或 `wait_agent` 重新确认状态。计划内的 suspend（第 12 节）不会丢。

## 11. 父子生命周期的关系

概括成一句话：**创建时从属于父 agent，运行时各自独立，关闭时向下级联。**

```mermaid
flowchart LR
    PT["父 agent 当前 turn"] -->|spawn| C["sub-agent<br/>后台运行"]
    PT -->|继续或结束| PT2["父 agent 后续 turn"]
    C -->|汇报结果| MB[("父 mailbox")]
    MB -.->|下一个 turn 读入| PT2
    C -.->|spawn| GC["孙级 sub-agent"]
    Close["close 父 agent"] ==>|级联关闭| C
    Close ==>|级联关闭| GC
    Int["interrupt 父 agent"] -->|只影响父 agent 自己| PT2
```

**创建时从属**

- sub-agent 只能由父 agent 的某个 turn spawn，config、权限、cwd 都是那一刻的快照。
- 之后父 agent 改 config，sub-agent 不会跟着变，service tier 例外。

**运行时独立**

- spawn 一完成，父 agent 就继续干自己的事；父 agent 的 turn 结束了，sub-agent **不会**跟着结束。
- sub-agent 结束只是往父 mailbox 里投一条消息，不打断父 agent，也不改变父 agent 的状态。
- interrupt 只影响被 interrupt 的那一个，不会连带它的子孙。
- V2 的 idle sub-agent 可以单独 evict，父 agent 不受影响。但重新 load 时，它的直接父 agent 必须还在运行。

**关闭时向下级联**

- close 一个 agent，会把它所有还在运行的子孙一起 shutdown，spawn edge 也标为 Closed。
- 反过来不成立：sub-agent 结束或被 close，父 agent 不受影响。
- **root session 退出时，整棵树一起停**：所有正在进行的 turn 被 abort，mailbox 关闭。这种整树 shutdown 属于正常收尾，不会当作 sub-agent 的结果报给父 agent。

## 12. Suspend：停下来，但不丢工作

### 12.1 Suspend 是什么

suspend 就是**把整棵 agent tree 冻结并存档再停掉**，以后能在新进程里按原样接着来。它和 shutdown 的区别在于：**shutdown 就是结束，suspend 是为了以后恢复。**

```mermaid
sequenceDiagram
    participant Host as host
    participant Codex as Codex
    participant Disk as 磁盘
    Host->>Codex: 请求 suspend 整棵树
    Codex->>Codex: 检查能否 suspend<br/>root 能存档、当前是普通任务
    Codex->>Codex: 记下哪些 turn 正在进行
    Codex->>Disk: 已完成 sub-agent 的结果<br/>写进父 agent 的存档历史
    Codex->>Codex: 停止整棵树，关闭 rollout 写入
    Codex-->>Host: 返回未完成的 turn 清单
    Note over Host: 升级 / 迁移 / 回收内存
    Host->>Codex: 新进程中 resume root thread
    Host->>Codex: 按需 load 某个 sub-agent
    Codex->>Disk: 按原身份 load 它和它的祖先
    Codex-->>Host: sub-agent 就绪，不会自动开跑
```

步骤：

1. **检查能否 suspend**：root thread 必须能写 rollout，当前也得是普通任务。比如正在 compact 时就不行，只能走普通 shutdown。
2. **记下未完成的工作**：哪些 turn 正在进行，包括 root 的和各 sub-agent 的。
3. **结果先落盘**：已经完成的 sub-agent，把还没交付的结果写进父 agent 存档的历史里，保证磁盘上的状态完整。
4. **恢复**：在新进程里按原身份把 sub-agent 和它的祖先 load 回来。**不会自动开始新 turn**，要不要接着跑，由 host 根据第 2 步的清单决定。如果 suspend 期间有结果写进了 root 的历史，host 可以据此唤醒 root 来处理。

### 12.2 什么时候用到

suspend 是一个**留给 host 调用的接口**。开源仓库里除了测试，没有地方调用它。按设计推断，典型场景有：

- **服务升级或重启**：托管 Codex 的服务要换新版本，但不想丢掉用户的 session 和后台 sub-agent。
- **session 迁移**：把 session 搬到另一台机器或另一个进程上。
- **资源回收**：长时间不活跃的 session 先存档、释放内存，用户回来时再恢复。

在本地 CLI 或 TUI 里正常退出，走的是普通 shutdown，用不到 suspend。

一句话：**mailbox 解决"消息先放着，对方有空再读"，suspend 解决"进程要停，但工作不能丢"。**

## 13. 和其他子 thread 的区别

Codex 里还有几处也会"再开一个 thread"，但它们**不属于** multi-agent 体系，不进 registry，也不用 mailbox：

- **review**：执行代码审查时，会起一个一次性的子 thread，跑完即结束，而且从不请求 approval。
- **compact**：对话太长时用于压缩历史。
- **memory consolidation**：后台整理长期记忆。

它们和 sub-agent 用的是同一套"开 thread"的底座，但用途单一，生命周期也很短。

## 14. 设计要点小结

1. **sub-agent = 完整 thread**：复用 thread 已有的全部能力，只在 session source 里多记一份身份。
2. **控制与执行分离**：AgentControl 是一个抽象接口，同一套 tool 既能在本地跑，也能交给 host 托管。
3. **权限只降不升**：approval policy、sandbox、cwd 在最后一步强制对齐父 agent；role 只能收窄；environment 权限取交集。
4. **异步 mailbox 通信**：结果默认不打断父 agent，而是放进 mailbox，需要时再显式 wait。
5. **失败自动回滚**：slot 和名字先 reserve 后 commit，spawn 中途失败不会留下残局。
6. **先落盘再行动**：spawn edge 先写数据库，崩溃后能把树重建出来。
7. **V2 面向规模**：agent path 对模型更友好，evict 和 lazy load 让一棵树能容纳更多成员，又不一直占着内存。
8. **协作靠约定**：共享 cwd，用 write set 不重叠来避免冲突，而不是在底层加锁。

---

## 附录：源码索引

> 以下路径相对于 `codex-rs/`，基于仓库快照 `3436831`。

| 正文概念 | 源码位置 |
|---|---|
| Tool 层（V1） | `core/src/tools/handlers/multi_agents/` |
| Tool 层（V2） | `core/src/tools/handlers/multi_agents_v2/`、`core/src/thread_spawn.rs` |
| tool 说明与给模型的约定 | `core/src/tools/handlers/multi_agents_spec.rs`、`prompts/src/multi_agent_instructions.rs` |
| Config 准备层 | `core/src/agent/child_config.rs` |
| role | `core/src/agent/role.rs`、`core/assets/agent/builtins/` |
| AgentControl（接口） | `core/src/agent/api.rs` |
| AgentControl（本地实现） | `core/src/agent/control.rs`、`core/src/agent/control/` |
| AgentControl（host 托管实现） | `core/src/agent/host/` |
| spawn 主流程 | `core/src/agent/control/spawn.rs` |
| registry、数量和 depth 上限 | `core/src/agent/registry.rs`、`core/src/config/mod.rs` |
| mailbox | `core/src/agent/control/mailbox.rs`、`core/src/agent_communication.rs` |
| 结果回传 | `core/src/agent/control/completion.rs`（V2），`core/src/agent/control.rs`（V1 completion watcher） |
| fork | `core/src/agent/history.rs` |
| agent path | `protocol/src/agent_path.rs` |
| sub-agent 列表放进 context | `core/src/session/world_state.rs` |
| spawn edge、threads 表 | `agent-graph-store/`、`state/src/runtime/threads.rs` |
| 恢复 | `core/src/agent/control/spawn.rs`、`core/src/agent/control/resume.rs` |
| close 级联 | `core/src/agent/control/legacy.rs` |
| 整树 shutdown 与 suspend | `core/src/agent/control/runtime.rs`、`core/src/thread_manager/shutdown.rs` |
| Thread 运行层 | `core/src/thread_manager.rs` |
| review 等一次性子 thread | `core/src/codex_delegate.rs`、`core/src/tasks/review.rs` |
| UI 展示 | `tui/src/multi_agents.rs`、`app-server-protocol/` |
