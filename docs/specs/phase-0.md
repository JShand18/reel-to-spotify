# Phase 0 — Caption Spine

> Prove the end-to-end plumbing: paste a reel URL → extract songs from caption/audio-tag →
> resolve on Spotify → add to playlist. No phone, no fingerprinting, no API server.

**Milestone:** Phase 0 — Caption spine  
**Status:** Not started  
**Depends on:** Planning phase complete

---

## Goal

Validate the riskiest integration points in isolation:

1. Download reel metadata via yt-dlp (caption + IG audio tag)
2. Extract song candidates via Claude caption parsing + audio tag
3. Authenticate with Spotify (OAuth once, cached refresh token)
4. Search and add resolved tracks to a target playlist

**Success looks like:** `python run.py https://www.instagram.com/reel/XXXX/` prints what it found and adds matching tracks to your playlist.

---

## Scope

### In scope

- Python package scaffold with SOLID module contracts
- `YtDlpDownloader` — metadata only (`skip_download=True`, no ffmpeg)
- `AnthropicCaptionExtractor` — Claude `messages.parse()` with Pydantic schema
- `AudioTagExtractor` — reads IG audio tag from metadata (no LLM)
- `SpotifyTrackResolver` + `SpotifyPlaylistWriter` — spotipy OAuth
- `Pipeline` — fetch → extract → dedupe → resolve → add
- `auth_spotify.py` — one-time OAuth browser flow
- `run.py` — CLI entrypoint
- Manual test pass on 3 reel archetypes

### Out of scope

- Audio download or fingerprinting (Phase 1)
- Speech-to-text or OCR (Phase 2)
- FastAPI backend or iOS Shortcut (Phase 3)
- Deployment (Phase 4)
- Confirmation UX (auto-add all resolved tracks; Phase 3 adds tap-to-confirm)
- OpenRouter provider (documented migration path only)

---

## Module checklist

| Module / file | Issue | Description |
|---|---|---|
| Project scaffold | [#2](https://github.com/JShand18/reel-to-spotify/issues/2) | `requirements.txt`, `.env.example`, `.gitignore`, package layout |
| `models.py` + `contracts.py` + `errors.py` | [#3](https://github.com/JShand18/reel-to-spotify/issues/3) | Domain types and protocol definitions |
| `config.py` | [#2](https://github.com/JShand18/reel-to-spotify/issues/2) | Env var loading and validation (part of scaffold) |
| `download.py` | [#4](https://github.com/JShand18/reel-to-spotify/issues/4) | `YtDlpDownloader` |
| `extract.py` | [#5](https://github.com/JShand18/reel-to-spotify/issues/5) | `AnthropicCaptionExtractor`, `AudioTagExtractor` |
| `spotify_client.py` + `auth_spotify.py` | [#6](https://github.com/JShand18/reel-to-spotify/issues/6) | OAuth, resolver, playlist writer |
| `pipeline.py` | [#7](https://github.com/JShand18/reel-to-spotify/issues/7) | Orchestrator + dedupe |
| `run.py` | [#8](https://github.com/JShand18/reel-to-spotify/issues/8) | CLI entrypoint |
| Manual test + README | [#9](https://github.com/JShand18/reel-to-spotify/issues/9) | Setup instructions, test pass |

---

## Acceptance criteria

- [ ] **AC-1:** Given a reel URL with songs listed in the caption, CLI prints all extracted candidates and adds tracks that resolve on Spotify.
- [ ] **AC-2:** Given a reel with only an IG audio tag (no caption mentions), CLI adds that track.
- [ ] **AC-3:** Given a reel with no music mentions, CLI exits cleanly with an informative message (no crash, no empty Spotify API calls).
- [ ] **AC-4:** Duplicate candidates (same artist+title from caption and audio tag) are deduped before Spotify search.
- [ ] **AC-5:** Tracks already in the target playlist are skipped gracefully (not re-added, not errored).
- [ ] **AC-6:** Missing env vars fail fast at startup with a clear error message.
- [ ] **AC-7:** Expired Spotify token surfaces `SpotifyAuthError` with instructions to re-run `auth_spotify.py`.

---

## Implementation notes

### `download.py`

```python
# yt-dlp options for Phase 0
opts = {"skip_download": True, "quiet": True}
info = ydl.extract_info(url, download=False)
# Pull: description (caption), track, artist, id, webpage_url, duration
```

### `extract.py`

- Use `client.messages.parse()` with `output_format=SongList` (see DESIGN.md §7)
- System prompt: extract every distinct song; return empty list if none; do not invent songs
- `MODEL` env var defaults to `claude-opus-4-8`; `claude-haiku-4-5` for cost savings
- `AudioTagExtractor`: if `reel.audio_tag_artist` and `reel.audio_tag_title` are set, return one candidate with `confidence=1.0`, `source="audio_tag"`

### `spotify_client.py`

- Scopes: `playlist-modify-public playlist-modify-private playlist-read-private`
- Redirect URI: `http://127.0.0.1:8888/callback` (Spotify requires loopback IP, not `localhost`)
- Search: `sp.search(q=f"track:{title} artist:{artist}", type="track", limit=1)`

### `pipeline.py`

- Run extractors sequentially (parallel in Phase 1+)
- Dedupe key: `(artist.strip().lower(), title.strip().lower())`
- Tie-break: higher confidence wins; on tie prefer `audio_tag > caption`

---

## Environment variables

```bash
# .env.example
ANTHROPIC_API_KEY=
MODEL=claude-opus-4-8

SPOTIPY_CLIENT_ID=
SPOTIPY_CLIENT_SECRET=
SPOTIPY_REDIRECT_URI=http://127.0.0.1:8888/callback
SPOTIFY_PLAYLIST_ID=
```

---

## Manual test plan

| # | Reel type | Expected behavior |
|---|---|---|
| T1 | Caption lists 3+ songs | All candidates printed; resolved tracks added |
| T2 | Audio-tag only (background music, minimal caption) | Single track from audio tag added |
| T3 | No music (meme, talking head, no songs) | Clean exit, "no songs found" message |
| T4 | Same song in caption AND audio tag | Deduped to one Spotify add |
| T5 | Re-run same reel | Track skipped (already in playlist) |

Collect test reel URLs in a private note (don't commit URLs — they may expire).

---

## Dependencies

```
anthropic>=0.69
spotipy
yt-dlp
python-dotenv
pydantic
```

No ffmpeg required for Phase 0.

---

## Related docs

- [contracts.md](../architecture/contracts.md)
- [module-map.md](../architecture/module-map.md)
- [DESIGN.md §7](../../DESIGN.md) — Claude API specifics
