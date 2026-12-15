# Trippy AI — Multi-Agent Travel Planner with LangGraph

- **What it is:** A stateful multi-agent travel planning backend built with LangGraph (`StateGraph`), LangChain (`ChatGroq`), and PostgreSQL checkpointing (`PostgresSaver`) that converts natural-language trip requests into structured travel plans.
- **Why and what it achieves:** Eliminates fragmented manual research across flight trackers, hotel directories, and planning notes by unifying live flight retrieval, accommodation discovery, itinerary synthesis, and structured budget output into a single thread-persisted execution pipeline.
- **How it works:** Executes a sequential four-node directed graph (`flight_agent` -> `hotel_agent` -> `itinerary_agent` -> `final_agent`) over a shared `TravelState`, combining NLP-based IATA route resolution via AviationStack (`airportsdata`, `pycountry`), web search via Tavily, LLM reasoning on Groq (`openai/gpt-oss-120b`), and `psycopg`-backed PostgreSQL state persistence exposed through `run_travel_agent()`.

---

## Architecture and Workflow

The orchestration pipeline in `backend.py` defines a typed `TravelState` (`messages`, `user_query`, `flight_results`, `hotel_results`, `itinerary`, `llm_calls`) and routes execution sequentially from `START` to `END`:

1. **`flight_agent`** — Invokes `search_flights(query)` from `tools/flight_tool.py`. It extracts origin and destination locations from natural language (supporting explicit IATA codes, `"from X to Y"` / `"to Y from X"` patterns, city/country mappings, and `DEFAULT_ORIGIN_IATA` fallback), resolves them via `airportsdata` and `pycountry`, and queries the AviationStack `/v1/flights` endpoint.
2. **`hotel_agent`** — Invokes `tavily_search()` from `tools/tavily_tool.py` (`TavilyClient`, top 5 results with 300-character snippet truncation) to gather accommodation options matching the user query.
3. **`itinerary_agent`** — Prompts `ChatGroq` (`openai/gpt-oss-120b`) with the user request, flight results, and hotel results to generate a budget-aware itinerary.
4. **`final_agent`** — Prompts `ChatGroq` (`openai/gpt-oss-120b`) to assemble the final response across six standardized sections: Trip Summary, Flight Information, Hotel Suggestions, Day-by-Day Itinerary, Estimated Budget, and Final Recommendations.

Graph execution state is persisted to PostgreSQL using `PostgresSaver` (`langgraph-checkpoint-postgres`) over a `psycopg` connection (`autocommit=True`, `dict_row`). If `DATABASE_URL` does not specify an `sslmode` parameter, `sslmode=require` is appended automatically before initializing the checkpointer schema via `checkpointer.setup()`.

### Flight Data Note

AviationStack provides live flight status, terminal/gate metadata, and schedule information rather than ticket fares. When pricing is unavailable from the API, the workflow explicitly notes this limitation in the output.

---

## Tech Stack

- **Orchestration:** LangGraph (`1.2.2`), LangGraph Postgres Checkpointer (`3.1.0`)
- **LLM Integration:** LangChain (`1.3.2`), LangChain Groq (`1.1.3`), `openai/gpt-oss-120b`
- **Database:** PostgreSQL via `psycopg[binary]` (`3.3.4`) and `psycopg_pool` (`3.3.1`)
- **External APIs and Geo Data:** AviationStack API (`requests`), `airportsdata`, `pycountry`, Tavily Search API (`tavily-python`, `langchain-tavily`)
- **Web Dependencies:** FastAPI (`0.136.3`), Uvicorn (`0.48.0`), `python-dotenv`, `certifi`

---

## Project Structure

```text
.
├── backend.py             # LangGraph StateGraph, agent nodes, PostgreSQL checkpointer, run_travel_agent()
├── tools/
│   ├── __init__.py
│   ├── flight_tool.py     # Natural-language route parser, IATA resolver, AviationStack client
│   └── tavily_tool.py     # Tavily web search wrapper for hotel discovery
├── test.py                # CLI test script exercising search tools and run_travel_agent()
├── app.py                 # FastAPI entry point (placeholder)
├── templates/index.html   # Frontend HTML template (placeholder)
├── static/                # Frontend CSS and JS assets (placeholders)
├── demo.excalidraw        # Workflow diagram source
├── requirements.txt       # Pinned Python dependencies
└── LICENSE                # MIT License
```

---

## Prerequisites

- Python 3.10 or higher
- A running PostgreSQL instance (e.g., local PostgreSQL or Render PostgreSQL)
- API keys for Groq, AviationStack, and Tavily

---

## Environment Variables

Create a `.env` file in the repository root:

```env
# Required
DATABASE_URL=postgresql://user:password@host:5432/dbname
GROQ_API_KEY=your_groq_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
TAVILY_API_KEY=your_tavily_api_key

# Optional
DEFAULT_ORIGIN_IATA=DAC

# Optional (LangSmith observability)
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT=your_project_name
```

---

## Installation

```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS / Linux:
source venv/bin/activate

pip install -r requirements.txt
```

---

## Usage

### Run the Interactive Test Script

`test.py` tests `tavily_search`, `search_flights`, and prompts for a travel query to execute `run_travel_agent`:

```bash
python test.py
```

### Invoke Programmatically

Import `run_travel_agent` from `backend.py` to execute the graph with optional conversation thread persistence:

```python
from backend import run_travel_agent

result = run_travel_agent(
    user_input="Plan a 5-day trip from Dhaka to Tokyo under $1500",
    thread_id="user_session_01",
)

print(result["thread_id"])
print(result["answer"])
```

`run_travel_agent()` returns a dictionary containing `thread_id`, `answer`, `flight_results`, `hotel_results`, `itinerary`, and `llm_calls`.

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
