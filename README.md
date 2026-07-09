# Movie Recommender Chatbot

Full-stack chatbot project that recommends movies using a React frontend and Flask/WebSocket backend. The app supports conversational input, intent matching, fallback handling, reset flow, connection status, and chat export.

## Highlights

- React chat interface with message bubbles, input bar, typing state, reset, and export.
- Flask backend with WebSocket communication.
- Intent JSON for genre/preference matching.
- Lightweight rule-based recommendation flow.

## Tech Stack

- React
- JavaScript
- Flask
- WebSockets
- Python

## Repository Structure

```text
frontend/        React application
backend/         Flask/WebSocket backend and chatbot engine
backend/intents.json
```

## How to Run

Backend:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Frontend:

```bash
cd frontend
npm install
npm start
```

## Screenshot

![Movie recommender chatbot interface](screenshots/chat-ui.png)

## My Role

I built the frontend chat flow, backend chatbot engine, WebSocket connection, intent handling, and export/reset user flows.

## Limitations and Next Steps

- Replace rule-based recommendations with an API or dataset-driven recommender.
- Add tests for backend intent matching and frontend states.
