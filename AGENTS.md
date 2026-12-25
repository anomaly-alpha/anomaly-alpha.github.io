# AGENTS.md

## Quick start

```bash
npm install && npm run build    # One-time setup (or after HTML changes)
```
Open `index.html` in a browser. Works from `file://`.

**Note:** Requires Node.js 18+ to build Tailwind. If `npm` isn't available, download from [nodejs.org](https://nodejs.org) for your platform.

## Git workflow preference

- Local and normal remote Git operations are authorized for the agent when the inherited SSH agent is available. The configured GitHub key is /home/prime/.ssh/github-anomaly-alpha; start MiMoCode from the same shell after ssh-add so SSH_AUTH_SOCK is inherited.
- Before remote operations, verify access with ssh -T git@github-anomaly-alpha and git ls-remote origin HEAD. Never request, store, or expose the SSH passphrase or private key.
- User preference: the agent may create local commits when asked, but must not run `git push`. The user will push from another terminal; remind them to push at the end of the task.
- Require explicit confirmation for destructive remote actions such as force-pushes or branch deletion.

## File ownership

| File | Role |
|------|------|
| `index.html` | HTML + 8 inline `<script type="application/json">` configs in `<head>` (ads, game, rewards, contributors, chart, countdown, ui, theme) + OG/Twitter/canonical tags + structured data |
| `script.js` | All JS (global scope, no imports/exports, minified via terser) |
| `theme.js` | Colour-mode module: applies `light-mode` to `<html>` before first paint, injects the fixed toggle, persists `gem_theme`, re-colours charts, updates `meta[theme-color]`. Loaded first in `<head>` on every page (hand-maintained, deliberately unminified) |
| `styles.css` | CSS custom property tokens + BEM classes (minified via csso) |
| `tailwind.css` | Generated Tailwind utility classes (from `npm run build`, minified via csso) |
| `package.json` | Dependencies (`chrome-launcher`) and devDependencies (`tailwindcss`, `csso`, `terser`) |
| `tailwind.config.js` | Tailwind content paths configuration (root, `guide/`, `music/`, `watch/`, `script.js`) |
| `src/tailwind-input.css` | Tailwind source with `@tailwind` directives |
| `robots.txt` | Crawl directives, sitemap reference |
| `.editorconfig` | Editor formatting defaults (indent, line endings, charset) |
| `CHANGELOG.md` | Release history (auto-curated from git log) |
| `sitemap.xml` | 15 URLs, editorial only: home, 9 guide pages, authors/anomaly, music, about, privacy, terms. The `<!--WATCH_SITEMAP_START-->` / `_END` region is kept but stays deliberately empty — watch pages are `noindex,follow`, so listing them would contradict their own robots directive. `/seo/`, `/skarn-bot/`, `404.html`, every `/watch/` URL and `/guide/creators/` are intentionally excluded |
| `og-images/*.png` | Per-page OG image PNGs (home, code, event, pvp, login, faq, beginners, xp, creators) |
| `404.html` | Custom 404 error page (GA4-tagged, no `og:site_name`) |
| `_headers` | Cloudflare Pages cache-control and security headers |
| `.nojekyll` | Empty marker that disables GitHub Pages' Jekyll build. Required: Jekyll silently excludes every `_`-prefixed path, which dropped the two watch pages whose YouTube IDs start with an underscore (`watch/_N_4zobsTWA/`, `watch/_nPghrSVmkI/`) from the live site. Do not delete |
| `ads.txt` | AdSense publisher authorization record (no ad runtime loaded) |
| `googleeb60e8e5ee55440e.html` | Google Search Console verification |
| `seo/index.html` | SEO utilities page |
| `privacy/index.html` | Privacy policy (documents GA4 analytics) |
| `terms/index.html` | Terms of service |
| `authors/anomaly/index.html` | Author profile (Schema.org ProfilePage + Person) |
| `about/index.html` | About page (indexable, in sitemap) |
| `guide/*/index.html` | Detail guides for code, event, wish-event, pvp, login, faq, beginners, xp, redeem, creators |
| `data/arena_payouts.txt` | Open + Restricted arena payout tables |
| `data/multiverse_war_payouts.txt` | Multiverse War payout tables |
| `data/codes.json` | Single source of truth for promo codes (hand-edited only) |
| `data/generated/promo-codes.js` | Generated active-codes bundle (from `npm run update-codes`) |
| `data/generated/seo-data.js` | Generated SEO data bundle (`npm run pull-gsc` / `npm run analyze-gsc`) |
| `data/gsc-api/YYYY-MM-DD/` | Search Console API snapshots (summary, queries, pages, sitemaps, URL inspection) written by `npm run pull-gsc` |
| `data/ga4-api/YYYY-MM-DD/` | Google Analytics 4 snapshots (daily, pages, countries, events, summary) written by `npm run pull-ga4` |
| `music-banner.js` | Collapse/toggle behaviour for the music banner: restores and persists `gem_music_banner`, flips `aria-expanded`, shows the floating trigger. Loaded with `defer` on every page (hand-maintained, deliberately unminified). It never writes the banner content — that markup is static |
| `data/playlists.json` | Single source of truth for music: `pages[]` assigns one Spotify playlist to each editorial/hub page (with `featured` cards shown on `/music/`), and `creators[]` assigns one playlist per YouTube channel used by the watch pages |
| `data/countries-list.txt` | Country reference data used by GSC analysis |
| `scripts/generate-codes.js` | Generator: reads `data/codes.json`, writes `data/generated/promo-codes.js` + updates `guide/code/index.html` via markers + updates `index.html` inline promo codes |
| `data/youtube-creators.json` | Approved creator/video source data with provenance and status history |
| `creators-feed.js` | Browsing behaviour for the creators feed: pure batching/filtering/month helpers (required by the generator and by `tests/creators-feed.test.js`) plus a DOM-guarded init that wires load-more, the category chips, the month select and `?category=` state. Loaded only by `/guide/creators/` |
| `scripts/generate-youtube-creators.js` | Validates creator data and generates the creators page: the complete static feed, the filter toolbar, JSON-LD and noscript links. Exports `buildVideoObject()` / `toIsoDateTime()` used by the watch page generator |
| `scripts/generate-watch-pages.js` | Generates `watch/<videoId>/index.html` per indexed video plus the `/watch/` hub, prunes stale directories, and keeps them out of `sitemap.xml`. Every generated page and the hub carry `noindex, follow` — they are one-video mirrors of creator content and were diluting the domain. Each generated page carries its creator's music banner from `data/playlists.json` |
| `scripts/generate-event-timeline.js` | Detects bursts of creator uploads and renders them into `/guide/event/` between `<!--EVENT_TIMELINE_START-->` / `_END`, plus `data/event-signals.json` and the page's six freshness fields (`npm run generate-events`) |
| `data/event-signals.json` | Generated record of every detected burst: date range, counts, label status (`confirmed` / `derived` / `unlabelled`), the entity or version behind a label, and the video ids |
| `scripts/generate-guide-nav.js` | Owns the guide-cluster nav: writes the same link order into the `<!--GUIDE_NAV_START-->` / `_END` markers on the 9 guide pages plus `/guide/creators/` and renders the current page as a non-link span (`npm run generate-nav`). The creators page is not an `ITEMS` entry — it gets the same 9 links with no `aria-current`, so it is not a dead end. Exports `ITEMS` / `PAGES` / `ALL_PAGES` / `renderNav()` used by `tests/guide-nav.test.js` |
| `watch/watch.css` | Shared stylesheet for watch pages and the hub |
| `watch/index.html` | Generated watch page hub, grouped by creator |
| `watch/<videoId>/index.html` | Generated per-video watch page: one `VideoObject`, eager player, breadcrumbs, related videos |
| `scripts/enrich-youtube-creators.js` | Harvests real per-video metadata (duration, view count, true upload timestamp, creator description, playability, embeddability) from the public watch page into `data/youtube-creators.json` under each video's `youtube` key (`npm run enrich-creators`). Re-runs skip records refreshed within 14 days; `--force` re-checks all |
| `scripts/audit-youtube-creators.js` | Audits creator video availability over HTTP (`npm run audit-creators`) |
| `scripts/audit-rich-results.js` | Runs Google's live Rich Results Test across `sitemap.xml` (`npm run audit-rich-results`). Google publishes no API for this tool, and its one submission RPC (`batchexecute?rpcids=RVtklb`) is reCAPTCHA-gated, so a self-launched headless browser is refused after a few pages however slowly it is paced. Driving the real Chrome app over CDP passes with no sign-in, so `--cdp` is the supported route and `--headed`/headless are best-effort fallbacks. Writes `data/rrt/<date>/results.json`; supports `--cdp`, `--scope all\|editorial\|watch`, `--sample N`, `--limit`, `--url` (comma-separated), `--gap`, `--cooldown`, `--resume`, `--headed` |
| `data/game-context.json` | Verified game-context knowledge base: one entry per game event/mode/system, each with aliases for matching against video text and a publisher-controlled `source.url`. Watch pages surface an entry only when its name actually appears in the video's title, description, or creator excerpt |
| `data/game-ratings.json` | Single source of truth for store ratings and quoted reviews: one entry per store (App Store, Google Play) with `ratingValue`/`ratingCount`/`source`/`retrieved`, plus verbatim reviews with author, rating and offset-qualified date. Hand-edited only via `npm run pull-game-ratings` |
| `scripts/pull-game-ratings.js` | Refreshes `data/game-ratings.json` from the two authorised sources (`npm run pull-game-ratings`). Apple via its public lookup API; Play via the page payload. Fails rather than writing a guessed value; leaves reviews alone |
| `scripts/generate-game-ratings.js` | Renders the homepage "Player ratings" block between `<!--GAME_RATINGS_START-->` / `_END` from `data/game-ratings.json` (`npm run update-ratings`). Exists so the marked-up values are visible on the page |
| `scripts/generate-music.js` | Rewrites the `/music/` card grid and ItemList schema and regenerates the static music banner on every page listed in `data/playlists.json`, between `<!--MUSIC_BANNER_START-->` / `_END` markers. Fails the build on a duplicate playlist, an unknown colour, or a page/creator without a playlist |
| `scripts/generate-skarn-index.js` | Regenerates the docs index inside `skarn-bot/index.html` via markers (`npm run skarn-index`) |
| `scripts/pull-gsc.js` | Pulls Search Analytics API data into `data/gsc-api/<date>/` (`npm run pull-gsc`; service-account auth, `--key <path>` overrides the key) |
| `scripts/pull-ga4.js` | Pulls GA4 Data API data into `data/ga4-api/<date>/` (`npm run pull-ga4`); requires Viewer access for the service account on the property |
| `scripts/lib/google-auth.js` | Shared credential discovery and service-account JWT minting for the two pullers; service-account key only (no user ADC), keys live outside the repo |
| `scripts/check-code-sources.js` | Diffs the publisher's patch-note reward codes and dates against `data/codes.json` (`npm run check-codes`); exits 1 on drift |
| `scripts/lib/patch-notes.js` | Shared patch-note harvest + slug/date parsing used by both code scripts |
| `scripts/harvest-codes.js` | Daily sync: publisher harvest + Gemini web search, verifies every candidate, auto-publishes only publisher-dated codes with a verified gem/ticket reward (`npm run harvest-codes`) |
| `scripts/lib/gemini.js` | Gemini Interactions API client (Google Search grounding, JSON-schema output) for code discovery |
| `data/code-candidates.json` | Review queue: codes found on the web but not auto-publishable, with evidence and status |
| `.github/workflows/update-codes.yml` | Daily cron that runs the sync, regenerates code pages, commits, pushes, and maintains the review issue |
| `.github/workflows/tests.yml` | CI on push to `main`, PR and manual dispatch: `npm test`, then runs the static generators and fails on any diff (skips `update-codes`, whose badges depend on the current date) |
| `tests/harvest-codes.test.js` | Offline tests for reward parsing, publication rules, URL safety, and model output |
| `scripts/analyze-gsc.js` | Analyzes GSC exports and rewrites `docs/reports/2026-08-20/unknown/SEO_PERFORMANCE.md` (`npm run analyze-gsc`) |
| `scripts/add-meta.js` / `add-more.js` / `add-schema.js` | Legacy guide-page meta/tag/schema helpers |
| `scripts/run-psi-audit.js` | PageSpeed Insights audit across the 8 audited pages |
| `scripts/serve.js` | Local development server (`npm start`) |
| `music/index.html` | Generated music page (hand-maintained shell; card grid, ItemList schema, dates and banner are rewritten from `data/playlists.json`) |
| `vendor/chart.umd.js` | Self-hosted Chart.js (downloaded via `npm run update-assets`) |
| `lighthouse-config.js` | Shared Lighthouse audit config (mobile, 3G, 4× CPU) |
| `lighthouserc.js` | CI assertion budget for Lighthouse performance checks |
| `scripts/run-lighthouse.ps1` | Batch PowerShell script auditing all 8 pages |
| `fonts/` | Self-hosted Rajdhani + Orbitron woff2 files |
| `tests/ads-fallback.test.js` | Validates ads-config and site-message fallback |
| `tests/ads-txt.test.js` | Validates ads.txt content |
| `tests/promo-codes-generator.test.js` | Validates promo code generation from `data/codes.json` |
| `tests/youtube-creators-generator.test.js` | Validates creator data and generated output |
| `tests/youtube-watch-pages.test.js` | Validates watch page VideoObject shape, uploadDate format, SEO head, meta uniqueness, `noindex,follow` and sitemap exclusion, pruning |
| `tests/youtube-creators-audit.test.js` | Validates creator audit output |
| `tests/structured-data.test.js` | Validates JSON-LD structured data across pages |
| `tests/guide-nav.test.js` | Validates the generated guide nav on the 9 guide pages plus the homepage: identical link order, exactly one `aria-current` per page, current page rendered as text not a self-link, and the `#gem-calculator` anchor sitting on the top-level container |
| `tests/music-banners.test.js` | Validates the music banners: unique playlist per page and per creator, `Video Game Soundtracks` on the code guide (the most-visited page), static link markup on every page, one banner per page, watch pages inheriting their creator's playlist, and the `/music/` card grid matching `data/playlists.json` |
| `tests/back-to-top.test.js` | Tests back-to-top button behavior. **Browser-only** — it uses `document`/`window`/`getComputedStyle`, so `node tests/back-to-top.test.js` fails with `describe is not defined`. Open `tests/back-to-top.html` (which loads `test-harness.js` first) in a browser to run it |
| `tests/test-harness.js` | Shared test helpers |
| `serp-dumps/YYYY-MM-DD/` | Historical SERP snapshot directories (INDEX.md + 40 query files, regenerated periodically) |
| `serp-dumps/YYYY-MM-DD/INDEX.md` | Index of all 40 tracked queries with rank/impressions/clicks + instructions for new dumps |
| `serp-dumps/YYYY-MM-DD/queries/*.txt` | Per-query SERP competitor analysis files (generated via `scripts/gen-serp-dumps.js`) |
| `scripts/gen-serp-dumps.js` | Generator: reads GSC query data and writes the 40 per-query SERP dump files into `queries/`. Writes **only** the `.txt` dumps — `INDEX.md` is hand-maintained, and the target `serp-dumps/2026-07-05/queries` path plus the `Date:` header are hard-coded, so a new dump needs a new directory and a manual `INDEX.md` |
| `CONTEXT.md` | Domain model, architecture summary |

