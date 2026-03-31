# 21. 记忆系统：CLAUDE.md、Session Memory 与 Agent Memory

> 所属层级：第四层「Anthropic 在做什么」
>
> 建议前读：[17. 系统提示词与模型决策](./17-system-prompt-and-model-resolution.md) 或 [19. 上下文压缩与历史治理](./19-context-compression-and-history-management.md)
>
> 建议后读：[16. 会话持久化与恢复机制](./16-session-persistence-and-recovery.md) 或 [13. 源码研究操作手册](./13-source-research-playbook.md)

## 研究问题

Anthropic 在 Claude Code 里到底把“记忆”做成了什么？它和 prompt、上下文压缩、会话恢复分别是什么关系？

## 一句话结论

Claude Code 的记忆不是单一 memory blob，而是三套并行机制：工作区指令记忆、会话摘要记忆、agent 持久记忆；它们共同服务于长期任务，而不是彼此替代。

## 这篇讲什么

这一章专门解释 `CLAUDE.md`、session memory、agent memory、snapshot memory 和 memdir 的关系，让读者不看源码也能理解 Anthropic 的“长期任务记忆观”。

## 如果你不看源码，只看这一章，应该记住什么

- `CLAUDE.md` 更像工作区规则与偏好，不是聊天历史。
- session memory 更像当前会话的滚动笔记，不是长期人格档案。
- agent memory 是按 agent 身份持久化的经验层，且有 user/project/local 三种范围。
- compact 和 memory 不是同一件事：compact 解决上下文容量，memory 解决长期可持续性。

## Anthropic 在这里想做什么

从当前快照看，Anthropic 似乎不相信“把所有重要信息都塞回上下文窗口”是长期可行的。Claude Code 的记忆设计更像是在解决三个不同问题：

- 工作区里有哪些稳定规则，模型应该长期遵守。
- 当前会话进行到哪里了，哪些关键信息以后还会继续用到。
- 某个 agent 角色跨会话应该记住什么经验。

这三个问题如果混在一起，系统会很快变得混乱：有些信息应该进 prompt，有些应该进会话摘要，有些应该属于 agent 的长期积累。Claude Code 选择把它们拆开。

## Mermaid 图：Claude Code 记忆分层图

```mermaid
flowchart TD
    A["工作区记忆"] --> A1["CLAUDE.md / .claude/CLAUDE.md / rules"]
    B["会话记忆"] --> B1["Session Memory markdown"]
    C["Agent 记忆"] --> C1["user / project / local agent memory"]
    A1 --> D["getUserContext"]
    B1 --> E["compact / session recovery / 长会话延续"]
    C1 --> F["agent system prompt"]
```

## 源码依据

- `CLAUDE.md` 发现与加载：[src/utils/claudemd.ts](../src/utils/claudemd.ts)
- 上下文装配：[src/context.ts](../src/context.ts)
- session memory：[src/services/SessionMemory/sessionMemory.ts](../src/services/SessionMemory/sessionMemory.ts)
- agent memory：[src/tools/AgentTool/agentMemory.ts](../src/tools/AgentTool/agentMemory.ts)
- agent memory snapshot：[src/tools/AgentTool/agentMemorySnapshot.ts](../src/tools/AgentTool/agentMemorySnapshot.ts)
- memory 目录扫描：[src/memdir/memoryScan.ts](../src/memdir/memoryScan.ts)

## `CLAUDE.md` 是什么

[src/utils/claudemd.ts](../src/utils/claudemd.ts) 直接给出了内存文件加载顺序：

1. managed memory
2. user memory
3. project memory
4. local memory

同一文件还明确：

- 项目目录会向上遍历查找
- 越接近当前目录优先级越高
- 支持 `@include` 指令
- 文件 closer to cwd 会更晚加载，也就更高优先

这说明 `CLAUDE.md` 在 Claude Code 里不是一个普通说明文件，而是正式参与上下文装配的“工作区指令层”。

## 为什么 `CLAUDE.md` 不等于 session memory

`CLAUDE.md` 更像环境规则、团队偏好和代码库约束。它通常来自磁盘上的稳定文档，并在 `getUserContext()` 中进入上下文。

session memory 则完全不同。[src/services/SessionMemory/sessionMemory.ts](../src/services/SessionMemory/sessionMemory.ts) 注释直接说它会自动维护一个 markdown 文件，用 forked subagent 周期性抽取当前对话中的关键信息。

所以：

