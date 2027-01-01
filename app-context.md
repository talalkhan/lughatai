# App context (for the AI team roles)

Written by Elena Marchetti (Architect, AI) on 2027-01-01 from the repo contents. Approved facts that the theta-agents roles read first. This file points to the existing docs instead of copying them; each fact lives in one place (see the doc map in `AGENTS.md`). Where this file and a linked doc disagree, trust the code, then fix the doc.

Items marked `UNKNOWN: ask owner` could not be verified from the repo.

## Product

- Name: UrduMeaning (repo name `lughatai`; the company and older docs also say LughatAI)
- One-line description: AI-generated English-to-Urdu dictionary. Cache-first: AI generates a word once, the result is stored forever in PostgreSQL (JSONB), and later lookups never call AI.
- Target users: English speakers looking up Urdu meanings; Urdu learners. Detail lives in `docs/UrduMeaning_PRD_v1.2.docx` (not read in this bootstrap).
- Voice and tone: UNKNOWN: ask owner
- Languages and locales: English UI; Urdu content in Nastaliq, right to left (`<span dir="rtl" lang="ur" className="font-nastaliq">` is mandatory, see `docs/CONVENTIONS.md`)
- Live URL: https://urdumeaning.com (beta). Phase: LIVE (beta), see `docs/STATUS.md`.
- Staging or preview URL: none. There is no staging environment; the only deployed environment is production on Azure.

## Stack (approved and locked; changes need the owner)

Locked decisions are in `docs/DECISIONS.md` and the stack table in `docs/ARCHITECTURE.md`. Summary:

- Frontend: Next.js 14, App Router only, TypeScript, Tailwind, next-pwa, SSR word pages (`web/`)
- Backend: ASP.NET Core 8 (`api/`); Dapper for all reads, EF Core for migrations only; Serilog; JWT auth with BCrypt
- Database: PostgreSQL 16 with JSONB (`word_definitions` is the core table); Redis is optional and OFF in production
- AI: OpenAI (`gpt-4o-mini` for live and batch) is what actually runs; the Anthropic path is unproven and its account balance was $0 (see `docs/COST_CONTROLS.md`)
- Hosting: Azure App Service, UAE North (`lughatai-beta-api`, `lughatai-beta-web`), Azure Blob and Speech for audio, Azure Front Door for `/audio/*`, Application Insights for monitoring, Cloudflare for DNS/CDN only
- Infrastructure as code: Bicep in `infrastructure/`
- Package manager: npm (web), NuGet (api)

## Commands

