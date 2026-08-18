# Data Pipeline

Every enrichment step is an idempotent script in `scripts/`, safe to re-run — it only fills gaps. Output lands in `data/` and `public/`, which the server reads live.

## Order of operations

1. **Extract** — the xlsx purchase list → `data/books.json` (done; see `source/`).
2. **Enrich** (`enrich.mjs`) — Open Library: subjects, first-publish year, ISBN, cover IDs → `books_enriched.json`.
3. **Metadata backfill** (`fill_metadata.mjs`) — Google Books → Open Library waterfall for missing year/ISBN/pages/subjects/publisher/description. Title cleaner strips parentheticals and slash-clauses so polluted titles still match.
4. **Covers** (`cache_covers.mjs`, `find_covers.mjs`) — download all covers locally (`public/covers/`). `find_covers` is a multi-source hunt: Google Books → Open Library → Apple Books, with author/title validation. 244/259 books have real jackets; the rest render a typeset placeholder.
5. **Synopses** (`synopses.mjs`) — a brief 1–2 sentence synopsis per book (batched).
6. **Research mining** (`miner.mjs`) — see below.
7. **Author OSINT** (`profile_authors.mjs`) — see [[The Intelligence Layer]].

## Research miner (`miner.mjs`)

For each book: YouTube-search for reviews/lectures/discussions → download → transcribe → attribute. Transcription uses YouTube auto-captions by default, or **ElevenLabs Scribe** when `ELEVENLABS_API_KEY` is set (higher quality, speaker labels). Output: `data/mined/<slug>.json` + `index.json`.

```
node scripts/miner.mjs 200          # mine 200 books
node scripts/miner.mjs --title "Chip War"
```

## The skeptic verifier (`verify_mined.mjs`)

**The accuracy gate.** Keyword search produces false matches — a casino video tagged to *The Song Machine* (the pop-music book), an SNL sketch tagged to an art monograph. A skeptic agent reviews every mined video against its book and drops the false matches, storing a `verified: {kind, reason}` verdict on survivors. On the first full pass it **dropped 24 of 77 videos (31%)**. The miner now runs this check inline, so future mining self-verifies.

```
node scripts/verify_mined.mjs        # clean existing data
node scripts/verify_mined.mjs --dry  # report only
```

This verify-before-trust pattern is the difference between a demo that sounds smart and a product that isn't confidently wrong — it belongs on every scraped or generated fact.

## Covers & portraits — source reliability

| Source | Books | Author photos |
|---|---|---|
| Open Library | primary | famous only |
| Google Books | descriptions, long tail | — |
| Apple Books | fallback | — |
| Goodreads | — | best coverage (but soft-blocks bursts — see issue #3) |
| Wikipedia | — | famous only |
| Model-found URL | — | primary for new profiles |

Author portraits: `scripts/lib_photos.mjs` (shared resolver), `find_author_photos.mjs` (backfill). Missing portraits fall back to the kappa placeholder icon.
