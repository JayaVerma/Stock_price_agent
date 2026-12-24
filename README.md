# Multi-Agent Stock Research Agent

A multi-agent system that researches NYSE stocks and suggests short-term trades. A LangGraph **supervisor** hands work to four specialist agents, one at a time. The agents get live web data through **Bright Data's MCP server** (Model Context Protocol).

> For learning and demonstration only. This is not financial advice.

## How it works

```
                 ┌──────────────────────┐
  user query ──► │   Supervisor agent   │ ──► final recommendation
                 └──────────┬───────────┘
        hands off to one agent at a time, then takes control back
   ┌──────────────┬─────────┴────────┬──────────────────────┐
   ▼              ▼                  ▼                      ▼
Stock finder   Market data        News analyst        Price recommender
picks 2 NYSE   price, volume,     last 3–5 days of    Buy / Sell / Hold
stocks         trends, RSI,       news, tagged        with a target
               moving averages    positive/negative/  price in USD
                                  neutral
        └──────── all agents call Bright Data MCP tools ────────┘
```

| Agent | Job |
|---|---|
| `stock_finder_agent` | Picks 2 liquid, actively traded NYSE stocks (no penny stocks) and explains each choice |
| `market_data_agent` | Collects current and previous close price, volume, 7- and 30-day trend, RSI, 50/200-day moving averages and any volume or volatility spikes |
| `news_analyst_agent` | Summarizes recent news for each stock, tags it positive, negative or neutral, and notes the likely short-term effect |
| `price_recommender_agent` | Combines the data and news into a Buy, Sell or Hold call with an entry or exit price for the next trading day |

The agents are built with `create_react_agent`, and the coordinator with `langgraph_supervisor.create_supervisor` (`output_mode="full_history"`). Every agent uses OpenAI `gpt-4.1` through `init_chat_model`. `langchain-mcp-adapters` starts the Bright Data MCP server (`npx @brightdata/mcp`) over stdio and turns its tools into LangChain tools.

## Files

| File | What it is |
|---|---|
| `stock_prediction_agent.py` | The full multi-agent pipeline (entry point) |
| `single_bright_data_agent.py` | A minimal single agent for checking that the Bright Data MCP tools work |
| `requirements.txt` | Python dependencies |
| `.env.copy` | Template for the environment variables |

## Setup

You need:
- Python 3.10+
- Node.js, because `npx` launches the Bright Data MCP server
- An OpenAI API key and a Bright Data API token

```bash
git clone https://github.com/JayaVerma/Stock_price_agent.git
cd Stock_price_agent
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.copy .env    # then fill in your own keys
```

`.env`:

```ini
OPENAI_API_KEY=your_openai_api_key
BRIGHT_DATA_API_TOKEN=your_bright_data_token
WEB_UNLOCKER_ZONE=unblocker
BROWSER_ZONE=scraping_browser
```

## Run

```bash
python single_bright_data_agent.py    # quick check: one agent, one tool call
python stock_prediction_agent.py      # full pipeline
```

The script prints each hand-off between the supervisor and the agents. It ends with the supervisor's summary: two stocks, each with an action, a target price in USD and the reasoning.

## Notes

- **Async tools:** MCP tools are async-only, so the graph runs with `supervisor.astream(...)`. The sync `.stream()` fails on the first tool call.
- **Live data:** results depend on what Bright Data can fetch at run time, so two runs can recommend different stocks.

## Ideas for next steps

- Support NASDAQ and other exchanges
- Return structured output (Pydantic) instead of plain text
- Add a Streamlit front end