- `CLAUDE.md` 讲“你应该如何在这个仓库里工作”。
- session memory 讲“这个会话已经发展到了哪里”。

## session memory 具体在做什么

从 `sessionMemory.ts` 可以确认：

- 它是后台周期性运行的。
- 触发条件与 token 增长、tool call 数量、自然停顿点有关。
- 它会创建或维护专门的 session memory markdown 文件。
- 它使用 forked subagent 更新记忆，不阻塞主会话。

这表明 Anthropic 对 session memory 的定位不是“随手记几条 note”，而是长期会话的后台维护机制。

## agent memory 和 session memory 的差别

[src/tools/AgentTool/agentMemory.ts](../src/tools/AgentTool/agentMemory.ts) 把 agent memory 明确区分为三种 scope：

- `user`
- `project`
- `local`

而且它会按 agent type 单独分目录，形成 `Persistent Agent Memory` prompt。

这说明 agent memory 不是“当前会话的总结”，而是“某个 agent 角色跨会话的长期经验层”。它服务的是 agent 身份，而不是某一次具体对话。

## 为什么还需要 snapshot

[src/tools/AgentTool/agentMemorySnapshot.ts](../src/tools/AgentTool/agentMemorySnapshot.ts) 展示了另一层设计：项目级 snapshot 可以初始化本地 agent memory，也可以在 snapshot 更新后提示覆盖或同步。

这表明 Anthropic 已经考虑到一个现实：

- agent memory 既可能是个人的
- 也可能需要从项目共享版本中拉取初始知识

换句话说，记忆本身也有“同步与继承”的问题。

## memdir 在这里扮演什么角色

[src/memdir/memoryScan.ts](../src/memdir/memoryScan.ts) 说明系统会扫描 memory 目录中的 markdown 记忆文件，读取 frontmatter、类型和描述，再构造成 manifest。

这意味着记忆不只是单文件入口，而是开始演化为一个“可检索的记忆目录”。Claude Code 不是只会塞一份 MEMORY.md，而是准备把多条记忆当成可选择、可注入的工作材料。

## 为什么 compact 不等于 memory

这点很容易混淆，但 Claude Code 其实分得很清楚：

- compact 解决上下文窗口太长的问题。
- session memory 解决当前会话长期延续的问题。
- agent memory 解决 agent 跨会话积累经验的问题。
- `CLAUDE.md` 解决工作区规则与偏好注入的问题。

如果把它们混为一谈，就会误以为“做了 compact 就等于有记忆”。实际上 compact 更多是在保容量，memory 才是在保长期连续性。

## 这套设计透露出的 Anthropic 思路

从这套分层看，Anthropic 似乎在有意避免两种坏设计：

- 把所有长期信息都塞回一次性 prompt。
- 把所有“记忆”都混成一种不分层的历史摘要。

Claude Code 选择的方向更接近：

- 规则记忆独立
- 会话记忆独立
- agent 记忆独立
- 压缩机制独立

这是一个很工程化的长期任务记忆模型。

## 你真正应该记住的点

- `CLAUDE.md` 是规则和环境层记忆。
- session memory 是当前会话的滚动工作笔记。
- agent memory 是按 agent 身份长期保存的经验。
- memory 和 compact 互补，但不互相替代。

## 这一章的工作结论

Claude Code 的记忆系统体现出的不是“给模型一个 memory 字段”，而是把长期规则、会话连续性和 agent 经验分别建模。对研究 Anthropic 来说，这比单纯讨论“是否有记忆”更重要。

## 延伸阅读

- [07-query-engine-and-context.md](./07-query-engine-and-context.md)
- [19-context-compression-and-history-management.md](./19-context-compression-and-history-management.md)
- [15-agent-philosophy-and-anthropic-design.md](./15-agent-philosophy-and-anthropic-design.md)
- [29. Team Memory Sync 与 Shared Repo Memory](./29-team-memory-sync-and-shared-repo-memory.md)
- [32. Harness 与 Eval Runtime](./32-harness-and-eval-runtime.md)
- [35. CLAUDE.md 加载算法与指令装配](./35-claude-md-loading-and-instruction-assembly.md)
- [36. Memory Taxonomy 与 Drift 防护](./36-memory-taxonomy-and-drift-prevention.md)
- [37. Agent Memory Snapshot 与 Sync Protocol](./37-agent-memory-snapshot-and-sync-protocol.md)
- [42. Agent Definition 加载与可用性](./42-agent-definition-loading-and-availability.md)
