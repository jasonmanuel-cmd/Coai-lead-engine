# PROJECT MEMORY — COAI Lead Engine (coaihq.online)
_Last updated: 2026-11-28 (audit + Night Ops). Originally written 2026-10-14. Read this before any future work on the project. Newest notes are at the bottom._

## What this product is
A SaaS lead-generation tool: scans any city + industry via live Google Maps data (server-side key, never exposed), scores leads, extracts contacts, generates AI outreach (emails/call scripts/texts), CRM pipeline + CSV export + webhooks. Owned by Chaotically Organized AI, LLC (jason / chaoticallyorganizedai@gmail.com).

## Key infrastructure
| Thing | Value |
|---|---|
| Repo | github.com/jasonmanuel-cmd/Coai-lead-engine (local: `C:\Users\blunts\Coai-lead-engine`) |
| Vercel project | **`coaileads`** (team "jason's projects", Pro) — NOTE: project name has NO hyphen. A past `vercel link` accidentally created a duplicate project `coai-leads` — it was deleted. |
| Domain | coaihq.online (Namecheap DNS) |
| Deploy | auto on `git push origin main` (GitHub integration, user `coaiebay-source`) |
| Pages | `/` = marketing landing · `/app` = the tool · `/tos` `/privacy` · `/robots.txt` `/sitemap.xml` |

## Plans & quotas (lib/saas.js)
- Free: **50 API calls/mo** (100 → 10 on 2026-10-14; raised to 50 on 2026-11-07 so a free user can finish one full ~40-call scan)
- Starter: $49/mo → 1,500 scans (env `STRIPE_PRICE_STARTER`)
- Pro: $199/mo (raised from $99 on 2026-11-08; new Stripe price needed) → 5,000 scans (env `STRIPE_PRICE_PRO`)
- 7-day money-back guarantee on all paid plans (landing page + TOS §2)

## Stripe (live account acct_1ScKln0u37S56JoG — "Chaotically Organized AI")
- Products: Starter `prod_VRMMwVPzsShgeX`, Pro `prod_VRMM8OUoZKRcXv`
- Prices: Starter `price_1UQTeN0u37S56JoGNneLXFfb` ($49/mo), Pro `price_1UQTeN0u37S56JoGmXYJ5Cqh` ($99/mo, OLD; STRIPE_PRICE_PRO must be switched to a new $199 price id or Pro checkout stays refused)
- Shareable payment links: Starter https://buy.stripe.com/fZu9ALfHH86z1Cy7kP5c401 · Pro: TODO create a $199 link (the old $99 link is retired; a buyer on it would pay $99 and be recorded as Starter)
- Webhook event destination `we_1UQXE30u37S56JoGPSWwQXXZ` (Workbench-style): URL = `https://coaihq.online/api/stripe-webhook?secret=<STRIPE_WEBHOOK_URL_SECRET>`, events: checkout.session.completed, customer.subscription.updated, customer.subscription.deleted, invoice.payment_failed — status enabled, livemode ✅
- Customer portal: ACTIVE. Portal login link: https://billing.stripe.com/p/login/5kQ3cn3YZ4Una948oT5c400
- Stripe account uses the new **Workbench** UI (events selected BEFORE the URL when creating destinations)

## Secrets (NEVER store in files — live only in Vercel env vars)
- `STRIPE_SECRET_KEY` (sk_live — set on Vercel Production 2026-10-14)
- `STRIPE_WEBHOOK_URL_SECRET` (random 40-char — URL password for the webhook)
- `APP_PASSWORD` (owner master key — dev value ≠ prod value; user knows the prod one)

## Vercel env vars on `coaileads` (Production)
STRIPE_SECRET_KEY, STRIPE_PRICE_STARTER, STRIPE_PRICE_PRO, STRIPE_WEBHOOK_URL_SECRET, DATABASE_URL, APP_PASSWORD, GOOGLE_PLACES_API_KEY, CRON_SECRET, EMAIL_*, GEMINI_API_KEY (+ Sentry ones)

## Money-path behavior (verified end-to-end 2026-10-14, 15/15 audit PASS)
- In-app checkout: POST /api/billing {action:'checkout'} → Stripe Checkout with `client_reference_id` = user id → success redirect `/app?upgraded=1`
- **Payment-link purchases** (buy.stripe.com): no client_reference_id → webhook matches buyer by EMAIL (added 2026-10-14, commit 78773a6). Buyer must use their account email.
- Portal: in-app "Manage" → Stripe billing portal session (per-customer)
- Analytics: `/api/track` — POST records pageviews (beacons on landing + app); GET with owner `Authorization: <APP_PASSWORD>` header returns today/7d/30d/all + top referrers. Also visible in-app: sidebar "Site Traffic (owner)" panel (enter owner key → ↻ refresh).

