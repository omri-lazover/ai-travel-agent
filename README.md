# AI Travel Agent

AI Travel Agent helps you plan a trip to a specific destination or find one that fits your budget.

> We’re flying from New York in June. Where can two of us go for four days for under $1,600? We’d like a beach and good local food.

The agent looks up flights, hotels, weather and nearby attractions. It returns up to three options with a day-by-day itinerary and a cost breakdown. Daily spending is an estimate. The booking links let you check current prices yourself.

## How it works

A supervisor decides which destination to search next based on the results so far. For each city, the app runs the searches in parallel. Python code checks the proposed prices against the search results and recalculates the totals. If a plan fails verification, the agent can try again.

```mermaid
flowchart TD
    request([Trip request]) --> supervisor[Supervisor]
    supervisor --> search[Search destinations]
    search -->|Results| supervisor
    supervisor --> draft[Build itineraries]
    draft --> check{Passes verification?}
    check -->|No| supervisor
    check -->|Yes| trips([Trip options])
```

[Implementation details](ARCHITECTURE.md)

## Run locally

Install the dependencies in a Python 3.11+ virtual environment.

```bash
python -m pip install -r requirements.txt
```

Create a `.env` file in the project directory. The RapidAPI key needs access to `booking-com15.p.rapidapi.com` for flights and hotels.

```dotenv
LLM_API_KEY=your_key
LLM_BASE_URL=https://api.llmod.ai/v1
LLM_MODEL=your_model
RAPIDAPI_KEY=your_rapidapi_key
```

Start the FastAPI server and open [localhost:8001](http://127.0.0.1:8001).

```bash
python -m uvicorn app.main:app --port 8001
```

Optional integrations include Pinecone for Wikivoyage search, OpenTripMap for attractions and Supabase for caching and trip storage. See [app/config.py](app/config.py) for the settings.

## Tests

The unit tests run without API keys.

```bash
python -m pip install pytest
python -m pytest -q tests/
```

Built by [Omri Lazover](https://github.com/omri-lazover) and [Ofek Fuchs](https://github.com/ofekfuchs).
