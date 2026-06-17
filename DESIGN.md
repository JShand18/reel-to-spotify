# reel-to-spotify — Design & Handoff Doc

> **Purpose of this file:** a self-contained brain dump so any future session (human or AI)
> can pick this project up cold. Read this top-to-bottom before writing code.
> Last updated: 2026-06-17.

---

## 1. The idea

When scrolling Instagram, you constantly see Reels/posts that mention songs or artists you'd
like to save to Spotify. Doing it manually (pause → note the song → switch to Spotify → search →
add to playlist → switch back → scroll) is tedious. This project automates that.

**Inspiration:** Shazam's "auto-add everything I Shazam to a Spotify playlist" integration. We want
the same feel, but sourced from Instagram Reels.

**End-user experience we're building toward:** tap **Share** on a Reel → it goes to our service →
the song(s) are identified → they land in a Spotify playlist. "Send it and forget it."

---

## 2. Key decisions (with rationale)

These were settled in the initial design conversation. Don't relitigate without reason.

### 2a. Trigger = iOS/Android Share Sheet, NOT an Instagram DM bot

The original idea was to DM a Reel to a dedicated bot account. **We rejected the DM-bot approach.**
Reasons:

- **Official route (Instagram Graph / Messaging API):** requires a Business/Professional account
  linked to a Facebook Page + a Meta app that passes App Review for `instagram_manage_messages`.
  Bureaucratic and slow. **Worst part:** when a Reel is shared into a DM, the webhook payload is
  often an attachment with an *expiring CDN link* (or no usable media reference at all) — so the
  bot frequently cannot resolve the actual audio. This breaks the whole concept.
- **Unofficial route (e.g. `instagrapi`):** violates Instagram ToS; a brand-new server-driven
  account gets flagged/checkpointed/banned fast; fragile reverse-engineered API.

**The share-sheet approach sidesteps all of it:** no Instagram login (zero ban risk), and the
share sheet hands us the canonical public URL (`https://www.instagram.com/reel/XXXX/`) every time,
which `yt-dlp` can resolve reliably.

### 2b. Song identification = audio fingerprinting (Shazam-style), multi-modal

Chosen over metadata-only. See Section 3 — this is the heart of the project.

### 2c. Spotify = official Web API

Fully supported, sanctioned. OAuth once, store refresh token, search + add to playlist. Easy part.

---

## 3. The core design problem: videos come in several shapes

**Critical nuance (from the user):** the posts are NOT all "one background song." There are at least
three shapes, and the system must handle all of them. A single audio fingerprint is NOT enough.

| Video type | Where the song info lives | How to extract it |
|---|---|---|
| **Audio-tag post** (one track behind the video) | Background audio + IG's attached audio tag | One fingerprint of the audio |
| **Creator listing songs** (plays clips in sequence) | Multiple short audio segments | Fingerprint the audio in **chunks**, collect all unique hits |
| **Creator talking / on-screen text** | Spoken names, text overlays, **and the caption** | Speech-to-text + OCR + caption parsing → LLM extracts "artist – title" |

**Design principle:** run several extractors in parallel on every Reel, pool all candidate songs,
dedupe, resolve against Spotify, then **confirm before adding** (because spoken/OCR/multi-song
extraction is inherently fuzzy).

### The extraction pipeline (target end state)

```
Reel URL
  ├─ Caption parsing      → LLM extracts {artist, title} candidates   (cheapest, high signal)
  ├─ Chunked fingerprinting → split audio into ~10s overlapping windows,
  │                            recognize each (AudD/ACRCloud), dedupe   (handles single AND multi-song)
  ├─ Speech-to-text       → Whisper transcript → LLM extracts mentions  (talking videos)
  └─ Frame OCR            → sample frames ~1-2s → OCR → LLM extracts     (on-screen text)
        ↓
  Merge + dedupe candidates (each carries source + confidence)
        ↓
  Resolve each against Spotify search → track URI
        ↓
  Confirm (high-confidence auto-add; fuzzy ones presented for a tap via
           the iOS Shortcut "Choose from List" action)
        ↓
  Add chosen URIs to the Spotify playlist
```

