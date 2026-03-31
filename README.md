# Claude Code 源码文档解析

> 一个面向研究者与工程读者的 `claude-code` 文档化源码解析仓库。目标不是复刻官方开发仓库，而是把当前可见源码快照整理成有主线、有层次、可直接研究的中文说明体系。

## 这是什么

这个仓库的定位很明确：**帮助读者不必先读源码，也能先理解 Claude Code 是怎么工作的，以及 Anthropic 在 agent 设计上到底在做什么。**

它主要服务三种阅读目标：

- 先建立 Claude Code 的整体图景，再决定深入哪个子系统。
- 直接研究热点问题，比如 prompt、上下文管理、记忆、工具调用和多 agent 协作。
- 带着文档回到 `src/` 做源码验证，而不是在代码里盲目搜索。

## 边界说明

这是一套基于当前可见源码快照整理出的文档化解析，不是官方 Anthropic 仓库，也不假设存在完整可运行的官方开发环境。

- 主体研究对象是 `src/` 中可见实现。
- 涉及真实账号、远程服务、OAuth、IDE 集成、MCP 外部系统的行为，仍应视为“需真实环境验证”。
- 文档中的方法论归纳是基于源码做的研究性解释，不等于 Anthropic 官方表述。

## 先看全局

### Claude Code 可以粗略看成什么

可以把它理解成一套围绕工程工作流设计的 agentic CLI 系统：

- `main.tsx` 负责启动与总装配。
- `commands.ts` 和 `tools.ts` 负责把“用户命令”和“模型可执行动作”分开建模。
- `QueryEngine` 负责把 prompt、上下文、工具调用、状态持久化和恢复串成长期工作会话。
- `permissions`、`plan mode`、`managed settings` 把安全与约束直接嵌进 agent 工作流。
- `AgentTool`、`tasks`、`swarm`、`coordinator` 进一步把单 agent 工作扩展成多角色协作。

## 项目架构图

```mermaid
flowchart TD
    A["入口层\nmain.tsx"] --> B["交互层\nApp / REPL / AppState"]
    A --> C["命令层\ncommands.ts"]
    A --> D["工具层\ntools.ts"]
    B --> E["执行层\nQueryEngine"]
    C --> E
    D --> E
    E --> F["上下文与记忆\ncontext / compact / session memory"]
    E --> G["权限与策略\npermissions / settings / policy"]
    D --> H["协作层\nAgentTool / tasks / swarm"]
    A --> I["扩展层\nplugins / skills / MCP / LSP"]
    A --> J["远程层\nbridge / remote / IDE"]
    I --> C
    I --> D
    J --> B
    J --> E
    H --> E
```

## 按路线进入

### 路线一：第一次进入仓库

先建立整体认知，再进入核心机制：

1. [项目总览](./docs/01-project-overview.md)
2. [目录导览与阅读顺序](./docs/02-repo-map-and-reading-order.md)
3. [启动与主循环](./docs/03-startup-and-main-loop.md)
4. [文档地图页](./docs/README.md)

### 路线二：研究 Anthropic 在做什么

适合想直接看热点研究问题的读者：

- Prompt 编排：[系统提示词与模型决策](./docs/17-system-prompt-and-model-resolution.md)
- 上下文治理：[QueryEngine 与上下文](./docs/07-query-engine-and-context.md)
- 长会话压缩：[上下文压缩与历史治理](./docs/19-context-compression-and-history-management.md)
- 记忆系统：[记忆系统：CLAUDE.md、Session Memory 与 Agent Memory](./docs/21-memory-and-claude-md.md)
- 工具调用：[工具系统](./docs/05-tool-system.md)
- 方法论总览：[Agent 设计理念研究](./docs/15-agent-philosophy-and-anthropic-design.md)

### 路线三：继续补齐第三阶段源码专题

适合已经读过主干文档，想继续扫清运行协议、灰度控制和特殊运行形态缺口的读者：

- 协议与 transport：[22. CLI Structured IO、Control Protocol 与 Transports](./docs/22-cli-structured-io-and-transports.md)
- API 接入层：[23. API Client、鉴权与 Provider 路由](./docs/23-api-client-auth-and-provider-routing.md)
- 灰度与实验控制：[24. GrowthBook、Analytics 与 Feature Control](./docs/24-growthbook-analytics-and-feature-control.md)
- Runtime hooks：[25. Hooks 与 Runtime Extensibility](./docs/25-hooks-and-runtime-extensibility.md)
- 输入系统：[26. Keybindings 与 Vim 输入状态机](./docs/26-keybindings-and-vim-input-state-machine.md)
- 输出风格：[27. Output Styles 与 Response Shaping](./docs/27-output-styles-and-response-shaping.md)
- 远程基础设施：[28. Direct Connect、Server 与 Upstream Proxy](./docs/28-direct-connect-server-and-upstream-proxy.md)
- 团队记忆：[29. Team Memory Sync 与 Shared Repo Memory](./docs/29-team-memory-sync-and-shared-repo-memory.md)
- 特殊运行形态：[30. Assistant、Voice 与 Runtime Modes](./docs/30-assistant-voice-and-runtime-modes.md)
- 工作流观察层：[31. Buddy、Git 状态与 Workflow Observability](./docs/31-buddy-git-and-workflow-observability.md)
- Harness / 评测运行层：[32. Harness 与 Eval Runtime](./docs/32-harness-and-eval-runtime.md)

