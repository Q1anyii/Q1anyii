<div align="center">

# Jaden

**Agent 系统 · 检索工程 · 后端**

把模型能力做成可运行、可评测、可维护的系统。

[个人网站](https://jaden.mittaai.xyz) · [Mitta 在线](https://www.mittaai.xyz) · [邮箱](mailto:qianyia@outlook.com)

[English](README.md) · **简体中文**

</div>

---

## 关于

我是 Jaden，软件工程在读，坐标南昌。相比让模型偶尔答对一次，我更关心把它变成一个系统：主循环可控、工具契约清晰、检索质量可量、部署后能长期运行。

我的工作大多落在 **Agent Runtime / RAG / MCP 工具编排**，以及让这些能力真正落地的后端工程之间。

## 关注方向

- **Agent Runtime**：显式主循环、工具注册、流式事件与会话级并发控制。
- **检索工程**：查询改写、混合召回、RRF 融合、重排、阈值与引用。
- **评测**：检索命中率、答案忠实度与 LLM-as-judge；先建立评测集，再调 Prompt。
- **交付**：FastAPI 服务、Docker、Nginx、TLS，以及从本地原型走到公网的最后一段路。

## 代表项目

### Mitta / 米塔 · 带 MCP 工具链的 RAG Agent
[仓库](https://github.com/Q1anyii/mitta) · [在线](https://www.mittaai.xyz)

面向自定义知识库的 AI 智能助理。LangGraph 编排主图与检索子图；MCP 工具由配置接入；四层检索缓存减少重复计算；长期记忆使用 mem0。检索与回答质量用自建评测集量化，而不是只看几个示例。

`Python` `LangGraph` `MCP` `RAG` `mem0` `Docker`

### agent-harness · 从零实现的 Agent Runtime
[仓库](https://github.com/Q1anyii/agent-harness)

不使用 LangGraph / LangChain 的轻量 Agent Runtime。主循环负责判定、调用工具、继续或终止；工具注册使用 JSON Schema；工具异常统一归一化后回喂，循环不因单点失败中断；会话互斥下沉到存储层，用 CAS 抢占。流式事件覆盖 reasoning、tool_call、tool_result 与 message_delta。**185 条测试。**

`Python` `FastAPI` `React / TypeScript`

### Sorts / 梭子 · Spring Cloud 日程与专注平台
[仓库](https://github.com/Q1anyii/sorts)

六个后端服务（五个业务域 + 统一网关），Nacos 注册发现。AI 助手「梭灵」用 7 个工具把自然语言拆成多日日程，其中 4 个读工具、3 个写工具；写工具要求服务端总开关与本次请求授权位同时到位；计时状态由服务端六态状态机裁定。**396 个后端单测**、GitHub Actions 全量 CI、Docker Compose 全栈容器化。

`Java` `Spring Cloud` `Nacos` `Docker`

### JDScope · 本地优先的 JD 决策工具
[仓库](https://github.com/Q1anyii/jd-scope) · [最新 Release](https://github.com/Q1anyii/jd-scope/releases/latest)

本地单机、零云端、零账号的桌面工具。把 JD 结构化为职责、要求、加分三段，按四个维度评分，并把跨岗位的缺口沉淀成台账。目标不是增加一个投递记录器，而是给出可回溯的匹配结论。

`Python` `Local-first` `LLM`

## 交互实验台

个人网站里有四个纯静态实验台。它们在浏览器本地运行，不连接后端，也不调用线上模型，用离线复刻解释项目逻辑。

- [Mitta 检索实验台](https://jaden.mittaai.xyz/demo-mitta.html) —— 查询改写 → 双路召回 → RRF → 重排 → 阈值 → 引用
- [agent-harness 运行时控制台](https://jaden.mittaai.xyz/demo-harness.html) —— 工具主循环、流式帧与会话 CAS
- [Sorts 日程解析器](https://jaden.mittaai.xyz/demo-sorts.html) —— 自然语言拆日程与六态计时状态机
- [JDScope 评分台](https://jaden.mittaai.xyz/demo-jdscope.html) —— 三段 JD 解析与四维评分

## 技术栈

- **语言**：Python、Java、TypeScript、JavaScript
- **AI / Agent**：LangGraph、LangChain、MCP、RAG、Function Calling、mem0、LLM-as-judge
- **后端**：FastAPI、Spring Cloud、Nacos、REST、流式事件
- **基础设施**：Docker、Docker Compose、Nginx、Linux、GitHub Actions

## 联系

- 个人网站：[jaden.mittaai.xyz](https://jaden.mittaai.xyz)
- 邮箱：[qianyia@outlook.com](mailto:qianyia@outlook.com)
- GitHub：[@Q1anyii](https://github.com/Q1anyii)

---

<sub>网站与四个实验台均为手写 HTML / CSS / JavaScript，无统计脚本、无第三方追踪。</sub>