---

## 4. Architecture (target end state)

```
iOS Share Sheet (Shortcut)
        │  POST { reel_url }
        ▼
┌─────────────────────────────────────────────┐
│  Backend service (Python / FastAPI)          │
│  1. Download   → yt-dlp: video + audio + caption
│  2. Extract (parallel): caption / fingerprint / STT / OCR
│  3. Resolve    → merge + dedupe → Spotify search
│  4. Confirm    → return candidate list        │
│  5. Add        → add chosen URIs to playlist   │
└─────────────────────────────────────────────┘
        │  candidate list
        ▼
Shortcut shows "Choose from List" → user taps songs → confirms → added
```

**Tech stack:** Python + FastAPI. Every piece has a mature Python lib (`yt-dlp`, `spotipy`,
`faster-whisper`, `pytesseract`, the `anthropic` SDK, `ffmpeg`).

---

## 5. Services / keys needed

| Service | Purpose | Cost |
|---|---|---|
| **Spotify Developer app** | Add tracks to playlist (OAuth, store refresh token) | Free |
| **ACRCloud** *or* **AudD** | Audio fingerprinting | ACRCloud free tier / AudD ~$5+/mo. Chunking multiplies calls — pick by pricing |
| **Anthropic API (Claude)** | Extract {artist, title} from caption / transcript / OCR | Cheap (see §7) |
| **Whisper** (local `faster-whisper`) | Speech-to-text | Free (local) |
| **yt-dlp + ffmpeg** | Download reel video/audio + caption | Free |
| Hosting (Fly.io / Railway / VPS) or ngrok/Tailscale for local testing | Make backend reachable from phone | Free–cheap |

---

## 6. Build phases (incremental, each testable)

- **Phase 0 — Prove the spine (no phone, no fingerprinting).** Local script: paste a reel URL →
  `yt-dlp` gets caption + metadata → LLM parses caption → Spotify search → add to playlist.
  Validates the riskiest plumbing (Spotify OAuth + download + add). **← we are about to build this.**
- **Phase 1 — Fingerprinting + multi-song.** Chunked audio recognition; test on an audio-tag reel
  AND a "creator lists 5 songs" reel. Merge + dedupe. **(Needs `ffmpeg` — `brew install ffmpeg`.)**
- **Phase 2 — Speech-to-text + OCR.** The fuzzy extractors for talking / text-overlay videos.
- **Phase 3 — Confirmation UX + iOS Shortcut.** Backend endpoint the Shortcut POSTs to; render
  "Choose from List".
- **Phase 4 — Deploy.** Fly.io / Railway so it runs without the laptop.

---

## 7. Claude API specifics (verified against the claude-api skill, 2026-06-16)

- **Use `client.messages.parse()` with a Pydantic schema** for extraction — it validates the
  response against the schema automatically (no manual JSON parsing). Pass the schema via
  `output_format=YourPydanticModel`.
- **Model:** default to `claude-opus-4-8` (the recommended default). **Cost lever:** for this
  high-volume, mechanical extraction task, `claude-haiku-4-5` ($1/$5 per MTok vs Opus $5/$25) is
  the obvious downgrade — but that's a deliberate user choice, so it's exposed as the `MODEL` env
  var (default `claude-opus-4-8`). Flip to `claude-haiku-4-5` if cost matters more than quality.
- Model IDs are exact strings (no date suffix): `claude-opus-4-8`, `claude-haiku-4-5`,
  `claude-sonnet-4-6`.
- SDK auth: `anthropic.Anthropic()` reads `ANTHROPIC_API_KEY` from env. Don't hardcode keys.
- Adaptive thinking is the default mode on Opus 4.8; for cheap extraction it's not needed —
  a plain `messages.parse()` call is fine.

### Sketch of the extraction call

