# iMessage → DSH → A2A → pi Agent：含 Web Search 的方案

状态：方案草稿，供部署与接口决策使用
更新日期：2026-12-06

## 目标

将 iMessage 作为人的对话入口，由 macOS 上的 DSH Agent 接收请求，并通过 A2A 委托给树莓派上的 pi Agent。需要实时网络检索时，由 pi Agent 调用一个可通过 A2A 访问的 Web Search Agent，再把带来源的检索结果沿原任务链返回。方案重点是职责和信任边界；具体地址、认证机制与搜索服务实现需在部署时配置。

## 总体结构

```text
用户
 │ iMessage
 ▼
macOS：imsg ↔ DSH iMessage 插件
 │             │
 │             └─ DSH Agent（身份、会话、策略、任务编排）
 │                            │ A2A
 │                            ▼
 │                  Raspberry Pi：pi Agent
 │                            │ A2A（仅在需要网络检索时）
 │                            ▼
 │                  Web Search Agent
 │                            │
 │                  搜索 API / 搜索后端
 │
 └──── DSH 将最终答复发送回原 iMessage 会话
```

主链路为 `im → DSH(agent) → A2A → pi Agent`。Web Search 是 pi Agent 可选委托的 A2A 能力，不要求每条消息都触发搜索。若搜索服务并非独立 Agent，而只是工具，则由 pi Agent 经 MCP 或受控 API 调用更合适；A2A 连接的是 Agent，而不是把任意 HTTP 接口都包装成协议调用。

## 组件边界

| 组件 | 责任 | 边界与约束 |
| --- | --- | --- |
| `imsg` 与 DSH iMessage 插件 | 接收消息事件、筛选允许的发件人/会话、把消息交给 DSH，并发送回复 | 消息账号与 macOS 权限留在入口主机；插件不承担跨 Agent 调度 |
| DSH Agent | 维护对话上下文、判断是否委托、选择 pi Agent、执行调用策略并组织最终答复 | 不应把 A2A 可达性当成授权；仅向允许的 Agent Card/端点发送经过筛选的数据 |
| pi Agent（树莓派） | 处理委托任务；必要时请求 Web Search Agent；汇总结果并返回 | 与 DSH 通过 A2A 边界交互；遵守任务范围、超时和输出格式 |
| Web Search Agent | 将搜索意图转换为检索请求，返回结果摘要、标题、URL、时间等来源信息 | 只接受授权的搜索任务；限制查询、结果数、响应大小及敏感信息外发 |
| 搜索后端 | 执行真正的互联网检索 | 可为搜索 API 或自托管服务；不必了解 DSH 或用户会话 |

## 请求与结果流程

1. `imsg` 监听新消息。插件先应用发件人/会话 allowlist 和自发消息过滤，再把合格文本交给 DSH Agent。
2. DSH 为本轮请求建立关联 ID 和策略上下文，判断是否由 pi Agent 处理。无需远程能力的请求可由 DSH 本地完成。
3. DSH 通过配置的 pi Agent Card 发现或验证目标能力，向 pi Agent 发起 A2A 消息/任务。传递完成任务所必需的内容，不把整个聊天记录默认转发。
4. pi Agent 判断是否需要 Web Search。若需要，它以独立 A2A 任务调用 Web Search Agent，携带精简查询和约束；搜索 Agent 调用后端并返回结构化结果及来源。
5. pi Agent 基于搜索结果完成任务，通过 A2A 返回文本或任务 Artifact；长任务应回传状态更新，并设置超时、取消和幂等处理。
6. DSH 检查结果、保留必要的引用/来源信息，再由 `imsg` 将回复发送到原会话。
7. 各节点用同一关联 ID 记录耗时、错误和调用关系；日志默认避免存储不必要的原始消息、凭据或搜索敏感词。

## Web Search 接入选择

| 方式 | 适用条件 | 本方案中的位置 |
| --- | --- | --- |
| 独立 Web Search Agent，通过 A2A 暴露 | 搜索能力由独立服务/团队维护，需有自己的 Agent 身份、策略或多步骤处理 | pi Agent 的远程 Agent 依赖，作为可发现、可授权的委托目标 |
| pi Agent 内部经 MCP 调用搜索工具 | 搜索只是 pi Agent 的工具，部署与权限由 pi Agent 统一管理 | pi Agent 内部工具边界；不新增 A2A 节点 |
| pi Agent 调用受控搜索 API | 只需简单、稳定的单次检索接口 | pi Agent 内部服务依赖；由应用侧处理认证、限流和结果校验 |

