# reel-to-spotify

Prototyping a share-sheet flow to send music from Instagram Reels to Spotify.

Tap **Share** on a Reel → our service identifies the song(s) → they land in a Spotify playlist.
Like Shazam's auto-add-to-playlist integration, but sourced from Instagram.

## Start here

| Doc | Purpose |
|---|---|
| [`DESIGN.md`](./DESIGN.md) | High-level design, key decisions, multi-modal extraction |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Branch/PR/issue conventions, dev setup |
| [`docs/specs/phase-0.md`](./docs/specs/phase-0.md) | Phase 0 spec — what to build next |
| [`docs/architecture/contracts.md`](./docs/architecture/contracts.md) | Module protocols (SOLID) |
| [`docs/workflow/github.md`](./docs/workflow/github.md) | GitHub milestones, labels, project board |

## Status

**Planning phase complete.** Specs, module contracts, and GitHub workflow are documented.
**Phase 0** (paste a reel URL → parse caption → add to Spotify) is next.

Track progress on the [GitHub Project board](https://github.com/users/JShand18/projects/3).

## Build phases

| Phase | Scope | Spec |
|---|---|---|
| 0 | Caption spine — CLI pipeline | [phase-0.md](./docs/specs/phase-0.md) |
| 1 | Fingerprinting + multi-song | [phase-1.md](./docs/specs/phase-1.md) |
| 2 | Speech-to-text + OCR | [phase-2.md](./docs/specs/phase-2.md) |
| 3 | Confirmation UX + iOS Shortcut | [phase-3.md](./docs/specs/phase-3.md) |
| 4 | Deploy | [phase-4.md](./docs/specs/phase-4.md) |
