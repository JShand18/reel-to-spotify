# GitHub Workflow

> How tasks, PRs, milestones, labels, and the project board are organized for reel-to-spotify.

Last updated: 2026-06-17.

---

## Repository

**URL:** https://github.com/JShand18/reel-to-spotify  
**Visibility:** Public  
**Default branch:** `main`

---

## Project board

**Board:** [reel-to-spotify (Project #3)](https://github.com/users/JShand18/projects/3)

### Columns

| Column | Meaning |
|---|---|
| **Backlog** | Spec'd but not started |
| **Ready** | Issue is clear, unblocked, ready to pick up |
| **In Progress** | Actively being worked on (branch open) |
| **In Review** | PR open, awaiting review |
| **Done** | Merged to main |

### Board hygiene

- Move issue to **In Progress** when you open a branch
- Move to **In Review** when PR is opened (link PR to issue)
- Move to **Done** when PR merges (auto-closes if `Closes #N` in PR body)
- Groom **Backlog** at the start of each phase

---

## Milestones

Milestones map 1:1 to build phases. Each milestone has a target description and groups all
issues for that phase.

| # | Title | Description |
|---|---|---|
| M0 | Phase 0 — Caption spine | CLI: URL → caption/audio-tag → Spotify add |
| M1 | Phase 1 — Fingerprinting | Chunked audio recognition, multi-song |
| M2 | Phase 2 — STT + OCR | Speech and on-screen text extraction |
| M3 | Phase 3 — Confirmation + Shortcut | FastAPI backend + iOS Share Sheet |
| M4 | Phase 4 — Deploy | Production hosting, stable URL |

---

## Labels

### Type labels

| Label | Color | Use for |
|---|---|---|
| `type:feature` | Green | New functionality |
| `type:bug` | Red | Something broken |
| `type:docs` | Blue | Documentation only |
| `type:chore` | Gray | Tooling, config, refactor |

### Phase labels

| Label | Use for |
|---|---|
| `phase:0` | Caption spine work |
| `phase:1` | Fingerprinting work |
| `phase:2` | STT + OCR work |
| `phase:3` | Confirmation + Shortcut work |
| `phase:4` | Deploy work |

### Area labels

| Label | Use for |
|---|---|
| `area:download` | yt-dlp, metadata fetching |
| `area:extract` | Song extractors (caption, fingerprint, STT, OCR) |
| `area:spotify` | OAuth, search, playlist operations |
| `area:pipeline` | Orchestration, dedupe, CLI |
| `area:infra` | Docker, deploy, CI, hosting |

### Status labels

| Label | Use for |
|---|---|
| `blocked` | Waiting on external dependency or decision |
| `good-first-issue` | Well-scoped, good entry point |

---

## Issue templates

Located in `.github/ISSUE_TEMPLATE/`:

- **task.yml** — standard task with acceptance criteria fields
- **bug.yml** — bug report with repro steps

### Creating issues via CLI

```bash
gh issue create \
  --title "[Phase 0] Add Spotify OAuth client" \
  --body "..." \
  --label "type:feature,phase:0,area:spotify" \
  --milestone "Phase 0 — Caption spine"
```

---

## PR template

Located at `.github/pull_request_template.md`. Auto-populates when opening a PR.

### Required PR checklist

- [ ] Linked issue (`Closes #N`)
- [ ] Phase label applied
- [ ] Contracts touched listed (if any)
- [ ] Manual test steps documented
- [ ] New env vars added to `.env.example`

---

## Branch → PR → merge flow

```mermaid
flowchart LR
    Issue["GitHub Issue"] --> Branch["Branch: phase-N/desc"]
    Branch --> PR["Pull Request"]
    PR --> Review["Review + CI"]
    Review --> Merge["Merge to main"]
    Merge --> Close["Issue auto-closed"]
    Merge --> Board["Board → Done"]
```

### Step by step

1. **Pick an issue** from the project board (Ready column)
2. **Create branch:** `git checkout -b phase-0/spotify-oauth`
3. **Implement** following the phase spec and module contracts
4. **Push:** `git push -u origin phase-0/spotify-oauth`
5. **Open PR:** `gh pr create --title "[Phase 0] Add Spotify OAuth client" --body "Closes #N"`
6. **Move issue** to In Review on the board
7. **Merge** when approved; issue closes automatically

---

## Issue inventory

### Planning phase

| Issue | Title | Labels |
|---|---|---|
| [#1](https://github.com/JShand18/reel-to-spotify/issues/1) | Planning phase — specs, contracts, GitHub workflow | type:docs, phase:0 |

### Phase 0

| Issue | Title | Area |
|---|---|---|
| [#2](https://github.com/JShand18/reel-to-spotify/issues/2) | Project scaffold | area:infra |
| [#3](https://github.com/JShand18/reel-to-spotify/issues/3) | Define domain models + protocol contracts | area:pipeline |
| [#4](https://github.com/JShand18/reel-to-spotify/issues/4) | ReelDownloader — yt-dlp metadata wrapper | area:download |
| [#5](https://github.com/JShand18/reel-to-spotify/issues/5) | SongExtractor — Anthropic caption parser | area:extract |
| [#6](https://github.com/JShand18/reel-to-spotify/issues/6) | Spotify OAuth + TrackResolver + PlaylistWriter | area:spotify |
| [#7](https://github.com/JShand18/reel-to-spotify/issues/7) | Pipeline orchestrator + dedupe logic | area:pipeline |
| [#8](https://github.com/JShand18/reel-to-spotify/issues/8) | CLI entrypoint run.py | area:pipeline |
| [#9](https://github.com/JShand18/reel-to-spotify/issues/9) | Phase 0 manual test pass + README setup | area:infra |

### Phase 1

| Issue | Title | Area |
|---|---|---|
| [#10](https://github.com/JShand18/reel-to-spotify/issues/10) | Extend download.py for audio extraction | area:download |
| [#11](https://github.com/JShand18/reel-to-spotify/issues/11) | FingerprintExtractor with chunked recognition | area:extract |
| [#12](https://github.com/JShand18/reel-to-spotify/issues/12) | Choose fingerprinting provider | area:extract |

### Phase 2

| Issue | Title | Area |
|---|---|---|
| [#13](https://github.com/JShand18/reel-to-spotify/issues/13) | WhisperExtractor — STT | area:extract |
| [#14](https://github.com/JShand18/reel-to-spotify/issues/14) | OcrExtractor — on-screen text | area:extract |

### Phase 3

| Issue | Title | Area |
|---|---|---|
| [#15](https://github.com/JShand18/reel-to-spotify/issues/15) | FastAPI /process and /confirm endpoints | area:pipeline |
| [#16](https://github.com/JShand18/reel-to-spotify/issues/16) | iOS Shortcut — Share Sheet integration | area:infra |

### Phase 4

| Issue | Title | Area |
|---|---|---|
| [#17](https://github.com/JShand18/reel-to-spotify/issues/17) | Dockerfile and container setup | area:infra |
| [#18](https://github.com/JShand18/reel-to-spotify/issues/18) | Deploy to Fly.io or Railway | area:infra |

---

## Related docs

- [CONTRIBUTING.md](../../CONTRIBUTING.md) — contributor guide
- [../specs/](../specs/) — per-phase specs with acceptance criteria
- [../architecture/contracts.md](../architecture/contracts.md) — module protocols
