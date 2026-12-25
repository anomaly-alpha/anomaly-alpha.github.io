# Runbook: produce a Rich Results Test report (Chrome app over CDP)

Self-contained. Assumes no prior knowledge of this repo, its tooling, or its schema work.

**Outcome:** a `data/rrt/<date>/results.json` file recording, per page, which rich result types
Google detects and whether each is clean.

**Shape of the whole job:** run one npm script, attached to a Chrome window you started.

**Do not self-launch a headless browser.** That route is refused by Google's gate; section 2
explains why, and it is the single most important fact in this document.

---

## 0. When to use this

Use it when you need Google's own verdict on a page's structured data — after deploying a schema
change, or to explain a rich-result warning that a local validator says is fine.

Do not use it for:

| You actually want | Use instead |
|---|---|
| Indexation / crawl status | `npm run pull-gsc` (URL Inspection API) |
| Structural schema validity while editing | `node scripts/verify-structured-data.js` |
| Committed-output regression guards | `npm run test:structured-data` |
| Page speed | `npm run lighthouse:all` |

The Rich Results Test reads a **live public URL**. It cannot see your working tree, a `file://`
path, or localhost. Nothing you have not pushed can be validated.

---

## 1. Fresh-machine checklist

Work through this once. Every step has a check, so you never have to guess whether it worked.

### 1.1 Be in the repository root

All commands run from the repo root — the directory containing `sitemap.xml`, `package.json`,
and `scripts/audit-rich-results.js`.

```powershell
Test-Path sitemap.xml, package.json, scripts/audit-rich-results.js   # expect True True True
```

If any is `False`, you are in the wrong directory. `cd` to the repo root before continuing.

### 1.2 Node.js 18 or newer

18 is a hard floor, not a preference: the script calls the global `fetch()` in `cdpReady()`,
which does not exist before Node 18.

```powershell
node --version    # v18.x or higher, e.g. v26.13.1
```

Older or missing → install from <https://nodejs.org> and reopen the shell.

### 1.3 Install the dependencies

`puppeteer-core` and `chrome-launcher` are the two the audit needs; both come from
`package.json`, so one install covers it.

```powershell
npm install
Test-Path node_modules/puppeteer-core, node_modules/chrome-launcher   # expect True True
```

Re-run `npm install` if either is `False`. If `npm` itself is not found, see 1.2.

### 1.4 Chrome must be installed

```powershell
node -e "const {Launcher}=require('chrome-launcher'); console.log(Launcher.getInstallations())"
```

Expect a one-element array with a real path, e.g.
`[ 'C:\\Program Files\\Google\\Chrome\\Application\\chrome.exe' ]`.

- **Empty array** → Chrome is not installed. Install it, or start any Chromium-based browser
  yourself with `--remote-debugging-port=9222` and skip to step 2; the `--cdp` route only needs a
  debugging endpoint, not Chrome specifically.
- On Windows, `chrome` is usually **not on PATH** — `Get-Command chrome` returning nothing is
  normal and not a problem. The script resolves the install itself.

### 1.5 Know what will be tested

Targets come from `sitemap.xml`. Pages deliberately excluded from the sitemap (`/seo/`,
`/skarn-bot/`, `404.html`) can never be reached by a scoped sweep.

```powershell
node -e "const fs=require('fs');const u=[...fs.readFileSync('sitemap.xml','utf8').matchAll(/<loc>([^<]+)<\/loc>/g)].map(m=>m[1]);console.log('total',u.length,'editorial',u.filter(x=>!x.includes('/watch/')).length)"
```

The **16 editorial pages** are the stable set and are what you normally want:

```
/                                        /guide/login/
/guide/code/                             /guide/faq/
/guide/beginners/                        /guide/xp/
/guide/event/                            /guide/redeem/
/guide/wish-event/                       /guide/creators/
/guide/pvp/                              /authors/anomaly/
                                         /music/
                                         /about/
                                         /privacy/
                                         /terms/
```

The `/watch/` tree is generated from the creators dataset and its size changes over time (242
total URLs at the time of writing, 226 of them watch pages). Never hard-code that number — read
it from the sitemap, as above.

---

## 2. Why the Chrome app, and never a self-launched browser

