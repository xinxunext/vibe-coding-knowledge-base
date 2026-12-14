> Source: Google ADK Recipes contributors, [Horizon architecture pinned at c96d72207052](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/architecture.md). [Apache License, Version 2.0](../../docs/source-licenses/google-adk-recipes-apache-2.0.txt).
> 非官方中文译本。变更包括正文翻译、标题与表格排版、相对链接改指上游固定提交；保留英文图和代码标识，并附图的中文读法。仅供研究，不在本地自动执行。

# Long Horizon 架构概览

这份文档为新维护者和想快速了解系统的读者说明 Long Horizon（`horizon` 包）的结构，以及理解或改变某项行为时应该从哪里查起。

Horizon 是基于 Google Agent Development Kit（ADK 2.x）与 Vertex AI 的长任务、自我改进 Agent。它在用户的 Google Cloud 和 Workspace 中工作，按用户隔离沙盒执行代码，按计划发起会话，使用用户自己的凭证而不把凭证暴露给模型。它在轮次之间把事实写入记忆、把技巧积累成技能，并尽量复用托管的 Agent 循环、记忆和会话持久化能力，而非重写一遍。

## 系统形态

```mermaid
flowchart TB
    Client["Client<br/>Vite chat shell · A2A peer · agents-cli one-shot"]

    subgraph Runner["lha Runner · FastAPI · ADK 2.5"]
        direction TB
        Plugins["plugins — IterationBudget · SiblingAgent · Guardrails"]
        Prompt["prompt — 3-tier (stable · cached · volatile + skills)"]
        Model["model — DispatchingLlm → Gemini 3.6 Flash / 3.1 Pro"]
        Compact["compact — HorizonSummarizer over old events"]
    end

    subgraph Tools["Tools"]
        ToolList["bash · file_ops · web<br/>clarify · memory<br/>subagent (blocking + fork)"]
    end

    subgraph Vertex["Vertex AI"]
        direction TB
        MemoryBank["Memory Bank<br/>cross-session"]
        AgentEngine["Agent Engine<br/>sessions"]
        AgentRuntime["Sandboxes<br/>per-user sandbox"]
    end

    subgraph Sandbox["Sandbox"]
        SandboxDetail["local fs (dev) · BYOC container (deployed)<br/>daily snapshot (opt-in)"]
    end

    Client -->|"A2A JSON-RPC + SSE"| Runner
    Runner -->|"tool call"| Tools
    Runner -->|"search_memory"| Vertex
    Tools --> Sandbox

    Judge["after every turn — judge fork writes memories<br/>and patches skills, never blocking the reply"]
    Dream["on a schedule — dream review reads recent<br/>sessions and curates the user profile"]
    Surface["next turn — both surface back via Memory Bank<br/>and the 3-tier system prompt"]

    Runner -.->|"self-improvement loop"| Judge
    Judge --> Dream
    Dream --> Surface
    Surface -.->|"closes the loop"| Runner

    classDef gcp fill:#4285F4,stroke:#1a73e8,color:#ffffff;
    classDef lha fill:#ede9fe,stroke:#7c3aed,color:#4c1d95;
    classDef tools fill:#d1fae5,stroke:#059669,color:#064e3b;
    classDef client fill:#f1f5f9,stroke:#64748b,color:#1e293b;
    classDef sandbox fill:#cffafe,stroke:#0891b2,color:#164e63;
    classDef loop fill:#fef3c7,stroke:#d97706,color:#78350f;

    class Client client;
    class Runner,Plugins,Prompt,Model,Compact lha;
    class Tools,ToolList tools;
    class Vertex,MemoryBank,AgentEngine,AgentRuntime gcp;
    class Sandbox,SandboxDetail sandbox;
    class Judge,Dream,Surface loop;
```

