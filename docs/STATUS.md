# UrduMeaning — Current Status

> **The first thing to read after AGENTS.md.** Keep it short and true. Update at the end of every session.
> Items marked *(as of DATE)* come from docs/people, not from a live check — the repo cannot see Azure. Re-verify before quoting them as fact.
> **App Insights (`lughatai-beta-insights`) retains only 90 days — AND it has a telemetry gap.** As of 2027-01-01, the `requests`/`dependencies` tables only have data starting *today*; nothing for the prior ~90 days despite the app serving normal traffic the whole time (confirmed via platform-level App Service metrics). Don't trust any App-Insights-sourced "since <date>" claim below 2027-01-01 — the app-level telemetry pipe was effectively empty until today, cause unconfirmed. Platform metrics (`az monitor metrics`) and the DB/API remain reliable.
> **🔴 DB backups have not run since 2026-06-07 (~7 months).** See Production snapshot below — fix before any destructive DB operation.

```
Last updated : 2027-01-01
Updated by   : Claude (live Azure re-verification session)
Repo head    : master @ 0936abd (2027-01-01) — docs-only since 9793df4 (2026-06-03); no code/infra commits in that gap
Phase        : LIVE (beta) at urdumeaning.com
```

## One-paragraph summary

UrduMeaning is live in beta. English-to-Urdu entries are AI-generated once and served from Postgres. Core product (search, word pages, browse, WOTD, accounts, favorites/history, flashcards, quiz, PWA/offline, push, audio, report-an-error) is built and deployed. **Live AI generation is ON in production by design** (`WordGeneration__Enabled=true`): any approved word is generated on cache miss regardless of whether a real user or a crawler/bot triggers it — `RequireApprovedWord` is the actual safety gate, not the `Enabled` switch (owner-confirmed policy, 2026-11-01; see `docs/COST_CONTROLS.md`). The dictionary is served from ~186k definitions (184k pre-generated + organic growth from live misses). The last work was data-quality repair and a controlled reopening of SEO crawling. Monetization (Stripe) has not started.

## Production snapshot *(live-verified 2027-01-01 via `az` CLI against resource group `lughatai-beta-rg`, tenant `726691ab-a6db-46f6-a9a1-8514ac57401e`, sub `8e1196e3-...-1189854`)*

| Item | Value | vs. previous (2026-11-01) |
|---|---|---|
| Definitions in Azure Postgres | **186,144** (verified via public `/api/browse` `total` field) | was 186,110 — grown only 34 in 2 months (cache is near-saturated; very few live misses now) |
| `WordGeneration__Enabled` | `true` | matches |
| `WordGeneration__RequireApprovedWord` | `true` | matches — real safety gate, unchanged |
| `BatchProcessor__Enabled` | `false` | matches |
| `Enrichment__Enabled` | `false` (`MaxPerHour=0`) | matches |
| `Redis__Enabled` | `false` | matches |
| `AI__BatchModel` / `AI__LiveModel` | `gpt-4o-mini` / `gpt-4o-mini` | matches |
| `Notifications__Email__Enabled` | `true` | matches |
| Web: `NEXT_PUBLIC_API_URL` | `https://lughatai-beta-api.azurewebsites.net` | matches |
| Web: `SITEMAP_WORD_LIMIT` | not set in Azure App Settings (code default `1000` applies) | matches |
| App Service state (API + web) | Both `Running`, `availabilityState: Normal`, last modified 2026-12-23 | healthy |
| Platform-level `Requests` metric (API, `az monitor metrics`, independent of App Insights SDK) | ~6k–16k/day through Dec 2026, trending down to ~3.1k on 2026-12-31 | App is genuinely serving normal traffic the whole time — see telemetry gap below |
| App Insights `requests`/`dependencies` tables, 90-day query window | **Only today (2027-01-01) has any rows** — 201 requests total, 0 to `api.openai.com`/`api.anthropic.com` | 🔴 New finding — see "App Insights telemetry gap" below. The 774-OpenAI-calls / 849,577-word-hits / 5-users figures from 2026-11-01 can no longer be cross-checked this way; not re-derived this session |
| DB backups in `db-backups` blob container | **Only 3 files total, newest `word_definitions_2026-06-07.sql.gz`** | 🔴 New finding — no backup in ~7 months despite documented weekly/12-week-retention policy, see below |
| Hosting | Azure UAE North, B2 plan, Cloudflare DNS | unchanged |
| Report emails | Gmail SMTP to admin; `Notifications__Email__Enabled=true` in Azure | matches |