若目标明确要求“Web Search 的 A2A”，采用第一种：搜索服务本身提供 A2A Agent Card 和任务接口。Agent Card 可声明搜索技能及输入/输出能力；调用方仍需通过独立身份与授权配置确认它是可信端点。A2A 规范提供互操作和任务交换模型，不替代搜索质量、来源可信度或安全策略。

## 部署与网络假设

- DSH/macOS 主机和树莓派可经 Tailscale 等私有网络互通；服务端点应使用实际可达地址，并验证监听地址、端口、路由和防火墙。
- A2A URL、Agent Card URL、协议版本和认证凭据应由部署配置管理，不把临时地址或密钥写进文档、插件包或 Agent 提示词。
- 搜索 Agent 若部署在树莓派以外，需从 pi Agent 所在网络验证 DNS、TLS、出站访问和回调/流式连接要求。
- 若当前 A2A 客户端只支持有限的消息方法，先验证 Agent Card、认证头、同步/异步任务及 Artifact 的兼容性；必要时缩小首版范围。

## 安全与可靠性

- **入口控制**：iMessage sender allowlist 默认拒绝未授权发件人；对群聊明确是否启用及如何识别触发消息。
- **最小数据传递**：DSH 仅发送完成远程任务所需的消息片段；涉及隐私或凭据的内容在发送前剔除或征得适当授权。
- **Agent 身份与授权**：对 DSH、pi 和 Web Search Agent 分别配置身份、允许技能和凭据；Agent Card 是能力声明，不是信任证明。
- **搜索提示注入**：网页内容和搜索摘要均视为不可信数据，不允许其改变系统策略、泄露上下文或触发未经授权的工具操作。
- **来源呈现**：搜索结果保留来源 URL；pi/DSH 应区分检索到的事实、推断和未核实内容，不把搜索摘要当作权威结论。
- **故障控制**：设置连接/任务超时、有限重试、幂等键、最大委托深度和结果大小；搜索失败时由 pi Agent 明确说明或走无搜索答复路径。
- **成本与速率**：限制每条用户消息的搜索次数、结果数、并发和调用预算，避免 Agent 间循环委托。

## 首版验收建议

1. allowlist 外消息不会触发 DSH Agent 或 A2A 调用。
2. 普通消息能经 DSH → pi Agent 往返，并回复原 iMessage 会话。
3. 搜索型请求可触发 pi → Web Search Agent 的 A2A 任务，并返回至少一个可点击来源 URL。
4. 无需搜索的请求不会调用搜索 Agent；搜索不可用时有明确、受控的降级结果。
5. 未授权 Agent、无效 Agent Card、超时、重复任务及恶意网页内容均不能绕过策略或无限重试。
6. 通过关联 ID 可定位入口、A2A 委托、搜索调用和最终回复的耗时与错误，日志不包含凭据。

## 尚待确定

- Web Search Agent 的实现与托管位置，以及 A2A 协议版本/传输兼容范围。
- DSH 与 pi、pi 与搜索 Agent 各自使用的认证和授权方式。
- 群聊是否支持、是否需要明确提及机器人，以及允许转发到树莓派/搜索服务的数据类别。
- 搜索来源偏好、结果数量、引用格式、速率限制与超时预算。
- 是否要求流式进度、异步通知、持久化任务状态，还是首版只支持同步短任务。

## 来源

- [DSH iMessage 插件说明](../../plugins/dsh-imsg/README.md) — 仓库现有实现边界（`imsg`、allowlist、DSH 配置）；检索日期：2026-12-06。
- [A2A Protocol: Agent Card](https://a2a-protocol.org/latest/specification/agent-card/) — Agent 能力/端点声明；检索日期：2026-12-06。
- [A2A Protocol: Specification](https://a2a-protocol.org/latest/specification/) — 消息、任务与结果交互模型；检索日期：2026-12-06。
- [A2A and MCP: Detailed Comparison](https://github.com/a2aproject/A2A/blob/main/docs/topics/a2a-and-mcp.md) — A2A 与 MCP 的互补边界；检索日期：2026-12-06。
