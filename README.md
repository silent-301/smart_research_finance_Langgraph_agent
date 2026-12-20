# Smart Research & Task Agent (Finance Domain) — LangGraph

A Colab-ready **Smart Research and Task Agent** built with **LangGraph** (`StateGraph`, `ToolNode`, `tools_condition`, and `MemorySaver`). Designed for the **Finance** domain, it combines real-time web research, background encyclopedic lookups, safe multi-step arithmetic, time zone utilities, persistent note-taking, and investment projections in a single conversational workflow.

---

## Features & Mandatory Tools (6/6)

| # | Tool Name | Purpose | Implementation |
|---|---|---|---|
| 1 | `tavily_search` | Real-time financial news with source links | `langchain-tavily` (`topic="finance"`) |
| 2 | `wikipedia_search` | Background knowledge and concept explanations | `wikipedia` with disambiguation handling |
| 3 | `calculator` | Multi-step arithmetic without unrestricted `eval()` | Safe `ast`-based expression evaluator |
| 4 | `get_datetime` | Current date, time, day of week, and days left in month for any time zone | Python `zoneinfo` + `calendar` |
| 5 | `notes_manager` | Save, list, search, and delete persistent notes | JSON-backed (`agent_notes.json`) |
| 6 | `compound_interest_calculator` | Custom Finance tool for investment growth projections | Compound interest + monthly contributions |

---

## Challenge Scenario

In a single conversation thread, the agent completes:
> *"Search for the latest news in my field, explain the main concept using Wikipedia, calculate how many days are left until the end of this month, and save a summary to my notes."*

It also includes verification cells to inspect `agent_notes.json` and a follow-up prompt testing the custom `compound_interest_calculator` tool within the same memory thread.

---

## Quick Start (Google Colab)

1. Upload `smart_research_finance_agent.ipynb` to [Google Colab](https://colab.research.google.com/).
2. Add your API keys in **Colab Secrets** (key icon in the left sidebar) or enter them when prompted in Step 2:
   - `TAVILY_API_KEY` (required for Tavily Search)
   - `OPENAI_API_KEY` (if using the OpenAI version) **or** `GROQ_API_KEY` (if using the Groq version)
3. Run all cells from top to bottom (**Runtime → Run all**).

---

## Dependencies

```bash
pip install -qU langgraph langchain langchain-openai langchain-tavily wikipedia tzdata
```

*(If running with Groq instead of OpenAI, replace `langchain-openai` with `langchain-groq`.)*

---

## Project Architecture

```text
START ──► agent_node (LLM + bound tools) ──► tools_condition
                ▲                                  │
                │                             tool call?
                │                            /          \
                └──────── ToolNode (6 tools) ◄─ yes     no ──► END
```

- **State Management:** `AgentState` tracks conversation messages via `add_messages`.
- **Memory:** `MemorySaver` persists conversation history per `thread_id`.
- **Persistence:** Notes are stored locally in `agent_notes.json`.

---

## Troubleshooting (Groq API Version)

If you switch the notebook from OpenAI to **Groq** (`ChatGroq`), keep these tips in mind:

- **404 `model_not_found`:** Avoid deprecated model IDs like `llama-3.3-70b-versatile`. Use an active model such as `openai/gpt-oss-20b` or `openai/gpt-oss-120b`.
- **413 `rate_limit_exceeded` (TPM limit):** Free-tier Groq organizations have tight tokens-per-minute caps (e.g., 8,000 TPM). Keep `tavily_search` to `max_results=3` with short snippets, cap `wikipedia_search` to 3 sentences, use `trim_messages` in `agent_node`, and start each run with a fresh `thread_id`.
- **400 `tool_use_failed`:** Groq strictly validates emitted tool names against `request.tools`. Remind the model of exact snake_case tool names in the prompt (e.g., `wikipedia_search`) or register an alias if needed.

---

## Files

- `smart_research_finance_agent.ipynb` — Main Google Colab notebook containing the agent, tools, graph, and challenge scenario.
- `agent_notes.json` — Created automatically at runtime when the agent saves notes.