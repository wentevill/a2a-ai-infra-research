# A2A 与 AI Infra 知识库

本目录用于持续积累 Agent 协作协议、AI 基础设施和架构方案。事实性内容应先检索网络来源，并在对应文档底部列出来源、页面标题与检索日期。方案中的推断和建议应明确标为建议，避免与来源事实混淆。

## 知识

- [A2A 与 AI infra 概念基线](knowledge/a2a-ai-infra.md)

## 方案

- [Agent 平台参考架构](solutions/agent-platform-reference-architecture.md)
- [iMessage → DSH → A2A → pi Agent（含 Web Search）](solutions/im-dsh-a2a-pi-web-search.md)

## 待研究问题

- [ ] A2A Agent Card 是由 A2A Agent 硬编码（hard code），还是由宿主 Agent 提供？（记录日期：2026-12-05）
- [ ] 如何防止 Agent 执行超出对外提供能力范围的请求？当上游要求执行的内容超过当前 Agent 对外提供的能力范围，但当前 Agent 实际具备该能力时，应通过 system prompt 还是其他机制约束和处理？（记录日期：2026-12-05）

## 维护约定

- 新主题优先新增专题文档，再从本页建立链接。
- 每篇文档底部保留来源清单；采用官方规范、项目文档或一手技术文档优先。
- 记录重要结论的日期和适用边界；协议或产品行为可能变化时重新搜索核验。
