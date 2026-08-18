# Kaptori

**A reading companion that knows your shelves.** Kaptori ingests a reader's library and holds a Socratic, opinionated conversation grounded in the books they own — steering toward seminal, off-the-bestseller-list recommendations, and building a deep model of both the reader and the authors on the shelf.

> Origin: built from a real 259-book purchase list and a founding brief — a reader who spent days hunting for something real on civilizational decline while generic engines fed him bestseller pablum, until he unearthed Spengler on his own. Kaptori exists so that hunt never takes days again.

## Wiki

- **[[Architecture]]** — how the pieces fit: server, data files, the request path.
- **[[Data Pipeline]]** — extraction, enrichment, covers, the research miner, the skeptic verifier, author OSINT.
- **[[The Intelligence Layer]]** — reader profile, reviewer agent, author profiles, "Talk to the author".
- **[[Running Locally]]** — setup, env, Docker.
- **[[Demo Runbook]]** — how to run the Tuesday demo.
- **[[SaaS Roadmap]]** — the path from single-user demo to product.

## Status at a glance

| Piece | State |
|---|---|
| Library | 259 books extracted → 242 after dedupe; 244 with local covers |
| Companion chat | Streaming `claude-opus-5`, opinionated persona, web search |
| Reader profile + reviewer | Live, self-updating each turn + per-conversation cognition study |
| Author profiles | 23/205 done (rest blocked on API credits — see issue #1/#2) |
| Talk to the author | Live, gated on profile depth |
| Research mining | ~40 books, skeptic-verified |

**Current blocker:** the Anthropic API account is out of credits (issue #1). Everything that calls Claude is paused until it's funded.