### 路线四：记忆与上下文算法深挖

适合已经知道主机制，但想继续研究 Claude Code 在长期会话里如何做记忆治理、上下文裁剪和文件视图控制的读者：

- Session Memory 调度：[33. Session Memory 调度与并发控制](./docs/33-session-memory-scheduling-and-concurrency.md)
- History Snip：[34. History Snip、Replay 与 Projected View](./docs/34-history-snip-and-replay-projection.md)
- `CLAUDE.md` 装配算法：[35. CLAUDE.md 加载算法与指令装配](./docs/35-claude-md-loading-and-instruction-assembly.md)
- Memory taxonomy：[36. Memory Taxonomy 与 Drift 防护](./docs/36-memory-taxonomy-and-drift-prevention.md)
- Agent memory snapshot：[37. Agent Memory Snapshot 与 Sync Protocol](./docs/37-agent-memory-snapshot-and-sync-protocol.md)
- 文件视图与上下文缓存：[38. ReadFileState、Context Cache 与 Partial View 机制](./docs/38-read-file-state-and-context-cache-mechanics.md)

### 路线五：回到源码验证

如果你已经有问题，想直接定位实现：

- 启动入口：[src/main.tsx](./src/main.tsx)
- 命令装配：[src/commands.ts](./src/commands.ts)
- 工具装配：[src/tools.ts](./src/tools.ts)
- 会话核心：[src/QueryEngine.ts](./src/QueryEngine.ts)
- 上下文装配：[src/context.ts](./src/context.ts)
- 权限系统：[src/utils/permissions/permissionSetup.ts](./src/utils/permissions/permissionSetup.ts)
- Agent 执行：[src/tools/AgentTool/AgentTool.tsx](./src/tools/AgentTool/AgentTool.tsx)

## 热点研究问题

这部分只负责导流，不在首页把所有链接铺开。

| 研究问题 | 先读 | 继续深入 |
| --- | --- | --- |
| Anthropic 如何设计 prompt | [17. 系统提示词与模型决策](./docs/17-system-prompt-and-model-resolution.md) | [15. Agent 设计理念研究](./docs/15-agent-philosophy-and-anthropic-design.md) |
| Anthropic 如何管理上下文 | [07. QueryEngine 与上下文](./docs/07-query-engine-and-context.md) | [19. 上下文压缩与历史治理](./docs/19-context-compression-and-history-management.md) |
| Anthropic 如何做记忆 | [21. 记忆系统](./docs/21-memory-and-claude-md.md) | [19. 上下文压缩与历史治理](./docs/19-context-compression-and-history-management.md) |
| Anthropic 如何做工具调用 | [05. 工具系统](./docs/05-tool-system.md) | [08. 权限与安全控制](./docs/08-permissions-and-safety.md) |
| Anthropic 如何做多 agent 协作 | [20. Coordinator、Swarm 与 Teammate 协作](./docs/20-coordinator-swarm-and-teammate-collaboration.md) | [11. 子代理与任务系统](./docs/11-agents-and-tasks.md) |
| Claude Code 如何被外部宿主接管 | [22. CLI Structured IO、Control Protocol 与 Transports](./docs/22-cli-structured-io-and-transports.md) | [28. Direct Connect、Server 与 Upstream Proxy](./docs/28-direct-connect-server-and-upstream-proxy.md) |
| 为什么源码里的功能不一定可见 | [24. GrowthBook、Analytics 与 Feature Control](./docs/24-growthbook-analytics-and-feature-control.md) | [18. Settings、Policy 与托管配置](./docs/18-settings-policy-and-managed-config.md) |
| Harness 在源码里到底是什么 | [32. Harness 与 Eval Runtime](./docs/32-harness-and-eval-runtime.md) | [22. CLI Structured IO、Control Protocol 与 Transports](./docs/22-cli-structured-io-and-transports.md) |
| Session Memory 到底何时触发 | [33. Session Memory 调度与并发控制](./docs/33-session-memory-scheduling-and-concurrency.md) | [19. 上下文压缩与历史治理](./docs/19-context-compression-and-history-management.md) |
| `CLAUDE.md` 为什么不是简单拼接 | [35. CLAUDE.md 加载算法与指令装配](./docs/35-claude-md-loading-and-instruction-assembly.md) | [38. ReadFileState、Context Cache 与 Partial View 机制](./docs/38-read-file-state-and-context-cache-mechanics.md) |

## 继续进入文档地图

首页只给方向，不展开全部章节。完整结构、分层目录和推荐主线在这里：

- [文档地图页](./docs/README.md)

如果你只想从一个最稳妥的入口开始，建议先读：

- [01. 项目总览](./docs/01-project-overview.md)
- [03. 启动与主循环](./docs/03-startup-and-main-loop.md)
- [15. Agent 设计理念研究](./docs/15-agent-philosophy-and-anthropic-design.md)
- [docs/README.md](./docs/README.md)
