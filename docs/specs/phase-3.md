# Phase 3 — Confirmation UX + iOS Shortcut

> Turn the CLI pipeline into a service the phone can call. Add user confirmation for fuzzy
> extractions before tracks land in the playlist.

**Milestone:** Phase 3 — Confirmation + Shortcut  
**Status:** Not started  
**Depends on:** Phase 2 complete (or Phase 1 if STT/OCR deferred)

---

## Goal

**End-user experience:** tap Share on a Reel → iOS Shortcut POSTs URL to backend → backend returns
candidate songs → Shortcut shows "Choose from List" → user taps songs to confirm → added to playlist.

**Success looks like:** share a reel from Instagram on your phone, pick songs from a list, and they appear in your Spotify playlist within ~30 seconds.

---

## Scope

### In scope

- FastAPI backend with two endpoints:
  - `POST /process` — accepts `{reel_url}`, runs pipeline extractors, returns candidate list
  - `POST /confirm` — accepts `{reel_url, chosen_uris}`, adds selected tracks to playlist
- Confirmation policy: auto-add high-confidence; present fuzzy ones for user tap
- iOS Shortcut definition (exportable `.shortcut` or step-by-step build instructions)
- Local testing via ngrok or Tailscale (phone → laptop)
- Response format optimized for Shortcuts "Choose from List" action

### Out of scope

- Android share intent (future; iOS first)
- Web UI / dashboard
- User accounts / multi-user auth
- Production deployment (Phase 4)

---

## API contract

### `POST /process`

**Request:**
```json
{ "reel_url": "https://www.instagram.com/reel/XXXX/" }
```

**Response:**
```json
{
  "reel_id": "XXXX",
  "candidates": [
    {
      "artist": "The Weeknd",
      "title": "Blinding Lights",
      "confidence": 0.95,
      "source": "audio_tag",
      "spotify_uri": "spotify:track:...",
      "spotify_name": "Blinding Lights",
      "auto_add": true
    },
    {
      "artist": "Drake",
      "title": "God's Plan",
      "confidence": 0.55,
      "source": "stt",
      "spotify_uri": "spotify:track:...",
      "spotify_name": "God's Plan",
      "auto_add": false
    }
  ],
  "auto_added": ["spotify:track:..."],
  "needs_confirmation": ["spotify:track:..."]
}
```

### `POST /confirm`

**Request:**
```json
{
  "reel_url": "https://www.instagram.com/reel/XXXX/",
  "chosen_uris": ["spotify:track:...", "spotify:track:..."]
}
```

**Response:**
```json
{
  "added": ["spotify:track:..."],
  "skipped": [],
  "failed": []
}
```

---

## Confirmation policy

| Condition | Behavior |
|---|---|
| `confidence >= 0.9` AND `source` in (`audio_tag`, `fingerprint`) | Auto-add |
| `confidence >= 0.8` AND `source == caption` | Auto-add |
| Everything else | Present in "Choose from List" |

Thresholds configurable via env vars for tuning.

---

## Module checklist

| Module / file | Description |
|---|---|
| `api.py` | FastAPI app, `/process` and `/confirm` endpoints |
| `pipeline.py` | Split into `extract_phase()` and `confirm_phase()` |
| `config.py` | `AUTO_ADD_THRESHOLD`, `API_HOST`, `API_PORT` |
| `shortcuts/` | iOS Shortcut build instructions or exported file |
| `tests/test_api.py` | Endpoint tests with mocked pipeline |

---

## Acceptance criteria

- [ ] **AC-1:** `POST /process` with a valid reel URL returns candidate list within 60s.
- [ ] **AC-2:** High-confidence candidates are auto-added; response includes `auto_added` list.
- [ ] **AC-3:** Low-confidence candidates appear in `needs_confirmation`; not auto-added.
- [ ] **AC-4:** `POST /confirm` with chosen URIs adds only those tracks.
- [ ] **AC-5:** iOS Shortcut successfully calls both endpoints from the Share Sheet.
- [ ] **AC-6:** Shortcut "Choose from List" displays artist + title for each candidate.
- [ ] **AC-7:** Invalid reel URL returns 400 with clear error message.
- [ ] **AC-8:** Service reachable from phone via ngrok/Tailscale during local dev.

---

## iOS Shortcut flow

```
Share Sheet (Instagram Reel)
  → Get URLs from Input
  → POST to {BASE_URL}/process with reel_url
  → Get Dictionary Value: needs_confirmation
  → If needs_confirmation is not empty:
      → Choose from List (display: "{artist} - {title}")
      → POST to {BASE_URL}/confirm with chosen_uris
  → Show Notification: "Added N songs to playlist"
```

`BASE_URL` stored as Shortcut variable (ngrok URL during dev; production URL in Phase 4).

---

## Environment variables (added)

```bash
AUTO_ADD_THRESHOLD=0.8
API_HOST=0.0.0.0
API_PORT=8000
```

---

## Manual test plan

| # | Scenario | Expected behavior |
|---|---|---|
| T1 | Share audio-tag reel via Shortcut | Auto-added; notification shows "Added 1 song" |
| T2 | Share multi-song reel | List appears; user picks 2 of 5; only those added |
| T3 | Share reel with no music | Notification: "No songs found" |
| T4 | Share same reel twice | Second time: tracks skipped (already in playlist) |
| T5 | Backend not running | Shortcut shows connection error |

---

## Related docs

- [phase-2.md](./phase-2.md)
- [DESIGN.md §4](../../DESIGN.md) — target architecture diagram
