# 07. QueryEngine 与上下文

> 所属层级：第二层「Claude Code 如何运行」
>
> 建议前读：[03. 启动与主循环](./03-startup-and-main-loop.md) 或 [05. 工具系统](./05-tool-system.md)
>
> 建议后读：[19. 上下文压缩与历史治理](./19-context-compression-and-history-management.md) 或 [21. 记忆系统](./21-memory-and-claude-md.md)

## 研究问题

Anthropic 为什么要在 Claude Code 里做一个持续存在的 QueryEngine，而不是把每轮对话都当成独立请求？

## 一句话结论

QueryEngine 的职责不是“帮模型说下一句话”，而是治理一个长期运行、可恢复、会调用工具、会积累上下文成本的工程会话。

## 这篇讲什么

这一章聚焦“真正的执行循环”：QueryEngine 如何维护会话状态、组装上下文、触发模型调用和工具调用，以及 Anthropic 为什么把上下文管理当成核心系统而不是附属功能。

## 如果你不看源码，只看这一章，应该记住什么

- Claude Code 的核心不是聊天窗口，而是一个长期运行的工作会话。
- 上下文在这里是稀缺资源，需要被主动治理。
- `CLAUDE.md`、memory、skill discovery、read cache 都属于同一类“会话工作记忆”。
- QueryEngine 是 prompt、工具、状态、压缩和恢复真正汇合的地方。

## Anthropic 在这里想做什么

Anthropic 显然不满足于“让模型读取上下文然后回复”。在 Claude Code 里，它更像是在构建一个持续在线的工程 agent 容器。

这个容器要同时处理：

- 用户当前输入
- 之前已经做过什么
- 哪些文件读过、哪些工具结果还有效
- 哪些 memory 已经注入
- 当前是否处在 plan / default / auto 等不同工作状态
- 会话过长时如何压缩而不丢工程语义

所以 QueryEngine 真正解决的是“长期工作会话如何被管理”，而不是“单轮推理如何被触发”。

## 机制直觉

可以把 QueryEngine 想成一个受控循环：

用户发起一轮工作
-> 系统装配当前上下文
-> 模型决定是回答还是调用工具
-> 工具结果回流到会话
-> 会话状态被记录、压缩、恢复
-> 下一轮继续在这个基础上前进

这就是 Claude Code 与“无状态问答接口”最根本的差别。

## 源码依据

- QueryEngine：[src/QueryEngine.ts](../src/QueryEngine.ts)
- 上下文收集：[src/context.ts](../src/context.ts)
- Tool 上下文类型：[src/Tool.ts](../src/Tool.ts)

## Mermaid 图：单轮 QueryEngine 执行流程图

```mermaid
flowchart TD
    A["用户输入"] --> B["getSystemContext"]
    A --> C["getUserContext"]
    B --> D["构造 system prompt / messages"]
    C --> D
    D --> E["query pipeline"]
    E --> F{"是否触发 tool call"}
    F -- 否 --> G["产出 assistant / SDKMessage"]
    F -- 是 --> H["执行 tool"]
    H --> I["写回消息与状态"]
    I --> E
    G --> J["累计 usage / cache / transcript"]
```

## QueryEngine 持有什么状态

从构造函数和成员变量可以确认，QueryEngine 至少长期维护：

- `mutableMessages`
- `abortController`
- `permissionDenials`
- `totalUsage`
- `readFileState`
- `discoveredSkillNames`
- `loadedNestedMemoryPaths`

这说明一次会话不是“每轮都重新开始”，而是存在跨轮共享状态。

## QueryEngine 配置里有什么

`QueryEngineConfig` 里能看到非常多的注入项，包括：

- `cwd`
- `tools`
- `commands`
- `mcpClients`
- `agents`
- `getAppState` / `setAppState`
- `initialMessages`
- `readFileCache`
- `customSystemPrompt`
- `appendSystemPrompt`
- `userSpecifiedModel`
- `fallbackModel`
- `thinkingConfig`
- `maxTurns`
- `maxBudgetUsd`

这说明 QueryEngine 并不是只关心“发请求给模型”，它需要知道当前会话的完整执行环境。

