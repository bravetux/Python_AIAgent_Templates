# Python AI Agent Templates

A curated index of **23 Copier templates** for building production-grade AI agent stacks: agent frameworks, supporting infrastructure, frontends, specialized agent shapes, TypeScript counterparts, and a multi-agent orchestrator that wires them together.

Every template lives in its own repo under [`bravetux`](https://github.com/bravetux). Each ships with the same modern toolchain — `uv` (Python) or `npm`/`pnpm` (TypeScript), `ruff` / `eslint`, `pre-commit`, tests, MkDocs (Python) or vitest (TS), and Docker — so you spend your time on agent logic, not scaffolding.

## How to use a template

```bash
uvx copier copy gh:bravetux/<template-name> my-project
cd my-project && cp .env.example .env && make install
```

Every Python template's quick-start: `make install && make run`. TypeScript: `npm install && npm run dev`.

---

## Table of contents

1. [Agent framework templates (11)](#agent-framework-templates) — pick when you need an opinionated framework for the agent core
2. [Infrastructure templates (4)](#infrastructure-templates) — wrap, expose, retrieve, or measure an agent
3. [Frontend templates (2)](#frontend-templates) — chat UI for an agent service
4. [Specialized agent shapes (3)](#specialized-agent-shapes) — voice, browser, sandboxed code-exec
5. [TypeScript templates (2)](#typescript-templates) — TS-first stacks
6. [How to choose](#how-to-choose) — decision guidance

---

## Agent framework templates

Pick one of these when you're building **the agent itself** and want a framework to handle the agent loop, tool calling, and provider abstraction. All ship with provider-switchable LLM (Anthropic / Bedrock / OpenAI), a Streamlit UI, an example tool, and tests.

| Template | Framework | Pick when… |
|----------|-----------|------------|
| [`python_ai_agno_template`](https://github.com/bravetux/python_ai_agno_template) | [Agno](https://github.com/agno-agi/agno) | You want lightweight, batteries-included agents — minimal abstraction, plain functions as tools, built-in memory, fast to grok. Good first choice for a prototype. |
| [`python_ai_autogen_template`](https://github.com/bravetux/python_ai_autogen_template) | [AutoGen](https://github.com/microsoft/autogen) | You need **multiple agents conversing** — group chat, role-played dialogs, agent-to-agent debate. Microsoft's flagship multi-agent framework. |
| [`python_ai_claude_agent_sdk_template`](https://github.com/bravetux/python_ai_claude_agent_sdk_template) | [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) | You're going all-in on Claude and want first-party tooling: prompt caching, computer use, file system access, sub-agents — the same primitives Claude Code uses. |
| [`python_ai_crewai_template`](https://github.com/bravetux/python_ai_crewai_template) | [CrewAI](https://github.com/joaomdmoura/crewAI) | **Role-based multi-agent crews** with explicit task hand-offs (manager → researcher → writer). Best when the work decomposes into distinct human-like roles. |
| [`python_ai_dspy_template`](https://github.com/bravetux/python_ai_dspy_template) | [DSPy](https://github.com/stanfordnlp/dspy) | You want **structured prompting + automatic prompt optimization** — declare signatures, let DSPy compile/optimize the prompts against eval data. Research-grade. |
| [`python_ai_langgraph_template`](https://github.com/bravetux/python_ai_langgraph_template) | [LangGraph](https://github.com/langchain-ai/langgraph) | You need **stateful, graph-shaped agent flows** with checkpoints, branching, human-in-the-loop, and persistent state. The framework when "the loop is the product." |
| [`python_ai_letta_template`](https://github.com/bravetux/python_ai_letta_template) | [Letta](https://github.com/letta-ai/letta) (formerly MemGPT) | Your agent needs **long-term, self-managed memory** that persists across sessions — chatbots that remember users over weeks. |
| [`python_ai_openai_agents_template`](https://github.com/bravetux/python_ai_openai_agents_template) | [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | You're committed to OpenAI / Azure OpenAI and want first-party agents with built-in tracing, hand-offs, and guardrails. |
| [`python_ai_pydanticai_template`](https://github.com/bravetux/python_ai_pydanticai_template) | [Pydantic AI](https://github.com/pydantic/pydantic-ai) | You want **type-safe agent outputs** — every agent reply is a validated Pydantic model. Great for production where schema correctness matters. |
| [`python_ai_smolagents_template`](https://github.com/bravetux/python_ai_smolagents_template) | [SmolAgents](https://github.com/huggingface/smolagents) | Minimalist HuggingFace framework where the agent **writes code** (Python / JS) instead of JSON tool calls. Powerful for code-shaped tasks. |
| [`python_ai_strands_template`](https://github.com/bravetux/python_ai_strands_template) | [Strands](https://github.com/strands-agents/sdk-python) | AWS's open-source agent framework — model-driven loop, MCP-native, deep AWS integration. Pick when you're on AWS and want a thin, transparent runtime. |

---

## Infrastructure templates

Pick one of these when you're **wrapping**, **exposing**, **retrieving for**, or **measuring** an agent — orthogonal to the framework you used.

| Template | Purpose | Pick when… |
|----------|---------|------------|
| [`python_mcp_server_template`](https://github.com/bravetux/python_mcp_server_template) | Build an MCP server | You want to expose **tools / resources / prompts to any MCP host** (Claude Desktop, Claude Code, custom agents). Ships stdio + streamable-HTTP via FastMCP, with one example of each capability type. |
| [`python_rag_template`](https://github.com/bravetux/python_rag_template) | Retrieval-augmented generation | Your agent needs **grounded retrieval** over a corpus. Pluggable at scaffold time: vector store (Chroma / Qdrant / pgvector / LangChain), embeddings (OpenAI / local / Voyage), retrieval mode (basic / hybrid / hybrid+rerank). Optional MCP entrypoint. |
| [`python_fastapi_agent_service_template`](https://github.com/bravetux/python_fastapi_agent_service_template) | Wrap an agent as an HTTP service | You need to **deploy an agent** and have UIs / other agents call it over the network. Streams responses using the [Vercel AI SDK Data Stream Protocol](https://sdk.vercel.ai/docs/ai-sdk-ui/stream-protocol) — pairs zero-glue with the Next.js chat template. |
| [`python_agent_eval_template`](https://github.com/bravetux/python_agent_eval_template) | Eval harness | You're past prototype and need to **measure quality**. Copier choice between [DeepEval](https://github.com/confident-ai/deepeval) (local), [Braintrust](https://www.braintrust.dev/) (managed), [Langfuse](https://langfuse.com/) (open-source). Cases live in YAML; CI-friendly exit codes. |

---

## Frontend templates

Pick when end-users need to **chat with** an agent.

| Template | Purpose | Pick when… |
|----------|---------|------------|
| [`nextjs_agent_chat_template`](https://github.com/bravetux/nextjs_agent_chat_template) | Next.js 15 chat UI | You want a **web app** with custom branding/theming. TypeScript, Tailwind v4, Vercel AI SDK `useChat()`, shadcn-style components inlined. Plugs into any service speaking the AI SDK Data Stream Protocol (e.g. the FastAPI template). |
| [`python_chainlit_template`](https://github.com/bravetux/python_chainlit_template) | [Chainlit](https://docs.chainlit.io/) chat UI | You want a **fast Python-native UI** for prototyping or internal tools — no frontend code. Copier choice: in-process (single Python process) or http-client (talks to a separate agent service). |

---

## Specialized agent shapes

Pick when the agent needs a **non-text input/output channel**, or has to **execute code or browse the web** safely.

| Template | Purpose | Pick when… |
|----------|---------|------------|
| [`python_voice_agent_template`](https://github.com/bravetux/python_voice_agent_template) | Real-time voice agent | The product is a **phone or voice app** — barge-in, low-latency speech↔text, WebRTC. Built on [LiveKit Agents](https://docs.livekit.io/agents/). Copier choice between OpenAI Realtime (single end-to-end model) or classic STT→LLM→TTS using OpenAI or Deepgram. |
| [`python_browser_agent_template`](https://github.com/bravetux/python_browser_agent_template) | Browser-using agent | The agent needs to **click around websites** — research, form filling, scraping that requires JS rendering. Built on [`browser-use`](https://github.com/browser-use/browser-use) + Playwright. |
| [`python_sandboxed_codegen_template`](https://github.com/bravetux/python_sandboxed_codegen_template) | LLM-driven code-exec loop | The task is **computational and the LLM should write Python** — data analysis, plotting, math, data transforms. The LLM emits Python; a remote sandbox runs it; the output goes back into the loop. Copier choice between [E2B](https://e2b.dev/) and [Modal](https://modal.com/). |

---

## TypeScript templates

Pick when your team / stack is **TypeScript-first**.

| Template | Stack | Pick when… |
|----------|-------|------------|
| [`typescript_ai_mastra_template`](https://github.com/bravetux/typescript_ai_mastra_template) | [Mastra](https://mastra.ai/) | You want a **TypeScript agent framework** with `Agent` + `tools` + `workflows`. The most ergonomic TS framework today; closer to the Python-style "framework" templates above. |
| [`typescript_ai_vercel_agents_template`](https://github.com/bravetux/typescript_ai_vercel_agents_template) | [Vercel AI SDK](https://sdk.vercel.ai/) | You want **closest-to-the-metal** — `generateText` + `tools` + `maxSteps`. No framework wrapper; the SDK runs the agent loop for you. Ideal for embedding agent logic in an existing TS codebase. |

---

## Orchestration

Pick when you've already prototyped individual agents and need to **compose them** into a single pipeline.

| Template | Purpose | Pick when… |
|----------|---------|------------|
| [`Python_AIAgent_Super_Templates`](https://github.com/bravetux/Python_AIAgent_Super_Templates) | Multi-agent orchestrator | You need to wire multiple agents (default 6, **no upper limit**) from any of the templates above into a sequential pipeline, parallel fan-out, supervisor router, or arbitrary DAG. Copier choice between in-process imports and HTTP coupling — same `flow.yaml`, two adapters. The "super" template that orchestrates instances of the other 22. |

---

## How to choose

Most real systems use **2–4 templates together**. A rough decision flow:

### 1. Pick the agent core
Start with a single agent framework template. The biggest splits:
- **Single agent doing one thing** → Agno, Pydantic AI, SmolAgents, or Strands
- **Multi-agent collaboration** → AutoGen, CrewAI
- **Stateful / graph-shaped flow** → LangGraph
- **Long-term memory** → Letta
- **Vendor lock-in is fine** → Claude Agent SDK or OpenAI Agents
- **Prompt-as-program / optimization** → DSPy
- **TypeScript** → Mastra (framework) or Vercel AI SDK (raw)

### 2. Add infrastructure as needed
- Need to **expose tools to other agents/hosts** → `python_mcp_server_template`
- Need **retrieval over a corpus** → `python_rag_template`
- Need to **deploy as a service** → `python_fastapi_agent_service_template`
- Need to **measure quality** → `python_agent_eval_template`

### 3. Add a frontend if humans need to talk to it
- **Web app for end users** → `nextjs_agent_chat_template`
- **Internal tool / prototype UI** → `python_chainlit_template`

### 4. Pick a specialized shape if the channel isn't text
- **Voice / phone** → `python_voice_agent_template`
- **Browser automation** → `python_browser_agent_template`
- **Code execution / data analysis** → `python_sandboxed_codegen_template`

### 5. If you have multiple agents to compose
- **Sequential / parallel / supervisor / DAG** of any combination → `Python_AIAgent_Super_Templates`. Default 6 agent slots, no upper limit. Switches between in-process and HTTP coupling at scaffold time.

### Common stacks

| Goal | Templates |
|------|-----------|
| Customer-facing chatbot with retrieval | `python_ai_langgraph_template` + `python_rag_template` + `python_fastapi_agent_service_template` + `nextjs_agent_chat_template` |
| Internal research assistant | `python_ai_agno_template` + `python_rag_template` + `python_chainlit_template` |
| Code-writing data analyst | `python_ai_claude_agent_sdk_template` + `python_sandboxed_codegen_template` + `python_chainlit_template` |
| Voice support agent | `python_voice_agent_template` + `python_rag_template` + `python_agent_eval_template` |
| MCP-based tool server | `python_mcp_server_template` (standalone — any MCP-aware agent host consumes it) |
| TS web app | `typescript_ai_vercel_agents_template` + `nextjs_agent_chat_template` |

---

## What every template ships with

**Python templates:**
- `pyproject.toml` managed by [`uv`](https://docs.astral.sh/uv/)
- `.env.example` with provider-switchable settings via [pydantic-settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/)
- `Makefile`: `install`, `run`, `test`, `lint`, `typecheck`, `format`, `docs`, `docker-build`
- [Ruff](https://docs.astral.sh/ruff/) lint + format + pre-commit hooks
- [`ty`](https://github.com/astral-sh/ty) type checking
- pytest with coverage
- Multi-stage Dockerfile + compose
- MkDocs Material site
- `AGENTS.md` for coding-agent context

**TypeScript templates:**
- `package.json` for npm or pnpm
- TypeScript strict mode
- vitest for tests
- Multi-stage Dockerfile

**All templates** use [Copier](https://copier.readthedocs.io/) so you can re-run `copier update` to pull template improvements into existing projects.

---

## Updating a project

```bash
uvx copier update --defaults
```

## License

Template content is published as-is under each template repo's license. This index is MIT.