Google publishes no API for the Rich Results Test. The tool submits through a single
`batchexecute` RPC (`rpcids=RVtklb`) guarded by reCAPTCHA.

A self-launched headless browser is scored as automated and refused after roughly 3–7 pages
**no matter how slowly you pace it** — multi-minute cooldowns do not help, because the refusal is
not a rate limit. The refusals arrive as **HTTP 200** carrying "Something went wrong / Log in and
try again", so there is no error status to check for; you only see it in the parsed page text.

Attaching to a real Chrome window passes with no sign-in, because it is exactly what the gate
expects. In that mode the script does not spoof a user agent — it drives the app's own identity
and profile.

Consequence for you: `--cdp` is the supported route. `--headed` and the default headless mode are
best-effort fallbacks that usually waste ten minutes.

---

## 3. The procedure

### Step 1 — cheap local checks first

The sweep is slow and rate-gated. Catch structural defects before spending it:

```powershell
node scripts/verify-structured-data.js    # CDP-based local structural checks
npm run test:structured-data              # committed-output guards
```

Neither is Google. `verify-structured-data.js` proves the JSON-LD graph is well-formed and that
`@id` references resolve. Only the RRT tells you how Google *classifies* the items.

### Step 2 — open the CDP port

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --remote-debugging-port=9222 `
  --user-data-dir="$PWD\.rrt-profile" `
  --no-first-run --no-default-browser-check
```

A Chrome window opens. Leave it open — you need it for Step 6.

- A **separate profile directory** (`.rrt-profile/`) keeps this instance out of the operator's
  normal browsing profile. It is gitignored (`.gitignore` line 24), so no cookie jar can be
  committed. Create it implicitly; Chrome does that.
- Substitute the path from checklist 1.4 if Chrome lives elsewhere.
- **Port already in use, or the window will not open:** something else holds 9222, or an earlier
  `.rrt-profile` instance is still running. Close stray Chrome windows, or use another port
  (e.g. `9223`) and pass that port to `--cdp` in Step 4.
- This step is technically optional: if nothing answers on the endpoint, `--cdp` launches a
  **detached** Chrome itself and waits 25 s. Detached matters — a Chrome spawned as a child of
  the run is killed when the run exits, which is what produced `Attempted to use detached Frame`
  errors mid-audit. Launching by hand is still preferable, because you can see what the run sees.

### Step 3 — confirm the endpoint answers

```powershell
Invoke-RestMethod http://127.0.0.1:9222/json/version
```

Expect JSON containing `Browser` and `webSocketDebuggerUrl`. This is the same check the script
performs against `<endpoint>/json/version`.

> This endpoint is unauthenticated and grants full control of that browser. Do not leave the port
> open on a shared machine. Close the window when finished (Step 8).

### Step 4 — run the sweep (start small)

```powershell
# recommended first run: the 16 editorial pages
npm run audit-rich-results -- --cdp http://127.0.0.1:9222 --scope editorial
```

Then scale to what you actually need:

```powershell
# spot-check the large watch set instead of grinding it
npm run audit-rich-results -- --cdp http://127.0.0.1:9222 --scope watch --sample 6

# named URLs, bypassing sitemap.xml entirely
npm run audit-rich-results -- --cdp http://127.0.0.1:9222 `
  --url "https://anomaly-alpha.github.io/guide/xp/,https://anomaly-alpha.github.io/about/"

# continue an interrupted run — same --out is mandatory
npm run audit-rich-results -- --cdp http://127.0.0.1:9222 --scope editorial --resume
```

**Per URL, internally:** loads `https://search.google.com/test/rich-results`, waits for
`input[type=url]`, types the URL, clicks the button whose text matches `/test url/i`, then polls
the page every 2 s for up to 110 s. A healthy page takes about 11 s.

**Expected output.** One progress line per URL:

```
scope=editorial queued=16/16 gap=15000ms cooldown=660s
output: data/rrt/2026-11-22/results.json
route: attached to Chrome app at http://127.0.0.1:9222
[1/16] / -> ok/valid | 8 valid items detected !! Software Apps (4 valid items detected / Non-critical issues detected)
[2/16] /guide/code/ -> ok/valid | 4 valid items detected !! Articles (1 valid item detected / Non-critical issues detected)
```

