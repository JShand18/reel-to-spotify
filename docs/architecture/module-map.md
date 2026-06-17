# Module Map

> How the codebase is organized, which module owns what, and how build phases map to modules.

Last updated: 2026-06-17.

---

## Package layout

```
reel-to-spotify/
├── reel_to_spotify/           # importable package
│   ├── __init__.py
│   ├── models.py              # domain types (SongCandidate, ReelMetadata, etc.)
│   ├── errors.py              # DownloadError, ExtractionError, SpotifyAuthError, ...
│   ├── contracts.py           # Protocol definitions (ReelDownloader, SongExtractor, ...)
│   ├── config.py              # env var loading + validation
│   ├── download.py            # YtDlpDownloader
│   ├── extract.py             # AnthropicCaptionExtractor, AudioTagExtractor
│   ├── spotify_client.py      # SpotifyTrackResolver, SpotifyPlaylistWriter
│   └── pipeline.py            # Pipeline orchestrator
├── auth_spotify.py            # one-time OAuth CLI (outside package)
├── run.py                     # CLI entrypoint
├── tests/
│   ├── test_pipeline.py       # fake injectors, dedupe logic
│   └── ...
├── requirements.txt
├── .env.example
└── docs/                      # you are here
```

---

## Dependency diagram

```mermaid
flowchart TB
    subgraph entry [Entry Points]
        RunPy["run.py"]
        AuthPy["auth_spotify.py"]
        FutureAPI["FastAPI app (Phase 3+)"]
    end

    subgraph orchestration [Orchestration]
        Pipeline["pipeline.py"]
        Config["config.py"]
    end

    subgraph contracts [Contracts]
        Models["models.py"]
        Protocols["contracts.py"]
        Errors["errors.py"]
    end

    subgraph implementations [Implementations]
        Download["download.py"]
        Extract["extract.py"]
        Spotify["spotify_client.py"]
    end

    subgraph external [External Services]
        YtDlp["yt-dlp"]
        Claude["Anthropic API"]
        SpotifyAPI["Spotify Web API"]
        Fingerprint["ACRCloud/AudD (Phase 1)"]
        Whisper["faster-whisper (Phase 2)"]
        OCR["pytesseract (Phase 2)"]
    end

    RunPy --> Pipeline
    RunPy --> Config
    AuthPy --> Spotify
    FutureAPI --> Pipeline

    Pipeline --> Protocols
    Pipeline --> Models
    Pipeline --> Download
    Pipeline --> Extract
    Pipeline --> Spotify

    Download --> YtDlp
    Extract --> Claude
    Spotify --> SpotifyAPI

    Extract -.-> Fingerprint
    Extract -.-> Whisper
    Extract -.-> OCR
```

**Key rule:** `pipeline.py` imports protocols and models only. It never imports `anthropic`,
`spotipy`, or `yt_dlp` directly.

---

## Module responsibilities

| Module | Owns | Depends on |
|---|---|---|
| `models.py` | Pydantic domain types | pydantic |
| `errors.py` | Exception hierarchy | — |
| `contracts.py` | Protocol definitions | models |
| `config.py` | Env var loading, validation | python-dotenv |
| `download.py` | `YtDlpDownloader` | yt-dlp, models, errors |
| `extract.py` | All `SongExtractor` impls | anthropic (Phase 0), models, errors |
| `spotify_client.py` | Resolver + playlist writer | spotipy, models, errors |
| `pipeline.py` | Orchestration, dedupe, result assembly | contracts, models |
| `run.py` | CLI arg parsing, wires concrete impls | pipeline, config, all impls |
| `auth_spotify.py` | One-time OAuth browser flow | spotipy |

---

## Phase-to-module mapping

| Phase | New/changed modules | New extractors | External deps added |
|---|---|---|---|
| **0 — Caption spine** | All core modules | `AnthropicCaptionExtractor`, `AudioTagExtractor` | anthropic, spotipy, yt-dlp |
| **1 — Fingerprinting** | `extract.py`, `download.py` | `FingerprintExtractor` | ffmpeg, ACRCloud or AudD |
| **2 — STT + OCR** | `extract.py`, `download.py` | `WhisperExtractor`, `OcrExtractor` | faster-whisper, pytesseract |
| **3 — Confirmation + Shortcut** | New `api.py` (FastAPI) | — | FastAPI, uvicorn |
| **4 — Deploy** | `Dockerfile`, hosting config | — | Fly.io/Railway |

---

## SOLID in practice: adding a new extractor

Example: adding fingerprinting in Phase 1.

1. Implement `FingerprintExtractor` in `extract.py` satisfying `SongExtractor`
2. Update `download.py` to optionally download audio to temp dir
3. Add extractor to the list in `run.py`: `extractors=[..., FingerprintExtractor()]`
4. **Do not change** `pipeline.py` merge/dedupe logic (it already handles multiple sources)

Example: swapping Anthropic for OpenRouter.

1. Implement `OpenRouterCaptionExtractor(SongExtractor)` in `extract.py`
2. Change one line in `run.py` wiring
3. **Do not change** pipeline, models, or Spotify modules

---

## Configuration surface

All config via environment variables (loaded in `config.py`):

| Variable | Phase | Required | Default |
|---|---|---|---|
| `ANTHROPIC_API_KEY` | 0 | yes | — |
| `MODEL` | 0 | no | `claude-opus-4-8` |
| `SPOTIPY_CLIENT_ID` | 0 | yes | — |
| `SPOTIPY_CLIENT_SECRET` | 0 | yes | — |
| `SPOTIPY_REDIRECT_URI` | 0 | no | `http://127.0.0.1:8888/callback` |
| `SPOTIFY_PLAYLIST_ID` | 0 | yes | — |
| `FINGERPRINT_API_KEY` | 1 | yes | — |
| `FINGERPRINT_PROVIDER` | 1 | no | `acrcloud` |
| `OPENROUTER_API_KEY` | optional | no | — |

See `.env.example` (created in Phase 0 scaffold issue).

---

## Related docs

- [contracts.md](./contracts.md) — full protocol specs, error types, invariants
- [../specs/phase-0.md](../specs/phase-0.md) — Phase 0 acceptance criteria and file checklist
- [../../DESIGN.md](../../DESIGN.md) — high-level design decisions and rationale
