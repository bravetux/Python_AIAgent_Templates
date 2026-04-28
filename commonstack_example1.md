# Common Stack Example 1 — Code-Writing Data Analyst

Build a **conversational data analyst** that takes natural-language tasks ("plot the daily revenue from sales.csv"), writes Python, runs it in a remote sandbox, and shows results in a chat UI — with an eval harness to keep it honest.

## The 4 templates

> The stack name in the [main README](./README.md) lists three templates as the *core*. We add a fourth here — the eval template — because a code-writing analyst is exactly the kind of system that drifts silently as models or prompts change. Skip step 4 if you don't want eval yet.

| # | Template | Role in this stack |
|---|----------|--------------------|
| 1 | [`python_ai_claude_agent_sdk_template`](https://github.com/bravetux/python_ai_claude_agent_sdk_template) | The agent runtime — Claude SDK runs the model→tool→model loop, handles prompt caching and message state. |
| 2 | [`python_sandboxed_codegen_template`](https://github.com/bravetux/python_sandboxed_codegen_template) | The execution surface — E2B/Modal sandbox where the LLM-emitted Python actually runs. Used as a **tool** by the agent, not as its own loop. |
| 3 | [`python_chainlit_template`](https://github.com/bravetux/python_chainlit_template) | The chat UI — streams the assistant's tokens, shows tool calls and their outputs in collapsible "steps", handles session state. |
| 4 | [`python_agent_eval_template`](https://github.com/bravetux/python_agent_eval_template) | The eval harness — a YAML dataset of "task → expected answer" cases that runs in CI and fails the build on regression. |

## Architecture

```
                  ┌──────────────────────────────────────┐
                  │   Chainlit chat UI (browser)         │
                  │   templates: python_chainlit         │
                  └───────────────────┬──────────────────┘
                                      │ on_message(text)
                                      ▼
                  ┌──────────────────────────────────────┐
                  │   Claude Agent SDK runtime            │
                  │   - tool: run_python(code) ──────────┼──┐
                  │   - tool: list_files / read_file      │  │
                  │   templates: python_ai_claude_agent   │  │
                  └───────────────────────────────────────┘  │
                                                             ▼
                                         ┌────────────────────────────┐
                                         │  Sandbox (E2B or Modal)     │
                                         │  exec(code) → stdout/stderr │
                                         │  template: python_sandboxed │
                                         └────────────────────────────┘

   Out of band (CI / nightly):
   ┌──────────────────────────────────────┐
   │  Eval harness                         │
   │  YAML cases → call agent → score      │
   │  template: python_agent_eval          │
   └──────────────────────────────────────┘
```

The chat path is one process: Chainlit hosts the agent, which calls the sandbox over the network. Eval is a separate process that imports the same agent function and feeds it test cases.

## Why this stack works

- **Claude Agent SDK** gives you the loop, tool dispatching, and prompt caching — no need to rewrite that wheel.
- **The sandbox is a tool, not the agent** — the agent owns the conversation; the sandbox just executes snippets it requests. This is cleaner than the standalone `sandboxed_codegen` agent loop, which only runs one task at a time.
- **Chainlit's `cl.Step`** renders each tool invocation as a foldable card, so the user can see the Python the agent wrote and the output it got — perfect for trust.
- **Eval cases stay framework-agnostic** — switching from Claude SDK to LangGraph later changes the agent module, not the dataset.

## Step-by-step integration

### 1. Scaffold all four projects in a workspace

```bash
mkdir analyst-stack && cd analyst-stack

uvx copier copy gh:bravetux/python_ai_claude_agent_sdk_template agent \
  --data package_name=analyst_agent \
  --data project_description="Code-writing data analyst" \
  --data github_username=YOU

uvx copier copy gh:bravetux/python_sandboxed_codegen_template sandbox \
  --data package_name=analyst_sandbox \
  --data project_description="Sandbox abstraction over E2B" \
  --data github_username=YOU \
  --data sandbox_provider=e2b

uvx copier copy gh:bravetux/python_chainlit_template ui \
  --data package_name=analyst_ui \
  --data project_description="Chat UI for the analyst" \
  --data github_username=YOU \
  --data integration_mode=in_process \
  --data llm_provider=anthropic

uvx copier copy gh:bravetux/python_agent_eval_template evals \
  --data package_name=analyst_evals \
  --data project_description="Eval cases for the analyst" \
  --data github_username=YOU \
  --data eval_framework=deepeval
```

You now have four sibling projects: `agent/`, `sandbox/`, `ui/`, `evals/`.

### 2. Make the sandbox importable from the others

The cleanest way is to install `sandbox/` into the other projects' venvs as an editable dependency. In each consuming project's `pyproject.toml`:

```toml
[project]
dependencies = [
    "analyst-sandbox @ file:../sandbox",
    # ...the project's existing deps
]
```

Then `make install` in `agent/`, `ui/`, and `evals/`. The sandbox package becomes `import analyst_sandbox`.

### 3. Expose the sandbox as a tool to the Claude Agent SDK

Edit `agent/src/analyst_agent/tools/example_tools.py` (replace the stock example tool):

```python
"""Tools the Claude Agent SDK can call."""

from claude_agent_sdk import tool
from analyst_sandbox.sandbox import get_sandbox

# Reuse a single sandbox across the conversation so the LLM can build on prior state.
_sandbox = None
def _sb():
    global _sandbox
    if _sandbox is None:
        _sandbox = get_sandbox()
    return _sandbox


@tool(
    name="run_python",
    description=(
        "Execute Python code in a fresh sandbox cell and return stdout/stderr. "
        "Imports persist across calls. Use this for any computation, plotting, "
        "or data analysis. Files you create are saved under /tmp/."
    ),
)
def run_python(code: str) -> dict:
    """Args:
        code: The Python source to run. Use print() to surface results.
    """
    result = _sb().run_code(code)
    return {
        "stdout": result.stdout,
        "stderr": result.stderr,
        "error": result.error,
    }
```

Update `agent/src/analyst_agent/agents/example_agent.py` so the system prompt nudges the model toward code-first behaviour:

```python
SYSTEM_PROMPT = (
    "You are a data analyst. To answer any non-trivial question, write and run "
    "Python via the run_python tool. Build up state across calls (variables and "
    "imports persist). When you have the answer, summarize concisely with the "
    "key numbers."
)
```

### 4. Wire Chainlit to the agent

Edit `ui/app.py` to call into the agent module instead of the stub agent shipped with the chainlit template:

```python
import chainlit as cl

# This is the function the chainlit template generated for you (in_process mode).
# Replace its body to delegate to the Claude Agent SDK runtime from agent/.
from analyst_agent.agents.orchestrator import build_orchestrator

_orchestrator = build_orchestrator()


@cl.on_chat_start
async def on_start() -> None:
    cl.user_session.set("history", [])


@cl.on_message
async def on_message(message: cl.Message) -> None:
    history: list[dict] = cl.user_session.get("history") or []
    history.append({"role": "user", "content": message.content})

    out = cl.Message(content="")
    # The orchestrator yields text deltas; tool calls are surfaced via cl.Step.
    async for chunk in _orchestrator.stream(history):
        if chunk["type"] == "text":
            await out.stream_token(chunk["text"])
        elif chunk["type"] == "tool_call":
            async with cl.Step(name=chunk["tool"], type="tool") as step:
                step.input = chunk["args"]
                step.output = chunk["result"]
    await out.send()

    history.append({"role": "assistant", "content": out.content})
    cl.user_session.set("history", history)
```

Note: `agent/src/analyst_agent/agents/orchestrator.py` ships with a `run(query) -> str` shape. To support streaming + tool surfacing in the UI, refactor it to expose `stream(history) -> AsyncIterator[dict]` returning `{"type": "text", "text": "..."}` and `{"type": "tool_call", "tool": "...", "args": ..., "result": ...}` events. The Claude Agent SDK exposes both via its event API.

### 5. Drop in eval cases

`evals/tests/eval_cases.yaml` ships with placeholder cases. Replace with analyst-style tasks:

```yaml
- id: sum_of_squares
  input: "What is the sum of squares of integers from 1 to 100? Reply with just the number."
  expected_keywords: ["338350"]
  metric: keyword

- id: csv_load
  input: "Load tests/fixtures/sales.csv with pandas and report the total revenue."
  expected_keywords: ["total", "revenue"]
  metric: keyword

- id: matplotlib
  input: "Plot y = x^2 for x in 0..10 and save it to /tmp/plot.png. Confirm when done."
  expected_keywords: ["plot.png"]
  metric: keyword
```

Wire `evals/src/analyst_evals/agent.py` to call the same agent the UI calls:

```python
"""The system under test."""

from analyst_agent.agents.orchestrator import build_orchestrator

_orchestrator = build_orchestrator()


def run(prompt: str, context: str | None = None) -> str:
    return _orchestrator(prompt)
```

Then `cd evals && make eval` runs the full stack against the dataset and exits non-zero if pass rate falls below `EVAL_PASS_THRESHOLD`.

### 6. Run it

```bash
# terminal 1: chat UI (which spawns the sandbox lazily on first tool call)
cd ui && cp .env.example .env       # add ANTHROPIC_API_KEY + E2B_API_KEY
make install
make run                             # http://localhost:8000

# terminal 2: nightly evals
cd evals && cp .env.example .env
make install
make eval
```

## Configuration cheat sheet

The same env vars need to be set in all three runtime projects (`agent/`, `ui/`, `evals/`) — easiest is a top-level `.env` symlinked into each:

```bash
ln -s "$(pwd)/.env" agent/.env
ln -s "$(pwd)/.env" ui/.env
ln -s "$(pwd)/.env" evals/.env
```

Required keys:

```env
ANTHROPIC_API_KEY=sk-ant-...
MODEL_ID=claude-sonnet-4-6
E2B_API_KEY=e2b_...
SANDBOX_PROVIDER=e2b
EVAL_PASS_THRESHOLD=0.8
```

## What to do next

- **Multi-tenant**: extract `agent/` into a FastAPI service (the `python_fastapi_agent_service_template`) and switch the chainlit template to `integration_mode=http_client`. Same protocol, different process.
- **Add data context**: drop in `python_rag_template` and expose a `lookup_context` tool alongside `run_python`. The analyst can now ground its answers in your docs.
- **Voice**: swap the chainlit UI for `python_voice_agent_template` and surface `run_python` as a function tool in the LiveKit agent. Now you have a code-writing analyst over the phone.
