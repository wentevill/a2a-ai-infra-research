# A2A 与 AI Infra：概念基线

检索日期：2026-12-05

## A2A 是什么

A2A（Agent2Agent）是用于不同 Agent 系统之间发现能力、委托任务、跟踪任务状态和交换结果的开放协议。A2A 的核心对象包括 Agent Card、Message、Task 和 Artifact；其交互可以是同步请求、流式更新或异步通知。Agent Card 描述 Agent 的身份、能力和通信入口，任务生命周期则使调用方能够跟踪正在执行或已完成的工作。

## AI infra 是什么

AI infra 是运行 AI 应用和 Agent 的基础设施集合，不是单一协议。一个生产系统通常需要模型推理服务、计算与 GPU 调度、数据和检索服务、工具连接、工作流/任务管理、身份与权限、可观测性、评测和成本治理。具体边界取决于产品形态与运行规模。

## A2A、MCP 与推理服务的边界

- **A2A** 面向 Agent 与 Agent：能力发现、跨 Agent 任务委托、过程状态和结果交换。
- **MCP** 面向 AI 应用/Agent 与工具或数据源：标准化工具调用及上下文访问。
- **模型推理协议** 面向客户端与模型服务：提交推理输入并获取模型输出。
- **基础设施** 承载这些交互，并处理部署、扩缩容、网络、身份、安全、观测与可靠性。

因此，A2A 与 AI infra 是上下层关系而非竞争关系。A2A 是 Agent 协作层的一种协议；AI infra 为 A2A 服务、Agent runtime、工具、模型和数据提供运行条件。MCP 通常补足 Agent 对工具和数据的访问。

## 何时需要 A2A

当多个独立 Agent 由不同团队维护、使用不同框架或部署在不同边界中，并且确实需要委托任务或交换结构化结果时，A2A 的互操作性有价值。若单个应用内的组件由同一团队控制，直接函数调用或内部工作流往往更简单；不应仅为采用协议而拆分 Agent。

## AI infra 能力清单

1. **模型服务**：模型加载、推理 API、批处理/流式响应、健康检查、并发控制和版本管理。
2. **调度与弹性**：CPU/GPU 资源隔离、队列、优先级、自动扩缩容、冷启动与容量规划。
3. **Agent runtime**：会话和任务状态、超时、重试、取消、幂等、异步执行和人工介入点。
4. **集成层**：A2A 用于 Agent 间协作；MCP 或受控 API 用于工具、数据和企业系统。
5. **安全治理**：身份认证、授权、租户隔离、密钥管理、审计、数据边界和策略执行。
6. **可观测与评测**：跨 Agent trace、日志、指标、质量评估、回归测试和成本归因。

这份清单是架构整理建议，不是某个规范强制规定的组件列表。

## 来源

- Agent2Agent Protocol, Specification（官方协议规范）：https://a2a-protocol.org/v0.2.6/specification/ （检索日期：2026-12-05）
- A2A Project, `docs/index.md`（官方项目文档，说明 A2A 与 MCP 的互补定位）：https://github.com/a2aproject/A2A/blob/main/docs/index.md （检索日期：2026-12-05）
- Model Context Protocol, Welcome to the MCP Blog（MCP 官方博客）：https://blog.modelcontextprotocol.io/posts/welcome-to-mcp-blog/ （页面日期：2025-07-02；检索日期：2026-12-05）
- KServe, Inference Protocol V2（官方推理协议文档）：https://kserve.github.io/website/docs/next/concepts/architecture/data-plane/v2-protocol （检索日期：2026-12-05）
