# Arbitrage 2.0

<p align="center">
  <img src="docs/img/cover.jpg" alt="Arbitrage 2.0 cover" width="560">
</p>

A multi-agent marketplace where one buyer agent negotiates with up to 10 seller agents, each with its own inventory, pricing policy and personality. Negotiations are opaque (the buyer never sees seller costs) and every decision is LLM-driven.

Winner of the Qualcomm Edge AI Track and Visa Challenge Track at HackNYU, and Best Use of Galileo at Daytona Hack Sprint NYC.

## Architecture

![Architecture](docs/assets/latest_architecture.png)

- **Daytona**: runs each negotiation simulation in an isolated sandbox.
- **Tigris**: stores full buyer-seller logs for deal analysis and policy updates.
- **Galileo**: tracks agents round by round, including strategy shifts and policy updates.
- **On-device**: LM Studio with Qwen3-1.7B on Snapdragon X Elite, no cloud needed.
- **Cloud**: OpenRouter (Gemini, Claude) for reasoning and post-deal analysis.

Flow: buyer message, @mention routing, parallel seller replies, accept/reject/continue decision, deal analysis, seller policy updates.

## Stack

FastAPI, LangGraph, SQLite with SQLAlchemy, SSE streaming, Next.js, Tailwind, Zustand.

## Run

```bash
cd backend
poetry install
cp env.template .env   # set LM Studio or OPENROUTER_API_KEY, plus Daytona, Tigris, Galileo keys
python -m app.core.database
uvicorn app.main:app --reload --port 8000

cd ../frontend
npm install && npm run dev
```

More detail is in [`docs/`](docs/).