| Task | Command |
| --- | --- |
| Start local services | `docker compose up -d` (Postgres on port 5433, Redis on 6379) |
| Apply DB migrations | `cd api && dotnet ef database update` |
| Run API locally | `cd api && dotnet run` (http://localhost:5000) |
| Install web deps | `cd web && npm install` |
| Run web locally | `cd web && npm run dev` (http://localhost:3000) |
| Lint | `cd web && npm run lint` |
| Build web (also type checks) | `cd web && npm run build` |
| Build API | `cd api && dotnet build` (standard .NET command, not written in the repo docs) |
| Unit tests | none exist for the API; none for web |
| End-to-end tests | `cd web && npm run test:e2e` (Playwright, Chromium; needs web and API running; `BASE_URL` env defaults to http://localhost:3000) |

Full local setup, DB backup and restore, and word-population procedures: `docs/OPERATIONS.md`. Port note: local Postgres is on 5433, and the connection string in the gitignored `api/appsettings.Development.json` must use it.

Commands above come from `package.json`, `web/e2e/playwright.config.ts`, and `docs/OPERATIONS.md`. They were not executed during this bootstrap.

## Environment

- Config keys and templates: `docs/CONFIG.md`. Production values live only in Azure App Settings, never in the repo.
- Config keys that matter for safety (names only): `WordGeneration__Enabled`, `WordGeneration__RequireApprovedWord`, `BatchProcessor__Enabled`, `Enrichment__Enabled`, `Redis__Enabled`, `AI__LiveModel`, `AI__BatchModel`, `Notifications__Email__Enabled`, `NEXT_PUBLIC_API_URL`, `SITEMAP_WORD_LIMIT`.
- Secrets exist for: admin API key, OpenAI, Anthropic, JWT, Azure Blob, Azure Speech, Gmail SMTP, Postgres connection string. Values are never written anywhere in the repo or in agent output.
- Test accounts: none documented. For local testing, register a throwaway account against the local API. `UNKNOWN: ask owner` whether a shared non-production test account is wanted.
- Local data: `data/word_definitions_backup*` restores a dictionary locally (`scripts/db_restore.ps1`, see `docs/OPERATIONS.md`).

## Critical user flows (QA checks these)

1. Search a word (for example "serenity") and land on `/word/[slug]` with the Urdu translation in Nastaliq, SSR rendered.
2. Unknown or invalid word URL shows a friendly not-found page (slug must match `^[a-zA-Z]+$`); unknown routes show the app 404; API down shows a friendly error, not a raw one.
3. Browse by context and difficulty filters, and "Load more" appends cards.
4. Word of the Day card on the home page: shows an Urdu translation, links to the word page, returns the same word all day.
5. Accounts: register, log in, favorites, history.
6. Flashcards (SM-2) and quiz.
7. Audio playback, and report-an-error (lands in `corrections`).
8. PWA: offline page and cached words.

Existing Playwright coverage: `web/e2e/` has 4 specs (404, browse, search, wotd). Flows 5 to 8 have no automated tests.

## Fragile areas and hard rules for every role

- AI spend. Read `docs/COST_CONTROLS.md` before any AI-related change. Never loosen `WordGeneration:RequireApprovedWord`, never enable `BatchProcessor` or `Enrichment`, never call AI from controllers (only through `WordService`). Bulk generation uses the OpenAI Batch scripts, never the live processor.
- Word page protections: keep the slug validation, the `React.cache()` wrapper in `web/app/word/[slug]/page.tsx`, and the crawler rules in `web/middleware.ts`.
- Database safety: never run `docker compose down -v` or any destructive DB operation without a fresh backup. Never touch production data.
- Traffic is mostly crawlers, so anything that raises per-request cost (especially AI calls) gets extra scrutiny.
- `scripts/*.ps1` are mostly PowerShell and need production credentials. Agents should not run them against production.
- Locked decisions (`docs/DECISIONS.md`) and the AI prompt (`api/Prompts/*`) change only on owner instruction.
- No `TODO` comments, `console.log`, or `Console.WriteLine` in committed code. Pending work goes in `PROJECT_PLAN.md`.

## Deploys and merging (important)

- Default branch is `master`. It has no branch protection today.
- A merge to `master` that touches `api/**` or `web/**` auto-deploys to production (`deploy-api.yml`, `deploy-web.yml`). Docs-only merges do not deploy. So every such merge is a production deploy and needs the owner. Roles never merge.
- `docs-freshness.yml` fails any PR that changes `api/`, `web/`, `infrastructure/`, or `scripts/` without also changing `docs/STATUS.md`.
- Every role session in this repo also follows the session protocol in `AGENTS.md`: read `docs/STATUS.md` first, and before finishing update `docs/STATUS.md`, `PROJECT_PLAN.md`, and add a row at the top of the work log in `docs/HISTORY.md` for meaningful work.

## Sensitive data

- User accounts: email addresses and BCrypt password hashes, plus per-user favorites, history, and push subscriptions. User error reports with definition snapshots (`corrections`).
- No payments yet (Stripe is Phase 6, not started). No location data.
- Security-sensitive areas need the owner and the architect: auth (`AuthController`, `AuthService`, JWT), the admin API (`X-Admin-Key` header only, no IP restriction; open question in `PROJECT_PLAN.md`), email sending, and anything that adds tracking or ads.

## Competitors and channels (marketing)

UNKNOWN: ask owner. The PRD (`docs/UrduMeaning_PRD_v1.2.docx`) may hold this and was not read. Current facts that matter to marketing, from `docs/STATUS.md` (as of 2026-11-01, not re-verified): only 5 registered users, and traffic looked crawler-dominated, so organic human demand is unproven.

## Known gaps (for the product owner and DevOps to turn into issues)

1. No CI on PRs for lint, build, or tests. Only `docs-freshness.yml` runs on PRs.
2. No branch protection on `master`, and merges that touch code deploy straight to production.
3. No staging or preview environment.
4. No API unit tests; only 4 Playwright specs, not run in CI.
5. No PR template, issue templates, or labels for the team workflow (this branch adds the PR template; labels still need creating).
6. `docs/ARCHITECTURE.md` says production has live generation OFF ("a miss = 404"), but `AGENTS.md`, `docs/STATUS.md`, and `docs/COST_CONTROLS.md` say it is ON by design. The architecture line looks stale. Not changed here.
7. Application Insights has an application-level telemetry gap, cause unconfirmed (see `docs/STATUS.md`).
8. Secrets appeared in plaintext in past agent tool output (see `docs/STATUS.md`); rotation of the Gmail app password and admin API key is recommended. Owner decision.
