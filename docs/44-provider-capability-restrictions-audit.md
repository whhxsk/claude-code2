# 44. Provider 能力限制审计

> 所属专题簇：控制、扩展与灰度治理
>
> 建议前读：[23. API Client、鉴权与 Provider 路由](./23-api-client-auth-and-provider-routing.md)
>
> 建议后读：[45. Telemetry、Analytics 与上报规则审计](./45-telemetry-and-reporting-rules-audit.md)

## 研究问题

Claude Code 对不同 provider 到底有哪些明确的能力限制，这些限制更像兼容性边界、产品策略，还是对其他 LLM 的刻意干扰？

## 一句话结论

当前源码没有表现出“故意干扰除 Claude 外其他 LLM”的直接逻辑；更准确的事实是，Claude Code 本身就是面向 Anthropic/Claude 家族的客户端，不同 provider 之间存在大量正式编码的能力限制，其中大部分属于产品策略和接入差异，而不是反竞争式干扰。

## 这篇讲什么

这一章把源码里和 provider 相关的限制逐项列出来，帮助读者区分三类情况：

- 架构边界：这套系统本来就不打算接其他模型家族
- 产品策略限制：同属 Claude 家族，但不同 provider 能力不同
- 误读风险：容易被误判成“故意打压其他模型”的地方

## 如果你不看源码，只看这一章，应该记住什么

- Claude Code 不是 OpenAI/Gemini/Claude 的统一路由器，它本身就是 Claude runtime。
- 所谓 provider 差异，主要是 `firstParty / bedrock / vertex / foundry` 这四种 Claude 接入面之间的差异。
- 代码里确实有不少对 3P provider 的限制，但大多是 beta、实验、服务面和产品能力上的限制，不是“检测到别家模型就故意破坏”。

## 源码依据

- provider 解析：[src/utils/model/providers.ts](../src/utils/model/providers.ts)
- API client 装配：[src/services/api/client.ts](../src/services/api/client.ts)
- beta 与能力判断：[src/utils/betas.ts](../src/utils/betas.ts)
- 3P capability override：[src/utils/model/modelSupportOverrides.ts](../src/utils/model/modelSupportOverrides.ts)
- policy limits 资格判断：[src/services/policyLimits/index.ts](../src/services/policyLimits/index.ts)
- 命令可见性：[src/commands.ts](../src/commands.ts)

## Mermaid 图：Provider 限制分层图

```mermaid
flowchart TD
    A["Claude Code provider model"] --> B["架构边界\n只接 Claude family"]
    A --> C["能力限制\nbetas / auto mode / structured outputs"]
    A --> D["服务面限制\npolicy limits / managed settings / team services"]
    A --> E["界面限制\n部分命令与入口只在特定 auth 或 provider 可见"]
    C --> F["firstParty / foundry / bedrock / vertex 行为分化"]
    D --> F
    E --> F
```

## 第一层限制：它根本不是多 LLM 路由器

[src/utils/model/providers.ts](../src/utils/model/providers.ts) 里 provider 只有：

- `firstParty`
- `bedrock`
- `vertex`
- `foundry`

这说明 Claude Code 的“多 provider”不是 OpenAI、Gemini、Claude 混路由，而是 Claude 模型通过不同基础设施接入。

[src/services/api/client.ts](../src/services/api/client.ts) 里构造的 client 也都是 Anthropic SDK 的不同变体，而不是异构 LLM SDK。

这里最重要的判断是：`不支持其他模型家族` 和 `故意干扰其他模型家族` 不是一回事。当前源码更符合前者。

## 第二层限制：结构化输出只对 firstParty / foundry 开

[src/utils/betas.ts](../src/utils/betas.ts) 的 `modelSupportsStructuredOutputs()` 明确写了：

- `firstParty` 支持
- `foundry` 支持
- `bedrock` / `vertex` 直接返回 `false`

注释也写得很直白：不是 Claude 模型不支持，而是“not Bedrock/Vertex yet”。

这类限制更像 provider rollout 差异，而不是反其他模型逻辑。

## 第三层限制：auto mode 外部只允许 firstParty

