# py-port-env

FastAPI with a committed **`.env`** declaring `PORT=8090`.

## Expected on deploy
**Port inference → 8090 via the `.env` chain** (above the source regex / AI
fallback). No `EXPOSE`, no compose; the only port signal is `.env` (`PORT=8090`),
which is not FastAPI's default (8000). The Procfile binds `${PORT:-8000}`, so if
the platform injects `PORT=8090` the app listens on 8090 too. Verify port=8090.

> `.env` is intentionally committed (no secrets, just `PORT`).

## Run
```bash
pip install -r requirements.txt
PORT=8090 uvicorn main:app --host 0.0.0.0 --port 8090
```
