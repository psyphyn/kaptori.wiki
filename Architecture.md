# Architecture

Kaptori is a single Node/Express server that streams from the Claude API, backed by flat JSON data files produced by an offline enrichment pipeline. No database — the demo is file-based and reads fresh on every request, so pipeline output flows in live without a restart.

## Request path

```
Browser (public/) ──HTTP/SSE──> server.js ──> Claude API (claude-opus-5)
                                   │
                                   ├── data/books_enriched.json   (library, deduped at load)
                                   ├── data/authors/*.json        (author OSINT profiles)
                                   ├── data/mined/*.json          (verified research transcripts)
                                   ├── data/profile.json          (reader model)
                                   └── data/conversations/*.json  (history)
```

## Server (`server.js`)

- **`loadLibrary()`** — reads `books_enriched.json`, **dedupes** by normalized title+author (merging so the survivor keeps the richest metadata; preserves the `golf` tag).
- **`buildSystemPrompt()`** — assembles the companion's cached system prompt: persona + library digest + absorbed author profiles + absorbed research transcripts + the reader profile (placed *after* the cache breakpoint so the big prefix stays cached).
- **Streaming chat** (`/api/chat`) — SSE, `claude-opus-5`, web-search tool, `pause_turn` continuation.
- **Reader profile** — `updateProfile()` runs after each turn; the **reviewer agent** (`runReviewer()`) studies a whole conversation when it ends.
- **Author profiles** — on-demand generation (`generateAuthorProfile()`) via prompt-JSON + web search; multi-source portrait resolver.
- **Talk to the author** (`/api/author-chat`) — in-character persona chat, gated by `isTalkable()`.

## Frontend (`public/`)

Vanilla HTML/CSS/JS (no framework). `index.html` + `app.css` + `app.js`. Modern reading-room aesthetic: warm paper, deep river green, brass; Fraunces + Instrument Sans + Newsreader. Panels for book detail, author "About", reader profile, history, roadmap; the "Talk to the author" overlay; river-ripple thinking animations.

## Why file-based

The demo's value is the *data* (curated library + deep profiles), not scale. Files make it inspectable, git-friendly, and race-free with the pipeline. The [[SaaS Roadmap]] moves this to Postgres/pgvector for multi-user.
