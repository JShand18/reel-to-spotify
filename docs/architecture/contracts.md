# Module Contracts

> Defines the protocol interfaces, domain types, error types, and invariants that every
> implementation must honor. The pipeline depends on **contracts**, not concrete classes.

Last updated: 2026-06-17.

---

## Design principles

These contracts follow **SOLID**:

| Principle | How it applies |
|---|---|
| **Single Responsibility** | Each protocol covers one concern (download, extract, resolve, write). |
| **Open/Closed** | New extractors (fingerprint, STT, OCR) implement `SongExtractor` without changing pipeline merge logic. |
| **Liskov Substitution** | Any implementation can replace another at runtime; behavior matches the guarantees below. |
| **Interface Segregation** | Four small protocols instead of one monolithic service interface. |
| **Dependency Inversion** | `Pipeline` accepts protocols via constructor injection; the CLI wires concrete implementations. |

---

## Domain types

All types live in `reel_to_spotify/models.py`. They are the single source of truth shared
across modules.

### `SongCandidate`

A song mention extracted from any source.

```python
class SongCandidate(BaseModel):
    artist: str
    title: str
    confidence: float          # 0.0–1.0
    source: Literal["caption", "audio_tag", "fingerprint", "stt", "ocr"]
    source_quote: str = ""     # snippet from caption/transcript/OCR that produced this
```

**Invariants:**

- `artist` and `title` are non-empty strings when the candidate is returned.
- `confidence` is always in `[0.0, 1.0]`.
- `source` identifies which extractor produced the candidate (used for dedupe tie-breaking and logging).

### `ReelMetadata`

Metadata fetched from a public Instagram reel URL (Phase 0: no audio download).

```python
class ReelMetadata(BaseModel):
    reel_id: str
    webpage_url: str
    caption: str
    audio_tag_artist: str | None = None
    audio_tag_title: str | None = None
    duration_seconds: float | None = None
```

**Invariants:**

- `webpage_url` is the canonical public URL passed in or resolved by yt-dlp.
- `caption` may be empty; extractors must handle that gracefully.
- `audio_tag_*` fields come from IG's attached audio tag when present (high-confidence signal).

### `ResolvedTrack`

Result of resolving a candidate against Spotify.

```python
class ResolvedTrack(BaseModel):
    candidate: SongCandidate
    spotify_uri: str | None = None   # e.g. "spotify:track:..."
    spotify_name: str | None = None  # display name from Spotify search result
    spotify_artist: str | None = None
```

**Invariants:**

- `spotify_uri=None` means no match found — this is **not** an error.
- When `spotify_uri` is set, `spotify_name` should also be set.

### `AddResult`

Result of adding tracks to a playlist.

```python
class AddResult(BaseModel):
    added_uris: list[str]
    skipped_uris: list[str]    # already in playlist or duplicate in batch
    failed_uris: list[str]     # API rejected (rare)
```

---

## Error types

Defined in `reel_to_spotify/errors.py`.

| Exception | Raised by | When | Caller action |
|---|---|---|---|
| `DownloadError` | `ReelDownloader` | Invalid URL, reel deleted/private, yt-dlp failure | Abort pipeline; surface message to user |
| `ExtractionError` | `SongExtractor` | LLM/API failure after retries | Log; treat as empty candidate list OR abort (configurable) |
| `SpotifyAuthError` | `TrackResolver`, `PlaylistWriter` | Token expired, OAuth not completed | Prompt user to run `auth_spotify.py` |
| `SpotifyAPIError` | `TrackResolver`, `PlaylistWriter` | Rate limit, server error | Retry with backoff OR abort |
| `ConfigError` | `config.py` | Missing/invalid env var at startup | Fail fast before pipeline runs |

**Rule:** resolution misses (`spotify_uri=None`) are **not** exceptions. Only infrastructure failures raise.

---

## Protocol: `ReelDownloader`

```python
class ReelDownloader(Protocol):
    def fetch(self, url: str) -> ReelMetadata: ...
```

### Preconditions

- `url` is a string that looks like a public Instagram reel/post URL.

### Postconditions

- Returns populated `ReelMetadata` on success.
- Phase 0: does **not** download audio or video files to disk.
- Phase 1+: may download audio to a temp directory; must clean up after pipeline completes.

### Guarantees

- Raises `DownloadError` on invalid/unreachable/deleted reels.
- Never requires Instagram login credentials.

### Phase 0 implementation

`YtDlpDownloader` — uses yt-dlp Python API with `skip_download=True`.

---

## Protocol: `SongExtractor`

```python
class SongExtractor(Protocol):
    def extract(self, reel: ReelMetadata) -> list[SongCandidate]: ...
```

### Preconditions

- `reel` has been successfully fetched by a `ReelDownloader`.

### Postconditions

- Returns a (possibly empty) list of candidates.
- Each candidate has a valid `source` tag identifying this extractor.
- Never invents songs not supported by the input text/metadata.

