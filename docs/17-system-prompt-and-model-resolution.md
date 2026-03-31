# 17. 系统提示词与模型决策

> 所属层级：第四层「Anthropic 在做什么」
>
> 建议前读：[15. Agent 设计理念研究](./15-agent-philosophy-and-anthropic-design.md)
>
> 建议后读：[19. 上下文压缩与历史治理](./19-context-compression-and-history-management.md) 或 [21. 记忆系统](./21-memory-and-claude-md.md)

## 研究问题

Anthropic 为什么要把 Claude Code 的 prompt 做成分层装配，而不是只写一个固定的 system prompt？

## 一句话结论

Claude Code 的 prompt 体系本质上不是人格设定，而是工作法编排系统；不同模式、角色和会话状态会决定模型“此刻应该以什么身份工作”。

## 这篇讲什么

这一章解释 Claude Code 最终到底把什么 prompt 发给模型，以及 session 最终到底选中了哪个模型。

## 如果你不看源码，只看这一章，应该记住什么

- Anthropic 主要用 prompt 来编排工作法，而不是塑造口吻。
- coordinator、agent、plan、proactive 等模式会直接改变 prompt 结构。
- 模型选择也不是独立层，它和 prompt 模式、provider 与订阅策略一起决定最终行为。

## Anthropic 的设计目标

从当前实现看，Anthropic 似乎想同时做到两件事：

- 保留一个稳定的 Claude Code 默认工作法。
- 在不同身份和模式下，局部替换或追加专门指令，而不是完全重写整个系统。

这会让 prompt 体系既有统一骨架，又能容纳 coordinator、agent、plan、proactive 这类特殊运行形态。

## 先给结论

Claude Code 的行为不是由一个固定 system prompt 决定，而是由一套分层装配逻辑决定：

- override prompt 可以整层替换
- coordinator prompt 可以替掉默认 prompt
- agent prompt 在普通模式下替换默认 prompt，在 proactive 模式下追加
- custom prompt / append prompt 再参与装配

模型选择也不是一个常量，而是 session override、CLI、环境变量、settings、订阅等级、provider 与 alias 共同决策的结果。

## 源码依据

- prompt 装配：[src/utils/systemPrompt.ts](../src/utils/systemPrompt.ts)
- 默认 prompt 常量：[src/constants/prompts.ts](../src/constants/prompts.ts)
- 模型解析与默认值：[src/utils/model/model.ts](../src/utils/model/model.ts)
- provider 差异：[src/utils/model/providers.ts](../src/utils/model/providers.ts)
- alias 与 picker 选项：[src/utils/model/aliases.ts](../src/utils/model/aliases.ts), [src/utils/model/modelOptions.ts](../src/utils/model/modelOptions.ts)

## Mermaid 图：system prompt 分层图

```mermaid
flowchart TD
    A["overrideSystemPrompt"] --> Z["最终 system prompt"]
    B["coordinator prompt"] --> Z
    C["agent prompt"] --> Z
    D["customSystemPrompt"] --> Z
    E["defaultSystemPrompt"] --> Z
    F["appendSystemPrompt"] --> Z
    A -.完全替换.-> Z
    B -.替换默认 prompt.-> Z
    C -.普通模式替换 / proactive 追加.-> Z
    D -.无 agent 时使用.-> Z
    F -.总是追加到尾部.-> Z
```

## Mermaid 图：模型决策流程图

```mermaid
flowchart TD
    A["/model 或 session override"] --> Z["最终 main loop model"]
    B["--model 启动参数"] --> Z
    C["ANTHROPIC_MODEL"] --> Z
    D["settings.model"] --> Z
    E["默认模型策略"] --> Z
    Z --> F["parseUserSpecifiedModel"]
    F --> G["provider 映射 / alias 展开 / 1M 变体"]
```

## prompt 的优先级是显式写死的

[src/utils/systemPrompt.ts](../src/utils/systemPrompt.ts) 的注释把优先级写得很清楚：

1. `overrideSystemPrompt`
2. coordinator prompt
3. agent prompt
4. `customSystemPrompt`
5. default prompt
6. `appendSystemPrompt` 作为尾部补充

