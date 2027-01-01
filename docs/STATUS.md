# UrduMeaning — Current Status

> **The first thing to read after AGENTS.md.** Keep it short and true. Update at the end of every session.
> Items marked *(as of DATE)* come from docs/people, not from a live check — the repo cannot see Azure. Re-verify before quoting them as fact.
> **App Insights (`lughatai-beta-insights`) retains only 90 days — AND it has a telemetry gap.** As of 2027-01-01, the `requests`/`dependencies` tables only have data starting *today*; nothing for the prior ~90 days despite the app serving normal traffic the whole time (confirmed via platform-level App Service metrics). Don't trust any App-Insights-sourced "since <date>" claim below 2027-01-01 — the app-level telemetry pipe was effectively empty until today, cause unconfirmed. Platform metrics (`az monitor metrics`) and the DB/API remain reliable.
> **✅ DB backups fixed 2027-01-01.** Was dead since 2026-06-07 — see "Resolved" note below. Weekly schedule is active again and a fresh backup exists.

```
Last updated : 2027-01-01
Updated by   : Claude (GA4/Search Console + admin IP restriction session)
Repo head    : master @ 23829a4 (2027-01-01); this session's admin-IP-restriction work is on branch `feature/admin-ip-restriction`, PR pending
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
| DB backups in `db-backups` blob container | **Fixed this session** — fresh backup `word_definitions_2027-01-01.sql.gz` (141 MB) now present, stale pre-2026-06 backups auto-pruned by the same run | Was dead since 2026-06-07; see "Resolved" note below |
| Hosting | Azure UAE North, B2 plan, Cloudflare DNS | unchanged |
| Report emails | Gmail SMTP to admin; `Notifications__Email__Enabled=true` in Azure | matches |

### ✅ Resolved 2026-11-01: `WordGeneration__Enabled=true` is intentional policy, not drift

Owner confirmed the real policy: generate any approved word on cache miss no matter who/what triggers the lookup — `RequireApprovedWord` is the actual safety control, not `Enabled`. Still true as of 2027-01-01, re-verified above.

### ✅ Resolved 2027-01-01: DB backups were dead since 2026-06-07 (~7 months) — now fixed

Two stacked root causes, both fixed:
1. **CLI syntax break (the real original cause):** `.github/workflows/backup-db.yml`'s "Open firewall for runner" / "Remove firewall rule" steps called `az postgres flexible-server firewall-rule create/delete --name lughatai-beta-db --rule-name AllowGHBackup`. Azure CLI 2.86.0 (the version GitHub-hosted runners now carry) shipped the documented breaking change for this command: `--rule-name/-r` was removed, `--name/-n` is now the *firewall rule* name, and `--server-name/-s` is now required for the *server*. The old syntax started erroring (`--server-name/-s required`) from the first run after runners picked up 2.86.0 — matching the failures from 2026-06-14 through 2026-08-09. Fixed in commit `98d9081`: now `--server-name lughatai-beta-db --name AllowGHBackup`.
2. **GitHub auto-disabled the schedule on top of that:** after the failures, the repo went quiet (`9793df4` 2026-06-03 → next commit 2026-11-01), and GitHub auto-disables scheduled workflows after ~60 days with no repository commits. `gh workflow list --all` showed `disabled_inactivity`; it was never manually re-enabled when commits resumed. Fixed by `gh workflow enable "Backup Database to Azure Blob Storage"`.

After both fixes, a manual run (`gh workflow run`) completed successfully end-to-end: firewall opened, `pg_dump` ran, uploaded `word_definitions_2027-01-01.sql.gz` (141 MB) to `db-backups`, pruned the 3 stale pre-2026-06 backups (now past 12-week retention), closed the firewall rule. Verified directly in Blob storage. The weekly Sunday 2am UTC schedule is active again — worth checking in a few weeks that it actually fires on schedule (manual `workflow_dispatch` succeeding doesn't *prove* the cron trigger itself is healthy, just that the job logic is).

### ✅ Resolved 2027-01-01: Cloudflare Workers Builds — diagnosed, verified harmless, and disconnected

This turned out to be a real, configured Cloudflare Pages deployment of the `web/` frontend, not meaningless leftover noise as first assumed. Checked directly in the Cloudflare dashboard (`dash.cloudflare.com` → Workers & Pages → `urdumeaning` → Production → build `#cd0b226f`):

- **Build command:** `npm run build:cf`
- **Deploy command:** `npx wrangler pages deploy .vercel/output/static --project-name urdumeaning`
- **Root directory:** `web`
- **Build variables configured:** `SKIP_PWA`, `NODE_VERSION`, `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_SITE_URL`