同一文件里的 `modelSupportsAutoMode()` 更严格：

- 外部用户在 launch 时仅 `firstParty` 允许
- 注释直接说明原因是 `PI probes not wired for Bedrock/Vertex/Foundry yet`
- GrowthBook override 也不能绕过这个 provider 限制

这说明 auto mode 被当成一个安全/评测耦合能力，而不是纯模型能力。

## 第四层限制：实验 beta 和 global cache scope 有 first-party 偏置

在 [src/utils/betas.ts](../src/utils/betas.ts) 里还能看到：

- `shouldIncludeFirstPartyOnlyBetas()` 只对 `firstParty` 和 `foundry` 开
- `shouldUseGlobalCacheScope()` 只对 `firstParty` 开

其中 global cache scope 的注释说明得很清楚：Foundry 之所以排除，不是技术上完全不能做，而是 rollout experiment 没覆盖它。

这类限制的本质是“实验/产品治理约束”，不是模型互相打压。

## 第五层限制：3P provider 允许用环境变量覆盖能力

[src/utils/model/modelSupportOverrides.ts](../src/utils/model/modelSupportOverrides.ts) 很关键，因为它说明：

- 对 `firstParty` 不走这套 override
- 对非 `firstParty`，可以通过 `ANTHROPIC_DEFAULT_*_MODEL_SUPPORTED_CAPABILITIES` 环境变量声明 capability

这说明 3P provider 不是被硬编码为永远弱化；相反，系统还预留了手动声明 3P 能力的路径。

这点反而削弱了“故意干扰其他接入”的猜想。

## 第六层限制：部分 Anthropic 自有服务只对 first-party API 面开放

[src/services/policyLimits/index.ts](../src/services/policyLimits/index.ts) 明确要求：

- provider 必须是 `firstParty`
- base URL 必须是 first-party Anthropic URL

否则连 policy limits endpoint 都不会访问。

同类限制还出现在 remote managed settings、team memory sync 这些 Anthropic 自有服务面里。它们的语义不是“把别家模型弄坏”，而是“Anthropic 的自家控制面只服务于 Anthropic 自家 API 面”。

## 第七层限制：部分命令和入口会按 provider / auth 隐藏

[src/commands.ts](../src/commands.ts) 的可用性判断会区分：

- `claude-ai`
- `console`
- `enterprise`
- `remote`

这会影响某些命令是不是显示出来。效果上看，确实会让不同 provider / auth 用户看到的界面不一样；但这属于产品面裁剪，不是模型干扰。

## 哪些看起来像“限制”，但不该误读成“恶意干扰”

- `firstParty` 才能用某些 beta
- `bedrock` / `vertex` 不支持部分高级能力
- 自有服务端点不对 custom base URL / 3P provider 开放
- Datadog 不记录 3P provider 事件

这些都说明 Claude Code 对不同接入面存在明显分层，但没有直接证据说明它在“故意让别的 LLM 表现更差”。

## 文档判断

如果用审计语言描述，当前源码里更接近这三个结论：

- `已证实`：Claude Code 只围绕 Claude family 设计
- `已证实`：不同 Claude provider 之间存在大量产品级能力限制
- `未证实`：存在专门针对 OpenAI / Gemini / 其他 LLM 的破坏性逻辑

所以研究时更准确的表述应该是：这是一个 Anthropic-first 的 Claude runtime，而不是一个故意打压异构 LLM 的多模型平台。

## 你真正应该记住的点

- 这里的 provider 差异，是 Claude 家族内部接入面的差异，不是跨 LLM 家族战争。
- 源码确实有很多 first-party 偏置，但大多能被解释为 rollout、beta、安全探针和自家服务边界。
- 目前没有看到“检测到其他 LLM 后故意让它失败”的直接代码证据。

## 延伸阅读

- [23. API Client、鉴权与 Provider 路由](./23-api-client-auth-and-provider-routing.md)
- [24. GrowthBook、Analytics 与 Feature Control](./24-growthbook-analytics-and-feature-control.md)
- [45. Telemetry、Analytics 与上报规则审计](./45-telemetry-and-reporting-rules-audit.md)