Text after `!!` is any item that is not `check_circle` — read it as "open this page", not "this
page is broken". Step 6 gets you the actual complaint.

**A finish looks like this:**

```
complete: 16 tested, 0 with invalid items
written: data/rrt/2026-11-22/results.json
```

`Ctrl+C` is safe: the script flushes partial results, prints `interrupted — partial results
saved`, and exits 130. Resume later with `--resume`.

### Step 5 — read the report

Default output is `data/rrt/<YYYY-MM-DD>/results.json` (the UTC date at process start). Override
with `--out <path>`; that is how the one-off verification runs were named
(`data/rrt/post-author-fix.json`).

```powershell
node -e "const r=require('./data/rrt/2026-11-22/results.json'); console.log(r.meta); r.results.forEach(x=>console.log(x.state, x.verdict, x.url, '|', x.summary))"
```

Field semantics are tabulated in section 5. **Exit code is not a result:** the script exits 0
even when items are invalid. Read the file.

### Step 6 — get the per-issue text (the JSON cannot give it to you)

The parser keeps only detail lines matching `/item|issue|valid|invalid|detected/`, so `detail`
stops at the phrase `Non-critical issues detected`. The actual message is **two clicks deeper**
and no committed code reads it:

1. In the Chrome window from Step 2, load the RRT page for the URL in question.
2. Click **`Non-critical issues detected`**.
3. Click the **item row** that appears.

That is how the real cause of a long-standing `Articles` warning was found:

```
author
  Missing field "url" (optional)
  └ type: Person, name: TheOneTruePanda
```

A previous session had guessed a different cause (a dangling `author` `@id`), fixed it, shipped
it, and the warning persisted. **Never infer a non-critical issue from the JSON-LD** — drill the
UI and quote what it says.

Automating the drill is possible but is new code needing its own verification. Reuse the
technique the script already uses to find the submit button — iterate candidates and match on
`innerText` — and verify every new selector against the live page first. The script's only two
proven selectors are `input[type=url]` and the `/test url/i` button text.

### Step 7 — record the outcome

Write findings to `docs/reports/YYYY-MM-DD/<model>/` following this repo's convention, quoting
the Step 6 text verbatim and stating that the RRT read the deployed URL.

`<model>` is your own model id with the org prefix stripped: read `model` from
`.mimocode/mimocode.json` (`opencode-go/deepseek-v4.1-flash` → directory
`deepseek-v4.1-flash`). Use `unknown` if you genuinely cannot determine it.

Commit the `data/rrt/.../results.json` snapshot alongside the report — those files are the
evidence. They contain nothing but this site's own public URLs, their verdicts, and the detected
types, so they are safe to publish.

### Step 8 — close out

Close the debugging Chrome window, which releases port 9222 and the `.rrt-profile/` lock. Never
commit `.rrt-profile/` — it is a browser profile and it is already gitignored.

---

## 4. Flag reference

| Flag | Default | Meaning |
|---|---|---|
| `--cdp <endpoint>` | off | Attach to a running Chrome app, e.g. `http://127.0.0.1:9222`. **Supported route.** Launches a detached Chrome if nothing is listening. |
| `--scope all\|editorial\|watch` | `editorial` | Filter `sitemap.xml`. `editorial` = every URL not containing `/watch/` (so it **excludes** the `/watch/` hub); `watch` = only those paths. |
| `--url <a,b>` | off | Explicit comma-separated targets. Overrides `--scope` completely. |
| `--sample N` | 0 (all) | Even-stride sample: index `floor(i * len / N)`. Deterministic, not random. |
| `--limit N` | 0 (all) | Slice the **pending** queue (after `--resume` filtering), not the target list. |
| `--gap <ms>` | `15000` | Pause between URLs. |
| `--cooldown <ms>` | `660000` | Pause after a `blocked` result before retrying that URL (11 min). |
| `--out <path>` | `data/rrt/<today>/results.json` | Report location. Must be identical across `--resume` calls. |
| `--resume` | off | Skip URLs whose last record is `state: "ok"`. Blocked/error/timeout URLs are retried. |
| `--headed` | off | Self-launched headed fallback. Still not a real app profile; may be refused. |

