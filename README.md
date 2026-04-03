# AI Sales Automation Agent

## Overview

This project demonstrates an AI-powered sales automation workflow:
1. Users send a message via Telegram bot.
2. FastAPI receives the webhook event and parses the customer query.
3. System sends a structured prompt to an LLM (OpenAI/Claude-like API).
4. LLM returns product suggestions + quote details.
5. Response is stored in SQLite and sent to user.

## Features
- Telegram webhook endpoint
- OpenAI chat completion integration
- SQLite tracking with SQLAlchemy
- Autonomously structured business response

## Setup

1. Create a virtual environment and install dependencies:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

2. Configure `.env`:

```
OPENAI_API_KEY=sk-...
TELEGRAM_BOT_TOKEN=123456:ABC-DEF
TELEGRAM_WEBHOOK_URL=https://your-host/telegram/webhook
DATABASE_URL=sqlite:///./data/sales_automation.db
MODEL=gpt-4o-mini
```

3. Start the app:

```bash
uvicorn src.main:app --reload --host 0.0.0.0 --port 8000
```

4. Set Telegram webhook (example):

```bash
curl -X POST "https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/setWebhook" -d "url=${TELEGRAM_WEBHOOK_URL}"
```

## Endpoints
- `GET /health`
- `POST /telegram/webhook`
- `POST /sales/query`

## Quick test

```bash
curl -X POST http://localhost:8000/sales/query -H 'Content-Type: application/json' -d '{"user_id": 1, "user_name": "Test", "message": "I need 20 units of industrial water pumps for a factory project with delivery in 3 weeks."}'
```