## Architecture rules

- **Never use `fetch()`** — all data from inline JSON configs loaded via `loadConfig(id)`
- **Colour mode is a class on `<html>`, set before first paint** — every light-mode rule is scoped `:root.light-mode`, so the theme must be applied to `documentElement`, never `body`. `theme.js` must stay the first element in `<head>` on every page (it is emitted by the watch generator too); moving it after the stylesheets reintroduces a dark→light flash. Dark is the default when nothing is stored: the site's identity is dark, so `prefers-color-scheme` is intentionally not consulted on first visit
- **Charts are re-coloured, never recreated, on theme change** — `theme.js` rewrites axis tick/grid colours on existing instances via `Chart.getChart(canvas)` and calls `chart.update('none')`, which keeps the "never recreate charts" rule intact
- **Ads disabled, site-message fallback** — Each eligible page has an `ads-config` inline JSON block with `"enabled": false` and a lower-content `gem-site-message` HTML fallback. GA4 analytics is active (`G-21RZK3GKKZ`) across all pages. `ads.txt` exists but no ad-serving runtime is loaded. The fallback is validated by `npm run test:ads-fallback` and `npm run test:ads-txt`.
- **No standard test framework** — custom Node test scripts in `tests/` (e.g. `npm run test:creators`, `npm run test:ads-fallback`, `npm run test:ads-txt`). `npm test` runs every non-browser Node suite plus `verify:schema`; `.github/workflows/tests.yml` runs it on push/PR together with a generated-output drift check (all static generators except `update-codes`, whose badges depend on the current date). Manual QA via browser open/reload for HTML/CSS/JS changes. Commits are pushed directly to GitHub Pages.
- **Daily code automation is publisher-gated** — `.github/workflows/update-codes.yml` runs `npm run harvest-codes` at 06:23 UTC. A code auto-publishes only when the publisher dated it (patch-note slug) and a fetched page shows a gem/ticket reward next to it. Web-only codes, item/hero or mixed rewards, and disagreeing sources go to `data/code-candidates.json` plus the rolling `Promo code review queue` issue. Nothing auto-expires. `GEMINI_API_KEY` is a repo secret; grounding also needs billing enabled on that project. Without the key or billing, the job runs official-only instead of failing.
- **Charts are lazy-loaded** — Chart.js loaded dynamically on first "Show Charts" click via `loadChartJs()` + `initCharts()`
- **Never recreate charts** — create once via `initCharts()`, update via `chart.update('none')`
- **Never use JSDoc** — minimal inline comments, section headers (`// ===== NAME =====`) only
- **Build tools (npm scripts) generate local Tailwind CSS** — output is committed, no runtime build needed
- **Prefer local assets over CDN dependencies** when practical for performance
- **One `VideoObject` per page, on watch pages only** — Google indexes videos only from *watch pages*: a page whose main purpose is a single video. `guide/creators/` is a category page, so it must declare a `CollectionPage` + `ItemList` of **links** to watch pages and must **never** emit `VideoObject` (doing so triggered "Video isn't on a watch page" for all 142 videos). Watch pages carry exactly one `VideoObject` whose `@id` is the target of `WebPage.mainEntity`. Since 2026-11-27 those pages are `noindex, follow`, so the `VideoObject` earns no Search result — it is kept because the markup is accurate and other consumers still read it. Do not "fix" rich results on watch pages; they cannot appear.
- **The watch cluster is deliberately out of the index** — all 225 `watch/` pages are one-video mirrors of creator uploads, so each carries `noindex, follow` and none is in `sitemap.xml`. This is a quality decision, not an oversight: before it, 0 of 225 watch pages were indexed (`URL is unknown to Google`) while the cluster was still the largest content block on the domain. Keep `follow` — the creators feed still links into these pages and should keep passing equity through. Only revisit if a watch page gains genuinely original editorial work that cannot live on `/guide/creators/`.
- **Audit rich results by attaching to the Chrome app, never a self-launched browser** — the Rich Results Test has no API and its submission RPC is reCAPTCHA-gated, so headless automation is refused after a handful of pages regardless of pacing. `scripts/audit-rich-results.js --cdp http://127.0.0.1:9222` drives a real Chrome window and passes with no sign-in. Nested `SoftwareApplication`-typed objects count as their own Software App items: the homepage's `VideoGame.associatedTool` was a bare three-property `WebApplication` and invalidated the whole page until it carried two of `offers`/`aggregateRating`/`applicationCategory`/`operatingSystem`. Never invent an `aggregateRating` to satisfy that rule — the sourced route is documented in the ratings rule below.
- **Google's supported gallery is the ceiling — "more schema types" is not a lever** — checked 2026-11-22 against the live gallery (last updated 2026-06-15). `FAQPage` and `HowTo` are **absent**: FAQ rich results stopped appearing 2026-05-07 and RRT support was removed in June 2026, so the eight `FAQPage` blocks now earn nothing in Search (they are kept because the Q&A is real, still parses for AI, and `tests/structured-data.test.js` asserts them). `Speakable` is **news-only** — its doc says "for your news content to be eligible as answers to topical news queries", US/English Google Assistant — so it must not be propagated across the guide cluster even though SEO blogs recommend it; the homepage's pre-existing `speakable` stays as-is. `Organization` belongs on the homepage **or** a single describing page: Google says "You don't need to include it on every page of your site", which is why `/about/` carries it as a top-level node and the other pages reference `#organization` by `@id`. Every other type this site legitimately needs (Article, Breadcrumb, Image metadata, Software app, Video, Profile page, ItemList/Carousel) is already present and valid.
- **Every `author` entry must be visible on the page and carry a `url` or `sameAs`** — the last `Articles` non-critical issue was `author → Missing field "url" (optional)` on `{ "@type": "Person", "name": "TheOneTruePanda" }`, a community contributor with no public profile, listed as an author on 8 guide pages that never credit them. Two rules follow. (1) Never invent a `url` to silence it — that is the same class of fabrication as an invented `aggregateRating`. (2) If the page does not present someone as an author, they must not be in `author`; if the page credits people under a "Contributors" heading (the homepage footer does), the accurate property is `contributor`, not `author`. To read the actual issue text you must drill the RRT twice — click `Non-critical issues detected`, then the item row — because `audit-rich-results.js` records only the phrase `Non-critical issues detected` in its `detail` field; the per-issue strings (`Missing field "url" (optional)`) are two clicks deeper and the script's parser drops them.
- **Ratings and reviews may only come from the two stores** — `aggregateRating` is no longer simply forbidden. It is allowed when, and only when, the exact values appear in `data/game-ratings.json`, which `npm run pull-game-ratings` fills from Apple's public lookup API (`averageUserRating`/`userRatingCount`) and the Play Store page payload. Both guards cross-reference that file — `tests/structured-data.test.js` I6 and `scripts/verify-structured-data.js` — so a hand-typed rating fails the suite rather than shipping. Three consequences: the homepage's generated "Player ratings" block exists because marked-up values must be visible; each store keeps its own `AggregateRating` on its own `MobileApplication` node, because Apple's 4.8/63,051 and Play's 4.4/87,749 are different populations that must not be blended into one figure no source publishes; and reviews are quoted verbatim from Apple's public `customerreviews` feed with the author's own spelling, with `reviewBody` visibility asserted. `ratingCount` moves daily — it changed mid-edit from 87,748 to 87,749 — so re-pull before quoting a number rather than trusting the file.
- **Watch pages need no JavaScript** — the player is a plain `<iframe>` with `loading="eager"` placed directly after the `<h1>`, so it exists at load without user interaction. A click-to-load facade would re-trigger "Cannot determine video position and size". The music banner is the one script they carry (`music-banner.js`, deferred, collapse state only); its link is static markup, so playback still needs no JS.
- **The music banner is static markup with one playlist per page** — every page's bar is written at build time between `<!--MUSIC_BANNER_START-->` / `_END` (editorial pages via `scripts/generate-music.js`, watch pages via `scripts/generate-watch-pages.js`) with the page's own Spotify playlist from `data/playlists.json`. Never reintroduce a `music-config` inline block or a JS-injected label: the old `initMusicBanner()` rendered `Listen: undefined` once the config was absent, left `/music/` stuck on "Loading..." because that page loads no `script.js`, and hid the link from crawlers and no-JS visitors. One playlist per page is enforced — two pages sharing an ID fails `npm run test:music`. Watch pages inherit their creator's playlist, since a channel is the only meaningful axis across 212 pages.
- **Banner link colours must clear 4.5:1 in both colour modes** — the label is 13px at normal weight, so the neon category tokens are only usable because `--gem-*` is darkened for light mode. Measured on the bar (`--gem-bg-dark`): dark mode gives event 6.99, pvp 4.73, login 9.03, code 9.43, cyan 12.88; light mode gives event 4.96, pvp 6.55, login 5.67, code 4.54, cyan 5.5. `purple` is excluded from `COLORS` in `scripts/generate-music.js` — #9b59b6 scores 4.24 on the dark bar, which is what caught it in Lighthouse.
- **The editorial video rail is gone on purpose — do not reintroduce it** — `scripts/generate-video-rail.js` injected an auto-scrolling YouTube rail into 14 editorial pages (home, about, music, privacy, terms and 9 guides). It was removed on 2026-11-27 for three measured reasons: it consumed 17% of `/guide/code/`'s HTML and 31% of `/guide/xp/`'s (16.3 KB per page), it made 16 third-party requests to `i.ytimg.com` on every one of those pages, and its documented purpose — internal links to `/watch/` pages — became worth nothing once those pages went `noindex`. It also injected a creator's "Grand Theft Auto 5" stream title into a page about Invincible codes. The `.gem-video-rail*` rules were deleted from `styles.css` on 2026-12-25. `/guide/creators/` is the single video surface.
- **The creators feed is complete, static, and browsable without JS** — `/guide/creators/` renders every playable video from every visible creator (390 today) into one `<ol id="creatorFeedList">`. Nothing is fetched and nothing is written by script: `creators-feed.js` only toggles classes, so with JS disabled the `<noscript>` rule `.gem-creators__feed .gem-creators__item--deferred{display:block}` (specificity 0,2,0, deliberately above the `display:none` hide rule which is 0,1,0, because an inline `<style>` sits after the head `<noscript>`) reveals all of them and the toolbar hides itself rather than offering dead controls. Each publication date is a `<li class="gem-creators__day">` owning one date marker and an `<ol class="gem-creators__day-list">` of that day's cards, so a marker structurally precedes every card. A flat list put the marker inside the day's first card, and hiding that card — which is exactly what a category filter does — orphaned its siblings under no heading; 43 of 127 Events cards rendered headerless before the fix, because 74 of 196 dates carry more than one category. A day hides as a unit and its marker counts the cards currently under it. Batches are 50 cards and **never split a `published` date**. Category filtering narrows the set and re-batches from the first 50; the month `<select>` reveals through the chosen month and scrolls to it, using `scroll-margin-top` to clear the fixed 44px music banner. The summary stats describe the feed while the roster above them stays `getActiveCreators()`-gated and is labelled "Active channels" for that reason — two different, both-true numbers.
- **`authors/anomaly/` uses the shared chrome** — it links `tailwind.css` + `styles.css`, wraps its content in `.gem-container`, and inherits Barlow/Rajdhani/Orbitron like every other page.
- **The guide nav order lives in one place, and the current page is rendered as text** — `scripts/generate-guide-nav.js` writes the nav between markers on the 9 guide pages (and on `/guide/creators/`, without a current-page marker), in the order `Codes · Redeem · Events · Wish Event · PvP · Login · FAQ · XP · Beginner Guide`, behind the pinned "← Gem calculator" backlink. The page's own entry is a `<span aria-current="page">` in its normal slot, not a link and not moved to the end. Hand-copying this nav is what produced six variants with different orders, three labels for the codes page, and a redeem page whose `aria-current` no stylesheet rendered — so never fix one page's links by hand; edit `ITEMS` and run `npm run generate-nav`. The homepage nav in `index.html` is hand-written but must keep the same destinations in the same order (asserted by `npm run test:nav`). Creators was dropped from `ITEMS` on 2026-11-27 when the directory went `noindex`.
- **The `#gem-calculator` anchor belongs at the top of `index.html`** — it sits on the `.gem-container` element with `scroll-mt-11` (44px, the fixed music banner's height) so the guide pages' "← Gem calculator" links land on the page top with the hero clear of the banner. It used to be on the "Your Weekly Gem Summary" card near the bottom, so every backlink dumped the visitor at the end of a long page.
- **`uploadDate` must carry a timezone** — prefer the harvested `youtube.publishedAt`, which already carries the creator's real UTC offset. Fall back to `toIsoDateTime(published)` (`YYYY-MM-DDT00:00:00+00:00`) only when metadata is missing. Bare dates fail Google's datetime validation.
- **Never publish a watch page for an unplayable video** — `npm run enrich-creators` flags active videos that are removed, embedding-disabled, or zero-duration (streams that never went live). Mark those `status: "unavailable"` with a `statusReason`; the generators then skip their watch page, card, and sitemap entry automatically. A watch page with a dead player cannot be indexed.
- **Discovery surfaces are gated to active creators** — the creators-page ticker and the "Active channels" roster (both via `getActiveCreators()` in `scripts/generate-youtube-creators.js`). The roster is renamed from "Channels in this feed" precisely because the feed below it carries pending creators too, so the two must not be read as one set advertise active creators only. Pending creators keep their videos in the timeline, their watch pages, and their own directory section; they are simply never promoted to a surface a visitor treats as "what's happening now". Active status is derived rather than editorial: at least six eligible videos and a newest eligible video inside `ACTIVE_RECENCY_DAYS` (60) — a cadence-of-one-a-quarter window that keeps a channel that stopped months ago out of the ticker while leaving its archive browsable.
- **Burst detection names an event only when a source supports the name** — `scripts/generate-event-timeline.js` sweeps publication dates for 7-day windows holding ≥5 videos from ≥3 creators. Detection runs over **all** visible creators, not the active-gated set: the active gate protects surfaces read as "what is happening now", while a dated history is the opposite, and active-only detection silently drops 7 of 26 bursts including the July 2026 Wish Event. Labelling has two attempts and then gives up: a **verbatim version** quoted by ≥2 creators (`Update 3.8`) outranks a curated entity match, because the version is the most specific verifiable string and the only measured conflict was with `Patch notes`, which is documentation of an update rather than an event; otherwise a curated `data/game-context.json` entity of type `event`/`mode`/`update` (never `system`, which is always-on) whose **multi-word** alias appears in ≥2 creators' videos — bare aliases like `summon` or `recruit` match half the corpus. Free n-gram naming was measured and rejected: it produced "criminal recruitment" for the Kradd burst. Unnamed bursts render beneath the named ones rather than being suppressed. The block carries **no structured data** — an inferred event name must not be marked up as a fact. A labelled row links videos that actually mention its label first, since a burst is a time window and can contain videos about something else.
- **Both data pullers use a service-account key, never user ADC** — `scripts/lib/google-auth.js` resolves `%APPDATA%\gcloud\service-account.json` (then `GOOGLE_APPLICATION_CREDENTIALS`, then `--key`) and refuses any other credential type. ADC is unsupported by design: the OAuth client is unverified/Testing, so its refresh token expires every ~7 days and Google blocks `analytics.readonly` outright. The service account needs **Full** on the Search Console property and **Viewer** on GA4 property `541253821`. Keys stay outside the repo; never write a credential path into `data/`.

## Commands

- `npm install` — Install dev dependencies (tailwindcss, csso, terser)
- `npm start` — Serve the site locally via `scripts/serve.js`
- `npm test` — Run every non-browser Node test suite plus `verify:schema` (chain of the `test:*` scripts and `test:codes`). Browser-only `tests/back-to-top.test.js` is excluded
- `npm run build` — Full build: generate codes + generate music + generate creators + generate watch pages + guide nav + Tailwind + CSS minification + JS minification
- `npm run build:css` — Tailwind + CSS minification only (skip code gen and JS minification)
- `npm run build:js` — JS minification only (via terser)
- `npm run build:tailwind` — Tailwind rebuild only (skip minification)
- `npm run update-codes` — Regenerate `data/generated/promo-codes.js` and update all code counts/descriptions/chips in `guide/code/index.html` from `data/codes.json`
- `npm run check-codes` — Diff the publisher's patch-note reward codes and release dates against `data/codes.json`; exits non-zero on drift. Run before shipping any code update
- `npm run harvest-codes` — Daily sync: harvest the publisher, search the web via Gemini, verify every candidate, and write `data/codes.json` / `data/code-candidates.json` (flags: `--dry-run`, `--no-llm`, `--report <path>`, `--summary <path>`, `--today <YYYY-MM-DD>`)
- `npm run test:harvest` — Offline tests for reward parsing, publication rules, URL safety, and model output
- `npm run generate-creators` — Validate creator source data and regenerate the creators directory page
- `npm run generate-watch` — Regenerate all `/watch/` pages, the hub, and the watch region of `sitemap.xml`
- `npm run generate-events` — Detect creator upload bursts, rewrite `data/event-signals.json` and the timeline region of `/guide/event/`, and sync that page's six freshness fields when the block changes
- `npm run generate-nav` — Regenerate the guide nav region on the 9 guide pages plus `/guide/creators/` from the canonical order in `scripts/generate-guide-nav.js`
- `npm run enrich-creators` — Refresh real YouTube metadata for creator videos (duration, views, upload timestamp, description, playability)
- `npm run audit-creators` — Audit creator video availability over HTTP
- `npm run audit-rich-results` — Run Google's live Rich Results Test over `sitemap.xml`. Launch the Chrome app first, then attach to it — a self-launched headless browser is reCAPTCHA-refused after a few pages:
  ```bash
  chrome --remote-debugging-port=9222 --user-data-dir=<repo>/.rrt-profile
  npm run audit-rich-results -- --cdp http://127.0.0.1:9222 --scope editorial --resume
  ```
  Writes `data/rrt/<date>/results.json`; `--sample N` spot-checks large sets instead of testing every page. Complements `npm run pull-gsc`, whose URL Inspection API under-reports: it does not surface `Organization` or `Software Apps` items, and it reported the homepage as PASS while the Rich Results Test found a critical issue in a nested `associatedTool`
- `npm run update-music` — Regenerate the `/music/` cards and every page's music banner from `data/playlists.json`
- `npm run update-ratings` — Regenerate the homepage "Player ratings" block from `data/game-ratings.json`
- `npm run pull-game-ratings` — Refresh the store ratings in `data/game-ratings.json` from the App Store and Google Play. Reviews are never auto-replaced; only ratings are refreshed
- `npm run skarn-index` — Regenerate the docs index inside `skarn-bot/index.html` via markers
- `npm run pull-gsc` — Pull Search Console API data into `data/gsc-api/<date>/` (service-account key only: `%APPDATA%\gcloud\service-account.json`, `GOOGLE_APPLICATION_CREDENTIALS`, or `--key <path>`)
- `npm run pull-ga4` — Pull Google Analytics 4 data into `data/ga4-api/<date>/` (same key; the service account needs Viewer on the GA4 property)
- `npm run analyze-gsc` — Analyze GSC exports and rewrite the SEO performance report
- `npm run test:creators` — Run the built-in creator generator and validation tests
- `npm run test:feed` — Unit-test the creators feed browsing rules (batching, category filtering, month jump)
- `npm run test:events` — Test burst detection, labelling, timeline rendering and the event page freshness wiring
- `npm run test:watch-pages` — Validate watch page output (schema, SEO head, sitemap, pruning)
- `npm run test:creator-audit` — Validate creator audit output
- `npm run test:ads-txt` — Validate ads.txt content
- `npm run test:ads-fallback` — Validate ads-config and site-message fallback across pages
- `npm run test:structured-data` — Validate JSON-LD structured data across pages
- `npm run test:music` — Validate music banners (unique playlists, static links, creator coverage) and the `/music/` card grid
- `npm run test:nav` — Validate the guide nav: identical link order on the 9 guide pages plus the homepage, one `aria-current` per page, no self-link
- `node tests/promo-codes-generator.test.js` — Validate promo code generation from `data/codes.json` (no npm alias)
- `npm run update-assets` — Download the pinned Chart.js build into `vendor/chart.umd.js` (fonts are committed by hand, not fetched by this script)
- `npm run lighthouse:home` — Run Lighthouse audit on homepage
- `npm run lighthouse:single` — Run Lighthouse against an arbitrary URL with the shared config
- `npm run lighthouse:all` — Batch audit all 8 pages via PowerShell script
- `npm run lighthouse:report` — Print score table from saved JSON reports
- `npm run lighthouse:budget` — Collect fresh runs of all 8 pages with `@lhci/cli` and assert them against the budgets in `lighthouserc.js` (results land in the gitignored `.lighthouseci/`)
- `node scripts/run-psi-audit.js` — Hosted PageSpeed Insights audit of the 8 audited pages (no npm alias). Requires a key: `PSI_API_KEY`, else `%APPDATA%\gcloud\psi-api-key.txt` or `~/.config/gcloud/psi-api-key.txt` — the key lives outside the repo and is never committed. The anonymous shared quota answers HTTP 429 most days, so a key is mandatory. PSI shares workers with every other caller, so a single low score is noise: re-run before acting on anything below ~90
- No runtime build — all generated files are committed

### Post-change verification

After any major HTML/CSS/JS changes, always:
1. Run `npm run build` to regenerate assets
2. Run `npm run lighthouse:all` to audit all 8 pages via Chrome headless
3. Check the score table with `npm run lighthouse:report`
4. Fix any regressions before committing

## Key conventions

- **JS**: `function` declarations, camelCase, UPPER_SNAKE_CASE for constants, `onclick` HTML attributes
- **CSS**: BEM (`.gem-block__element--modifier`), custom property tokens (`--gem-*`), category suffixes (`--event`, `--pvp`, `--login`, `--code`)
- **Config**: inline JSON in HTML, always use `loadConfig(id)` to parse
- **State**: `selectedModes` array (defaults: event, pvp, login — CODE inactive) + `currentChartFilter` string, persisted via `savePageState()`/`loadPageState()`
- **localStorage keys**: `gem_theme` (`light`/`dark`, written by the theme toggle), `gem_modes`, `gem_chartFilter`, `gem_chartsVisible`, `pvp{1,2,3}_league`, `pvp{1,2,3}_rank`, `gem_copiedCode`, `gem_music_banner`, `gem_visits`. `gem_beacon` (changelog freshness beacon) is a **sessionStorage** key, not localStorage
- **URL params**: `?theme=light|dark&mode=<name>&chart=<name>` restored on page load (`theme.js` reads the theme param, persists it, and wins over the stored value)
- **Code rewards**: defined in `REWARDS.promoCodes[]` with per-code gem/ticket values; `promo` card total animates via `animateValue()`
- **Single source of truth**: `data/codes.json` is the only hand-edited file for promo codes. Run `npm run update-codes` to regenerate `data/generated/promo-codes.js` (active codes) and update all dynamic content in `guide/code/index.html` via markers
- **`dateAdded` is the publisher's release date, never an aggregator's listing date**: patch-note codes take theirs from the help-centre article (the section index slug carries the date, each article ends with `Reward Code: XXX`), social codes from the dated official post on `x.com/InvincibleGtG`. Code-aggregator "added" columns lag by 3–10 days and caused the site to trail real drops by 3–4 days. `npm run check-codes` verifies every patch-note code against the source
- **`expiredDate` is an observation date, not a published one** — no source publishes expiry dates (no Ubisoft page, and every aggregator lists expired codes with `Rewards not listed`). It means "observed dead by", and its only effect is ordering the expired chip list, since `expiredChip()` renders the code name alone. Take it from git history: the first commit where the code carries `"expired": true` is a provable upper bound, and a value later than the last commit that still listed the code as active is impossible. Leave the field absent when neither bound is known rather than inventing one
- **Guide code page markers**: 11 injected regions in `guide/code/index.html` (`GUIDE_DESC`, `GUIDE_OG_DESC`, `GUIDE_OG_IMAGE_ALT`, `GUIDE_TWITTER_DESC`, `GUIDE_TAB`, `GUIDE_UPDATED`, `GUIDE_DATE_META`, `GUIDE_ARTICLE_MODIFIED`, `GUIDE_CODES_TABLE`, `GUIDE_CODES_ACTIVE`, `GUIDE_CODES_EXPIRED`), written by `scripts/generate-codes.js` from `data/codes.json`. The generator also writes `"dateModified"` in the JSON-LD block via `GUIDE_LD_DATEMODIFIED` or a bare-field fallback. Required markers are asserted at generation time.
- **Guide code page must include `script.js`** — `guide/code/index.html` needs `<script src="../../script.js">` before `</body>` for `copyCode()` to work on code chips
- **OG images**: 9 per-page PNG files in `og-images/` (`home.png`, `code.png`, `event.png`, `pvp.png`, `login.png`, `faq.png`, `beginners.png`, `xp.png`, `creators.png`); SVGs previously served as editable sources

## PvP system

- `getPvpPayout(arena, leagueId, rank)` — core function, reads per-league payout tables from `GAME.pvp.arenas` (restricted/open) and `GAME.pvp.multiverse` (6 grouped leagues)
- 3 PvP cards with league/rank `<select>` elements, initialized via `initializePvPCards()`
- Restricted + Open Arena: 14 leagues with gems, PvP Currency, Hero Shop Tickets
- Alliance War: 6 league groups (intern/junior/intermediate/senior/elite/invincible) with gems, Totem Fragments, Modules
- Demotion threshold: rank 86 (`GAME.pvp.demotionThreshold`)
- On any PvP change: call `updatePvpCard(id)` → `updateAllPageTotals()` → `updateChartsByModes(selectedModes)`

## Animation rules

- Prefer CSS `@keyframes` over JS-driven animation
- `requestAnimationFrame` only for `animateValue()` (counter)
- Chart animations disabled (`duration: 0`, update with `'none'`)
- Countdown refreshes every 5s (`setInterval`)

## Ticker ("Why Use This")

- **HTML**: scrolling `<section class="gem-ticker">` in `index.html` with duplicated content for seamless loop
- **CSS**: BEM classes `.gem-ticker`, `__track`, `__content`, `__item`, `__label`, `__sep` + `@keyframes gem-ticker` (0%→-50% X translation)
- **Height**: 44px, monochrome (no category colors), old-school newspaper scroll
- **Content**: "PvP 1,850+/wk • Codes 36 active • Login 1,393/wk • Events 500/wk • Total ~4,043/wk" repeated twice; the code count is rewritten by `npm run update-codes` (`scripts/generate-codes.js` patches the `gem-ticker__label">Codes</span> N active` pattern)
- **Duration**: 40s linear infinite, will-change:transform

## Category colors

| Category | Hex |
|----------|-----|
| event | `#ff6b35` |
| pvp | `#e91e8a` |
| login | `#f39c12` |
| code | `#2ecc71` |
| cyan (accent) | `#00e5ff` |

These fills are neon and fail AA against white text — white on `#2ecc71` is 2.1:1 and on `#e91e8a` 4.2:1, both under the 4.5:1 needed at the tab's 11.2px bold size. `.gem-card__tab` therefore uses dark ink (`#050a14`) in both colour modes, which clears 4.5:1 on all five variants (`--pvp` is the tightest at 4.73:1). The same rule is duplicated in the inline critical CSS of the six guide pages — change both together. Never put white text on these fills.

## Asset sources (zero CDN dependencies)

- **Chart.js** — self-hosted `vendor/chart.umd.js` (downloaded via `npm run update-assets`)
- **Tailwind CSS** — local build via `npm run build`, committed as `tailwind.css`
- **Icons** — inline SVGs (replaced Font Awesome, ~300 KB saved)
- **Fonts** — self-hosted woff2 files in `fonts/` (Barlow 400/500/600 for body copy, Rajdhani 400/600/700 for labels and UI, Orbitron 500-900 for display headings). Preloaded: Barlow-Regular, Barlow-Medium, Barlow-SemiBold, Orbitron-Variable, Rajdhani-SemiBold; keep that preload set in sync with `scripts/generate-watch-pages.js` when changing it. Every face is `font-display: swap`, so `styles.css` also declares metric-matched `"Barlow Fallback"` / `"Rajdhani Fallback"` faces whose `size-adjust` is the real face's advance width over Arial at 100px (Barlow ≈ 93%, Rajdhani ≈ 88%). Without those, a late swap re-wraps body text and moves `<main>` by ~280px on a long article — the 0.188 CLS that appeared when the Rajdhani preloads were dropped

## SEO conventions

- **OG/Twitter tags** — every page needs `og:title`, `og:description`, `og:url`, `og:type`, `og:image`, `twitter:card`
- **Canonical** — self-referencing canonical on every page
- **Structured data** — WebPage + FAQPage schema on main page; Guide schema on detail pages; CollectionPage, ItemList, and VideoObject entries on the creators directory
- **Internal linking** — bidirectional nav between main page and all guide pages, guide pages link to each other
- **Guide page structure** — Each guide links to the maintained guide cluster + back to the main page
- **Creator directory** — `/guide/creators/` is a static, generated directory and is `noindex, follow` since 2026-11-27: it is 1.1 MB of HTML with 412 third-party thumbnails whose content is other people's video metadata, and it earns ~11 clicks per 28 days. It stays live and linked for visitors but out of `sitemap.xml` and out of the guide nav. Active creators require six eligible videos and a newest eligible video no more than 60 days old (`ACTIVE_RECENCY_DAYS`); pending creators render verified available items at the bottom and keep their videos in the timeline but never reach the discovery surfaces; hidden candidates remain source-only.

## Docs structure

Always save every new or updated spec, plan, report, handoff, and guide directly under `docs/{type}/YYYY-MM-DD/<model>/`:

```
docs/
├── adr/                        # Architecture Decision Records (sequential, undated)
├── specs/YYYY-MM-DD/<model>/   # Design specs
├── plans/YYYY-MM-DD/<model>/   # Implementation plans
├── reports/YYYY-MM-DD/<model>/ # Audit reports, findings
├── handoffs/YYYY-MM-DD/<model>/ # Agent handoffs and delivery context
├── guides/YYYY-MM-DD/<model>/  # Agent workflow guides
├── runbooks/YYYY-MM-DD/<model>/ # Operational runbooks
├── research/YYYY-MM-DD/<model>/ # Raw research data (e.g. TSV feeds)
├── prompt/                     # Reusable generation prompts
└── compose/                    # Legacy compose skill output (do not add new files)
```

- **Model name**: use the model ID from the system prompt (e.g. `opencode-go/deepseek-v4-flash`), dropping the org prefix (e.g. `deepseek-v4-flash`)
- **Handoffs**: save handoffs to `docs/handoffs/YYYY-MM-DD/<model>/`
- Type suffixes (`-plan`, `-spec`, `-design`) and model suffixes (`-sonnet-5-medium`) are stripped from filenames since both are encoded in the directory path
- **Unknown metadata**: use `unknown` for the date or model only when the source document does not record it
- **Never save to `docs/compose/` or singular `docs/plan/`** — always use the `docs/{type}/YYYY-MM-DD/<model>/` structure above
- **Go-build workflow**: first plan, then build — never skip the plan step

### Existing plans

A comprehensive set of 161 executable improvement plans exists at:
**`docs/plans/2026-05-20/deepseek-v4-flash/`**

| File | Focus |
|------|-------|
| `01-10` | Architecture, Foundation, Testing |
| `11-30` | Content, SEO, UX, DevOps |
| `31-50` | Features, Performance, CI, Code Quality |
| `51-70` | Features, Performance, Security |
| `71-80` | SEO, Structured Data |
| `81-90` | Accessibility, Inclusive Design |
| `91-100` | Process, DX, Documentation |
| `101-108` | bfcache, IndexedDB, CSS Nesting, View Transitions, Prerendering |
| `109-135` | Security headers, Modern CSS, JS APIs, Build tooling, PWA depth |
| `136-160` | CSS functions, Encapsulation, Storage, Campaign, Search, RUM |

Each plan is self-contained with file paths, code snippets, and verification steps.

### Post-160 plans

Plans 161–162 for the 2026-05-28 batch. Note the 2026-05-20 folder also contains a `161-add-codes-update-rewards.md`; plan numbers are per-batch, not global.

| Plan | Date | Focus |
|------|------|-------|
| `161` | 2026-05-28 | Gems/Codes SEO, Breadcrumbs, Article Schema (copywriting overhaul + meta refresh + dynamic code count + breadcrumb nav + Article schema) |
| `162` | 2026-05-28 | GSC Export Analyzer (standalone plan for AI models to analyze Google Search Console exports and update SEO performance report) |
| `161` | 2026-05-20 | Add New Codes & Update Reward System |

Located at `docs/plans/2026-05-28/deepseek-v4-flash-free/` with INDEX.md.

## Reference docs

> **Before changing MiMoCode global/project config or `.mimocode/agent/` definitions**, read [`docs/guides/2026-08-22/gpt-5.6-luna/subagent-strategy.md`](docs/guides/2026-08-22/gpt-5.6-luna/subagent-strategy.md).

- `CONTEXT.md` — domain model (categories, leagues, tiers, tokens)
- `docs/DESIGN_SYSTEM.md` — complete CSS token reference
- `docs/reports/2026-08-20/unknown/SEO_PERFORMANCE.md` — SEO performance report (updated from GSC exports)
- `docs/reports/2026-07-26/unknown/LIGHTHOUSE_AUDIT.md` — Lighthouse performance audit scores + fix plan
- `docs/plans/2026-05-20/deepseek-v4-flash/` — 161 improvement plans

---

## `skarn-bot/` sub-project

**`skarn-bot/` is an independent service package** — its own Discord bot, Node.js project (`package.json`), database schema, and lifecycle. It is deployed by Railway from the monorepo's `/skarn-bot` root directory.

### skarn-bot docs structure

Plans, specs, reports, ADRs, and prompts live under `skarn-bot/docs/` organized by type, then date, then model:

```
skarn-bot/docs/
├── adr/                           # Architecture Decision Records (sequential)
│   └── 0001-tiered-context-assembly.md
├── plans/
│   └── YYYY-MM-DD/
│       └── <model>/               # Implementation plans
├── specs/
│   └── YYYY-MM-DD/
│       └── <model>/               # Design specs
├── reports/
│   └── YYYY-MM-DD/
│       └── <model>/               # Audit reports, findings
└── prompts/
    └── <model>/                   # Model prompts (not date-dependent)
```

Type suffixes (`-plan`, `-spec`, `-design`) and model suffixes (`-sonnet-5-medium`) are stripped from filenames since both are encoded in the directory path.

### skarn-bot conventions

- **skarn-bot plans**: saved to `skarn-bot/docs/plans/YYYY-MM-DD/<model>/`
- **skarn-bot specs**: saved to `skarn-bot/docs/specs/YYYY-MM-DD/<model>/`
- **skarn-bot reports**: saved to `skarn-bot/docs/reports/YYYY-MM-DD/<model>/`
- **skarn-bot prompts**: saved to `skarn-bot/docs/prompts/<model>/`
- ADRs go to `skarn-bot/docs/adr/` as `NNNN-title.md`
- All service work is committed to this repo's main branch. The root website is published by GitHub Pages; skarn-bot is deployed by Railway; skarn-rpc is checked out and supervised by Ubuntu systemd.

## Monorepo service layout

This repository is one monorepo with three separately deployed surfaces:

- Root files and directories: the public anomaly-alpha.github.io website published by GitHub Pages.
- skarn-bot/: the Railway Discord bot package, including its SQLite/runtime data and Railway-specific lifecycle.
- skarn-rpc/: the Ubuntu desktop Rich Presence package, including its own package.json, runtime data directory, and systemd lifecycle.
- skarn-bot/presence-assets/: tracked shared presence assets read by both service packages — `presence-mood-contract.json` (mood policy, sleep window, dwell, weights), `presence-phrases.json` (5,000 mood-tagged phrases, ≥500 per mood), and `railway-symbol-palette.json`. Each process owns only its current mood state; the datasets themselves are Git-tracked and shared, not process-local.

Deployments must keep the service boundaries intact. Railway uses skarn-bot/ as its service root. Ubuntu checks out the full repository into the user's home directory and runs skarn-rpc/rich-presence.js from that checkout. Do not treat the Ubuntu runtime as a second copy of the repository or place its source outside the checkout.
