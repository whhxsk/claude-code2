# 43. Agent 组织学与 Anthropic 的工作模型

> 所属分卷：卷五「Anthropic Agent 设计研究」
>
> 建议前读：[15. Agent 设计理念研究](./15-agent-philosophy-and-anthropic-design.md) 或 [20. Coordinator、Swarm 与 Teammate 协作](./20-coordinator-swarm-and-teammate-collaboration.md)
>
> 建议后读：[13. 源码研究操作手册](./13-source-research-playbook.md)

## 研究问题

Anthropic 的 agent 设计为什么越来越像工程组织结构，而不是抽象多智能体框架？

## 一句话结论

Claude Code 里的 agent 体系背后真正稳定的设计语言不是“多智能体自治”，而是“团队组织学”：谁该继承上下文，谁该 fresh start，谁该综合，谁该验证，谁该审批，都被写进 prompt、任务协议和团队结构里。

## 这篇讲什么

这一章不是再解释某个单一模块，而是把前面分散的几条线收束起来：

- fork 与 fresh subagent 的不同角色
- coordinator 作为 team lead
- verification 的独立职责
- teammate 与 leader approval
- 汇报、综合与继续交办的契约

## 如果你不看源码，只看这一章，应该记住什么

- Anthropic 不是在追求“完全自治 agent 社会”，而是在追求“受控工程团队”。
- Claude Code 的核心角色不是 super-agent，而是 coordinator + workers 的组织结构。
- 最重要的能力不是让每个 agent 都更强，而是让组织分工更稳定。

## 源码依据

- coordinator prompt：[src/coordinator/coordinatorMode.ts](../src/coordinator/coordinatorMode.ts)
- agent tool prompt：[src/tools/AgentTool/prompt.ts](../src/tools/AgentTool/prompt.ts)
- swarm / teammate：[src/utils/swarm/](../src/utils/swarm/)
- agent runtime：[src/tools/AgentTool/AgentTool.tsx](../src/tools/AgentTool/AgentTool.tsx)

## Mermaid 图：Anthropic agent 组织模型图

```mermaid
flowchart TD
    A["User"] --> B["Coordinator / Lead"]
    B --> C["Research worker"]
    B --> D["Implementation worker"]
    B --> E["Verification worker"]
    B --> F["Fork child"]
    C --> B
    D --> B
    E --> B
    F --> B
    D -.需要权限.-> G["Leader approval / permission bridge"]
    E -.独立审查.-> B
```

## Anthropic 在这里想解决什么

多 agent 系统真正难的地方，从来不是“能不能多开几个模型”，而是：

- 如何避免重复劳动
- 如何避免实现者自己给自己验收
- 如何让主线程保持综合能力
- 如何让 agent 之间的上下文关系稳定可预测

Claude Code 给出的答案，是把这些关系做成组织结构。

## fork 与 fresh subagent 其实对应两种组织角色

fork child 更像“你的上下文分身”：

- 继承当前背景
- 共享 prompt cache
- 目标是把噪声移出主上下文

fresh subagent 更像“一个新进场的专业同事”：

- 需要完整 briefing
- 依赖角色 definition
- 适合独立视角

这说明 Anthropic 并不把所有 delegation 都看成同一件事，而是区分“上下文分叉”和“组织分工”。

## coordinator 的角色更像工程经理

[src/coordinator/coordinatorMode.ts](../src/coordinator/coordinatorMode.ts) 的 prompt 非常能说明问题。它反复强调：

- 自己负责 synthesis
- 研究、实现、验证可委派
- 不允许把理解工作再次甩给 worker
- worker 的结果不是用户对话，而是内部信号

这几条组合起来，几乎就是“技术负责人 / 工程经理”的行为描述。

## verification worker 说明 Anthropic 不信任自证

Anthropic 在 verification 上的设计非常清晰：

- verifier 要 fresh eyes
- verifier 要尝试找错，而不是确认存在
- verifier 和 implementer 不应共享同一认知路径

这本质上是职责分离原则，而不是多模型并发技巧。

## leader approval 暴露了怎样的团队边界

swarm 里的 permission bridge、mailbox、leader approval 说明 Anthropic 的多 agent 不是全自治联盟，而是带中心化审批的团队结构：

- teammate 可以工作
- 但某些决定要上收给 leader

这和企业组织里的授权边界非常相似。

## flat roster 与“不要让 teammate 再生 teammate”意味着什么

`AgentTool.tsx` 里直接限制 teammate 不要再继续生成 teammate，因为 team roster 是 flat 的。这个限制非常重要，因为它揭示了 Anthropic 对多 agent 复杂度的态度：

- 可以有并行
- 可以有层次
- 但不要无限层级嵌套

这是一种很明显的复杂度控制哲学。

## 汇报契约为什么也属于组织设计

无论是 agent tool prompt、fork boilerplate 还是 coordinator mode，都非常强调：

- 结果要简洁
- 事实优先
- 主线程再综合后告诉用户

这说明 Anthropic 并不追求 agent 之间进行丰富对话，而是追求结构化工作汇报。agent 被设计成同事，不是聊天室角色。

## 这和很多通用 agent 框架的差别

常见 agent 框架更强调：

- agent 能否自治规划
- agent 之间如何互相对话
- agent 之间如何自发协商

Claude Code 更强调：

- 主线程负责综合
- worker 负责执行具体角色
- 验证单独分工
- 权限可回到 leader
- context economics 要被控制

它更像一套工程组织 runtime，而不是通用 multi-agent sandbox。

## 对 Anthropic agent 研究意味着什么

如果要用一句研究判断来概括：

Anthropic 在 Claude Code 里最深的创新，可能不是“发明了更多 agent 角色”，而是把 prompt、权限、记忆、背景任务和协作协议统一成一套组织行为模型。

这也是为什么很多看起来分散的细节，最后都指向同一种工作法：

- 先综合，再派工
- 让独立视角做验证
- 控制上下文污染
- 让 leader 保持最终责任

## 这篇的工作结论

Claude Code 里的 agent 设计越来越不像“很多聪明体同时行动”，而更像“一个有纪律的工程团队在运行”。这大概是 Anthropic 在 agent 产品化上最有辨识度的路线。

## 延伸阅读

- [15-agent-philosophy-and-anthropic-design.md](./15-agent-philosophy-and-anthropic-design.md)
- [20-coordinator-swarm-and-teammate-collaboration.md](./20-coordinator-swarm-and-teammate-collaboration.md)
- [39-forking-subagents-and-context-economics.md](./39-forking-subagents-and-context-economics.md)
- [42-agent-definition-loading-and-availability.md](./42-agent-definition-loading-and-availability.md)