### Guarantees

- Idempotent: same input → same output (modulo LLM non-determinism; use low temperature).
- Raises `ExtractionError` only on infrastructure failure (API down, auth error), not on "no songs found."
- Empty list is the correct response when no songs are mentioned.

### Phase 0 implementations

| Class | Source tag | Input used |
|---|---|---|
| `AnthropicCaptionExtractor` | `caption` | `reel.caption` via Claude `messages.parse()` |
| `AudioTagExtractor` | `audio_tag` | `reel.audio_tag_artist`, `reel.audio_tag_title` (no LLM) |

### Future implementations (no pipeline changes)

| Class | Source tag | Phase |
|---|---|---|
| `FingerprintExtractor` | `fingerprint` | 1 |
| `WhisperExtractor` | `stt` | 2 |
| `OcrExtractor` | `ocr` | 2 |
| `OpenRouterCaptionExtractor` | `caption` | optional swap for Anthropic |

---

## Protocol: `TrackResolver`

```python
class TrackResolver(Protocol):
    def resolve(self, candidate: SongCandidate) -> ResolvedTrack: ...
```

### Preconditions

- `candidate.artist` and `candidate.title` are non-empty.
- Spotify OAuth token is valid.

### Postconditions

- Always returns a `ResolvedTrack` (never raises on search miss).
- `spotify_uri=None` when Spotify search returns no confident match.

### Guarantees

- Idempotent.
- Uses structured search query: `track:{title} artist:{artist}`.
- Raises `SpotifyAuthError` if token is invalid/expired.
- Raises `SpotifyAPIError` on repeated API failures.

### Phase 0 implementation

`SpotifyTrackResolver` — wraps `spotipy.Spotify.search()`.

---

## Protocol: `PlaylistWriter`

```python
class PlaylistWriter(Protocol):
    def add_tracks(self, playlist_id: str, uris: list[str]) -> AddResult: ...
```

### Preconditions

- `uris` contains valid Spotify track URIs (non-None, non-empty).
- Spotify OAuth token is valid.
- `playlist_id` is a valid Spotify playlist ID from config.

### Postconditions

- Returns `AddResult` summarizing what was added, skipped, or failed.
- Does not raise on duplicate tracks already in playlist (skips gracefully).

### Guarantees

- Raises `SpotifyAuthError` if token is invalid/expired.
- Idempotent with respect to playlist contents (re-adding same track = skip, not error).

### Phase 0 implementation

`SpotifyPlaylistWriter` — wraps `spotipy.Spotify.playlist_add_items()`.

---

## Pipeline orchestration contract

`Pipeline` is not a protocol — it is the orchestrator that composes the four protocols.

```python
class Pipeline:
    def __init__(
        self,
        downloader: ReelDownloader,
        extractors: list[SongExtractor],
        resolver: TrackResolver,
        playlist_writer: PlaylistWriter,
        playlist_id: str,
    ): ...

    def run(self, url: str) -> PipelineResult: ...
```

### `Pipeline.run()` behavior

1. **Fetch** — `downloader.fetch(url)` → `ReelMetadata`
2. **Extract** — run all extractors (sequentially in Phase 0; parallel in Phase 1+)
3. **Merge + dedupe** — normalize `(artist.lower(), title.lower())`, keep highest-confidence per key
4. **Resolve** — `resolver.resolve()` for each unique candidate
5. **Add** — collect non-None URIs, `playlist_writer.add_tracks()`
6. **Return** — `PipelineResult` with full audit trail

### Dedupe rules

- Key: `(artist.strip().lower(), title.strip().lower())`
- On collision: keep candidate with higher `confidence`
- On confidence tie: prefer source order `audio_tag > caption > fingerprint > stt > ocr`

---

## LLM provider note

Phase 0 uses the **Anthropic SDK** directly inside `AnthropicCaptionExtractor`. The extractor
implements `SongExtractor` — the pipeline never imports Anthropic.

To swap to OpenRouter later:

1. Implement `OpenRouterCaptionExtractor(SongExtractor)` using OpenAI-compatible `response_format`
2. Change the CLI wiring to pass the new extractor
3. Pipeline, models, and resolver code unchanged

See [module-map.md](./module-map.md) for the dependency diagram.

---

## Testing with fakes

Because all dependencies are protocols, unit tests inject fakes:

```python
class FakeDownloader:
    def fetch(self, url: str) -> ReelMetadata:
        return ReelMetadata(reel_id="test", webpage_url=url, caption="Song: Blinding Lights - The Weeknd")

class FakeExtractor:
    def extract(self, reel: ReelMetadata) -> list[SongCandidate]:
        return [SongCandidate(artist="The Weeknd", title="Blinding Lights", confidence=0.9, source="caption")]
```

This enables testing dedupe, resolve, and add logic without network calls.
