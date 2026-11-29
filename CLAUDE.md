# CLAUDE.md — portfolio-backend

FastAPI + FastRTC + LangGraph voice agent ("Nova"). Python 3.12, uv. Default branch `master`.
**Pushing to `master` deploys to production** (see Deployment). Work on a branch.

## Commands

```bash
uv sync
# Imports are relative to app/ (e.g. `from business... import`), so run from inside app/.
# The README's `uvicorn app.main:app` does NOT work.
cd app && uv run uvicorn main:app --reload --port 8000
```

- No automated tests or test runner exist.
- Settings (`app/config/settings.py`) load `.env` from the **current working directory**, or `.env.<ENV>` if `ENV` is set. Every field is required; see the README for the variable list. Running from `app/` means `.env` must be found there (or the vars exported).
- `prototypes/` holds standalone experiments (older RAG/agent scripts), not used by the app.

## Docker

- The build needs a `requirements.txt` that is not committed: `uv pip compile pyproject.toml -o requirements.txt` first (CI does this).
- The image is Python 3.13 and runs `gunicorn -c gunicorn.conf.py main:app` via `entrypoint.sh`: 1 Uvicorn worker, `preload_app = True`, so `main.py`'s import-time model loading happens once in the gunicorn master. `app/` is copied flat into `/app`.

## Architecture

### Voice flow

1. Frontend calls `POST /api/v1/portfolio-agent/turn-credentials` for short-lived Cloudflare TURN ICE servers, then posts the SDP offer to `/webrtc/offer`.
2. `/webrtc/offer` is not a hand-written route: FastRTC mounts it via `stream.mount(app)` in `app/main.py`.
3. `OrchestratorService.create_stream()` builds a FastRTC `Stream` with `ReplyOnPause`: STT (FastRTC built-in) → `PortfolioAgent.generate_response()` → TTS streamed back. A startup greeting plays on connect. VAD thresholds, sample rates and session limit (900 s) come from `FASTRTC_*` settings.
4. `PortfolioAgent` does **manual RAG**: `similarity_search(k=3)` on Pinecone (Bedrock Titan embeddings), stuffs results into the user message, then invokes a LangGraph `create_react_agent` with Gemini and **no tools**. System prompt: `app/business/prompt_templates/v1/portfolio_agent.py`.

The TURN TTL (900 s) matches the FastRTC session limit; change both together.

### Ingestion

`POST /api/v1/ingestion/upload` (multipart PDF) requires header `x-portfolio-signature` = hex HMAC-SHA256 of `APP_SECRET_MESSAGE` keyed by `APP_SECRET_KEY` (a static shared signature, not computed over the body). `IngestionService` uploads to the Supabase Storage bucket, loads with PyPDF, chunks, and upserts into the same Pinecone index the agent reads.

### Layering

- `app/presentation/`: routers, request schemas, middleware, service-level DI (`presentation/dependencies.py`).
- `app/business/`: agents, services, clients (Supabase singleton), agent/client DI (`business/dependencies.py`). DI uses `Annotated[..., Depends(...)]` aliases such as `IngestionServiceDependency`; follow that pattern.
- Gotcha: `main.py` builds one `PortfolioAgent` + `OrchestratorService` at import time for the stream, but the DI providers create **new** ones per request (the turn-credentials route instantiates `OrchestratorService`, which loads STT/TTS models). Mind latency and memory.

## Deployment

Push to `master` → `.github/workflows/build-and-deploy-to-ec2.yml` builds the image, pushes `:latest` to ECR, SSHes to EC2 and runs `docker-compose pull && up -d` in `/opt/portfolio-backend`. Compose uses `network_mode: host` (needed for WebRTC UDP). Exposed through a Cloudflare tunnel. Infra lives in `../portfolio-infrastructure`.
