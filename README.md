<div align="center">

# Jaden Guo

**Agent systems · Retrieval engineering · Backend**

I build LLM-powered systems that can run, be evaluated, and stay maintainable.

[Personal site](https://jaden.mittaai.xyz) · [Mitta Live](https://www.mittaai.xyz) · [Email](mailto:qianyia@outlook.com)

**English** · [简体中文](README.zh-CN.md)

</div>

---

## About

I am a software engineering student based in Nanchang, China. My interest is not just getting a model to answer once, but turning it into a system: explicit control loops, narrow tool contracts, measurable retrieval quality, and a deployment path that survives contact with the public internet.

Most of my work sits between **agent runtime / RAG / MCP tooling** and the backend work required to keep those pieces honest.

## Focus

- **Agent runtime** — explicit loops, tool registration, streaming events, and session-level concurrency.
- **Retrieval engineering** — query rewriting, hybrid recall, RRF fusion, reranking, thresholds, and citations.
- **Evaluation** — retrieval hit rate, answer faithfulness, and LLM-as-judge; build the evaluation set before tuning the prompt.
- **Delivery** — FastAPI services, Docker, Nginx, TLS, and the last mile from a local prototype to a public URL.

## Selected work

### Mitta · A RAG agent with MCP tooling
[Repository](https://github.com/Q1anyii/mitta) · [Live](https://www.mittaai.xyz)

A knowledge-base AI assistant. LangGraph orchestrates a main graph and a retrieval subgraph; MCP tools are configuration-driven; a four-layer retrieval cache removes repeated work; mem0 carries long-term memory. Retrieval and answer quality are measured with a self-built evaluation set.

`Python` `LangGraph` `MCP` `RAG` `mem0` `Docker`

### agent-harness · An agent runtime from scratch
[Repository](https://github.com/Q1anyii/agent-harness)

A lightweight agent runtime written without LangGraph or LangChain. The main loop decides, calls a tool, then continues or stops. Tool registration uses JSON Schema; tool errors are normalized and fed back into the loop; session mutual exclusion is pushed down to the storage layer with CAS. Streaming events cover reasoning, tool calls, tool results and message deltas. **185 tests.**

`Python` `FastAPI` `React / TypeScript`

### Sorts · Spring Cloud schedule and focus platform
[Repository](https://github.com/Q1anyii/sorts)

A six-service backend (five domain services plus a gateway) with Nacos discovery. An AI assistant turns natural language into multi-day schedules using seven tools, four read and three write. Write tools require both a server-side master switch and a per-request authorization bit; timer transitions are adjudicated by a six-state server state machine. **396 backend tests**, GitHub Actions CI, and Docker Compose.

`Java` `Spring Cloud` `Nacos` `Docker`

### JDScope · A local-first decision tool for job descriptions
[Repository](https://github.com/Q1anyii/jd-scope) · [Latest release](https://github.com/Q1anyii/jd-scope/releases/latest)

A desktop tool with no cloud and no account. It structures a JD into responsibilities, requirements, and bonus points; scores it across four dimensions; and keeps a cross-role gap ledger. The point is a decision that can be traced, not another application tracker.

`Python` `Local-first` `LLM`

## Interactive demos

The personal site contains four static demos. They run in the browser, do not call a backend, and do not call a live model; they reproduce the logic offline.

- [Retrieval lab](https://jaden.mittaai.xyz/demo-mitta.html) — query rewrite → hybrid recall → RRF → rerank → threshold → citations
- [Runtime console](https://jaden.mittaai.xyz/demo-harness.html) — tool loop, streaming frames, and session CAS
- [Schedule parser](https://jaden.mittaai.xyz/demo-sorts.html) — natural-language schedule parsing and the six-state timer
- [JD scoring](https://jaden.mittaai.xyz/demo-jdscope.html) — three-part JD parsing and four-dimension scoring

## Stack

- **Languages:** Python, Java, TypeScript, JavaScript
- **AI / agents:** LangGraph, LangChain, MCP, RAG, Function Calling, mem0, LLM-as-judge
- **Backend:** FastAPI, Spring Cloud, Nacos, REST, streaming events
- **Infrastructure:** Docker, Docker Compose, Nginx, Linux, GitHub Actions

## Contact

- Personal site: [jaden.mittaai.xyz](https://jaden.mittaai.xyz)
- Email: [qianyia@outlook.com](mailto:qianyia@outlook.com)
- GitHub: [@Q1anyii](https://github.com/Q1anyii)

---

<sub>I write the site and the demos by hand: HTML, CSS and JavaScript, no analytics, no third-party tracking.</sub>
