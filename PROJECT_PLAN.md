# UrduMeaning — Roadmap & Backlog

> This file is the **forward-looking plan only**. Where things stand now: `docs/STATUS.md`.
> What already happened: `docs/HISTORY.md`. Archived specs for Phases 0–5: `docs/archive/COMPLETED_PHASES.md`.
> Update this file when you start, finish or add a task; mirror the change in `docs/STATUS.md`.

## Phase Summary

| Phase | Name | Status |
|-------|------|--------|
| 0 | Bootstrap | [x] Complete |
| 1 | MVP Backend | [x] Complete |
| 2 | MVP Frontend | [x] Complete |
| 3 | Integration & Deploy | [x] Complete (live at urdumeaning.com) |
| 4 | User accounts & Phase 2 features | [x] Complete |
| 5 | PWA | [x] Complete |
| 6 | Monetization | [ ] Not started (0 / 8) |

Also in flight outside the numbered phases: data-quality work (semantic repair of Urdu translations) and SEO/crawler reopening — see STATUS.md.

## Status Key

```
[ ]  Not started
[~]  In progress (add agent name + date: [~ Codex 2026-04-29])
[x]  Complete (add date)
[!]  Blocked (describe blocker in Notes)
[-]  Skipped / deferred (with reason)
```

---

## Phase 6 — Monetization
**Goal:** Pro tier subscription, ads, API licensing portal.
**Prerequisite:** Phase 5 gate passed.

---

### P6-001 — Stripe Checkout integration
- **Status:** `[ ]`
- **Completed:** —
- **Agent:** —
- **Description:** Pro tier: $2.99/month or $19.99/year. Stripe Checkout (no app store fee).
- **Notes:** —

---

### P6-002 — Pro tier enforcement
- **Status:** `[ ]`
- **Completed:** —
- **Agent:** —
- **Description:** Gate Pro features (no ads, offline packs, extended history, exports) behind `tier='pro'` check.
- **Notes:** —

---

### P6-003 — Ad integration (free tier)
- **Status:** `[ ]`
- **Completed:** —
- **Agent:** —
- **Description:** Show ads for non-Pro users. Tasteful placement (not intrusive).
- **Notes:** —

---

### P6-004 — PDF/CSV export
- **Status:** `[ ]`
- **Completed:** —
- **Agent:** —
- **Description:** Pro feature: export word lists as PDF or CSV.
- **Notes:** —

---

### P6-005 — API licensing portal
- **Status:** `[ ]`
- **Completed:** —
- **Agent:** —
- **Description:** Developer signup for API keys. Free tier: 100 req/day. Paid tiers: 10k/100k/unlimited.
- **Notes:** —

---

### P6-006 — OpenAPI documentation page (/api-docs)
- **Status:** `[ ]`
- **Completed:** —
- **Agent:** —
- **Description:** Public-facing API docs for B2B developers. Auto-generated from Swagger + custom layout.
- **File:** `web/app/api-docs/page.tsx`
- **Notes:** —

---

### P6-007 — B2B API key management
- **Status:** `[ ]`
- **Completed:** —
- **Agent:** —
- **Description:** Issue, rotate, and revoke API keys. Store hashed. Rate limit per key.
- **Notes:** —

---

### P6-008 — Expand to 500k words
- **Status:** `[ ]`
- **Completed:** —
- **Agent:** —
- **Description:** Run batch pipeline to 500k words using Claude Haiku + GPT-4o Mini mix.
  Estimated cost: $600–$800. Target: 14–28 hours of processing.
- **Notes:** Monitor AI costs closely. Use GPT-4o Mini as primary for cost once past 100k.

---

## Known Issues / Blockers

> Document any blockers here. Format: `[DATE] [AGENT] Description — Resolution pending`

*None currently.*

### Engineering hygiene backlog (found during the AI team bootstrap, 2027-01-01)

Not blockers. Proposed for the owner to prioritize; turn into issues when the team labels exist.

- [ ] CI on PRs: lint, `next build`, and a minimal API build/test gate (only `docs-freshness.yml` runs on PRs today)
- [ ] Branch protection on `master` (owner setting): require PRs and required checks
- [ ] A preview or staging environment so QA does not need production
- [ ] API unit test project; run the Playwright specs in CI; add specs for accounts, favorites, flashcards, quiz, audio, report-an-error
- [ ] Fix stale line in `docs/ARCHITECTURE.md` (says production generation is OFF; policy is ON, see `docs/COST_CONTROLS.md`)
- [ ] Create team workflow labels in GitHub (`scripts/setup-labels.sh` in theta-agents)

---

## Questions for Owner (ThetaFoundry)

> Agent: if you have a question that blocks progress, add it here and continue with unblocked tasks.

<!-- Removed 2027-01-01 as resolved/moot: word-frequency seed list (SCOWL+WordNet already used, ~186k words generated, well past the original 10k seed), Azure region (live in UAE North), Datadog plan (App Insights is the monitoring source of truth; Datadog unconfirmed/not in use) -->
<!-- Removed 2027-01-01: admin IP restriction — code now supports an optional `Admin__AllowedIps` allowlist on top of `X-Admin-Key` (PR pending), unset/no-op by default. Owner decision needed before *setting* it: identify a stable IP/range (see docs/DEPLOYMENT.md "Admin Operations" caveat about dynamic residential IPs locking yourself out). -->

2. **Raise `SITEMAP_WORD_LIMIT`?** Still open — blocked on real traffic data. GA4 + Search Console went live 2027-01-01 (same day); App Insights telemetry also only resumed 2027-01-01 after a ~90-day gap. Same-day check (2027-01-01): only 136 `/api/word/*` requests in 24h, 8 of them 404s — far too small/fresh a sample to act on (see `docs/COST_CONTROLS.md` "keep an eye on `/api/word/*` request volume and 404s before raising further"). Re-check in a few days once GA4/Search Console/App Insights have a real multi-day trend.
