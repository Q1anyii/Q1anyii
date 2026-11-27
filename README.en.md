<div align="center">

# Jaden Guo

**Backend engineering · Agent systems**

Make the service solid first; then let the model do real work.

[Personal site](https://jaden.mittaai.xyz) · [Mitta Live](https://www.mittaai.xyz) · [Email](mailto:qianyia@outlook.com)

**English** · [简体中文](README.md)

</div>

---

## About

I am a software engineering student based in Nanchang, China. My work is not only in the agent loop, but also in the service layer behind it: API boundaries, state consistency, concurrency, caching, and deployment.

Mitta and Sorts are my two main projects: a Python / FastAPI AI service and a Java / Spring Cloud microservice system. They let me treat **backend engineering** and **agent capability** as one problem: the service has to be stable, maintainable, and shippable; the model is only one layer of it.

## Engineering

- **Microservices & gateway (Sorts)** — Spring Cloud Gateway, Nacos, and OpenFeign; database-per-service with contract-only cross-service calls. The gateway owns JWT verification and Redis token-bucket rate limiting, and strips forged identity headers at the edge.
- **Consistency & concurrency (Sorts / Mitta)** — JWT access/refresh tokens with immediate logout invalidation; Redisson locks plus conditional updates to prevent over-deduction, with refunds on failure; state machines, notifications, and reports made idempotent on business keys.
- **APIs & streaming (Mitta)** — FastAPI REST and SSE; events are persisted in Redis with sequence numbers and can be replayed after a reconnect via `after=<seq>`; chat requests are de-duplicated with Redis SETNX.
- **Data & caching (Mitta / Sorts)** — MySQL, PostgreSQL, and Redis; private databases per service, separate storage paths for checkpoints and long-term memory; cache entries managed by business key and TTL, with degradation on failure.
- **Delivery (Mitta / Sorts)** — Docker Compose, Nginx with buffering disabled for SSE, TLS, GitHub Actions, and health checks; the same configuration carries from local to public deployment.
- **Agents & retrieval (Mitta / agent-harness)** — LangGraph main graph, a five-stage RAG path (rewrite / hybrid recall / RRF / rerank / threshold), MCP tooling, and evaluation.

## Projects

[Mitta](https://github.com/Q1anyii/mitta) · [agent-harness](https://github.com/Q1anyii/agent-harness) · [Sorts](https://github.com/Q1anyii/sorts) · [JDScope](https://github.com/Q1anyii/jd-scope)

## Stack

- **Languages:** Java, Python, TypeScript, JavaScript
- **Backend:** Spring Boot, Spring Cloud, Nacos, OpenFeign, MyBatis-Plus, FastAPI, REST, SSE
- **Data & middleware:** MySQL, PostgreSQL, Redis, Redisson
- **AI / agents:** LangGraph, LangChain, MCP, RAG, Function Calling, LLM-as-judge
- **Infrastructure:** Docker, Docker Compose, Nginx, Linux, GitHub Actions

## Contact

- Personal site: [jaden.mittaai.xyz](https://jaden.mittaai.xyz)
- Email: [qianyia@outlook.com](mailto:qianyia@outlook.com)
- GitHub: [@Q1anyii](https://github.com/Q1anyii)

---

<sub>Personal site built by hand: HTML, CSS and JavaScript. No analytics, no third-party tracking.</sub>