The build log shows Initializing → Cloning → Installing all succeed, then it fails in 3 seconds at the Build step with:
```
npm error Missing script: "build:cf"
npm error Did you mean this?
npm error   npm run build # run the "build" package script
```
`web/package.json` only has a plain `build` script (`next build`) — no `build:cf`. Someone set this Cloudflare Pages project up expecting a Cloudflare-specific build script (almost certainly meant to wrap `next build` with `@cloudflare/next-on-pages` to produce `.vercel/output/static`), but that script was never added to `web/package.json`, or was removed. This has been failing this exact way on every push since at least PR #2 (2026-11-01) — it is **not** related to anything built via GitHub Actions, and does not block merges (`master` has no branch protection).

This looks like an abandoned/unfinished attempt at mirroring the frontend to Cloudflare Pages (as a CDN-fronted alternative to Azure App Service), inconsistent with the current documented architecture (Cloudflare = DNS only, web served from Azure).

**Verified safe to disconnect, then disconnected (owner-confirmed):** Before touching anything, confirmed from multiple independent angles that this project had zero connection to the live site:
- The Cloudflare project's own "Domains" tab showed its `workers.dev` URL toggled **off**, and "Custom Domains and Routes" completely **empty** — no domain of any kind attached.
- `urdumeaning.com`'s response carries `Set-Cookie: ARRAffinity=<value>` (Azure App Service's own session-affinity cookie) with the **exact same value** as a direct request to `lughatai-beta-api.azurewebsites.net` — proving Cloudflare (DNS/CDN only, as documented) proxies straight through to Azure as the origin. `x-powered-by: Next.js` confirms it's serving the real app, not a Cloudflare Pages static export.
- Every build of this project failed before ever reaching the deploy step (see log above) — nothing was ever successfully live from it.
- The repo's real deploy pipeline (`deploy-web.yml` / `deploy-api.yml`, triggered on `web/**`/`api/**` pushes to `master`, deploying to Azure App Service) is completely separate and unaffected.

Disconnected via Cloudflare dashboard → Workers & Pages → `urdumeaning` → Settings → Builds → "Disconnect" (confirmed the "Once disconnected, future pushes will no longer trigger automatic deployments" dialog). Verified immediately after: `urdumeaning.com` and the API both still return `200 OK` as normal. The `Workers Builds: urdumeaning` check will no longer appear on future commits.

### 🔴 New 2027-01-01: App Insights application-level telemetry gap (~90+ days), cause unconfirmed