这说明 Claude Code 不是“把所有 prompt 拼起来试试看”，而是维护一套明确的 prompt 覆盖关系。

## coordinator 和 agent 为何重要

`buildEffectiveSystemPrompt()` 里有两个关键分支：

- 如果 `COORDINATOR_MODE` 打开且当前不是 main-thread agent，就直接使用 coordinator prompt。
- 如果设置了 `mainThreadAgentDefinition`，则使用 agent prompt；在 proactive / KAIROS 模式下改为“默认 prompt + Custom Agent Instructions”。

这意味着 Anthropic 把“当前线程扮演什么工作身份”直接编码进 prompt 分层，而不是只靠运行时元数据。

## 模型选择的优先级

[src/utils/model/model.ts](../src/utils/model/model.ts) 里，`getUserSpecifiedModelSetting()` 与 `getMainLoopModel()` 给出了明确顺序：

1. session 内 `/model` 覆盖
2. 启动时 `--model`
3. `ANTHROPIC_MODEL`
4. saved settings
5. built-in default

同一文件还会在设置不在 allowlist 时直接忽略该 model。也就是说，模型选择不是单向用户控制，而是受策略约束。

## 默认模型不是固定给所有用户的

`getDefaultMainLoopModelSetting()` 表明默认模型取决于用户类型与订阅：

- ant 用户可走内部 override
- Max / Team Premium 默认更偏 Opus
- 其他用户默认更偏 Sonnet

这说明 Claude Code 的“默认模型”是商业与能力分层的一部分，而不是仓库内写死的唯一型号。

## provider 差异如何进入模型层

[src/utils/model/providers.ts](../src/utils/model/providers.ts) 说明 provider 至少分为：

- `firstParty`
- `bedrock`
- `vertex`
- `foundry`

而 [src/utils/model/configs.ts](../src/utils/model/configs.ts) 为同一个模型家族维护了不同 provider 的 canonical ID。也就是说，Claude Code 的 model abstraction 不只是“模型名字符串”，而是“同一逻辑模型在不同 provider 下的映射表”。

## alias 与 plan mode 的关系

[src/utils/model/aliases.ts](../src/utils/model/aliases.ts) 可确认支持：

- `sonnet`
- `opus`
- `haiku`
- `best`
- `sonnet[1m]`
- `opus[1m]`
- `opusplan`

同一个 `model.ts` 里还写了 `getRuntimeMainLoopModel()`：

- `opusplan` 在 `plan` 模式下会切到 Opus
- `haiku` 在 `plan` 模式下默认升级到 Sonnet

这说明 plan mode 不只是权限切换，也可能改变实际运行模型。

## 1M context 是模型决策的一部分

[src/utils/model/modelOptions.ts](../src/utils/model/modelOptions.ts) 明确区分普通模型和 `1M context` 变体，且会根据订阅、provider 与计费语义展示不同 option。当前快照里，长上下文已经是 picker 和默认策略中的正式分支，不是实验开关的附加参数。

## 对研究者的意义

如果你想研究 Claude Code 的行为，不拆 prompt 和 model 两层很容易误判：

- 同一个 agent 行为可能来自 prompt 身份差异，而不是模型差异。
- 同一个 prompt 表现差异也可能来自 provider 与 alias 展开后的模型差异。
- `plan`、coordinator、agent、proactive 这些模式会直接改变 prompt 组合方式。

## 这一章的工作结论

Claude Code 的推理入口不是“一个固定模型 + 一个固定 prompt”，而是“按权限模式、角色模式、provider 与用户配置动态决策的一套装配系统”。

## 延伸阅读

- [07-query-engine-and-context.md](./07-query-engine-and-context.md)
- [15-agent-philosophy-and-anthropic-design.md](./15-agent-philosophy-and-anthropic-design.md)
- [19-context-compression-and-history-management.md](./19-context-compression-and-history-management.md)
- [21-memory-and-claude-md.md](./21-memory-and-claude-md.md)
- [23. API Client、鉴权与 Provider 路由](./23-api-client-auth-and-provider-routing.md)
- [27. Output Styles 与 Response Shaping](./27-output-styles-and-response-shaping.md)
- [35. CLAUDE.md 加载算法与指令装配](./35-claude-md-loading-and-instruction-assembly.md)
