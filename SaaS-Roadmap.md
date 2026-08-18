# SaaS Roadmap

Full detail in the repo at `docs/SAAS_PLAN.md`. Headline: **almost every hard piece already exists** across the user's other repos — the genuinely greenfield work is billing and the canonical book catalog.

## Stack (fork the Ocelot skeleton)

Next.js 16 + React 19 · FastAPI + async SQLAlchemy · Postgres 16 + **pgvector** · Celery + Redis · Voyage embeddings · Claude API · Docker Compose. Lifted from `marks_project`/`ocelot_perspective-main`.

## What ports from existing repos

| Concern | Source |
|---|---|
| App skeleton, chat models, RBAC, Alembic | Ocelot (`marks_project`) |
| Social login (Apple/Google/FB/LinkedIn) + refresh rotation | SlopSpotter |
| Redis rate limiting, threat model | SlopSpotter |
| SSE streaming, per-user entitlements, owner-scoping | odysseus |
| Token/cost metering, magic-link invites | ODS (token-spy) |
| Anthropic client (retry, cost calc), force-graph UI | Ocelot |

## Greenfield

- **Billing** — Stripe Checkout + webhooks + entitlements.
- **Book catalog** — canonical works/editions/authors/subjects; enrichment waterfall (Open Library → Google Books → ISBNdb → Hardcover); embed works into pgvector.
- **Reader-profile engine** — the demo's per-turn extractor + reviewer, scaled: typed facts with reinforcement dynamics, embedded in the same vector space as the catalog, feeding retrieval-grounded recommendations.

## Phases

1. **SaaS skeleton (~2-3 wk)** — social login, library import, per-user streaming chat. *Outcome: a reader signs in with Google and gets the exact demo experience, multi-user.*
2. **Catalog + engine (~3 wk)** — works/editions catalog, retrieval-grounded recs, reader-profile memory, magic-link invites.
3. **Business layer (~2-3 wk)** — Stripe, quotas, metering, seminal-works index.
4. **Differentiators** — voice, journey map, author graph, YouTube research at scale.

## Verify-before-trust

Every scraped/generated fact (mined videos, author claims, especially politics) passes a **skeptic/verifier agent** before it reaches the reader — already proven in the demo (`verify_mined.mjs` dropped a 31% false-match rate). This is a first-class pattern in the SaaS, not an afterthought.

## Related issues

- #6 SaaS migration · #7 Voice · #8 Journey map
