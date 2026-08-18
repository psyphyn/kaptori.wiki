# Demo Runbook

## Before the demo

1. **Fund the API account** (or drop a funded key in `.env`) — see issue #1. Everything depends on this.
2. `npm start`, open http://localhost:3459.
3. **Run one live exchange yourself** — it warms nothing technically, but confirms credits, streaming, and the profile loop all work, and it's the one thing that can't be verified without a key.
4. Reset to a blank slate: delete `data/profile.json` and `data/conversations/*` so the reader profile visibly builds during the demo.

## The flow

1. **The entrance.** Open on the sign-in screen — the wall of the reader's actual book covers. "Each reader signs in and gets *their* library." Continue with Google, or Enter the private demo.
2. **The shelf.** "It's absorbed the whole purchase list — covers, subjects, ISBNs, and what it's read *about* these books." Click a book → synopsis, metadata, the author link.
3. **The author.** Click an author → the About dossier (bio, stance, politics, interviews, lineage, where they're contested). Then the headline: **Talk to [author]** — interview them in character.
4. **The conversation.** Let the reader answer the opening question (the decline thread lands well). Watch it push back rather than lecture, ground everything in the shelf, and land on a seminal recommendation.
5. **The learning.** After a few turns, open **Reader profile** — show it having modeled how they think. Open **History** — every conversation kept and searchable.
6. **Where this is going.** The Roadmap panel + `docs/SAAS_PLAN.md`.

## If something breaks

- Blank author bios / "couldn't gather a profile" → out of credits (issue #1), or that author isn't cached yet (on-demand gen needs credit).
- Slow first author click → on-demand profiling (~40-70s); pre-warm with `profile_authors.mjs --all`.