客户端可以是 Vite 聊天界面、A2A 对等端或运行一次即退出的 agents-cli。它通过 A2A JSON-RPC／SSE 接入基于 FastAPI 与 ADK 2.5 的 Runner。Runner 组装预算、并行 Agent 与防护插件，注入三级提示及技能，用分发模型在 Gemini 3.6 Flash、3.1 Pro 等模型间选择，并压缩旧事件。工具处理文件、命令、网页、澄清、记忆和子 Agent。Vertex 提供跨会话记忆、会话及用户沙盒；开发用本地文件系统，部署用自带镜像的容器，可选每日快照。改进环路中，轮末后台评判负责写记忆和更新技能，定时回顾整理用户画像，下一轮再用记忆与三级提示吸收成果。

## 本文目录

- [各层职责](#各层职责)：区分 Horizon、ADK 和 Vertex 的职责。
- [构建](#构建)：服务入口及 `_build_app_object` 所组装的模型、工具、回调、插件、App。
- [执行](#执行)：单轮执行、环境接口与部署请求路径。
- [后端代码导航](#后端代码导航)：各子系统的阅读入口。
- [哪些地方值得自写代码](#哪些地方值得自写代码)：需要自有的接口、只需设置的开关与组合出来的应用。
- [排查问题](#排查问题)：按表现定位组件及原因。
- [架构取舍](#架构取舍)：设计优化了什么、付出了什么。
- [进一步阅读](#进一步阅读)：关联文档。

## 各层职责

绝大多数问题都能先确定归属，再去读实现。

| 层 | 职责 |
| --- | --- |
| Horizon | 自定义环境接口、防护、凭证、委派与人工介入、自我改进、三级提示词 |
| ADK | Agent 循环：Runner、回调、插件、App、会话、记忆 |
| Vertex AI | 托管的 Gemini、Memory Bank、Agent Platform Sessions、沙盒 |

- **Vertex AI** 是托管底座，提供 Gemini、跨会话的 Memory Bank、可恢复的 Agent Platform Sessions、每用户一个自带容器镜像（BYOC）的沙盒。Horizon 配置而不实现这些能力。
- **ADK** 是运行时。`Runner` 反复调用模型并执行工具；`App` 管 Agent、插件、压缩、缓存与可恢复性；按顺序运行的回调链及插件是挂载点，会话与记忆服务可换。Horizon 不另外实现运行时。
- **Horizon** 是 ADK 上的一套执行框架，负责组装工具、回调链、插件和 `App`，也加上长期运行通常需要的[自定义接口](#哪些地方值得自写代码)。

定位问题时，模型怎么被调用、步骤间状态怎么传、会话如何持久化或恢复，要先读 `horizon/agent.py` 的接线，再查 ADK；模型、记忆、沙盒、区域和配额等托管行为到 Vertex 查启用状态和区域。提示组装、防护、凭证、环境接口、委派和改进环路则到 Horizon 仓库查。

## 构建

**`horizon/agent.py`** 定义 `root_agent` 与 ADK `App`，接好工具、回调和插件，一次性构建模块级的 `app`／`root_agent`。**`horizon/fast_api_app.py`** 对外提供服务：从环境解析会话、记忆、工件后端及沙盒，建立 ADK `Runner` 并挂载路由。

```bash
uvicorn horizon.fast_api_app:app --port 8001   # 启动服务入口
```

```python
from horizon.fast_api_app import build_runner

runner = build_runner()  # 不启 FastAPI，用于嵌入 CLI／批处理；从环境解析服务
```

- **`horizon.fast_api_app:app`** 暴露 A2A、`/lha/*`、`/scheduler/*`；模块以 `__getattr__` 延迟构造，单纯 `import horizon` 不联网。默认挂载全部路由。只提供一部分时，删除相应 `attach_*` 调用，见 [安全模型](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/security-model.md)。
- **`build_runner()`** 解析会话、记忆、工件服务及沙盒，返回没有 HTTP 层的 ADK Runner，适合嵌入。
- **环境配置**包括 `LHA_ROOT_MODEL`、`LHA_ENVIRONMENT_BACKEND` 及 `SESSION_DB_URL`、`AGENT_ENGINE_RESOURCE_NAME`、`LOGS_BUCKET_NAME` 等服务地址。用 `set_environment_provider(factory)` 接入沙盒后端；更深的改动去 `horizon/agent.py`。见[配置目录](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/configuration.md)。

`agent.py` 在导入时执行 `app = _build_app_object()`；包的 `__init__` 不导入 `agent`，所以只 `import horizon` 不触发构建。实际访问 `horizon.agent` 或 `horizon.fast_api_app.app` 才会触发。

`_build_app_object` 按以下顺序组装：

1. **模型**：`_resolve_root_model` 在值为 `None` 时用 `build_root_llm()`，从 `LHA_ROOT_MODEL` 等环境默认值决定；传注册键则使用 `MODEL_REGISTRY` 上的 `DispatchingLlm`；已有 `BaseLlm` 原样传入，绕过注册表和 `/model`。
2. **工具**：一份显式清单包括记忆增／查（原独立 `session_search` 已归并，另有 `PreloadMemoryTool`）、文件（含合并后的 `read`）、工件、`bash`／`process`、子 Agent、会话绑定的技能加载与重载 `load_skill`、`routine`、`clarify`，以及作为 `AgentTool` 的 `web_research`。
3. **有序回调链**：Agent 上的 `before_agent`、`before_model`、`after_model`、`before_tool`、`after_tool`、`after_agent` 六条链。顺序就是约定：每条链从头到尾运行，后面的回调读取前面写的状态。
4. **插件**：`IterationBudgetPlugin`、`SIBLING_AGENT_PLUGIN`、`GuardrailsPlugin` 在 `_build_app_object` 中显式列出。每个挂载点先运行插件，再跑 Agent 级回调；停止逻辑归 `GuardrailsPlugin`。
5. **App**：封装 `root_agent`，启用 `ResumabilityConfig(is_resumable=True)`、前缀缓存 `ContextCacheConfig`，及使用 `HorizonSummarizer` 的 `EventsCompactionConfig`。后者是 ADK 的可配置项，不是新运行时接口。

## 执行

每轮由 ADK Runner 驱动，插件先于同阶段回调。运行顺序：

- **`before_agent`**：受状态保护的首次初始化。 `on_session_start_callback` 解析工作区、载入用户画像、准备记忆预加载，随后 `bind_session_skills_callback` 把模块级技能工具集切到该会话的工作区。
- **`before_model`**：`select_model_callback` 标记会话模型，接着裁减工具输出、遮盖工件 URL、分发斜杠命令、组装稳定层及上下文层、将波动信息添到消息尾部以维持缓存前缀逐字节稳定，并添加对子 Agent 的说明。
- 模型返回文本或工具调用。
- **`before_tool`**：先记录，依次检查外传防护（A 层）、硬拒绝及确认策略（C 层）、交互审批（D 层，最后）。工具通过环境接口在本地开发后端 `LocalEnvironment` 或按用户隔离的沙盒执行，而不绕过该接口直接触及宿主机。
- **`after_tool`**：技能遥测与工具日志。重入循环，直至模型给出最终回复。
- **`after_agent`**：限流写回 Memory Bank；维护技能升降级；后台派出评判分支提取持久事实。

停止理由保存在 `session.state["halt_reason"]`。`GuardrailsPlugin` 根据迭代预算、无进展、反复失败设置该值，下一个 `before_model` 读出。Agent 的 `after_model` 本身为空；无进展判断在插件中。

部署请求经 FastAPI 入口：

```mermaid
flowchart TB
    User(["user"])
    IAP["IAP"]
    Web["lha-web
Vite SPA + Express proxy · Cloud Run"]
    Backend["lha
FastAPI + ADK Runner · Cloud Run"]

    MemoryBank["Memory Bank
cross-session memory"]
    AgentEngine["Agent Platform Sessions
session persistence (resumable)"]
    AgentRuntime["Sandboxes
per-user sandbox (BYOC image)"]
    CloudSQL["Cloud SQL
scheduler store: cron + routines"]

    User --> IAP --> Web
    Web -->|"ID token + IAP JWT (X-LHA-IAP-Assertion)"| Backend
    Backend --> MemoryBank
    Backend --> AgentEngine
    Backend --> AgentRuntime
    Backend --> CloudSQL
```

用户经 IAP 进入 `lha-web`（Cloud Run 上的 Vite SPA 与 Express 代理），Web 层带 ID token 和 IAP JWT（`X-LHA-IAP-Assertion`）访问 Cloud Run 上的 FastAPI／ADK 后端。后端连接 Memory Bank、Agent Platform Sessions、按用户的 BYOC 沙盒与用于 cron 和例行任务的 Cloud SQL。

FastAPI（`horizon/fast_api_app.py`）暴露 A2A JSON-RPC、OAuth 回调与 `/lha/*` 下的状态、会话、任务、记忆、凭证、反馈、上传和沙盒路由。A2A 走上面的 ADK Runner。Memory Bank 存跨会话记忆：`PreloadMemoryTool` 按轮预取、后台评判回写、夜间回顾合并结构化画像和通用记忆，详见[记忆](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/memory.md)。会话在 Agent Runtime 的托管服务中持久化，可恢复。Cloud Scheduler 触发例行任务和夜间回顾；例行任务与 Web 共用 A2A 处理器，留下真实持久会话。例行任务入口 `POST /scheduler/routine-tick` 用三个 ContextVar：`set_routine_run` 分配全新隔离沙盒而非个人工作区，`set_routine_secret_scope` 限定为声明的凭证，`set_headless_mode` 标识没有交互提示；命令在隔离区运行，非命令类审批默认拒绝。见[例行任务](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/routines.md)。

Web UI 是独立的 Vite 单页应用。生产环境由 IAP 后面的 `web/server/` Express 代理提供，FastAPI 不提供 Web 静态包。

## 后端代码导航

Python 包在 `horizon/`，外层仓库目录名仍是 `lha/`。先沿下表找入口，再扩到支撑文件。

| 想弄懂的部分 | 阅读入口 | 其他相关位置或文档 |
| --- | --- | --- |
| Agent、工具、回调顺序、插件、App | `horizon/agent.py` | `horizon/fast_api_app.py`；本文；[AGENTS.md](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/AGENTS.md) |
| 记忆及自我改进 | `horizon/memory/add_memory_tool.py` | `auto_capture.py`、`review_fork.py`、`dream_review.py`、`user_profile.py`、`skill_curator.py`；[记忆](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/memory.md) |
| 沙盒、工作区、环境接口 | `horizon/environment/base.py`、`horizon/sandbox/provider.py`、`horizon/sandbox/lifecycle.py` | `horizon/environment/local.py`、`horizon/environment/sandbox.py`、`sandbox/runtime/`（容器内适配层）、`horizon/environment_context.py`、`horizon/workspace_window.py`；[沙盒生命周期](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/sandbox-lifecycle.md) |
| 外传防护 | `horizon/guardrails/exfil_guard.py` | `guardrails/exfil_config.py`；[安全模型](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/security-model.md) |
| A2A JSON-RPC | `horizon/a2a/routes.py` | `a2a/executor.py`（流转换）、`a2a/user_converter.py`（已认证用户 ID）、`a2a/datapart.py` |
| 系统提示及轮次引导 | `horizon/conversation/system_prompt.py` | `conversation/reminders.py`（动态层）、`conversation/session_start.py`、`conversation/soul_loader.py` |
| 防护与停止 | `horizon/guardrails/guardrails_plugin.py` | `guardrails/policies.py`、`policy_grants.py`、`no_progress.py`、`repeated_failure.py`；[安全模型](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/security-model.md) |
| 工具权限审批 | `horizon/guardrails/permission_guard.py` | `guardrails/permission_rules.py`、`guardrails/command_classify.py`；[权限模型](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/permission-model.md) |
| 文件、命令、网页工具 | `horizon/tools/file_ops.py` | `tools/read.py`（文本及媒体）、`tools/processes/`、`tools/web_search.py` |
| 子 Agent 委派 | `horizon/subagents/subagent.py` | `subagents/delegate.py`（阻塞式内部委派）、`subagents/spawn.py`（异步内部派发）、`subagents/profiles.py`、`subagents/descriptions.py` |
| 上下文压缩 | `horizon/context/summarizer.py` | `context/tool_output_pruning.py`、`context/compaction_context.py`；[记忆](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/memory.md) |
| 定时回顾与快照 | `horizon/scheduler/dream_review_endpoint.py` | `scheduler/snapshot_endpoint.py`、`scheduler/auth.py` |
| 无人值守例行任务 | `horizon/routines/tools.py` | `routines/manifest.py`、`routines/run_context.py`、`scheduler/routine_store.py`、`scheduler/routine_postgres_store.py`、`scheduler/cron.py`、`scheduler/routine_tick_endpoint.py`；[例行任务](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/routines.md) |
| 凭证 | `horizon/secrets/store.py` | `secrets/inject.py`、`secrets/dotenv.py`、`horizon/auth/oauth.py`（连接 Google） |
| 斜杠命令 | `horizon/commands/__init__.py` | `commands/dispatcher.py` |
| 模型路由 | `horizon/models/dispatcher.py` | `models/registry.py`、`models/selector.py`、`models/media.py` |
| HTTP 路由 | `horizon/api/` | 每个路由一个文件，由 `horizon/fast_api_app.py` 挂载；不需要的可从挂载点裁剪；[安全模型](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/security-model.md) |
| 反馈链 | `horizon/feedback/sink.py` | `feedback/context.py`、`feedback/models.py`、`horizon/api/feedback.py` |
| 遥测／可观测性 | `horizon/telemetry/otel.py` | `telemetry/ui.py`（界面内的实时工具日志） |
| 数据库韧性／基础设施 | `horizon/infrastructure/db_resilience.py` | `infrastructure/resilient_session_service.py`、`infrastructure/memory_config.py`、`infrastructure/constants.py` |

## 哪些地方值得自写代码

尽量复用 ADK 和 Vertex，其余分为三类：真正自有的接口，只需配置的平台能力，以及把接口组合成的应用。按类型定位，可以先判断是否有必要读自定义代码。

### 自定义接口：ADK／Vertex 没有给出的扩展点

这些扩展点是真正的 Protocol、ContextVar 或有序回调链，大致六类：

1. **环境接口**：`horizon/environment/base.py` 的 `Environment` 扩展 ADK 的 `BaseEnvironment`；增加目录列出、删除、创建，ZIP 下载与上传、进程启动及 `on_host_fs` 能力标记，由 ContextVar 绑定。工具按方法和能力分发，不依赖 `isinstance` 检查实现类。这样同一工具可在 `LocalEnvironment` 或按用户隔离的沙盒中运行。由 `LHA_ENVIRONMENT_BACKEND` 字符串或 `set_environment_provider(factory)` 选择后端。从 `horizon/environment_context.py`、`horizon/environment/`、`horizon/sandbox/` 和 `horizon/conversation/session_start.py` 的 `_build_environment` 阅读。
2. **工具防护**：按序运行 A 层外传防护、C 层硬拒绝及确认、D 层交互审批。命令审批在最后统一处理，检查命令的组合组成，避免已许部分夹带受限操作。预算、无进展与反复失败共用插件的 `halt_reason`。部署时默认网络隔离，本地开发则允许出网；`LHA_SANDBOX_INTERNET_ACCESS` 可覆盖。不论网络模式，A 层均检查凭证材料、凭证读取、元数据服务和向非允许站点上传等行为。实现见 `horizon/guardrails/`，细节见[安全模型](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/security-model.md)和[权限模型](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/permission-model.md)。
3. **按用户隔离的凭证**：`SecretStore` Protocol 可选 `SecretManagerStore`、`InMemorySecretStore`，由 `LHA_SECRET_BACKEND` 或 `set_secret_store` 决定。`secret_env` 环境注入配合“连接 Google”的 OAuth 流程，让 Agent 代表用户行动，而模型不读到凭证值。和环境接口一样是协议加工厂，ADK 没提供这层；看 `horizon/secrets/` 与 `horizon/auth/oauth.py`。
4. **子 Agent 委派和把人工审批带回上层**：有等待结果的 `delegate`，和异步的 `agent`（`spawn`、`status`、`result`、`wait`、`cancel`、`list`），各自隔离上下文和工具集。阻塞式委派的可恢复子 Runner（`build_resumable_child_runner`／`drive_child`）遇到风险操作先暂停，把批准请求送回人，随后用保存的 `FunctionResponse` 恢复，而不重新执行整轮；子 Agent 也可用 `ask_parent` 向上请示一个自由文本决定。看 `horizon/subagents/`。
5. **自我改进闭环**：`after_agent` 的限流工作包括记忆写回 `auto_capture_callback`、技能升降级 `skill_curator_callback`、后台评判 `review_fork_callback`。总结器在有损压缩前派出 `spawn_flush_fork` 抽取事实；夜间回顾再整理 Memory Bank。看 `horizon/memory/`。
6. **三级系统提示词**：构造一次的常量层用 `Agent(static_instruction=build_static_instruction(...))`，由 ADK 请求处理器放在所有回调之前，不手写每会话缓存；当前目录项目文件等会话上下文进 `before_model_callback`；每轮变化的迭代数、上次错误、日期、预算提醒、环境提示和凭证提示以系统提醒附在尾部，稳定层前缀保持逐字节不变。看 `horizon/conversation/system_prompt.py` 和 `horizon/conversation/reminders.py`。

### ADK／Vertex 配置项：设置，而非重写机制

- **压缩**：`EventsCompactionConfig` 决定触发、保留和事件改写；ADK 的 `LlmEventSummarizer` 管生命周期。`HorizonSummarizer` 只换结构化摘要提示并加上仅供参考的标记；真正自有的是上文的压缩前记忆写回。看 `horizon/context/summarizer.py`。
- **可恢复性**：用一行 `ResumabilityConfig(is_resumable=True)` 配好，耐久保存依靠 Vertex 的 Agent Platform Sessions。自定义价值在可恢复子任务的委派驱动，不在基础恢复本身。
- **前缀缓存**：`ContextCacheConfig`；三级提示词正是为了让缓存前缀保持逐字节稳定。

### 由接口组合的应用

- **无人值守例行任务**：组合专用的临时 `lhart-` 沙盒、没有交互提示的防护、仅限清单内的凭证这三层。执行时拿带标签的会话走同一个 A2A 入口，因而留下真实任务和历史；直接调用 Runner 不会在 UI 留下同样记录。触发路径在 `scheduler/routine_tick_endpoint.py`，隔离在 `routines/run_context.py`。见[例行任务](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/routines.md)。
- **调度器**：两项 cron 维护工作，不是 Agent 对话轮次。夜间回顾是定时版自我改进，不走 A2A、不生成任务；快照和清理则让每用户沙盒在超过 TTL 后仍能恢复。看 `horizon/scheduler/`。

记忆从 `horizon/memory/` 和[记忆文档](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/memory.md)看；沙盒从 `horizon/sandbox/`、`horizon/environment_context.py` 和[沙盒生命周期](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/sandbox-lifecycle.md)看；例行任务从 `horizon/routines/`、`horizon/scheduler/routine_*` 和[例行任务](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/routines.md)看。要在自己的 ADK 应用中复用某个子系统，上游建议复制对应目录，再按该系统文档说明接入挂载点。

## 排查问题

先找出行为归属，再改代码。这些回调按[执行](#执行)一节的顺序运行。

| 现象 | 去哪里查 | 原因 |
| --- | --- | --- |
| 一轮意外停止（`[halted: …]`） | `GuardrailsPlugin` 和 `session.state["halt_reason"]` | 迭代预算、无进展或反复失败触发停止，下次 `before_model` 读取具体原因。 |
| 工具调用被阻止或拒绝 | `before_tool` 的 A、C、D 层 | 找到哪一层返回错误：A 管凭证或外传，C 管硬拒绝与确认，D 管交互询问。 |
| 合法模型返回 404 | `GOOGLE_CLOUD_LOCATION` 和 Vertex 启用情况 | 有效的模型注册键不代表每区域都开通；例如需核对是否使用支持的 `global` 区域。 |
| 导出的地区或提供方配置没按预期生效 | `horizon/agent.py` 顶层的 `os.environ.setdefault(...)` | 在构建／导入前设置的值可优先于默认值；导入后才设置可能已经错过构建时点。 |
| 一次会话选错模型 | `selected_model` 与 `select_model_callback`（`horizon/models/selector.py`） | `/model` 写入选择；`before_model` 第一项把值写入 `llm_request.model`；缺省用 `LHA_ROOT_MODEL` 或注册表默认。 |
| `<available_skills>` 出现其他用户的技能 | `bind_session_skills_callback`（`horizon/tools/skill_reload.py`） | 技能工具集是模块级；`before_agent` 应把它重新指向当前会话工作区。 |
| 某个事实或偏好没有进入下一会话 | `auto_capture_callback`、夜间回顾及 `PreloadMemoryTool` | 写回不是每轮无条件做；检查抓取／写回与读取／预取各侧，而不能直接判作状态丢失。 |
| 模型发出坏的 `attachment://` 链接或泄露签名 URL | `redact_artifact_urls_callback` 和 `_strip_fake_artifact_links` | 签名 URL 不应出现在模型视野里；客户端按 FilePart 渲染，执行器另外剔除生成的伪附件路径。 |

## 架构取舍

优化点：

- **优先托管**：ADK 管 Agent 循环，Vertex 管模型、记忆、会话和沙盒；自写的东西收敛到少量[接口](#哪些地方值得自写代码)。
- **每用户隔离**：个人各有沙盒、凭证范围和记忆；例行任务另得一个临时沙盒。
- **可恢复**：Agent Platform Sessions 保留会话；用缓存和三级提示保持前缀在轮次之间稳定。
- **接口可读**：回调按序，主要防护有名字，便于沿控制流把本说明对应到代码。

代价：

- **绑定 GCP／Vertex**：部署依赖 Vertex 的模型、Memory Bank、会话、沙盒，以及配套 Cloud Run、Cloud SQL、IAP。
- **冷启动**：分配个人沙盒与解析服务会增加第一轮延迟。
- **维护成本**：回调顺序是约定，插到错误位置会导致真实故障；挂载接口要跟随 ADK 版本更新。

## 进一步阅读

- [扩展](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/extending.md)：运行和定制 recipe，包含环境参数、工具、路由和后端。
- [配置参数](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/configuration.md)：环境变量和可选能力清单。
- [安全模型](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/security-model.md)：按层理解身份验证和安全边界。
- [记忆](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/memory.md)：记忆、自我改进与夜间回顾。
- [命令](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/docs/commands.md)：斜杠命令清单。
- [AGENTS.md](https://github.com/google/adk-recipes/blob/c96d722070521c4cf66d0f3965d6b2e8fc56acde/core/python/long-horizon-harness/AGENTS.md)：跟随上游版本的完整内部结构，包括回调顺序、状态键和环境变量。
