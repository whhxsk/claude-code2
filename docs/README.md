# Claude Code 文档地图

如果你刚进入仓库，先看根目录的 [README.md](../README.md)。根 README 负责建立整体方向；这里负责把整套文档展开成一张有层级的知识地图。

## 这张地图怎么读

这套文档不是按“文件平铺列表”来设计的，而是按五个递进层次组织主体，再接四组第三阶段专题：

1. 先理解 Claude Code 是什么。
2. 再理解 Claude Code 如何运行。
3. 再理解它如何扩展、远程接入和组织协作。
4. 再进入 Anthropic 的热点研究问题。
5. 最后再看 CLI 操作与源码研究手册。
6. 如果你想继续扫清剩余缺口，再进入第三阶段专题簇。
7. 如果你关心内部宿主和评测控制，再看 Harness 专题。
8. 如果你想深挖记忆与上下文算法，再进入第五阶段专题簇。

## Mermaid 图：文档结构图

```mermaid
flowchart TD
    A["根 README\n仓库主入口"] --> B["第一层\n先理解 Claude Code 是什么"]
    A --> C["第二层\nClaude Code 如何运行"]
    A --> D["第三层\nClaude Code 如何扩展与协作"]
    A --> E["第四层\nAnthropic 在做什么"]
    A --> F["第五层\n如何使用与继续研究"]
    A --> G["第三阶段专题簇"]
    A --> H["Harness / Eval Runtime"]
    A --> I["第五阶段\n记忆与上下文算法深挖"]
    B --> B1["00 / 01 / 02"]
    C --> C1["03 / 04 / 05 / 06 / 07 / 08"]
    D --> D1["09 / 10 / 11"]
    E --> E1["15 / 16 / 17 / 18 / 19 / 20 / 21"]
    F --> F1["12 / 13 / 14"]
    G --> G1["22 / 23 / 24 / 25 / 26 / 27 / 28 / 29 / 30 / 31"]
    H --> H1["32"]
    I --> I1["33 / 34 / 35 / 36 / 37 / 38"]
```

## 第一层：先理解 Claude Code 是什么

这一层回答的不是实现细节，而是“我面对的到底是什么系统”。

推荐顺序：
1. [00. 快照与边界](./00-snapshot-and-scope.md)
2. [01. 项目总览](./01-project-overview.md)
3. [02. 目录导览与阅读顺序](./02-repo-map-and-reading-order.md)

这一层最关键的两篇：
- [01. 项目总览](./01-project-overview.md)
- [02. 目录导览与阅读顺序](./02-repo-map-and-reading-order.md)

## 第二层：Claude Code 如何运行

这一层是整套文档的主干，回答启动、命令、工具、UI、上下文、权限这些核心机制。

推荐顺序：
1. [03. 启动与主循环](./03-startup-and-main-loop.md)
2. [04. 命令系统](./04-command-system.md)
3. [05. 工具系统](./05-tool-system.md)
4. [06. UI、状态与 REPL](./06-ui-state-and-repl.md)
5. [07. QueryEngine 与上下文](./07-query-engine-and-context.md)
6. [08. 权限与安全控制](./08-permissions-and-safety.md)

这一层最关键的三篇：
- [03. 启动与主循环](./03-startup-and-main-loop.md)
- [05. 工具系统](./05-tool-system.md)
- [07. QueryEngine 与上下文](./07-query-engine-and-context.md)

## 第三层：Claude Code 如何扩展与协作

这一层回答系统如何接入外部能力、远程会话和子代理协作。

推荐顺序：
1. [09. 扩展体系：Plugins、Skills、MCP、LSP](./09-extensions-plugins-skills-mcp-lsp.md)
2. [10. Bridge、Remote 与 IDE 集成](./10-bridge-remote-and-ide.md)
3. [11. 子代理与任务系统](./11-agents-and-tasks.md)

这一层最关键的两篇：
- [09. 扩展体系：Plugins、Skills、MCP、LSP](./09-extensions-plugins-skills-mcp-lsp.md)
- [11. 子代理与任务系统](./11-agents-and-tasks.md)

## 第四层：Anthropic 在做什么

这一层面向热点研究问题，重点不是“哪个文件在哪”，而是“Anthropic 为什么这样设计”。

推荐顺序：
1. [15. Agent 设计理念研究](./15-agent-philosophy-and-anthropic-design.md)
2. [17. 系统提示词与模型决策](./17-system-prompt-and-model-resolution.md)
3. [19. 上下文压缩与历史治理](./19-context-compression-and-history-management.md)
4. [21. 记忆系统：CLAUDE.md、Session Memory 与 Agent Memory](./21-memory-and-claude-md.md)
5. [20. Coordinator、Swarm 与 Teammate 协作](./20-coordinator-swarm-and-teammate-collaboration.md)
6. [16. 会话持久化与恢复机制](./16-session-persistence-and-recovery.md)
7. [18. Settings、Policy 与托管配置](./18-settings-policy-and-managed-config.md)

这一层最关键的三篇：
- [15. Agent 设计理念研究](./15-agent-philosophy-and-anthropic-design.md)
- [17. 系统提示词与模型决策](./17-system-prompt-and-model-resolution.md)
- [21. 记忆系统：CLAUDE.md、Session Memory 与 Agent Memory](./21-memory-and-claude-md.md)