**Retry policy.** Up to 3 attempts per URL, cooling down `--cooldown` between blocked attempts.
On a navigation error with `--cdp`, the run re-attaches and retries that URL. Three **consecutive**
`blocked` results ends the run with `blocked 3x — Google is refusing this IP; stopping`, keeping
everything already written.

---

## 5. Report file schema

```json
{
  "meta": { "generatedAt": "…", "scope": "editorial", "gapMs": 15000,
            "cooldownMs": 660000, "source": "Google Rich Results Test (…)" },
  "results": [
    { "url": "https://anomaly-alpha.github.io/guide/code/",
      "state": "ok",
      "checkedAt": "…",
      "summary": "4 valid items detected",
      "verdict": "valid",
      "types": [ { "kind": "check_circle", "name": "Articles",
                   "detail": "1 valid item detected / Non-critical issues detected" } ],
      "elapsedMs": 11653 }
  ]
}
```

| Field | Values | Meaning |
|---|---|---|
| `state` | `ok` `blocked` `error` `timeout` | Whether the attempt produced a reading. **Not** Google's opinion. |
| `verdict` | `valid` `invalid` `none` `unknown` | Google's answer; only meaningful when `state` is `ok`. |
| `types[].kind` | `check_circle` `warning` `error` | Per-item status. `error` ⇒ `verdict: "invalid"`. |
| `types[].name` | e.g. `Articles`, `Breadcrumbs`, `Image Metadata`, `Organization`, `Software Apps` | The item family Google classified. |
| `summary` | e.g. `8 valid items detected` | The headline count Google printed. |
| `types[].detail` | counts, sometimes `Non-critical issues detected` | Never the per-issue text — see Step 6. |

Four interpretation rules that prevent false alarms:

- **`verdict: "none"` is not a failure.** It means Google detects no supported rich result on that
  page. The `/watch/` hub legitimately reports `none`.
- **`valid` + `Non-critical issues detected` is a valid item with a suggestion.** Not an error.
  Decide whether to act; record the decision either way.
- **Records are de-duplicated per URL, last one wins** — a resumed run replaces an earlier
  `blocked` entry rather than stacking duplicates. So `results.length` is the number of distinct
  URLs, not the number of attempts.
- **`meta.scope` echoes the `--scope` flag, not what was tested.** With `--url` it is misleading:
  `data/rrt/post-deploy/results.json` has `meta.scope: "watch"` while every URL in it is editorial
  plus the `/watch/` hub. Trust `results[].url`, never `meta.scope`, when reporting coverage.

---

## 6. What a healthy sweep looks like

`data/rrt/post-deploy/results.json` — 17 URLs, 16 `valid`, and the hub correctly `none`:

```
ok valid https://anomaly-alpha.github.io/                   8 valid items detected
ok valid https://anomaly-alpha.github.io/guide/code/        4 valid items detected
…
ok none  https://anomaly-alpha.github.io/watch/             (no rich result)
```

`data/rrt/2026-11-22/results.json` — an editorial sweep that hit the gate once:

```json
{ "url": "https://anomaly-alpha.github.io/guide/xp/", "state": "blocked",
  "checkedAt": "2026-11-22T04:51:50.919Z", "elapsedMs": 6590 }
```

8 pages read fine, one was refused. That is a normal, resumable outcome, not a broken tool.

---

## 7. Time expectations

- Clean editorial sweep: 16 × (~11 s + 15 s gap) ≈ **7 minutes**.
- Every `blocked` costs an **11-minute** cooldown before the retry, and a URL can be tried 3
  times — a badly gated run can take **40+ minutes** before it gives up.
- A watch sweep is 226 URLs: **hours**. Use `--sample` or accept several `--resume` sessions.

Do not kill a run because it looks idle — it sleeps between URLs by design. Watch for the progress
line, not for CPU activity.

---

## 8. Traps that look like failures but are not

