# 42. Agent Definition 加载与可用性

> 所属分卷：卷五「Anthropic Agent 设计研究」
>
> 建议前读：[11. 子代理与任务系统](./11-agents-and-tasks.md) 或 [21. 记忆系统：CLAUDE.md、Session Memory 与 Agent Memory](./21-memory-and-claude-md.md)
>
> 建议后读：[43. Agent 组织学与 Anthropic 的工作模型](./43-agent-organization-theory-and-anthropic-work-model.md)

## 研究问题

Claude Code 是如何把 scattered 的 built-in、plugin、user、project、policy agent 定义装配成“当前会话可用 agent 集”的？

## 一句话结论

agent definition 在 Claude Code 里不是静态配置文件，而是一套多源装配、字段校验、优先级覆盖、MCP 可用性过滤和 snapshot 状态补丁之后得到的运行时可用集合。

## 这篇讲什么

这一章解释：

- agent definition 的来源
- frontmatter / JSON 字段如何解析
- 多源定义如何覆盖
- 为什么某个 agent “存在于源码里”却不一定“当前可用”

## 如果你不看源码，只看这一章，应该记住什么

- Claude Code 的 agent 列表是运行时产物，不是固定常量。
- 一个 agent 是否可见，取决于 source 优先级、MCP server 状态、权限过滤和 feature gate。
- agent definition 里很多字段本身就体现了 Anthropic 的 agent 工作法，如 `permissionMode`、`background`、`memory`、`omitClaudeMd`、`requiredMcpServers`。

## 源码依据

- 定义加载核心：[src/tools/AgentTool/loadAgentsDir.ts](../src/tools/AgentTool/loadAgentsDir.ts)
- built-in agents：[src/tools/AgentTool/builtInAgents.ts](../src/tools/AgentTool/builtInAgents.ts)
- AgentTool 运行时过滤：[src/tools/AgentTool/AgentTool.tsx](../src/tools/AgentTool/AgentTool.tsx)

## Mermaid 图：agent definition 装配与过滤图

```mermaid
flowchart TD
    A["built-in agents"] --> F["allAgents"]
    B["plugin agents"] --> F
    C["user/project/policy/flag agents"] --> F
    F --> G["按 source 优先级合并"]
    G --> H["activeAgents"]
    H --> I["按 requiredMcpServers 过滤"]
    I --> J["按 permission rules 过滤"]
    J --> K["得到当前可用 agent 集"]
```

## Anthropic 在这里想解决什么

一旦 agent 成为正式工作单元，就不能再把它们写死成几个内建 prompt。Claude Code 需要同时支持：

- Anthropic 自带的工种 agent
- 插件带来的 agent
- 用户或项目级 agent
- policy 管控下的 agent

`loadAgentsDir.ts` 本质上是在解决“agent surface 的装配问题”。

## agent 来源不是同一级

`getActiveAgentsFromList()` 非常值得注意。它不是简单拼接，而是按组装顺序覆盖：

- built-in
- plugin
- userSettings
- projectSettings
- flagSettings
- policySettings

后来的同名 agent 会覆盖前面的定义。这说明 Anthropic 把 agent surface 视为可配置控制面，而不是不可变内建集。

## 这些 frontmatter 字段最值得关注

`loadAgentsDir.ts` 里最有研究价值的字段包括：

- `tools`
- `disallowedTools`
- `model`
- `effort`
- `permissionMode`
- `maxTurns`
- `background`
- `memory`
- `isolation`
- `hooks`
- `mcpServers`
- `requiredMcpServers`
- `omitClaudeMd`
- `criticalSystemReminder_EXPERIMENTAL`

这些字段很重要，因为它们说明 Anthropic 定义 agent 时考虑的不是“风格”，而是执行协议。

## 为什么 `omitClaudeMd` 很关键

`omitClaudeMd` 的注释写得很明确：只读 agent 不需要完整 `CLAUDE.md` 层级，因为主线程会负责解释它们的输出。这个字段暴露了一个很 Anthropic 的思路：

- agent definition 直接参与上下文成本控制
- 不是所有 agent 都需要完整工程规则

这说明 definition 本身就在编码上下文预算。

## 为什么 `requiredMcpServers` 会影响“可用性”

`hasRequiredMcpServers()` 和 `filterAgentsByMcpRequirements()` 说明，某个 agent 能否出现在当前列表里，取决于它依赖的 MCP server 是否已可用。

这带来一个很重要的研究结论：

- agent availability 是动态的
- 它跟运行时外部能力接入状态相关

所以“某 agent 在仓库里有定义”不代表当前 session 一定能用到它。

## built-in agent 也不是固定全集

[src/tools/AgentTool/builtInAgents.ts](../src/tools/AgentTool/builtInAgents.ts) 表明 built-in 也受多重条件影响：

- explore/plan 是否开启
- verification gate 是否开启
- coordinator mode 是否切换成另一套 worker agents
- SDK 入口是否禁用 built-in agents

这意味着“系统默认 agent 集”本身也不是静态的。

## snapshot update 把 definition 和 memory 连起来了

`pendingSnapshotUpdate` 把 agent definition 和 agent memory snapshot 机制连接起来。也就是说，definition 不只定义 agent 的当前执行方式，还可以携带“项目快照有更新”的状态信号。

这也是为什么本章和 [37](./37-agent-memory-snapshot-and-sync-protocol.md) 是一条线。

## AgentTool 运行时还有第二层过滤

即使 definition 已加载完成，`AgentTool.prompt()` 还会做两层过滤：

1. 按 MCP requirements 过滤
2. 按 permission rules 过滤

因此最终出现在模型可见 tool description 里的 agent 列表，是一个运行时二次裁剪的结果。

## 对 Anthropic agent 设计研究意味着什么

从这一章能看出，Anthropic 把 agent 当作“受治理的组织资源”而不是“prompt 列表”：

- 能否存在，受配置与策略治理
- 能否可见，受会话状态治理
- 怎么工作，受 definition 字段治理

这使 agent 更像一个受控劳动力市场，而不是自由组合的角色库。

## 这篇的工作结论

Claude Code 的 agent definition 装配系统说明，Anthropic 真正在管理的是“当前允许哪些工种参与工作、每个工种带什么约束、在什么条件下可见”。这已经明显超出了普通 agent registry 的范畴。

## 延伸阅读

- [11-agents-and-tasks.md](./11-agents-and-tasks.md)
- [21-memory-and-claude-md.md](./21-memory-and-claude-md.md)
- [37-agent-memory-snapshot-and-sync-protocol.md](./37-agent-memory-snapshot-and-sync-protocol.md)
- [43-agent-organization-theory-and-anthropic-work-model.md](./43-agent-organization-theory-and-anthropic-work-model.md)