`requests` and `dependencies` Log Analytics tables in `lughatai-beta-insights` have **zero rows for the entire 90-day query window except today**, despite the app serving normal traffic throughout (confirmed via App Service platform `Requests` metric, which is independent of the app's telemetry SDK and shows 6k–16k requests/day in December). `APPLICATIONINSIGHTS_CONNECTION_STRING` is set (confirmed non-empty, value not inspected). Telemetry resumed today (2027-01-01, first row 15:15 UTC) for reasons not identified in this session — not obviously tied to anything this session did (app last modified 2026-12-23, before today's docs-only push, and that push touched no `api/`/`web/` code so wouldn't redeploy anyway). **Practical effect:** the engagement/cost analysis from 2026-11-01 (774 OpenAI calls, 849,577 word-page hits, 5 real users, crawler-dominated traffic) cannot be refreshed the same way right now — there's essentially one day of application telemetry to look at. Platform metrics and the DB/API remain trustworthy. Worth a deeper look at the App Insights resource/SDK config if this recurs.

### 📊 Engagement reality check (2026-11-01): traffic looks bot-dominated, real usage is tiny

Only 5 user accounts have ever been registered (confirmed by owner from the `users` table — App Insights' 90-day window only showed 1, the other 4 predate retention). Against 849,577 `/api/word/{word}` hits in the same 90-day window, there were only 1,222 real searches, 303 random-word requests, and 139 audio plays. This strongly suggests the large majority of traffic is search-engine crawlers walking the sitemap, not people reading definitions. **Before investing in monetization (ads or Stripe), the real open question is whether this product has meaningful organic human traffic at all** — ad revenue in particular depends on human impressions, and a bot-heavy site risks an "invalid traffic" flag from an ad network rather than earning anything.

### ✅ Confirmed 2027-01-01: real human traffic is ~300 visits/30 days, via Cloudflare Web Analytics

Google Search Console and GA4/Plausible were never actually turned on in production (`NEXT_PUBLIC_GA_MEASUREMENT_ID` and `NEXT_PUBLIC_PLAUSIBLE_DOMAIN` are unset in Azure App Settings, despite the code path existing since the 2026-05-24 launch work), so there was no first-party, bot-filtered visitor count anywhere — until this session found one. **Cloudflare Web Analytics** (a separate, beacon-based product from the raw zone traffic/edge stats, reached via Cloudflare dashboard → Web Analytics, not the zone's Analytics tab) has been silently auto-injected into `urdumeaning.com` for ~7 months and excludes bots by default:

- **Last 30 days: 300 real visits, 520 real page views** (~10 visits/day).
- Compare to the raw zone Analytics for the same 30 days (unfiltered, bot-included): 1.39M requests, 296k "pageviews," 255.92k "visits." The bot-filtered figure is **~3 orders of magnitude smaller** than the raw edge-traffic count.
- Raw-traffic breakdown backing this up: top user agents include Baiduspider (46.3k), bingbot (19.4k), five variants of Meta's AI crawler (`meta-webindexer`/`meta-externalagent`, ~24.3k combined), Applebot (3.0k), an "Unknown/Others" browser bucket (82.4k), plus many "Chrome" UAs with the `X.0.0.0` version-string pattern typical of scraping tools/headless browsers rather than real Chrome (real Chrome never ships a bare `.0.0.0` build number). Pakistan — the actual target market for an English→Urdu dictionary — ranks 19th of the top 20 countries by raw pageviews (0.4%), behind Kazakhstan and Peru.
- This quantifies and confirms the 2026-11-01 engagement reality check rather than changing its conclusion: **organic human usage is real but small (order of 10/day), and the product has no proof yet of meaningful demand from its intended Pakistani/Urdu-speaking audience specifically.**
- Recommended before any further traffic-dependent decision: turn on GA4 (env var already coded, just needs a Measurement ID) and verify a Google Search Console property (DNS TXT record via Cloudflare) to get forward-looking, corroborating numbers — neither was ever set up.

### ✅ Resolved 2027-01-01: GA4 + Google Search Console turned on (owner-confirmed)

**GA4:** Created a new GA4 property (account `ThetaFoundry`, property `UrduMeaning`, Web stream `https://urdumeaning.com`, Measurement ID `G-YGQ1KFN43Z`) under the owner's personal Google account. Real finding: the frontend's `NEXT_PUBLIC_GA_MEASUREMENT_ID` code path (`web/components/AnalyticsScripts.tsx`) has existed since the 2026-05-24 launch but was never wired up — and critically, setting it as an Azure App Setting on `lughatai-beta-web` would **not** have worked, since Next.js bakes `NEXT_PUBLIC_*` vars in at build time, not runtime. Fixed by adding it as a build-time `env:` var in `.github/workflows/deploy-web.yml` instead (see `docs/CONFIG.md`). Also updated the privacy policy's Cookies section, which previously said "we do not set any tracking or advertising cookies" — false once GA4 ships. Merged via PR #4 (owner-confirmed), triggered a real web redeploy, verified live: `gtag.js?id=G-YGQ1KFN43Z` loads and `window.dataLayer` populates on urdumeaning.com.

**Google Search Console:** Added `urdumeaning.com` as a Domain property (covers all subdomains/protocols), verified ownership via a DNS TXT record added directly in Cloudflare (declined Google's one-click "authorize Google to access your Cloudflare DNS account" OAuth option to avoid granting that access). Submitted the current sitemap `https://urdumeaning.com/sitemap.xml` — processed successfully, **1,004 pages discovered**. Real finding: Search Console auto-surfaced a stale sitemap submission from 2023, `https://urdumeaning.com/sitemap_index.xml`, last successfully read 2025-01-15 — that path now 404s (verified via `curl`), almost certainly a leftover from a pre-Next.js version of the site. Removed it from Search Console as housekeeping. Search Console's Performance/Indexing reports need a day or so to start populating (both showed "Processing data" at setup time).

### ✅ Resolved 2027-01-01: Azure cost reviewed, Postgres downsized — saves ~$44/month

Owner asked about Azure hosting cost given the low real-traffic numbers above. Found via Cost Management API: steady **~$96/month** for 6 straight months (Jul–Dec 2026), broken down as Postgres compute $58.78 + Postgres storage $4.42 + App Service (hosts both API and web) $32.74 + negligible storage/speech. Checked 30-day utilization before touching anything:

- **Postgres (B2s, 2 vCore/4GiB):** CPU averaged 4.6% (peaks 18–45%), storage 17% used, connections averaged 10 (peak 31) — heavily over-provisioned for a largely-static 186k-row dataset with ~10 real visits/day. Memory averaged 52% (peak 71.5%) — likely OS/Postgres page-cache opportunism rather than a hard requirement, but the one thing worth watching post-downsize.
- **App Service (B2, 2 vCore):** CPU averaged 7.95% but **peaked at 83%** at least once in 30 days, memory averaged 54% (peak 81%). Given real human traffic is ~10/day, that CPU spike is almost certainly bot/crawler bursts, not people. **Not downsized** — halving to B1 (1 vCore) risked real slowdowns during those spikes; cutting bot traffic at the Cloudflare edge first would make this safer to revisit later, for an additional ~$16/month.

**Action taken (owner-confirmed):** resized Postgres from `Standard_B2s` to `Standard_B1ms` via `az postgres flexible-server update --sku-name Standard_B1ms --tier Burstable`. Took a few minutes (one restart, no data loss — confirmed a same-day backup existed first, `word_definitions_2027-01-01.sql.gz`). Verified healthy immediately after: homepage, a direct word lookup, and `/api/browse` (a real DB query) all returned 200 OK at normal speed. **New steady-state cost: ~$52/month (down from ~$96, a 46% cut, ~$530/year saved)**. Worth checking back in a day or two for any memory-pressure symptoms (slow queries, connection errors) — fully reversible by resizing back to B2s if so.

### ⚠️ Secrets were displayed in this session

The `az webapp config appsettings list` commands used to verify the above returned full plaintext values (Admin API key, Anthropic key, OpenAI key, Jwt secret, Blob account key, Speech key, Gmail SMTP app password, Postgres connection string). They were not deliberately echoed to the user, but appeared in raw tool output. Per the existing guidance in `docs/OPERATIONS.md`, treat these as exposed and consider rotating, especially the Gmail SMTP app password and Admin API key.

## What is done

Build phases 0–5 complete (backend, frontend, deploy, accounts, PWA). Cost-control hardening after three credit-drain incidents (2026-05-27). Trusted-word bulk generation via OpenAI Batch (SCOWL+WordNet list, 0 trusted words missing). Report feedback with definition snapshots. Details: `docs/HISTORY.md`.

## In flight / open

1. **SEO reopening monitoring** — last checked 2026-11-01 via App Insights (now known to have had a telemetry gap, see above); `/api/word/*` volume was heavy (up to 155k/week) with thousands of 404s/week as of 2026-11-01. Re-checked 2027-01-01 (same day telemetry resumed): only 136 requests/24h, 8 of them 404s — much lower, but it's under a day of fresh data, not a trend. Still holding off on raising `SITEMAP_WORD_LIMIT` until a few days of real volume accumulate (see `docs/COST_CONTROLS.md`).
2. **Semantic repair of Urdu translations** — paused. ~4.3k heuristic "assistant-like" rows remain; classified as review/defer, not confirmed bad. No safe automated bulk fix (see HISTORY 2026-06-02). Don't auto-regenerate.
3. **Monetization (build Phase 6)** — not started (0/8). Open question ahead of starting: confirmed 2027-01-01 via Cloudflare Web Analytics that real (bot-excluded) traffic is only ~300 visits/30 days, with no proof of demand from the Pakistani/Urdu-speaking target audience specifically (see "Confirmed" note above). GA4 and Google Search Console are now both live (see "Resolved" note above) — check back in a few days to a week once they've accumulated real data, for a second, corroborating read on traffic before deciding whether to pursue organic growth/SEO further or start building Stripe/ads.
4. **Report inbox** — user reports land in `corrections`; review via `GET /api/admin/corrections`.
5. **Watch the backup schedule** — confirm next Sunday 2am UTC cron run actually fires and succeeds (see "Resolved" note above; the manual trigger worked, the cron trigger itself isn't proven yet).
6. **Watch the downsized Postgres server (B1ms)** — check for memory pressure (slow queries, connection errors) over the next few days; resize back to B2s if symptoms appear (see "Resolved" cost note above).
7. **Consider rate-limiting bot traffic at Cloudflare** — would reduce App Service CPU spikes (currently peaking at 83%) and might make downsizing that plan (B2→B1, ~$16/month more savings) safe too.
8. **Admin IP restriction** — implemented, PR pending (`feature/admin-ip-restriction`): `AdminController.IsAuthorized()` now also checks an optional `Admin__AllowedIps` config value (comma-separated IPs/CIDR ranges) before the existing `X-Admin-Key` check. Unset by default — no behavior change until the owner opts in by setting it in Azure App Settings. See `docs/DEPLOYMENT.md` "Admin Operations" for the caveat about dynamic IPs before setting it.
9. **AI team setup (pilot repo):** `app-context.md`, `.github/pull_request_template.md`, and an "AI team roles" section in `AGENTS.md` for the `theta-agents` roles landed on `master` via PR #3 (`740fd1d`, docs/config only, no app code). Its source branch `agents/bootstrap-team-context` was deleted from `origin` 2027-01-01 (already squash-merged, no longer needed). GitHub labels for the team workflow (`ready`, `in-qa`, `needs-decision`, etc.) are not created yet. The known gaps found during the bootstrap are listed at the end of `app-context.md`.

### Housekeeping done 2027-01-01
- Deleted the stale `claude/stoic-gauss-2ai2o1` branch (local + `origin`) — it was already fully merged via PR #2 (`ff5decb`), just a leftover that showed up as "possible unmerged work" in `scripts/agent_status.sh` output.
- Deleted the stale `agents/bootstrap-team-context` branch (`origin` only, no local copy existed) — already squash-merged into `master` via PR #3 (`740fd1d`); flagged by the dispatcher digest as safe-to-delete leftover.
- Pruned `PROJECT_PLAN.md`'s "Questions for Owner": removed 3 of 4 as resolved/moot (word-frequency seed list, Azure region, Datadog plan). Kept the admin-endpoint IP-restriction question — still open, verified against `docs/DEPLOYMENT.md` (admin routes are still header-key-only, no IP restriction found anywhere in `docs/`).
- **Fixed dead DB backups** (see "Resolved" note above) — CLI syntax fix in `backup-db.yml` + re-enabled the GitHub Actions schedule + triggered and verified a fresh backup.
- **Disconnected the stale Cloudflare Workers Builds project** (see "Resolved" note above) — verified it had zero connection to the live site first, then disconnected its GitHub integration; `urdumeaning.com` confirmed still serving normally afterward.

## Risks & known gaps

- **🔴 App Insights app-level telemetry gap, ~90+ days, cause unconfirmed** — see above. Re-check this in a few weeks to see if it's stable now that it's flowing again.
- No API unit tests; only 4 Playwright specs. A code/infra change merged to `master` auto-deploys to prod (docs-only changes do not — confirmed this session via `gh run list`, no deploy workflow fired for the 2026-11-01 or 2027-01-01 docs commits).
- Several hosted-service flags default differently in code vs. docs; production values are only in Azure App Settings (not in repo).
- Anthropic path unproven; app effectively runs on OpenAI.
- Legacy docs mention Azure DevOps pipelines (`.azure/`); real CI/CD is GitHub Actions.
- Datadog is optional/not confirmed active; App Insights is the monitoring source of truth for app-level telemetry, but see the telemetry-gap finding above — platform metrics (`az monitor metrics`) are the more reliable fallback right now. Only retains 90 days regardless — don't trust "since <date>" claims against it; use the DB/API for lifetime cumulative facts instead.
- Secrets were pasted in chats historically — rotation guidance is in `docs/OPERATIONS.md` (Gmail app password). This recurred 2026-11-01 (`az webapp config appsettings list` with no `--query` filter dumped full plaintext secrets into tool output). **Not repeated this session** — all `appsettings list` calls used `--query` to return only non-secret flag names/values.
- **Owner has login access to `urdumeaningreport@gmail.com`** (confirmed 2027-01-01) — the Gmail account used for report-email SMTP (`docs/OPERATIONS.md`, `docs/CONFIG.md`). Access had briefly been uncertain during this session; owner confirmed they have it. This is the account to use for rotating the exposed Gmail App Password (see note above) and is a project-owned Google identity, distinct from the owner's personal Google account — worth knowing before creating any other project-level Google resource (e.g. GA4, currently under the owner's personal account by owner's choice — see `HISTORY.md`).

## Suggested next steps (propose to owner, don't assume)

1. ~~Fix DB backups~~ — done 2027-01-01, see "Resolved" note above.
2. ~~Verify production health~~ — done 2026-11-01 and re-verified 2027-01-01, see production snapshot above.
3. Decide: keep SEO cap at 1000 or raise — needs fresh traffic numbers once App Insights telemetry is confirmed stable again.
4. Decide whether to start monetization (build Phase 6) or more content-quality work.
5. Add a minimal API test project and a CI build/test gate on PRs.
6. ~~Cloudflare Workers Builds~~ — done 2027-01-01, disconnected; see "Resolved" note above.

## Open questions for owner

See `PROJECT_PLAN.md` -> "Questions for Owner" (some are probably answered already — ask and clean up).
