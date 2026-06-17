# Phase 2 — Speech-to-Text + OCR

> Handle reels where the creator talks about songs or displays track names as on-screen text.
> These are the fuzziest extractors — caption and fingerprinting alone won't catch them.

**Milestone:** Phase 2 — STT + OCR  
**Status:** Not started  
**Depends on:** Phase 1 complete

---

## Goal

Extract song mentions from:

1. **Spoken content** — creator says "this song is X by Y" → Whisper transcript → LLM extraction
2. **On-screen text** — track names overlaid on video → frame sampling → OCR → LLM extraction

**Success looks like:** a "creator talking about 3 songs" reel yields 3 candidates from STT, and a "text overlay listing songs" reel yields matches from OCR.

---

## Scope

### In scope

- `WhisperExtractor` — `faster-whisper` local STT → Claude extracts songs from transcript
- `OcrExtractor` — sample frames at ~1–2s intervals → `pytesseract` → Claude extracts songs
- Reuse `AnthropicCaptionExtractor` LLM call pattern (same Pydantic schema, different input text)
- Merge STT/OCR candidates into existing pipeline dedupe
- Confidence scoring: STT/OCR candidates default lower confidence than caption/audio-tag

### Out of scope

- Video frame analysis beyond OCR (no object detection, no scene understanding)
- Real-time processing optimizations
- Confirmation UX (Phase 3)

---

## Module checklist

| Module / file | Description |
|---|---|
| `extract.py` | `WhisperExtractor`, `OcrExtractor` |
| `download.py` | Ensure video file available for frame extraction |
| `config.py` | `WHISPER_MODEL` env var (default: `base`) |
| `tests/test_stt_ocr.py` | Unit tests with sample transcript/OCR text |

---

## Acceptance criteria

- [ ] **AC-1:** Reel where creator verbally names 2+ songs → STT extractor returns those candidates.
- [ ] **AC-2:** Reel with on-screen text listing song names → OCR extractor returns those candidates.
- [ ] **AC-3:** STT/OCR candidates merge with caption/fingerprint candidates; dedupe works across all sources.
- [ ] **AC-4:** Empty transcript or unreadable frames → empty candidate list (no crash).
- [ ] **AC-5:** STT/OCR candidates carry `confidence ≤ 0.7` by default (lower than caption/audio-tag).
- [ ] **AC-6:** LLM extraction uses same `SongList` schema; does not invent songs from garbled OCR.

---

## Extraction flow

### WhisperExtractor

```
reel audio → faster-whisper transcribe → transcript text
  → AnthropicCaptionExtractor-style LLM call (system prompt adapted for spoken content)
  → list[SongCandidate(source="stt")]
```

### OcrExtractor

```
reel video → sample frame every 1-2s → pytesseract image_to_string per frame
  → concatenate unique text → LLM call (system prompt adapted for on-screen text)
  → list[SongCandidate(source="ocr")]
```

Both reuse the same Pydantic `SongList` output schema from Phase 0.

---

## Confidence defaults

| Source | Default confidence | Rationale |
|---|---|---|
| `audio_tag` | 1.0 | IG's own metadata |
| `caption` | model-provided | LLM self-assessment |
| `fingerprint` | API-provided | Recognition service score |
| `stt` | min(model, 0.7) | Transcription errors possible |
| `ocr` | min(model, 0.7) | OCR garbling common |

---

## Environment variables (added)

```bash
WHISPER_MODEL=base    # tiny, base, small, medium, large-v3
```

---

## Manual test plan

| # | Reel type | Expected behavior |
|---|---|---|
| T1 | Creator talks, names 3 songs | 3 STT candidates |
| T2 | On-screen text overlay with song list | OCR candidates match visible text |
| T3 | Talking + caption both mention same song | Deduped to one add |
| T4 | Garbled OCR (blurry text, fast transitions) | Empty or low-confidence; no invented songs |
| T5 | Music-only reel (no speech, no text) | STT/OCR return empty; fingerprint handles it |

---

## System dependencies

```bash
brew install tesseract   # macOS OCR engine
pip install faster-whisper pytesseract
```

Whisper runs locally (no API cost). First run downloads model weights.

---

## Related docs

- [phase-1.md](./phase-1.md)
- [contracts.md](../architecture/contracts.md) — `SongExtractor` protocol
