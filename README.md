# AI Travel Agent

Compare the cost of a whole trip before choosing a destination. This FastAPI app turns a plain-English request into up to three travel plans, each with flights, a hotel, weather, a daily itinerary and an estimated total.

Built by [Omri Lazover](https://github.com/omri-lazover) and [Ofek Fuchs](https://github.com/ofekfuchs) for the AI Agents course at the Technion. This is Omri’s fork of our [shared project](https://github.com/ofekfuchs/ai-travel-agent).

[Run locally](#run-locally) · [Architecture](#how-it-works) · [API](#use-the-api) · [Tests](#run-the-tests)

## Which trip actually costs less?

> We’re flying from New York in June. Find us a four-day beach trip for two under $1,600. We like snorkeling and local food.

A cheaper flight can lead to a more expensive trip. Here’s an illustrative comparison using sample prices in USD.

| Cost for two travelers | Miami | San Juan |
|---|---:|---:|
| Round-trip flights | $220 × 2 | $290 × 2 |
| Hotel for three nights | $840 | $540 |
| Estimated daily spending | $400 | $400 |
| **Total** | **$1,680** | **$1,520** |

**San Juan comes in $80 under budget.** The hotel saves $300, more than offsetting the extra $140 in airfare. The agent also uses the travelers’ interests to suggest activities for each day.

The app links to flight and hotel searches. Prices and availability can change before checkout. It never makes a reservation.

## How it works

The **Supervisor** runs a ReAct loop. After each destination search, it reads the results and decides whether to search another city, ask a question, revise the plan or build packages. All five components share one [state object](app/models/shared_state.py).

| Component | What it does |
|---|---|
| [Supervisor](app/agents/supervisor.py) | Chooses the next action based on available offers, constraints and remaining model calls. |
| [Planner](app/agents/planner.py) | Extracts dates, budget and preferences, then groups search tasks by destination. It can retrieve Wikivoyage passages from Pinecone. |
| [Executor](app/agents/executor.py) | Runs up to four tools in parallel per batch without calling a chat model. |
| [Trip Synthesizer](app/agents/synthesizer.py) | Drafts itineraries, matches prices to search results and recalculates totals in Python. |
| [Verifier](app/agents/verifier.py) | Checks dates, prices and required fields, then uses a model to assess the plan. A failed rule can trigger replanning. |

The [request loop](app/main.py) limits each request to **8 supervisor rounds and 12 chat model calls**. Before drafting itineraries, it estimates a minimum cost using the cheapest fares and hotel stay found, plus $50 per traveler per day. If that estimate exceeds the budget by more than 5%, the app shows the gap and suggests what to adjust.

![Travel request flowing through the Supervisor, Planner, search tools, budget check, Trip Synthesizer and Verifier](architecture.png)

[Explore the architecture and data flow](ARCHITECTURE.md)

## Run locally

Use Python 3.11 or newer. FastAPI serves the [chat interface](frontend/) and API from the same process.

```bash
git clone https://github.com/omri-lazover/ai-travel-agent.git
cd ai-travel-agent
python -m venv .venv
```

Activate the environment with `source .venv/bin/activate` on macOS or Linux, or `.\.venv\Scripts\Activate.ps1` in Windows PowerShell. Then install the dependencies.

```bash
python -m pip install -r requirements.txt
```

Create a local `.env` in the repository root. Replace the placeholders with your model settings and a RapidAPI key with access to the Booking.com flights and hotels API at `booking-com15.p.rapidapi.com`.

```dotenv
LLM_API_KEY=your_key
LLM_BASE_URL=https://api.llmod.ai/v1
LLM_MODEL=your_chat_model
RAPIDAPI_KEY=your_rapidapi_key
```

<details>
<summary>Optional integrations and data setup</summary>

| Integration | Configuration |
|---|---|
| Open-Meteo | No key needed. The app uses forecasts for near-term trips and historical averages for later dates. |
| OpenTripMap | Set `OPENTRIPMAP_API_KEY` to fetch nearby attractions. |
| Pinecone | Set `PINECONE_API_KEY`, `PINECONE_INDEX_NAME` and `EMBEDDING_MODEL`. Use an index with dimensions matching your embedding model. |
| Supabase | Set `SUPABASE_URL` and `SUPABASE_ANON_KEY`. The [cache](app/utils/cache.py) and [trip store](app/utils/trip_store.py) use the tables `cache`, `trips`, `sessions` and `execution_logs`. |

To preview the cost of indexing Wikivoyage articles, run `python scripts/seed_test_data.py --dry-run`. To embed and upload a small batch, run `python scripts/seed_test_data.py --batch 5`. Embedding calls may incur charges.

</details>

Start the server.

```bash
python -m uvicorn app.main:app --host 127.0.0.1 --port 8001
```

Open the [chat interface](http://127.0.0.1:8001/) and try the beach trip above. Expand the execution trace to inspect the prompts and responses behind the recommendations.

## Use the API

```bash
curl -X POST http://127.0.0.1:8001/api/execute \
  -H "Content-Type: application/json" \
  -d '{"prompt":"Four days in Rome from London in September for two, under $2000. We love food and history."}'
```

`POST /api/execute` accepts a `prompt` and an optional `session_id`. To keep context across API requests, choose a unique session ID and reuse it for follow-ups. Active conversation memory lives in the server process.

| Response field | Meaning |
|---|---|
| `status` | `ok` or `error`. An over-budget result can still have status `ok`. |
| `error` | Error message on failure, otherwise `null`. |
| `response` | A string or `null`. Trip packages, clarification questions and budget results are serialized as JSON inside this field. |
| `steps` | Ordered model calls with the module name, prompt and response. |

The [local API docs](http://127.0.0.1:8001/docs) also cover `GET /health`, `GET /api/agent_info`, `GET /api/model_architecture` and `GET /api/team_info`.

## Run the tests

The [deterministic tests](tests/test_deterministic.py) cover pricing, date checks, destination grouping, session handling and model call limits. They run without a server or API keys.

```bash
python -m pip install pytest
python -m pytest -q tests/
```

For integration checks, start the server first. These commands can use live services and consume API credits.

```bash
python scripts/check_endpoints.py --base-url http://127.0.0.1:8001
python scripts/test_e2e_smoke.py --base-url http://127.0.0.1:8001
python scripts/test_tools_dry.py
```
