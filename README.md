# PolyMind

A full-stack AI chat app: React + Node/Express + MongoDB, with models served through [OpenRouter](https://openrouter.ai). Optional document Q&A (RAG) runs as a small Python service.

- Live demo: [polymind-red.vercel.app](https://polymind-red.vercel.app)
- The backend is on Render's free tier, so the first request after idle can take 20–30 seconds. The UI tells you when this is happening.
- Document Q&A isn't deployed. It only works when you run the Python service yourself.

## Features

- Sign up / sign in (JWT + bcrypt), with per-user conversations stored in MongoDB
- Conversation list grouped by Today / Yesterday / Previous 7 days / Older, with search and delete
- **Model fallback**: set several OpenRouter models; if one is rate limited or unavailable the next is used, and the UI shows which model answered
- Markdown replies with tables, syntax-highlighted code and one-click copy
- AI-generated conversation titles (created after the reply, so they never slow the answer)
- Retry button when a request fails
- Light and dark themes, responsive down to phone width
- Optional: upload PDF / DOCX / TXT / MD and ask questions about it (the button only appears when the backend has document Q&A enabled)
- Rate limiting on auth, chat and upload endpoints

## Project layout

```
Backend/              Express API  (config.js, app.js, server.js, routes/, utils/, tests/)
Backend/ai_services/  Optional FastAPI RAG service (embeddings + ChromaDB)
Frontend/             React + Vite app
```

## Run locally

Requires Node 20+. Python 3.10+ only if you want document Q&A.

```bash
# 1. API
cd Backend
npm install
cp .env.example .env      # fill in MONGODB_URI, JWT_SECRET, OPENROUTER_API_KEY
npm run dev

# 2. Frontend (new terminal)
cd Frontend
npm install
cp .env.example .env      # VITE_API_URL=http://localhost:8080
npm run dev               # http://localhost:5173
```

The API refuses to start and prints exactly what is missing if a required variable isn't set.

### Document Q&A (optional)

```bash
cd Backend/ai_services
pip install -r requirements.txt
uvicorn main:app --port 8001
```

Then add `RAG_SERVICE_URL=http://localhost:8001` to `Backend/.env` and restart the API. If you deploy the Python service, set the same `RAG_API_KEY` on both sides so only your API can call it.

## Deploying

| Where | Set |
|---|---|
| Render (API) | `MONGODB_URI`, `JWT_SECRET`, `OPENROUTER_API_KEY`, `FRONTEND_URL=https://<your-vercel-domain>` |
| Vercel (frontend) | `VITE_API_URL=https://<your-render-domain>` |

`FRONTEND_URL` must match the site's address exactly (a trailing slash is fine) or the browser will block every API call. Use `GET /health` as Render's health check path.
On MongoDB Atlas, allow Render's IP in Network Access (or `0.0.0.0/0` for a hobby project).

## Tests

```bash
cd Backend && npm test
```

17 integration tests run the real Express app against a fake OpenRouter server and in-memory model stand-ins. They need no database or API key. They cover auth, validation, model fallback, error mapping, CORS, rate limiting and per-user data isolation.

## Known limitations

- Replies are not streamed; the answer appears all at once after the model finishes.
- Free OpenRouter models are rate limited and change over time. Check [openrouter.ai/models](https://openrouter.ai/models?q=free) and update `OPENROUTER_MODELS` if answers start failing.
- Uploaded documents are per user, not per conversation: every chat can draw on everything you've uploaded, and there's no screen yet to list or remove documents.
- The sign-in token is kept in `localStorage` and lasts 7 days. There is no refresh token, password reset or email verification.
- The vector store is a local folder. It is wiped when a free-tier host redeploys.

## Roadmap

- [ ] Streaming responses
- [ ] Document manager (list / delete), per-chat document scope
- [ ] Password reset
- [ ] Let users pick the model per chat
