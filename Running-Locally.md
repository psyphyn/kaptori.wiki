# Running Locally

## Prerequisites

- Node 20+ (or Docker)
- An Anthropic API key with credit
- Optional: `yt-dlp` + `ffmpeg` (research miner), `ELEVENLABS_API_KEY` (Scribe transcription)

## Setup

```bash
git clone https://github.com/psyphyn/kaptori.git
cd kaptori
cp .env.example .env          # then paste ANTHROPIC_API_KEY=sk-ant-...
npm install
npm start                     # http://localhost:3459
```

Or with Docker:

```bash
docker compose up --build     # http://localhost:3459
```

## Environment

| Var | Purpose |
|---|---|
| `ANTHROPIC_API_KEY` | Required — the companion, author chat, and all profiling need it |
| `MODEL` | Optional, default `claude-opus-5` |
| `PORT` | Optional, default `3459` |
| `ELEVENLABS_API_KEY` | Optional — ElevenLabs Scribe for the research miner |
| `CONCURRENCY` | Optional — parallel workers for `profile_authors.mjs` (default 5) |

## Regenerating / extending data

The repo ships with enriched data and cached assets, so it runs out of the box. To extend:

```bash
node scripts/profile_authors.mjs --all   # profile every author (concurrency pool)
node scripts/miner.mjs 200               # mine research for more books
node scripts/verify_mined.mjs            # skeptic-clean the mined data
node scripts/fill_metadata.mjs           # backfill book metadata
node scripts/find_covers.mjs             # hunt missing covers
node scripts/find_author_photos.mjs      # backfill author portraits
```

## Handy URLs (dev)

- `/#study` — skip the sign-in screen
- `/#author=<name>` — open an author's About view
- `/#talk=<name>` — open the persona chat (if talkable)
- `/#book=<index>` — open a book detail
- `/#think` — preview the thinking animations (no API call)

## Notes

- `.env` is gitignored — never commit a key.
- `data/conversations/` and `data/profile.json` are ephemeral demo state (gitignored). Delete them to reset to a blank acquaintance.
