# Contributing to reel-to-spotify

Thank you for contributing. This project uses a phase-based workflow with explicit module
contracts, GitHub milestones, and one-concern-per-PR discipline.

---

## Before you start

1. Read [DESIGN.md](./DESIGN.md) — the high-level design and key decisions
2. Read the spec for your phase: [docs/specs/](./docs/specs/)
3. Read [docs/architecture/contracts.md](./docs/architecture/contracts.md) — module protocols
4. Pick an issue from the [GitHub Project board](https://github.com/users/JShand18/projects/3)

---

## Branch naming

```
phase-<N>/<short-description>
```

Examples:

- `phase-0/spotify-oauth`
- `phase-0/pipeline-dedupe`
- `phase-1/fingerprint-extractor`
- `planning/specs-and-workflow`

For docs-only or cross-phase work, use a descriptive prefix:

- `docs/update-phase-1-spec`
- `chore/add-ci`

---

## Pull request conventions

### Title format

```
[Phase N] Short description of change
```

Examples:

- `[Phase 0] Add Spotify OAuth client`
- `[Planning] Add specs, contracts, and GitHub workflow`
- `[Phase 1] Implement chunked fingerprint extractor`

### PR body

Use the PR template (auto-populated from `.github/pull_request_template.md`):

- Link the issue: `Closes #N`
- Check off the template checklist
- List contracts touched (if any)
- Document manual test steps performed

### Rules

- **One concern per PR.** Don't mix scaffold + extractor + Spotify in one PR.
- **Specs/docs PRs are welcome** before or alongside code PRs.
- **Don't commit secrets.** Never commit `.env`, token caches, or API keys.
- **Follow SOLID contracts.** New implementations satisfy existing protocols; don't import
  concrete deps into `pipeline.py`.

---

## Issue conventions

### Creating issues

Use the **Task** issue template for new work. Include:

- Clear acceptance criteria (copy from phase spec when applicable)
- Phase label (`phase:0`, etc.)
- Area label (`area:download`, `area:extract`, etc.)
- Milestone assignment

### Labels

| Category | Labels |
|---|---|
| Type | `type:feature`, `type:bug`, `type:docs`, `type:chore` |
| Phase | `phase:0`, `phase:1`, `phase:2`, `phase:3`, `phase:4` |
| Area | `area:download`, `area:extract`, `area:spotify`, `area:pipeline`, `area:infra` |
| Status | `blocked`, `good-first-issue` |

### Milestones

Each build phase is a milestone:

| Milestone | Scope |
|---|---|
| Phase 0 — Caption spine | CLI pipeline, caption + audio-tag extraction |
| Phase 1 — Fingerprinting | Chunked audio recognition |
| Phase 2 — STT + OCR | Speech and on-screen text extraction |
| Phase 3 — Confirmation + Shortcut | FastAPI + iOS Share Sheet |
| Phase 4 — Deploy | Production hosting |

---

## Development setup (Phase 0+)

```bash
# Clone and enter repo
git clone https://github.com/JShand18/reel-to-spotify.git
cd reel-to-spotify

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies (once scaffold issue is done)
pip install -r requirements.txt

# Copy and fill env vars
cp .env.example .env
# Edit .env with your API keys

# One-time Spotify OAuth
python auth_spotify.py

# Run the pipeline
python run.py https://www.instagram.com/reel/XXXX/
```

---

## Code style

- Python 3.12+
- Type hints on all public functions
- Pydantic models for all domain types (see `reel_to_spotify/models.py`)
- Protocol-based dependency injection (see `reel_to_spotify/contracts.py`)
- No comments that just narrate what the code does — only non-obvious business logic

---

## Testing

- Unit tests use fake protocol implementations (no network calls)
- Manual test plans are in each phase spec (`docs/specs/phase-N.md`)
- Run tests: `pytest` (once test scaffold exists)

---

## Questions?

Open a GitHub issue with the `type:chore` label, or check [docs/workflow/github.md](./docs/workflow/github.md)
for detailed GitHub workflow documentation.