## 第五层：如何使用与继续研究

这一层是辅助层，分别服务“如何操作”和“如何继续验证源码”。

推荐顺序：
1. [12. CLI 操作手册](./12-cli-operations.md)
2. [13. 源码研究操作手册](./13-source-research-playbook.md)
3. [14. 术语表](./14-glossary.md)

这一层最关键的两篇：
- [12. CLI 操作手册](./12-cli-operations.md)
- [13. 源码研究操作手册](./13-source-research-playbook.md)

## 第三阶段专题簇：补齐剩余高价值缺口

这一组不是新的主线起点，而是在你已经读过主体后，继续把“运行协议、灰度控制、输入系统、团队记忆、特殊运行形态”这些仍然重要但此前缺失的部分补齐。

### 运行协议与接入面

- [22. CLI Structured IO、Control Protocol 与 Transports](./22-cli-structured-io-and-transports.md)
- [23. API Client、鉴权与 Provider 路由](./23-api-client-auth-and-provider-routing.md)
- [28. Direct Connect、Server 与 Upstream Proxy](./28-direct-connect-server-and-upstream-proxy.md)

### 控制、扩展与灰度治理

- [24. GrowthBook、Analytics 与 Feature Control](./24-growthbook-analytics-and-feature-control.md)
- [25. Hooks 与 Runtime Extensibility](./25-hooks-and-runtime-extensibility.md)
- [27. Output Styles 与 Response Shaping](./27-output-styles-and-response-shaping.md)

### 交互输入与运行形态

- [26. Keybindings 与 Vim 输入状态机](./26-keybindings-and-vim-input-state-machine.md)
- [30. Assistant、Voice 与 Runtime Modes](./30-assistant-voice-and-runtime-modes.md)
- [31. Buddy、Git 状态与 Workflow Observability](./31-buddy-git-and-workflow-observability.md)

### 协作型长期记忆

- [29. Team Memory Sync 与 Shared Repo Memory](./29-team-memory-sync-and-shared-repo-memory.md)

### 内部运行与评测控制

- [32. Harness 与 Eval Runtime](./32-harness-and-eval-runtime.md)

## 第五阶段专题簇：记忆与上下文算法深挖

这一组不是再补目录覆盖，而是专门深挖长会话治理里的算法、状态机和不变量。

### Session Memory 与历史裁剪

- [33. Session Memory 调度与并发控制](./33-session-memory-scheduling-and-concurrency.md)
- [34. History Snip、Replay 与 Projected View](./34-history-snip-and-replay-projection.md)

### 指令装配与文件视图

- [35. CLAUDE.md 加载算法与指令装配](./35-claude-md-loading-and-instruction-assembly.md)
- [38. ReadFileState、Context Cache 与 Partial View 机制](./38-read-file-state-and-context-cache-mechanics.md)

### 记忆策略与同步协议

- [36. Memory Taxonomy 与 Drift 防护](./36-memory-taxonomy-and-drift-prevention.md)
- [37. Agent Memory Snapshot 与 Sync Protocol](./37-agent-memory-snapshot-and-sync-protocol.md)

## 按目标直接进入

| 如果你想… | 先读 |
| --- | --- |
| 快速知道 Claude Code 是什么 | [01. 项目总览](./01-project-overview.md) |
| 从启动链路理解整体执行 | [03. 启动与主循环](./03-startup-and-main-loop.md) |
| 研究工具调用为什么不是普通 function calling | [05. 工具系统](./05-tool-system.md) |
| 研究上下文和长会话治理 | [07. QueryEngine 与上下文](./07-query-engine-and-context.md) |
| 研究 Anthropic 的方法论 | [15. Agent 设计理念研究](./15-agent-philosophy-and-anthropic-design.md) |
| 研究 prompt、记忆、压缩 | [17](./17-system-prompt-and-model-resolution.md)、[19](./19-context-compression-and-history-management.md)、[21](./21-memory-and-claude-md.md) |
| 研究 Claude Code 的协议层和宿主控制 | [22](./22-cli-structured-io-and-transports.md)、[28](./28-direct-connect-server-and-upstream-proxy.md) |
| 研究灰度、feature control 和 hooks | [24](./24-growthbook-analytics-and-feature-control.md)、[25](./25-hooks-and-runtime-extensibility.md) |
| 研究 harness、评测环境和内部控制层 | [32](./32-harness-and-eval-runtime.md) |
| 深挖记忆、上下文与文件视图算法 | [33](./33-session-memory-scheduling-and-concurrency.md)、[35](./35-claude-md-loading-and-instruction-assembly.md)、[38](./38-read-file-state-and-context-cache-mechanics.md) |

## 写作约定

- 结论优先来自源码可见事实。
- 研究型章节会显式区分“源码事实”和“设计归纳”。
- 文档中的 Mermaid 图是帮助理解结构与流程的图，不代表官方图纸。
- 早期主干章节编号保持不变；后续专题以连续编号追加，层级主要体现在入口、目录和导读结构中。
