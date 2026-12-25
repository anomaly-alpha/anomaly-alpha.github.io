# Baseline sweep — website cleanup, tests/CI, content audits, service checks (2026-12-25)

Environment: WSL on Windows, repo on `/mnt/c`. Root tests and generators ran under Node
v26.13.1 (Windows); `skarn-bot` smokes ran under a portable Node v24.24.0 because the
installed `better-sqlite3` binary was compiled for Node 24 (NODE_MODULE_VERSION 137).
Lighthouse ran from PowerShell 7.6.11 against a local `scripts/serve.js` on port 8080.

## Changes made

| Area | Change |
|---|---|
| `styles.css` | Removed the unreferenced `.gem-video-rail*` block, `@keyframes gem-video-rail-scroll`, the `prefers-reduced-motion` rail rules, and the two leftover selector references. 63,365 → 60,284 bytes after csso. |
| `script.js` | Removed the unreachable Forecaster code (`initForecaster`, `renderForecast`, `initForecastChart`, `getMilestones`, `shareForecast`) and its `DOMContentLoaded` call. 45,809 → 41,844 bytes before final minification. No `forecast` identifiers remain. |
| `package.json` | Added `npm test` (all non-browser Node suites + `verify:schema`) and `test:codes` alias. |
| `.github/workflows/tests.yml` | New CI: `npm test` on push to `main`, PR and manual dispatch, then runs the static generators and fails on a diff. `update-codes` is excluded because its NEW/Recent badges depend on the current date. |
| `AGENTS.md`, `CONTEXT.md` | Updated stale references: removed the Forecaster bullet, recorded the video-rail CSS deletion, documented `npm test` / CI, fixed the promo-code counts (32 active + 36 expired as of 2026-12-25). |
| `docs/runbooks/…/rich-results-test-via-chrome-cdp.md` | Committed the previously untracked runbook (`412f754`). |

Internal-link audit confirmed `/watch/` is linked from outside the watch tree only by
`guide/creators/index.html` and `guide/event/index.html` — the two intentional `follow`
surfaces. No changes needed.

## Verification

- `npm run build`: exit 0. Only `script.js` and `styles.css` changed; every generator
  (codes, music, ratings, creators, watch pages, event timeline, guide nav) was idempotent.
- `npm test`: all 13 steps pass (12 suites + `verify:schema`, 20/20 pages).

### Lighthouse — working tree via local server

`pwsh -NoProfile -File scripts/run-lighthouse.ps1 -BaseUrl http://127.0.0.1:8080`

| Page | Perf | A11y | BP | SEO | LCP | TBT | CLS |
|---|---|---|---|---|---|---|---|
| home | 80 (rerun 86) | 100 | 100 | 100 | 2.5 s | 550 ms (rerun 320 ms) | 0 |
| code | 86 | 100 | 100 | 100 | 2.2 s | 440 ms | 0 |
| event | 89 | 100 | 100 | 100 | 2.1 s | 360 ms | 0 |
| pvp | 89 | 100 | 100 | 100 | 2.1 s | 350 ms | 0 |
| login | 90 | 100 | 100 | 100 | 1.9 s | 340 ms | 0 |
| faq | 93 | 100 | 100 | 100 | 2.0 s | 250 ms | 0 |
| beginners | 93 | 100 | 100 | 100 | 2.0 s | 250 ms | 0 |
| xp | 91 | 100 | 100 | 100 | 1.9 s | 340 ms | 0 |

Budget status from `lighthouserc.js`: all pass except a first-run home TBT warning
(550 ms vs 500 ms warn). A rerun on unchanged bytes gave 320 ms, matching the documented
run-to-run variance.

## Content and code audits

- **`npm run check-codes`**: exit 0 — 31 patch notes scanned, 21 carry a reward code, 21
  dates match `data/codes.json`, 0 fetch failures. Review-only notice: `UPDAT3` is marked
  expired but the publisher published it 2026-09-15 (update 3.6).
- **Code candidates** (`data/code-candidates.json`): 4 pending, all first seen 2026-12-25
  and none in `codes.json` — `XMAS26`, `H3R001`, `BRG3R0`, `AR3N45` (the last is
  community-reported, 500 multiverse chips). Reasons: no publisher date or verified
  reward. Left for human/editorial verification.
- **Event timeline** (`data/event-signals.json`): 27 bursts — 10 confirmed, 4 derived, 13
  unlabelled. Titles in the unlabelled windows include events that look nameable (Black
  Friday, Art's Outlet, Hero Bootcamp, The Ones in Charge, 4th of July, Wish Event,
  Tech Jacket, Thragg, Volcanikka, Thaedus), but none currently satisfies the labelling
  rule (≥2 creators quoting a curated multi-word alias in the same window, backed by a
  publisher-controlled source). No `game-context.json` entries were added without a
  verified source.
- **Music**: `npm run update-music` produced no diff; `test:music` passes (19 pages,
  27 creators, 11 cards).

