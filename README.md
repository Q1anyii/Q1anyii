<div align="center">

# Jaden

**后端工程 · Agent 系统**

把服务做稳，再让模型能力真正落地。

[个人网站](https://jaden.mittaai.xyz) · [Mitta 在线](https://www.mittaai.xyz) · [邮箱](mailto:qianyia@outlook.com)

[English](README.en.md) · **简体中文**

</div>

---

## 关于

我是 Jaden，软件工程在读，坐标南昌。我的工作不只在 Agent 的调用链上，也在它背后的服务端：接口边界、状态一致性、并发控制、缓存与部署。

Mitta 和 Sorts 是两个主要工程：前者是 Python / FastAPI 的 AI 服务，后者是 Java / Spring Cloud 的微服务系统。它们让我把**后端工程**和 **Agent 能力**放在同一个问题里考虑：服务要稳定、可维护、可交付，模型只是其中一层。

## 工程能力

- **微服务与网关（Sorts）**：Spring Cloud Gateway + Nacos + OpenFeign，按服务拆库、跨服务只走契约接口；网关统一 JWT 与 Redis 令牌桶限流，外部伪造的身份头在入口剥离。
- **一致性与并发（Sorts / Mitta）**：JWT 双令牌与登出即时失效；积分扣减用 Redisson 锁 + 条件更新防超扣，失败退砂；计时状态机、通知与报告按业务键做幂等。
- **API 与流式（Mitta）**：FastAPI REST / SSE；事件带序号落 Redis，断线可按 `after=<seq>` 重放；对话请求用 Redis SETNX 做幂等去重。
- **数据与缓存（Mitta / Sorts）**：MySQL / PostgreSQL / Redis；服务私有库，检查点与长期记忆分通道存储；缓存按业务键与 TTL 管理，异常时降级。
- **部署与交付（Mitta / Sorts）**：Docker Compose、Nginx（SSE 关闭缓冲）、TLS、GitHub Actions、健康检查；从本地到公网按同一套配置走。
- **Agent 与检索（Mitta / agent-harness）**：LangGraph 主图、RAG 五节点（改写 / 混合召回 / RRF / 重排 / 阈值）、MCP 工具编排与评测。

## 项目

[Mitta](https://github.com/Q1anyii/mitta) · [agent-harness](https://github.com/Q1anyii/agent-harness) · [Sorts](https://github.com/Q1anyii/sorts) · [JDScope](https://github.com/Q1anyii/jd-scope)

## 技术栈

- **语言**：Java、Python、TypeScript、JavaScript
- **后端**：Spring Boot、Spring Cloud、Nacos、OpenFeign、MyBatis-Plus、FastAPI、REST、SSE
- **数据与中间件**：MySQL、PostgreSQL、Redis、Redisson
- **AI / Agent**：LangGraph、LangChain、MCP、RAG、Function Calling、LLM-as-judge
- **基础设施**：Docker、Docker Compose、Nginx、Linux、GitHub Actions

## 联系

- 个人网站：[jaden.mittaai.xyz](https://jaden.mittaai.xyz)
- 邮箱：[qianyia@outlook.com](mailto:qianyia@outlook.com)
- GitHub：[@Q1anyii](https://github.com/Q1anyii)

---

<sub>个人网站为手写 HTML / CSS / JavaScript，无统计脚本、无第三方追踪。</sub>