### ✅ Resolved 2026-11-01: `WordGeneration__Enabled=true` is intentional policy, not drift

Owner confirmed the real policy: generate any approved word on cache miss no matter who/what triggers the lookup — `RequireApprovedWord` is the actual safety control, not `Enabled`. Still true as of 2027-01-01, re-verified above.

### 🔴 New 2027-01-01: DB backups have not run since 2026-06-07 (~7 months)

`.github/workflows/backup-database.yml` runs weekly (`0 2 * * 0`) and uploads to the `db-backups` blob container with documented 12-week retention. In fact: it ran successfully through 2026-06-07, then failed every week from 2026-06-14 through 2026-08-09 (reason not yet diagnosed — old runs, not re-investigated), and then **stopped running entirely**. `gh workflow list --all` shows it as `disabled_inactivity`: GitHub auto-disables scheduled workflows after ~60 days with no repository commits, which matches the repo's quiet period between `9793df4` (2026-06-03) and the next commit on 2026-11-01. It was never manually re-enabled when commits resumed. Only 3 backup files exist in Blob storage total (2026-05-24, 2026-05-31, 2026-06-07) — the newest usable backup is **~7 months stale** and predates most of the current ~186k-word dataset and all current user activity. **Do not run any destructive DB operation until this is fixed and a fresh backup exists** (AGENTS.md guardrail #3). Fix = re-enable the workflow (`gh workflow enable "Backup Database to Azure Blob Storage"`) and trigger one run now (`gh workflow run`) — not done yet this session, needs owner confirmation since it changes CI/CD config.

### 🔴 New 2027-01-01: App Insights application-level telemetry gap (~90+ days), cause unconfirmed

