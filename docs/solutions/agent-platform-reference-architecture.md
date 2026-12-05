# Agent 平台参考架构

状态：初稿，适合作为讨论基线
更新日期：2026-12-05

## 目标

为多个 Agent、模型和企业工具提供一套可逐步演进的平台边界：Agent 间通过 A2A 协作，Agent 对工具/数据使用 MCP 或受控 API，模型通过独立推理服务提供能力；平台负责运行时、安全、状态和可观测性。

## 参考结构

```text
用户 / 产品 / 上层工作流
             |
       入口与策略层
             |
     Agent Runtime / Orchestrator
       |                 |
       | A2A             | MCP / 受控 API
       v                 v
 外部或专业 Agent       工具与企业数据
       |
       +------ Agent 调用模型服务 ------+
                                       |
                            推理 API / Model Gateway
                                       |
                          CPU / GPU 推理工作负载

横向平台能力：任务状态与队列、身份与授权、密钥管理、审计、
日志/指标/分布式追踪、评测、限流、重试、成本归因与租户隔离。
```

## 组件职责

| 组件 | 职责 | 关键设计问题 |
| --- | --- | --- |
| Agent Runtime / Orchestrator | 执行单 Agent 流程，管理会话、任务、超时、重试和人工审核 | 任务状态放在哪里；如何取消、幂等和恢复 |
| A2A 接入层 | Agent Card 发现、远程任务委托、状态/结果处理、协议版本兼容 | 信任如何建立；如何约束可调用 Agent 与任务范围 |
| 工具接入层 | 通过 MCP 或业务 API 接入工具和数据 | 工具权限、凭据下发、输入输出验证和审计 |
| Model Gateway / 推理服务 | 路由到模型版本，提供推理接口、限流和用量统计 | 多模型路由、隔离、流式输出、延迟和成本目标 |
| 推理运行层 | 部署模型工作负载并分配 CPU/GPU 资源 | 冷启动、容量、显存、扩缩容信号和故障恢复 |
| 可观测与评测 | 关联一次用户请求跨 Agent、工具和模型调用的 trace，并记录质量/成本 | Trace/会话标识传播、敏感数据脱敏和评测集治理 |

## 请求流程

1. 入口层验证用户身份、租户和策略，生成贯穿整个请求的 trace 标识。
2. Orchestrator 选择本地流程或远程 Agent。跨独立 Agent 的委托使用 A2A，并根据任务状态处理同步返回、流式更新或稍后完成的任务。
3. Agent 按最小权限调用 MCP 工具或受控业务 API；敏感操作可要求人工批准。
4. Agent 通过 Model Gateway 调用模型推理服务；模型服务与 Agent 运行时分别扩缩容。
5. Orchestrator 收集结果/artifacts，执行必要的校验和质量检查，再返回用户。
6. 每个边界记录可关联的状态、耗时、错误和成本数据；避免默认持久化不必要的原始提示或敏感内容。

## 落地顺序建议

1. 先明确单个业务用例的成功指标、权限边界、延迟与成本预算。
2. 建立一个 Agent runtime、一个模型服务入口、工具权限和端到端 tracing。
3. 对确实需要跨进程/团队/供应商协作的 Agent，再接入 A2A，并验证 Agent Card、认证授权、任务生命周期、超时和故障处理。
4. 根据真实负载选择推理部署和扩缩容策略；使用队列、并发或模型运行指标，而不是只看 CPU 利用率。
5. 通过离线评测和线上观测验证新增 Agent 是否改善任务成功率、总延迟或单位任务成本。

## 主要风险与决策点

- **协议不等于信任**：A2A 能描述互操作，不会自动解决 Agent 身份、授权、数据治理或供应商信任；接入时需要独立的认证与策略层。
- **异步任务复杂度**：任务可能运行较久或跨服务重试，需要定义状态持久化、幂等键、取消语义、超时和补偿行为。
- **级联延迟与成本**：多 Agent 委托会增加模型调用、网络往返和失败面；需要限制委托深度、预算和并发。
- **观测完整性**：如果 trace/context 在 A2A、MCP 和模型调用间丢失，就难以定位质量和成本问题。
- **弹性策略依负载而定**：Scale-to-zero 能节省空闲资源，但可能增加冷启动延迟；常驻副本能降低延迟但提高成本。

## 尚待具体业务确定

- Agent 是否跨组织/供应商边界，还是仅由同一服务团队维护。
- 任务是否要求长时间运行、人工审批、断点恢复或强审计。
- 模型部署形态、GPU 类型、峰值并发、延迟目标和预算。
- Agent Card 发布与发现机制、身份提供方及跨租户授权模型。

## 来源

- Agent2Agent Protocol, Specification（Agent Card、任务与消息模型、传输交互）：https://a2a-protocol.org/v0.2.6/specification/ （检索日期：2026-12-05）
- A2A Project, `docs/index.md`（A2A 与 MCP 的职责互补）：https://github.com/a2aproject/A2A/blob/main/docs/index.md （检索日期：2026-12-05）
- Model Context Protocol, Welcome to the MCP Blog（MCP 的工具、数据与上下文连接定位）：https://blog.modelcontextprotocol.io/posts/welcome-to-mcp-blog/ （页面日期：2025-07-02；检索日期：2026-12-05）
- KServe, Inference Protocol V2（模型服务的数据面接口与健康检查）：https://kserve.github.io/website/docs/next/concepts/architecture/data-plane/v2-protocol （检索日期：2026-12-05）
- KServe, Autoscaling for Generative Inference（推理服务扩缩容配置参考）：https://kserve.github.io/website/docs/model-serving/generative-inference/autoscaling （检索日期：2026-12-05）