## 上下文由谁提供

[src/context.ts](../src/context.ts) 把上下文拆成两类：

### 1. `getSystemContext()`

可包含：

- 启动时的 git 状态快照
- 某些 cache breaker / 注入信息

其中 git 状态并不是实时刷新，而是“对话开始时的快照”。

### 2. `getUserContext()`

可包含：

- `CLAUDE.md` / memory 文件内容
- 当前日期

`getUserContext()` 中还明确处理了：

- bare mode
- 显式额外目录
- `CLAUDE_CODE_DISABLE_CLAUDE_MDS`

这说明本项目非常重视从工作区自动提取补充上下文。

## 为什么 `CLAUDE.md` 值得关注

从 [src/context.ts](../src/context.ts) 和 QueryEngine 的相关字段看，`CLAUDE.md`/memory 文件在系统里不是装饰品，而是进入用户上下文、影响 system prompt 和后续工具/对话行为的重要来源。

如果你研究的是“Claude Code 如何利用仓库内文档上下文”，这里是必须看的位置。

## QueryEngine 在会话中扮演什么角色

它可以简化理解为：

```text
接收一轮输入
  -> 读取系统上下文 / 用户上下文
  -> 组装消息和 system prompt
  -> 调用 query pipeline
  -> 处理工具调用、副作用和结果消息
  -> 累积 usage / 缓存 / 会话记录
  -> 产出 SDKMessage 流
```

## 它为什么适合 SDK/REPL 复用

源码注释明确提到：

- 一个 QueryEngine 对应一个 conversation。
- `submitMessage()` 是在同一 conversation 内启动新 turn。
- 这套逻辑未来可以被 headless/SDK 和 REPL 路径复用。

这反映出 QueryEngine 的定位是“会话执行核心”，而不是只服务当前某一个 UI 页面。

## 与工具系统的接口

QueryEngine 会持有工具列表、权限上下文、文件缓存和 AppState 读写函数，因此 tool 调用可以：

- 访问统一的会话环境。
- 读取和更新全局状态。
- 共享读文件缓存。
- 与 UI/SDK 保持一致的消息流。

这也是为什么 QueryEngine、Tool.ts 和 permissions 系统常常需要一起读。

## 设计观察

如果把这一层放回 Anthropic 的 agent 设计框架里看，QueryEngine 体现出的不是“让模型不停说话”，而是“治理一个长期运行的工作会话”。`discoveredSkillNames`、`loadedNestedMemoryPaths`、读文件缓存和 system/user context 拆分，都说明上下文在这里被当作需要主动管理的资源，而不是无限可用的黑板。再结合 prompt 中对 fork、subagent 和避免重复劳动的强调，可以推断 Anthropic 很在意 agent 在长会话中的上下文卫生。

## 你真正应该记住的点

- QueryEngine 是 Claude Code 的会话治理器，不只是推理调用器。
- 上下文、memory、工具结果和压缩策略都在这里汇合。
- Anthropic 设计的是“长期工作会话”，不是“逐轮聊天”。

## 研究 QueryEngine 的正确切入点

1. 看 `QueryEngineConfig` 确认输入边界。
2. 看成员变量理解它长期维护什么状态。
3. 看 `submitMessage()` 理解一轮处理生命周期。
4. 回头对照 [src/context.ts](../src/context.ts) 看上下文来源。

## 这一章的工作结论

如果说 `main.tsx` 是应用装配器，那么 QueryEngine 就是会话执行器。它把上下文、工具、状态、usage 和消息流真正串成了一个可持续运行的交互循环。

## 延伸阅读

- [17-system-prompt-and-model-resolution.md](./17-system-prompt-and-model-resolution.md)
- [19-context-compression-and-history-management.md](./19-context-compression-and-history-management.md)
- [21-memory-and-claude-md.md](./21-memory-and-claude-md.md)
- [33. Session Memory 调度与并发控制](./33-session-memory-scheduling-and-concurrency.md)
- [34. History Snip、Replay 与 Projected View](./34-history-snip-and-replay-projection.md)
- [38. ReadFileState、Context Cache 与 Partial View 机制](./38-read-file-state-and-context-cache-mechanics.md)
