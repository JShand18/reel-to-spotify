# Phase 4 — Deploy

> Run the backend without the laptop. Make the iOS Shortcut point at a stable URL.

**Milestone:** Phase 4 — Deploy  
**Status:** Not started  
**Depends on:** Phase 3 complete

---

## Goal

Deploy the FastAPI backend to a hosted environment so the iOS Shortcut works without ngrok
or Tailscale. "Send it and forget it" — share a reel anytime, tracks land in the playlist.

**Success looks like:** share a reel from Instagram while your laptop is closed; songs appear in Spotify within ~30 seconds.

---

## Scope

### In scope

- Dockerfile (Python + ffmpeg + tesseract)
- Deploy to Fly.io or Railway (decision at Phase 4 start)
- Environment variable management (secrets, not committed)
- Stable HTTPS URL for iOS Shortcut
- Basic health check endpoint (`GET /health`)
- Graceful handling of cold starts (Shortcut timeout awareness)
- README deployment section

### Out of scope

- CI/CD pipeline (nice-to-have; manual deploy is fine initially)
- Multi-user / auth beyond Spotify OAuth
- Monitoring/alerting (future)
- Custom domain (use platform-provided URL initially)

---

## Hosting decision

| Platform | Pros | Cons | Cost |
|---|---|---|---|
| **Fly.io** | Good Docker support, free tier, global edge | ffmpeg in Docker adds image size | Free tier → ~$5/mo |
| **Railway** | Simple deploy from GitHub, good DX | Less control over runtime | ~$5/mo hobby |
| **Small VPS** | Full control, ffmpeg pre-installed | Manual ops | ~$5/mo |

**Decision deferred to Phase 4 start.** Default recommendation: Fly.io (Docker-native, free tier).

---

## Module checklist

| Module / file | Description |
|---|---|
| `Dockerfile` | Python 3.12, ffmpeg, tesseract, faster-whisper model |
| `fly.toml` or `railway.json` | Platform config |
| `.dockerignore` | Exclude `.venv`, `.env`, tests |
| `api.py` | Add `GET /health` endpoint |
| `README.md` | Deployment instructions |

---

## Acceptance criteria

- [ ] **AC-1:** `GET /health` returns 200 on deployed instance.
- [ ] **AC-2:** `POST /process` works end-to-end on deployed instance (reel URL → candidates).
- [ ] **AC-3:** iOS Shortcut updated to use production URL; share flow works with laptop off.
- [ ] **AC-4:** Secrets (API keys, Spotify tokens) stored as platform env vars, not in image.
- [ ] **AC-5:** Cold start completes within iOS Shortcut timeout (~30s for Shortcuts network actions).
- [ ] **AC-6:** ffmpeg and tesseract available in container (Phase 1+2 deps).
- [ ] **AC-7:** README documents deploy steps reproducibly.

---

## Dockerfile sketch

```dockerfile
FROM python:3.12-slim

RUN apt-get update && apt-get install -y ffmpeg tesseract-ocr && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY reel_to_spotify/ reel_to_spotify/
COPY api.py .

EXPOSE 8000
CMD ["uvicorn", "api:app", "--host", "0.0.0.0", "--port", "8000"]
```

Whisper model weights: download at build time or on first request (trade-off: image size vs cold start).

---

## Secrets management

| Secret | Storage |
|---|---|
| `ANTHROPIC_API_KEY` | Platform env var |
| `SPOTIPY_CLIENT_ID/SECRET` | Platform env var |
| `SPOTIFY_PLAYLIST_ID` | Platform env var |
| `FINGERPRINT_API_KEY` | Platform env var |
| Spotify refresh token | Platform env var or persistent volume |

Spotify token: run `auth_spotify.py` locally once, copy refresh token to platform secrets.

---

## Environment variables (production)

All vars from Phases 0–3, plus:

```bash
# Production-specific
ENV=production
LOG_LEVEL=info
```

---

## Manual test plan

| # | Scenario | Expected behavior |
|---|---|---|
| T1 | Deploy, hit `/health` | 200 OK |
| T2 | Share reel via Shortcut (laptop off) | Songs added to playlist |
| T3 | Restart deployed instance | Cold start; next share still works |
| T4 | Invalid API key in env | `/process` returns 500 with logged error (not leaked to client) |

---

## Related docs

- [phase-3.md](./phase-3.md)
- [module-map.md](../architecture/module-map.md) — full dependency list for Docker
