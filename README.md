# Agentic AI Assistant

An AI assistant that **reasons about your request, decides which tools to call, and executes them** — a practical demonstration of LLM tool-calling and agent orchestration.

```
User request → Plan → Route → Call tool → Observe → (repeat) → Confirm
```

> "Schedule a meeting tomorrow at 3 PM with Rahul and email Rahul the details"
> → the agent breaks this into subtasks, calls the **calendar** tool, then the **email** tool, and confirms exactly what it did.

## Why this is *agentic*

Instead of a single prompt→answer, the assistant runs a **ReAct-style loop** on a
[LangGraph](https://langchain-ai.github.io/langgraph/) state machine:

```
START ─▶ plan ─▶ execute ──(tool call)──▶ act ─┐
                   ▲                            │
                   └────────── observe ─────────┘
                   │
                   └──(final answer / step budget)──▶ END
```

- **plan** — decompose the request into ordered subtasks.
- **execute** — the LLM decides the single best next action (call a tool or finish).
- **act** — run the tool, feed the result back as an observation, and loop.

## Tools

| Tool | What it does | Live integration |
|------|--------------|------------------|
| `calculator` | Safe arithmetic (AST-based, no `eval`) | none needed |
| `web_search` | Web search snippets | Tavily (`TAVILY_API_KEY`) |
| `email_draft` | Composes an email draft for confirmation (never auto-sends) | none needed |
| `calendar` | Schedules events, parses "tomorrow at 3 PM" | none needed |
| `weather` | Current conditions for a city | OpenWeatherMap (`OPENWEATHER_API_KEY`) |

Every tool has an **offline stub**, so the whole agent runs — and is fully
testable — with **no API keys**.

## Online vs. offline mode

- **Online** (set `OPENAI_API_KEY`): a real LLM plans and uses **native function
  calling** to pick tools and arguments.
- **Offline** (no key): a deterministic heuristic engine drives the *same graph*
  and the *same tools*. Great for demos, CI, and understanding the flow. Swapping
  in a key changes nothing about the orchestration.

## Project layout

```
agentic-assistant/
  app/
    main.py                FastAPI app + chat UI + /api/chat
    config.py              env-based settings
    tools/                 calculator, web_search, email, calendar, weather + registry
    agent/
      graph.py             LangGraph state machine (plan → execute → act loop)
      llm.py               LLM abstraction: OpenAI function-calling + offline backend
      offline.py           deterministic intent parser (no-key mode)
      memory.py            per-session conversation memory
      prompts.py           planner + executor system prompts
      state.py             typed graph state
    schemas/chat.py        request/response models
    static/index.html      chat UI with live plan + tool-call trace
  eval/                    agent evaluation harness + labeled dataset
  tests/                   offline unit + end-to-end tests
  Dockerfile, docker-compose.yml
```

## Setup

```bash
cd agentic-assistant
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env      # optional: add OPENAI_API_KEY for real reasoning
```

## Run

```bash
uvicorn app.main:app --reload
```

- Chat UI: http://127.0.0.1:8000
- API docs: http://127.0.0.1:8000/docs
- Health / mode: http://127.0.0.1:8000/health

### Try it via the API

```bash
curl -s -X POST http://127.0.0.1:8000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Schedule a meeting tomorrow at 3 PM with Rahul and email Rahul the details"}' \
  | python -m json.tool
```

The response includes the `reply`, the `plan`, and a structured `trace` of every
tool call and result — you can literally see the agent reason.

Inspect what it drafted/scheduled this session:

```bash
curl -s http://127.0.0.1:8000/api/outbox | python -m json.tool
```

## Evaluate the agent

A small labeled dataset measures **routing quality** (did it pick the right
tools?) and **task completion**:

```bash
python -m eval.run_eval
```

## Tests

Fully offline — no key required:

```bash
pytest
```

## Docker

```bash
docker compose up --build            # offline
OPENAI_API_KEY=sk-... docker compose up --build   # online
```

## Key concepts demonstrated

**Tool calling** (JSON-schema function specs) · **planning** (task decomposition) ·
**routing** (intent → tool) · **memory** (per-session history) ·
**hallucination reduction** (calculator for math, web_search for facts, grounded
confirmations) · **agent evaluation** (routing + completion metrics).

## Extending

- **Add a tool**: subclass `Tool` in `app/tools/`, set `name`/`description`/
  `parameters`, implement `_run`, and register it in `build_default_registry`.
  The LLM sees it automatically via the generated function schema.
- **Swap the LLM**: implement the `plan`/`decide` interface in `app/agent/llm.py`
  (e.g. a local model via Ollama).
- **Persist memory**: replace `ConversationMemory` with a Redis/DB-backed store.
# Agentic-Assistant