`requests` and `dependencies` Log Analytics tables in `lughatai-beta-insights` have **zero rows for the entire 90-day query window except today**, despite the app serving normal traffic throughout (confirmed via App Service platform `Requests` metric, which is independent of the app's telemetry SDK and shows 6k–16k requests/day in December). `APPLICATIONINSIGHTS_CONNECTION_STRING` is set (confirmed non-empty, value not inspected). Telemetry resumed today (2027-01-01, first row 15:15 UTC) for reasons not identified in this session — not obviously tied to anything this session did (app last modified 2026-12-23, before today's docs-only push, and that push touched no `api/`/`web/` code so wouldn't redeploy anyway). **Practical effect:** the engagement/cost analysis from 2026-11-01 (774 OpenAI calls, 849,577 word-page hits, 5 real users, crawler-dominated traffic) cannot be refreshed the same way right now — there's essentially one day of application telemetry to look at. Platform metrics and the DB/API remain trustworthy. Worth a deeper look at the App Insights resource/SDK config if this recurs.

### 📊 Engagement reality check (2026-11-01): traffic looks bot-dominated, real usage is tiny

Only 5 user accounts have ever been registered (confirmed by owner from the `users` table — App Insights' 90-day window only showed 1, the other 4 predate retention). Against 849,577 `/api/word/{word}` hits in the same 90-day window, there were only 1,222 real searches, 303 random-word requests, and 139 audio plays. This strongly suggests the large majority of traffic is search-engine crawlers walking the sitemap, not people reading definitions. **Before investing in monetization (ads or Stripe), the real open question is whether this product has meaningful organic human traffic at all** — ad revenue in particular depends on human impressions, and a bot-heavy site risks an "invalid traffic" flag from an ad network rather than earning anything.

### ⚠️ Secrets were displayed in this session

The `az webapp config appsettings list` commands used to verify the above returned full plaintext values (Admin API key, Anthropic key, OpenAI key, Jwt secret, Blob account key, Speech key, Gmail SMTP app password, Postgres connection string). They were not deliberately echoed to the user, but appeared in raw tool output. Per the existing guidance in `docs/OPERATIONS.md`, treat these as exposed and consider rotating, especially the Gmail SMTP app password and Admin API key.

## What is done

Build phases 0–5 complete (backend, frontend, deploy, accounts, PWA). Cost-control hardening after three credit-drain incidents (2026-05-27). Trusted-word bulk generation via OpenAI Batch (SCOWL+WordNet list, 0 trusted words missing). Report feedback with definition snapshots. Details: `docs/HISTORY.md`.

## In flight / open

1. **🔴 Fix DB backups — top priority.** No fresh backup exists; see production snapshot above. Needs: re-enable the GitHub Actions schedule, trigger a run, and confirm it succeeds (the pre-disable failures from 2026-06-14–2026-08-09 aren't diagnosed — may recur).
2. **SEO reopening monitoring** — last checked 2026-11-01 via App Insights (now known to have a telemetry gap, see above); not re-assessed with real numbers this session. `/api/word/*` volume was heavy (up to 155k/week) with thousands of 404s/week as of 2026-11-01. Still worth deciding whether to raise `SITEMAP_WORD_LIMIT`.
3. **Semantic repair of Urdu translations** — paused. ~4.3k heuristic "assistant-like" rows remain; classified as review/defer, not confirmed bad. No safe automated bulk fix (see HISTORY 2026-06-02). Don't auto-regenerate.
4. **Monetization (build Phase 6)** — not started (0/8). Open question ahead of starting: as of 2026-11-01 only 5 users had ever registered and traffic looked crawler-dominated; not re-verified this session (App Insights gap). Owner may want to confirm there's real organic human demand before building Stripe/ads.
5. **Report inbox** — user reports land in `corrections`; review via `GET /api/admin/corrections`.

### Housekeeping done 2027-01-01
- Deleted the stale `claude/stoic-gauss-2ai2o1` branch (local + `origin`) — it was already fully merged via PR #2 (`ff5decb`), just a leftover that showed up as "possible unmerged work" in `scripts/agent_status.sh` output.
- Pruned `PROJECT_PLAN.md`'s "Questions for Owner": removed 3 of 4 as resolved/moot (word-frequency seed list, Azure region, Datadog plan). Kept the admin-endpoint IP-restriction question — still open, verified against `docs/DEPLOYMENT.md` (admin routes are still header-key-only, no IP restriction found anywhere in `docs/`).

## Risks & known gaps

- **🔴 DB backups dead since 2026-06-07** — see above, top priority.
- **🔴 App Insights app-level telemetry gap, ~90+ days, cause unconfirmed** — see above. Re-check this in a few weeks to see if it's stable now that it's flowing again.
- No API unit tests; only 4 Playwright specs. A code/infra change merged to `master` auto-deploys to prod (docs-only changes do not — confirmed this session via `gh run list`, no deploy workflow fired for the 2026-11-01 or 2027-01-01 docs commits).
- Several hosted-service flags default differently in code vs. docs; production values are only in Azure App Settings (not in repo).
- Anthropic path unproven; app effectively runs on OpenAI.
- **Undocumented Cloudflare Workers Builds integration:** GitHub PR checks show a `Workers Builds: urdumeaning` check (Cloudflare account project `urdumeaning`) that fails instantly on PR #2 (docs-only). The repo has no `wrangler` config and docs say Cloudflare is DNS only (prod web is on Azure). Owner should confirm whether this Cloudflare project is intended; if not, disconnect it in the Cloudflare dashboard, otherwise document it in DEPLOYMENT.md. Observed 2026-11-01; cause not confirmed (dashboard not accessible to agents); not re-checked this session.
- Legacy docs mention Azure DevOps pipelines (`.azure/`); real CI/CD is GitHub Actions.
- Datadog is optional/not confirmed active; App Insights is the monitoring source of truth for app-level telemetry, but see the telemetry-gap finding above — platform metrics (`az monitor metrics`) are the more reliable fallback right now. Only retains 90 days regardless — don't trust "since <date>" claims against it; use the DB/API for lifetime cumulative facts instead.
- Secrets were pasted in chats historically — rotation guidance is in `docs/OPERATIONS.md` (Gmail app password). This recurred 2026-11-01 (`az webapp config appsettings list` with no `--query` filter dumped full plaintext secrets into tool output). **Not repeated this session** — all `appsettings list` calls used `--query` to return only non-secret flag names/values.

## Suggested next steps (propose to owner, don't assume)

1. **Fix DB backups now** — re-enable the workflow and trigger a run. Held this session pending owner confirmation (CI/CD config change).
2. ~~Verify production health~~ — done 2026-11-01 and re-verified 2027-01-01, see production snapshot above.
3. Decide: keep SEO cap at 1000 or raise — needs fresh traffic numbers once App Insights telemetry is confirmed stable again.
4. Decide whether to start monetization (build Phase 6) or more content-quality work.
5. Add a minimal API test project and a CI build/test gate on PRs.
6. Resolve the Cloudflare Workers Builds question (needs owner to paste dashboard info — not accessible to agents).

## Open questions for owner

See `PROJECT_PLAN.md` -> "Questions for Owner" (some are probably answered already — ask and clean up).