```python
from pydantic import BaseModel
import anthropic

class Song(BaseModel):
    artist: str
    title: str
    confidence: float       # 0.0–1.0, model's confidence this is a real song mention
    source_quote: str       # the caption snippet it came from

class SongList(BaseModel):
    songs: list[Song]

client = anthropic.Anthropic()
resp = client.messages.parse(
    model="claude-opus-4-8",            # or claude-haiku-4-5 for cost
    max_tokens=2000,
    system=("Extract every distinct song mentioned in this Instagram caption as "
            "{artist, title}. If no songs are mentioned, return an empty list. "
            "Do not invent songs."),
    messages=[{"role": "user", "content": caption_text}],
    output_format=SongList,
)
candidates = resp.parsed_output.songs
```

---

## 8. Module contracts (SOLID architecture)

The codebase follows SOLID principles with explicit protocol contracts between modules.
The pipeline depends on **interfaces**, not concrete implementations — so extractors, downloaders,
and Spotify clients can be swapped without changing orchestration logic.

**Key protocols:** `ReelDownloader`, `SongExtractor`, `TrackResolver`, `PlaylistWriter`

**Full specs:** [`docs/architecture/contracts.md`](docs/architecture/contracts.md)  
**Module map:** [`docs/architecture/module-map.md`](docs/architecture/module-map.md)

### LLM provider

Phase 0 uses the **Anthropic SDK** (`client.messages.parse()` + Pydantic) inside
`AnthropicCaptionExtractor`, which implements `SongExtractor`. The pipeline never imports Anthropic
directly. To swap to OpenRouter later, implement `OpenRouterCaptionExtractor(SongExtractor)` and
change the CLI wiring — pipeline code unchanged.

---

## 9. Build phases and specs

Each phase has a detailed spec with acceptance criteria, module checklist, and test plan.

| Phase | Spec | Status |
|---|---|---|
| 0 — Caption spine | [`docs/specs/phase-0.md`](docs/specs/phase-0.md) | **Next up** |
| 1 — Fingerprinting | [`docs/specs/phase-1.md`](docs/specs/phase-1.md) | Not started |
| 2 — STT + OCR | [`docs/specs/phase-2.md`](docs/specs/phase-2.md) | Not started |
| 3 — Confirmation + Shortcut | [`docs/specs/phase-3.md`](docs/specs/phase-3.md) | Not started |
| 4 — Deploy | [`docs/specs/phase-4.md`](docs/specs/phase-4.md) | Not started |

**GitHub tracking:** milestones, labels, issues, and project board — see
[`docs/workflow/github.md`](docs/workflow/github.md) and [`CONTRIBUTING.md`](CONTRIBUTING.md).

Phase 0 file layout and implementation notes are in [`docs/specs/phase-0.md`](docs/specs/phase-0.md).

---

## 10. Open questions / decisions still pending

- **Fingerprinting provider:** ACRCloud vs AudD — decide in Phase 1 based on pricing against
  expected reels/day. Chunking a 60s reel into ~6 windows = ~6 recognition calls per reel.
- **Confirmation policy:** exact threshold for auto-add vs ask. (Phase 3.)
- **Hosting target:** Fly.io vs Railway vs small VPS. (Phase 4.)
- ~~**Spotify dev app:** does the user already have client ID/secret?~~ **Resolved** — user has a Spotify Developer account.
- **OpenRouter migration:** optional; `SongExtractor` protocol supports swapping without pipeline changes.

---

## 11. Notes / caveats

- **Downloading IG videos via yt-dlp is a gray area in IG's ToS.** For personal, single-user use
  it's low-risk, and this approach avoids the *account-ban* risk entirely (we never log into IG).
  Worth knowing it's not officially sanctioned.
- **Fingerprinting cost is the main ongoing expense** once Phase 1 lands (calls scale with chunks
  per reel). Caption/STT/OCR extraction via Claude is comparatively cheap, especially on Haiku.
- **Environment:** Python 3.12.1 confirmed on the dev machine; `brew` available (use it for
  `ffmpeg` at Phase 1). macOS (darwin).