## Rebrand decision (2026-10-14)
Keep "COAI Lead Engine" + coaihq.online for now; if traction in 3-6 months, buy a .com and 301-redirect. COAI ties to the company (Chaotically Organized AI, LLC).

## Launch checklist — ALL DONE ✅
Products/prices ✅ · env vars ✅ · webhook ✅ · portal ✅ · deployed ✅ · landing page ✅ · SEO files (robots/sitemap/meta/JSON-LD) ✅ · free tier 10 ✅ · analytics ✅ · guarantee ✅ · Search Console property verified ✅

## Remaining / next ideas (in priority order)
1. Search Console: submit sitemap + request indexing for `/` and `/app` (user's browser task)
2. Marketing posts (LinkedIn/Reddit/X — draft copy already given to user) + 60-sec demo video → embed on landing hero
3. Bing Webmaster Tools (import from GSC)
4. Product Hunt launch, free directories (AlternativeTo, SaaSHub, Indie Hackers)
5. Dogfood: use the tool itself to find local businesses with bad websites → sell them web services
6. Later: onboarding tour in-app, testimonials (real only), annual plans, /blog for SEO, Square as 2nd provider (Square connection to Composio is ACTIVE; code supports SQUARE_* env vars + square-webhook)

## Sales-readiness audit fixes (2026-10-19)
Branch `arena/cdaaea30-coai-lead-engine`. Found + fixed before selling:
1. **Pro-plan bug (money!)** — `checkout.session.completed` read plan from session metadata (always empty → 'starter'), and `subscription.created` wasn't handled. Pro buyers got Starter quota. Now: price-ID → plan mapping + `subscription.created` handler + subscription lookup fallback. **ACTION: add `customer.subscription.created` to the Stripe webhook destination events.**
2. **AI outreach dead for customers** — `generateAIOutreach()` required the owner key in sessionStorage; paying customers got an alert telling them to "run a scan to authenticate". Now uses the session cookie + passes the sender profile. Also fixed: server prompt was hardcoded to Jason's wholesale smoke-shop pitch with his real phone number — now generic, profile-driven (name/business/offer/tone from Settings).
3. **Contact auto-enrich dead for customers** — `enrichAllLeads()` silently returned without the owner key. Now cookie-authenticated.
4. **New-user identity leak** — default sender profile was Jason's real name/phone; any customer who skipped Settings sent outreach as Jason. Defaults are now blank with neutral fallbacks; price line is conditional (no more hardcoded "$1,200").
5. **Quota honesty** — marketing said "scans", metering counts API calls (a full 40-lead scan ≈ 40+ calls). Landing FAQ/cards/JSON-LD, in-app pricing modal, and sidebar now say API calls with scan estimates (≈30+ Starter, ≈100+ Pro).
6. **Wrong-city scans** — location defaulted to Bakersfield; geocode failures silently scanned Bakersfield coords. Now: empty input requires a city; geocode failure shows an error.
7. **Misc**: `/app?upgraded=1` return URL no longer rewrites to `/`; "150+" → "100+ categories"; `/api/stats` is now owner-only; login/signup rate-limited; security headers in vercel.json; favicon + theme-color everywhere; real support email (chaoticallyorganizedai@gmail.com) in TOS/privacy/landing.
Still open (deliberately not built): email verification on signup, demo video embed, testimonials, annual plans, raising free quota 10 → 50. Known issue: Vercel cron can't send the `Authorization: CRON_SECRET` header, so the 4 scheduled orchestrator jobs likely 401 — owner's private pipeline only; trigger manually or add query-secret support.

## 10/10 pass (2026-10-19, same branch)
- **Password reset**: `lib/email.js` mailer + `password_resets` table + `forgot`/`reset` actions in api/auth.js (rate-limited, anti-enumeration, 1-hour single-use tokens, auto-login after reset) + full UI (forgot link, reset mode via /app?reset=, Enter-to-submit). **ACTION: set EMAIL_USER + EMAIL_PASS on Vercel or resets silently can't send.**
- **AI provider choice now works**: client sends preference, server honors it when that key is configured.
- **Onboarding**: first-run welcome modal (3 steps + profile nudge), shown once after signup.
- **Social image**: `og-image.png` (1200×630) generated + wired into landing/app meta, Vercel build/route.
- **Mobile**: 640px breakpoint (header declutter, 2-col stats, stacked message types, wrapping action bars).
- **Small UX**: usage meter refreshes after every scan; "Ready to Scan" empty state; signup auto-welcome.
- **LAUNCH-KIT.md**: full marketing copy — video script, Reddit/LinkedIn/X/IndieHackers/PH posts, directory blurbs, dogfood DM scripts, 30-day calendar, payment links.

## Gotchas learned this session
- Vercel CLI + PowerShell: `$` vars get eaten through cmd/powershell quoting layers → write .ps1 script files and run with `-File` instead
- `vercel project rm` has no `--yes` flag (pipe `echo y`); `vercel link --yes --project <name>` is safe
- Production secrets pull as `[SENSITIVE]` placeholders — dev ≠ prod values
- Stripe Workbench webhook UI flow: events first, then destination type "Webhook", then URL

## Hardening pass (2026-10-19, later)
- Crons: `lib/cron-auth.js` accepts `Bearer CRON_SECRET` (what Vercel sends), bare secret or `?secret=`; fails CLOSED if CRON_SECRET unset (was open).
- Pipeline unblocked: discover fetches Place Details (phone/website, `place_id` dedupe column), audit uses https base URL + scrapes emails, qualify scores no-website leads and moves rejects to `audited`, outreach adds CAN-SPAM footer + unsubscribe suppression. **ACTION: set CRON_SECRET and OUTREACH_POSTAL_ADDRESS on Vercel.**
- SSRF guard `lib/ssrf.js` on /api/audit, /api/scrape, /api/discover. CORS restricted to SITE_URL/coaihq.online. Webhook URL secrets compared timing-safe.
- Stripe: real `current_period_end` from the subscription (was NOW()+1 month).
- Removed hardcoded `COAIGODMODE2026` from Python/YAML (use env). **Rotate it anywhere it was real.** `.env.example` added.
- Still open: Stripe raw-body signature verification (needs bodyParser off), redirect-based SSRF, unsubscribe is reply-based (no hosted link).

## Nov 2026: what changed (PRs #8 to #16)
- The Oct 19 merge (685aba0) left `api/stripe-webhook.js` broken (HTTP 500), so paid checkouts did not activate plans. Fixed Nov 7 (#8).
- Free tier is now **50 API calls** (one full scan). Pro is **$199**; checkout refuses if the Stripe price behind `STRIPE_PRICE_PRO` does not charge $199 (#13).
- Funnel tracking with UTM tags (`lib/events.js`); owner controls only at `/app?owner=1`.
- Metering: email lookups and AI messages cost 1 call each; discovery/audit are owner-only; the four hourly orchestrator crons are removed from `vercel.json` (#9).
- **Night Ops** (#14 to #16): a separate pipeline for Jay's own web-building outreach in Bakersfield. Own Neon database `coai-nightops` (`NIGHTOPS_DATABASE_URL`). Crons at 08:15 / 08:30 / 08:40 UTC: harvest, contact finding, follow-up **drafts** (never sends). `NIGHTOPS_RUN_SECRET` allows manual runs. An outside routine reads the rows at 1:43 AM Pacific. See `docs/nightops-build-track.md`.

## Audit 2026-11-28 (branch `fixes/audit-2026-11-28`)
Fixed in code: security headers were silently ignored (`headers` is dropped when `routes` is used) and are now set by a `continue: true` route; `.gitattributes` forces `sql/nightops.sql` to LF (Windows checkouts were converting it to CRLF, which failed one `npm test` case; the committed file was already LF); AI outreach now charges a call only when the AI produced a message; docs refreshed.

Owner steps still open (cannot be done from code):
1. Stripe: create the $199 Pro price and payment link, set `STRIPE_PRICE_PRO`, redeploy. Confirm the webhook includes `customer.subscription.created` and that recent deliveries return 200.
2. Domain: `coaihq.online` 307-redirects to `www.coaihq.online`, but canonical tags, sitemap, og tags, JSON-LD and the documented Stripe webhook URL all use the apex. Stripe does not follow redirects. Make the apex primary in Vercel (www redirects to apex), or move everything to www.
3. Secrets: `COAIGODMODE2026` is in public git history (repo is public). Rotate `APP_PASSWORD`, `ANTHROPIC_API_KEY`, `SENTRY_AUTH_TOKEN`; re-save as Sensitive.
4. Google spend: set a billing budget alert and a daily quota on the Places key (free signups get 50 calls each with no email verification; the in-memory rate limit is per serverless instance).
5. Remove `NIGHTOPS_KEY` (env var and the unmetered branch in `api/search.js`) once the Night Ops routine is confirmed to read from Neon only.
6. Check the first Night Ops run: `nightops_runs` row for 2026-11-28.

Known, not fixed: a failed payment (`past_due`) removes the plan at once while Stripe retries for days; `/api/scrape` checks only the first URL against the SSRF guard (not each redirect hop); `/api/track` accepts unauthenticated pageview writes; the 7 `SENTRY_*` env vars are unused by the code.
