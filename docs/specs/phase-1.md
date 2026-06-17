# Phase 1 — Fingerprinting + Multi-Song

> Add chunked audio fingerprinting so we can identify background tracks and reels where the
> creator plays multiple song clips in sequence.

**Milestone:** Phase 1 — Fingerprinting  
**Status:** Not started  
**Depends on:** Phase 0 complete

---

## Goal

Handle the two audio-centric reel types that caption parsing alone cannot solve:

1. **Audio-tag posts** — one background track; fingerprint confirms/supplements the IG tag
2. **Multi-song reels** — creator plays clips in sequence; chunked fingerprinting finds all unique tracks

**Success looks like:** `python run.py <multi-song-reel-url>` finds 3+ distinct songs via fingerprinting and adds them to the playlist.

---

## Scope

### In scope

- Download audio from reel via yt-dlp + ffmpeg
- Chunk audio into ~10s overlapping windows
- `FingerprintExtractor` implementing `SongExtractor`
- Integration with ACRCloud or AudD (TBD — see open question)
- Merge fingerprint candidates with caption/audio-tag candidates in existing pipeline
- Temp file cleanup after pipeline run
- Cost logging (recognition calls per reel)

### Out of scope

- Speech-to-text / OCR (Phase 2)
- Confirmation UX (Phase 3)
- Parallel extractor execution (optional optimization; sequential is fine initially)

---

## Module checklist

| Module / file | Description |
|---|---|
| `download.py` | Extend to download audio to temp dir; add cleanup |
| `extract.py` | `FingerprintExtractor` + chunking utility |
| `config.py` | `FINGERPRINT_API_KEY`, `FINGERPRINT_PROVIDER` env vars |
| `pipeline.py` | Optional: run extractors in parallel |
| `tests/test_fingerprint.py` | Unit tests with mocked API responses |

---

## Acceptance criteria

- [ ] **AC-1:** Single-song audio-tag reel: fingerprint returns the same track as the IG audio tag (confirms match).
- [ ] **AC-2:** Multi-song reel (creator lists 5 clips): fingerprint finds ≥3 unique tracks.
- [ ] **AC-3:** Fingerprint candidates merge with caption candidates; dedupe prevents duplicate Spotify adds.
- [ ] **AC-4:** Temp audio files are deleted after pipeline completes (success or failure).
- [ ] **AC-5:** Recognition API failures for individual chunks do not abort the entire pipeline.
- [ ] **AC-6:** CLI prints per-chunk recognition summary for debugging.

---

## Chunking strategy

```
Reel duration: D seconds
Chunk size: 10s
Overlap: 2s
Step: 8s

Chunks for 60s reel: [0-10], [8-18], [16-26], [24-34], [32-42], [40-50], [48-58] ≈ 7 calls
```

Each chunk → fingerprint API → `{artist, title, confidence}` → `SongCandidate(source="fingerprint")`.

Dedupe across chunks by normalized `(artist, title)`.

---

## Fingerprinting provider decision

| Provider | Free tier | Paid | Notes |
|---|---|---|---|
| ACRCloud | 3,000 identifications/month | ~$05/1K after | Mature, good docs |
| AudD | 300/month free | ~$5+/month | Simpler API |

**Decision deferred to Phase 1 start.** Evaluate against expected reels/day × chunks/reel.

At 5 reels/day × 7 chunks = 35 calls/day ≈ 1,050/month → ACRCloud free tier likely sufficient.

---

## Environment variables (added)

```bash
FINGERPRINT_API_KEY=
FINGERPRINT_PROVIDER=acrcloud   # or "audd"
```

---

## Manual test plan

| # | Reel type | Expected behavior |
|---|---|---|
| T1 | Single background song (audio-tag post) | 1 fingerprint hit matching audio tag |
| T2 | Creator plays 5 song clips | ≥3 unique fingerprint hits |
| T3 | Reel with music + caption listing same songs | Deduped; no duplicate adds |
| T4 | Reel with no recognizable music (ambient noise) | Empty fingerprint results; no crash |

---

## System dependencies

```bash
brew install ffmpeg   # macOS
```

Add `ffmpeg` to Phase 4 Dockerfile.

---

## Related docs

- [phase-0.md](./phase-0.md)
- [contracts.md](../architecture/contracts.md) — `SongExtractor` protocol