| Trap | What happens | What to do |
|---|---|---|
| There is **no `--help`**, and unknown flags are silently ignored | `npm run audit-rich-results -- --help` starts a real headless sweep of 16 pages that will be refused | Never pass a flag you have not seen in section 4. `Ctrl+C` safely to abort. |
| Exit code 0 | Even with invalid items, the process exits 0 | Read the report; do not gate on exit status. |
| `--cdp` written with no value | The next argument is consumed as the endpoint and the run fails loudly after a 25 s wait | Always write `--cdp http://127.0.0.1:9222`. |
| `--resume` with a different `--out` | Resume reads a file that does not exist, so everything is retested | Keep the `--out` identical across runs. |
| `--scope editorial` | The `/watch/` **hub** is excluded (its URL contains `/watch/`) | Use `--scope watch`, `--scope all`, or `--url` when the hub must be covered. |
| Expecting your local edit to show | The RRT reads the deployed URL only | Push first; this is post-deploy verification. |
| Assuming URL Inspection is equivalent | It never surfaces `Organization` or `Software Apps`, and it reported the homepage as `PASS` while the RRT found a critical nested-object issue | Use URL Inspection for indexation only. |

---

## 9. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `Something went wrong` / `Log in and try again`, `state: "blocked"` | The reCAPTCHA gate refused the session — you are most likely not on `--cdp`. Re-run against the real Chrome app; if you already are, wait and `--resume`. |
| Every URL blocked immediately | The endpoint belongs to something other than the Chrome app (another Chromium, or a stale port). Recheck Step 3. |
| `Chrome app did not expose CDP at <endpoint>` | Chrome failed to start on that port, usually because it is in use. Close stray windows, or start Chrome yourself and re-check Step 3. |
| `Attempted to use detached Frame` mid-run | A Chrome launched as a child process died with its parent. Let `--cdp` launch it detached, or launch it yourself. |
| `no Chrome installation found` | `chrome-launcher` cannot find a browser. Pass an endpoint that is already listening (Step 2). |
| Everything `timeout` | The RRT layout changed or the network is slow. Open the RRT by hand and confirm it accepts a URL; the parser depends on the `Detected structured data` / `Detected items` markers. |
| `TEST URL button not found` | The RRT UI changed. The lookup is a text match on `/test url/i`. |
| `sitemap.xml not found at <path>` | You are not in the repo root, or the file is missing. See checklist 1.1. |
| Run prints nothing and exits | Dependencies missing — checklist 1.3. |

---

## 10. Guardrails

- **Never fabricate a value to clear an RRT warning.** An invented `aggregateRating`, an invented
  date, or an invented `url` is fabricated review data and a Google guidelines violation. Record
  the warning as accepted divergence instead. `tests/structured-data.test.js` (I6) and
  `scripts/verify-structured-data.js` both fail on invented ratings for exactly this reason.
- **Never invent selectors or per-issue strings.** Quote what the UI says, or say you did not
  read it.
- **Never run a full `--scope all` sweep as a first action.** 242 URLs is hours of a rate-gated
  third-party service. Start with `--scope editorial`; use `--sample` for the watch tree.
- **Never commit `.rrt-profile/`.** It is a browser profile; the entry is already in `.gitignore`.
- **Respect this repo's git rule:** local commits only when asked, and **never `git push`** — the
  operator pushes from another terminal. Confirm explicitly before any destructive remote action.

---

## 11. Quick reference

```powershell
# once
npm install
node -e "const {Launcher}=require('chrome-launcher'); console.log(Launcher.getInstallations())"

# every run
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="$PWD\.rrt-profile"
Invoke-RestMethod http://127.0.0.1:9222/json/version
npm run audit-rich-results -- --cdp http://127.0.0.1:9222 --scope editorial
node -e "const r=require('./data/rrt/<date>/results.json'); r.results.forEach(x=>console.log(x.state,x.verdict,x.url,'|',x.summary))"

# on a block, later
npm run audit-rich-results -- --cdp http://127.0.0.1:9222 --scope editorial --resume
```

**Files this runbook touches**

| Path | Role |
|---|---|
| `scripts/audit-rich-results.js` | The only tool. Flags documented in section 4. |
| `sitemap.xml` | Source of targets. |
| `data/rrt/<date>/results.json` | Output — commit it as evidence. |
| `.rrt-profile/` | Chrome profile for the debug instance. Gitignored, never commit. |
| `docs/reports/YYYY-MM-DD/<model>/` | Where the human-readable finding goes (Step 7). |
| `AGENTS.md` | Repo-wide rules; the RRT architecture rule lives there too. |