## `skarn-rpc` baseline

- `npm install` ran; `npm run check` passes; `npm run news:report` passes (read-only, 0
  cached items in this checkout).
- `data/news-sources.json` matches the README: 167 sources, 156 enabled, 129 official /
  38 publisher.
- `verify:shared-catalog`, `test:contract`, `test:content`, `test:preview`, `test:selector`
  fail because the gitignored, RPC-owned `skarn-rpc/data/icon-registry.json` is absent
  from this checkout (it is created at runtime on the Ubuntu host).
- `test:activity`, `test:news`, `test:quality`, `test:security` fail on POSIX mode
  assertions (`0o600`/`0o700`) because the repo and `os.tmpdir()` live on NTFS under
  Windows; a Linux checkout with the icon registry should pass those.
- No skarn-rpc source changes.

## `skarn-bot` baseline

- `npm run audit:docs`: pass (4/4 checks).
- `npm audit --omit=dev`: 2 vulnerabilities — `semver` (moderate, ReDoS) and `ws` (high,
  unbounded pong DoS; top-level and under `discord-rpc`). `npm audit fix` is available;
  not applied here because it changes the lockfile.
- `npm run check:presence`: fails on the same missing `skarn-rpc/data/icon-registry.json`.
- Smoke suites (Node 24, 35 suites): 31 pass, 4 fail.
  - `08-persona-invariants.js`: `primary path prompt wraps memory in untrusted_data` is
    `false`. `buildContext` now gates `allowPersonalContext` on `canInteract()`, which
    requires `user_preferences.proactive_opt_in = 1`; the smoke test seeds a memory entry
    but no preference, so `memoryLine` is empty.
  - `11-rag-scoping.js`: `uA cache read is user-scoped` is `false` for the same reason —
    `buildContext` skips the RAG block without the opt-in preference.
  - `16-presence-catalog.js`: ENOENT on `skarn-rpc/data/icon-registry.json` (environment).
  - `17-friend-confidant.js`: `appendExchange()` returns `false` because
    `confidantStore.js` selects `status, started_at, origin_guild_id` (no `thread_id`) and
    then compares `current.thread_id !== expectedThread.thread_id`. The same omission is in
    `updateSummary()`. This is a real code bug: any call passing `expectedThread`
    (including the production Confidant flow) is rejected.

## Resolution — fixes applied after the baseline pass

- **`confidantStore.js` bug fixed**: `appendExchange()` and `updateSummary()` now select
  `thread_id` alongside the other columns. Smoke `17-friend-confidant.js` passes.
- **Smoke 08/11 fixed**: both now seed `setUserPreference(..., 'proactive_opt_in', 1)` for
  the test users so `canInteract()` allows personal context (the tests previously relied on
  the pre-gate behaviour).
- **All skarn-bot smokes pass**: 35/35 with Node 24, including `16-presence-catalog.js`.
- **skarn-bot `npm audit fix` applied**: `ws` and `semver` bumped in `package-lock.json`
  only; `npm audit --omit=dev` now reports 0 vulnerabilities.
- **skarn-rpc**: copied the local, gitignored `icon-registry.json` from
  `skarn-bot/data/` into `skarn-rpc/data/` on this machine. `verify:shared-catalog`,
  `check:presence`, `test:presence` and `test:all` now pass. Added a `win32` guard to the
  POSIX mode check in `clean-news-cache.js` and to the mode assertions in
  `test-activity-publisher.js` / `test-news-pipeline.js`; Linux still enforces 0700/0600.
- **Event timeline**: added the `black-friday` entity to `data/game-context.json` backed
  by the official post at `https://x.com/InvincibleGtG/status/2126300014209110281`
  (verified 2026-12-25). `npm run generate-events` now reports 27 bursts: 11 confirmed,
  4 derived, 12 unlabelled; four watch pages gained the Black Friday context block.
- **Promo codes reviewed, no data change**: `UPDAT3` was observed dead on 2026-12-25
  across multiple lists, so the review-only notice is expected. The four pending candidates
  (`XMAS26`, `H3R001`, `BRG3R0`, `AR3N45`) are Advent Calendar codes announced via the
  official X post (Dec 1–25, codes distributed in Discord); there is no publisher-dated
  reward page for them yet, and `AR3N45`'s 500-multiverse-chips reward is community-only.
  They stay in `data/code-candidates.json`.

## Follow-ups

1. `icon-registry.json` is still a machine-local, gitignored runtime file; fresh checkouts
   will need it (or a copy from `skarn-bot/data/`) before the shared-catalog checks pass.
2. Keep watching the four pending Advent Calendar candidates for a publisher-dated reward
   source; they auto-drop from the queue once verified or expired.
3. If named event labels are wanted for the remaining 12 unlabelled bursts, add curated
   `data/game-context.json` entries only after finding publisher-controlled sources for
   them (e.g. "The Ones in Charge", "Art's Outlet" and "Hero Boot Camp" each have only one
   qualifying creator in their windows).
