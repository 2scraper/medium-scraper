# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project follows [Semantic Versioning](https://semver.org/) as closely
as a CLI toolkit can. Read a PATCH as "fixes", not as "no flag moved": where a
default changes because a measurement said it should, that is called out at
the top of the release rather than left to be discovered from a bill or an
empty output file.

## [Unreleased]

### Changed

- Docs: `.env.example`, the placeholder note in `env_config.py` and the hint printed when the Scraping Browser endpoint answers HTTP 401 show the Browser API endpoint as the dashboard gives it, `ws://{login}-country-{cc}-pid-{profileId}:{password}@cb.2captcha.com:9222`, without a `-zone-` segment. The 401 hint used to tell a reader to check the endpoint against a `-zone-` shape that the dashboard does not issue. Nothing in the code required that segment; `smoke_test.py` now checks both places.
- CI only: the offline-checks job runs on `ubuntu-24.04` instead of `ubuntu-latest`, which moved to Ubuntu 26.04, where `actions/setup-python` has no Python 3.9 build. 3.9 stays the supported floor.
- Docker: the image installs `libatomic1` before Playwright. Recent Playwright releases' Node driver needs it to run `playwright install` at all, and the slim base image does not ship it, so the image build failed.
- CI only: the canary now runs weekly (Mondays 06:20 UTC) and on a manual dispatch, with its optional secret `MEDIUM_PROXY` passed on every run; the daily schedule is removed.
- README: "Related scrapers" now lists all six related repositories; one Q&A sibling had been left out. The smoke check that keeps a sibling site's vocabulary out of shipped files rejected any mention of that repository's name, so the link could not be added; it now skips only the README's "Related scrapers" section (up to the next heading) and still fails on the same word anywhere else in the README or in any other file.

## [0.2.0] — 2026-10-16

> **Behaviour changes in this batch:**
> - `--pages 0`, `--concurrency 0`, and a negative `--delay`, `--retry-delay`
>   or `--proxy-block-retries` are now usage errors (exit 2) naming the flag,
>   as is a negative `--retries` on `scraper_api_client.py`.
> - Output files are written to a temporary file and renamed into place. A
>   new file gets the mode `open()` would have given it (`0o666 & ~umask`); an
>   existing one keeps its mode.
> - CSV cells beginning with `=`, `+`, `-`, `@`, a tab, CR or LF get a leading
>   apostrophe (CSV only; JSON is unchanged, numbers are never touched) and
>   the sidecar records `csv_cells_escaped`.
> - A page classified `empty` is no longer parsed, so it contributes 0 rows.
> - `--category` is documented as accepted and unused, and warns when passed.
> - The canary is red when it did not read Medium (exit 3, 4 or 5).

> **Behaviour change:** `--retries 0` is now a usage error (exit 2). It used
> to be accepted and made the page-load loop unreachable, so nothing was
> fetched and the engine reported the browser's own blank page as a result:
> exit 3 or 4 with a 39-byte "capture", in tens of milliseconds. If a
> script of yours passes 0, pass **1**: the flag counts ATTEMPTS, so 1 means
> "try once and do not retry".

> **Correction to v0.1.0.** That release's README said of Medium's two
> refusal pages: *"Neither is solvable … there is nothing to hand a captcha
> solver."* The first half is true — the WAF refusal carries no widget. The
> second is not: a Cloudflare **managed challenge** publishes no sitekey *in
> the markup*, but Cloudflare passes `sitekey`, `action`, `cData` and
> `chlPageData` to `turnstile.render()` once, those arguments can be captured
> with an init script, and 2Captcha solves the result as
> `TurnstileTaskProxyless`. The sentence told readers a 2Captcha key would
> not help them here, which is a claim about the product and was wrong. What
> is true is narrower and is now what the README says: **this repo does not
> implement that interception**, because the challenge here is transient and
> a retry in a fresh context cleared 9 of 9 measured.

### Fixed

- **A paid solve could be bought once per retry.** The check right after
  navigation called the solver with no budget, so one page with no proxy pool
  could buy four solves against a limit of one (measured with detection forced
  and the solver stubbed). One `page_flow.SolveBudget` per page now covers both
  call sites in all three engines, is checked before each purchase and is not
  reset by a retry or relaunch. The README no longer says nothing can ever be
  charged: a rendered reCAPTCHA, not seen on Medium in testing, is the one paid
  path, at most once per page.
- **An interrupted write destroyed the previous output.** `out.json`,
  `out.csv` and `out.meta.json` were truncated in place; a crash mid-write
  left a 13-byte invalid JSON or an empty CSV. Writes are now atomic.
- **Spreadsheet formulas from story text reached the CSV unchanged.**
- **The parse ignored the state policy.** `should_parse` gated the wait and the
  scroll but not the parse, so a page classified `empty` emitted rows.
- **The HTTP status never reached the classifier** in Playwright and pyppeteer,
  so a bare 403/429/5xx with no recognisable body was not read as a refusal.
  Selenium exposes no status and still classifies on the body.
- **The credential scan read nothing from a clone under a `venv` directory**
  and reported it clean. Exclusions are now judged relative to the repo, a
  scan of zero files fails, and data files (`.json`, `.html`, `.csv`, ...) and
  renamed `.env.*` files are read too; a hit in a git-ignored file is a warning.
- **Multi-page and top-level HTML dumps were not git-ignored** (`x.page3`,
  `root.html`, `live/`, `out/` and similar).
- **Comments described another site**, two cited a file that does not exist,
  and the sample check counted a column `Post` does not have.
- **A 401 from `--cdp-endpoint` claimed the login lasts "about a day".** That
  figure was never measured; the message now says the credentials were
  refused.
- **The README's exit 5 row** now says what 5 means here: nothing was
  obtained (remote API error, navigation timeout, dead proxy, refused batch).
- **Public files cited private notes by section number.** Removed, with a
  suite check that fails if one comes back.
- `tests.yml` no longer carries inline copies of the `--help` and sample
  checks; it runs `.github/ci_checks.py`, and the suite fails if a workflow
  imports a local module inline.
- **`--retries 0` fetched nothing and called it a result.** The load loop is
  `range(1, retries + 1)`, so 0 never runs it and the engine judged
  `about:blank`. Three third-party audits of this family ran exactly that and
  reported a working scraper as broken. `--retries` now goes through
  `page_flow.attempts` in every entry point; a check reads the source of each
  one and calls the validator, so a new engine declaring the flag with a
  plain int fails the suite.
- **A refused `--cdp-endpoint` explained the wrong cause.** Every connect
  failure was followed by the same paragraph about `profile_locked`, so an
  expired login (HTTP 401, `deny_no_user`) sent the reader looking for a
  run holding the pid. The text is now chosen by what the failure says:
  expired credentials, a held profile, an unreachable host, or — for a bare
  timeout — an honest "no status, try fresh credentials first". pyppeteer
  also crashed with a traceback and exit 1 on the same failure; it now
  exits 5 like Playwright, with the endpoint's password masked. Pinned by
  offline checks that drive each engine's real connect path with the
  driver stubbed; verified by planting four faults and requiring the named
  check to go red.
- **The tag-feed canary asserted that ONE row had claps.** Claps and
  responses ride on the Apollo rows only; the 20 rows that come from
  JSON-LD never carry them, so a share over all rows tracks the source mix,
  not the read. The canary now judges the Apollo rows (at least 15, claps
  and responses on at least 80% of them) and fails if a JSON-LD row ever
  carries either. Measured 2026-10-05 over four live runs of `/tag/python`:
  34-35 Apollo rows, 100% in three runs and 30 of 35 in the fourth, 0 of 20
  JSON-LD rows in every run.
- **The Scraper API path sent `waitFor` in a form the live API rejects,
  and read the wrong field as the target's status.** Measured 2026-09-23
  against `scraper.2captcha.com/tasks/sync`: `waitFor` sent as a
  JSON-encoded string (what this client built for every `--wait-*` flag)
  is answered HTTP 422 "params.waitFor must be an object" and is still
  billed ($0.0005); the same request with an object gets HTTP 200. It is
  now an object. And the response's `status` is the API's own verdict
  ("success"), not the target site's HTTP code, which is `http_code` —
  so a target 403 or 503 never reached the page classifier. The target
  status is now read from `http_code` (falling back to `status` only if
  that is an integer). Pinned by an offline check that drives the real
  client with `requests.post` stubbed; verified by control (red with the
  old client).
- **Help text and log lines that described a different site.** `--mode`,
  `--category`, `--pages` and `--concurrency` help in the engines, and the
  Scraper API client's `--url` help, described a Q&A site's questions,
  topics and vote counts. `--pages`/`--concurrency` also claimed no mode has
  per-page addresses, while `--mode archive` does and the Playwright worker
  pool uses them. The readiness log named the donor sites' card kinds (an
  answer in Playwright and pyppeteer, a rental property in Selenium); all
  three now say "No story cards".
- **The Scraper API client's refusal messages** claimed this site answers the
  API's exit with nothing and that a rendered browser is required. The
  README measured the Scraper API served on all four modes; the messages now
  say so and point at `--retries` / `--cdp-url` as the next step.
- **`diff_runs.py`** docstring, comments, `--price-tolerance-pct` help and
  its `source_changed` line described answers, questions and topic feeds;
  they now describe stories, tag feeds and archive/author/post views. The
  `source_changed` view fields no longer include `text_chars`, a column this
  repo's row does not have.
- `output_writer`'s `mode` default was `"topic"`, a mode this repo does not
  have; it is now `"tag"`. Every engine passes its mode explicitly.
- **CONTRIBUTING.md and both issue templates were about another site** — its
  card hooks, inline payload, columns and URLs. Rewritten from this repo's
  README and parser: the two payloads and two fallbacks, and the properties
  the suite pins.
- `requirements*.txt` named another repo and described another site's
  browser measurements (including `playwright install chrome`, which the
  README does not need); they now carry this repo's own measurements.
- `.dockerignore` ignored another repo's output prefix; it now ignores
  `medium_posts.*`, the engines' real `--out` default.
- Stray donor wording in `TROUBLESHOOTING.md` and in suite comments, and a
  `min_matches` check that exercised a mode named `question`.
- **README no longer claims a captcha cannot be solved.** The measurements
  are unchanged — 0 `data-sitekey` attributes and 0 iframes on the managed
  challenge, 9 of 27 first attempts challenged, all 9 served on the next
  attempt in a fresh context. Only the conclusion drawn from them changed,
  from "not solvable" to "not implemented here, and here is why that is the
  cheaper choice on this site".
- **The reCAPTCHA Enterprise paragraph** now says plainly that this repo does
  not implement `RecaptchaV2EnterpriseTaskProxyless`, rather than leaving a
  reader to infer that nothing could be done. Medium ships the loader on
  every page and has never rendered a challenge to answer.
- **`test_challenge_is_not_solvable` is renamed**
  `test_a_challenge_is_never_paid_for_here`. Its assertions are unchanged and
  still correct; the name asserted something about 2Captcha that the test
  never measured.

### Changed

- The suite's foreign-vocabulary guard also scans `.txt` files and
  `.dockerignore`, and knows the Q&A sibling's vocabulary. Both new halves
  were controlled: planting the old `requirements.txt` header and the old
  Selenium log line each turned the suite red on that check. (This entry
  describes the old wording rather than quoting it, because CHANGELOG.md is
  scanned too.)
- `SECURITY.md` said this project has no releases or version tags; it has
  both. "Supported versions" now names the latest release and `main`.

### Added

- **`test_captcha_capability_claims_match_the_code`** — a guard in both
  directions. It fails the build on a documented conclusion that a captcha
  cannot be solved, and equally on a README that claims this repo solves
  Turnstile when the task type or the `turnstile.render` interception is
  absent. Verified by reverting the README sentence: the check goes red.

## [0.1.0] — 2026-09-16

First release. A complete rewrite: the repository previously held three
standalone scripts with no shared row model, no run metadata, no exit-code
contract and no tests. Nothing of that survives except the licence.

### Added

- **Four modes, one row shape.** `--mode tag`, `--mode archive`,
  `--mode author`, `--mode post`, inferred from the URL. All four yield the
  `Post` dataclass with the family's `source / scraped_at / url / sku / title`
  prefix, in JSON and CSV with identical column order.
- **Both of Medium's renderers are read.** The modern `__APOLLO_STATE__` and
  the legacy `window["obvInit"]` that a tag's DAY ARCHIVE ships — 84 fields
  per story and up to 128 stories in one fetch, against 21 fields and 34
  stories on a tag feed. Two further fallbacks behind those: the page's
  JSON-LD and its rendered cards. The `data_source` column on every row says
  which view built it.
- **Addressable pagination for the one mode that has it.**
  `/tag/{slug}/archive/{yyyy}/{mm}/{dd}` is walked backwards a day at a time,
  and `--concurrency` runs those days across workers in the Playwright
  engine. Verified before it is planned: a day with no stories redirects up
  to its month view, which is a different renderer, and the walk stops rather
  than attributing one period's stories to another.
- **Four engines**: Playwright (primary), Selenium, pyppeteer and 2Captcha's
  Scraping Browser over CDP, agreeing on rows, exit codes and run metadata.
- **Run metadata** in `<out>.meta.json` — status, stop reason, which pages
  failed by number, the scroll trace, and the size of the tag's whole
  catalogue where Medium states it.
- `diff_runs.py`, which compares two runs by `sku` and refuses a pair whose
  modes differ or which are not both complete.
- An offline suite of over 700 checks with fixtures cut from real captures by
  `make_fixtures.py`, which proves each fixture parses identically to its
  untrimmed original — column for column — and replaces every real author
  handle with a pseudonym before anything is written to disk.

### Measured, and worth knowing before you run it

- **What Cloudflare hard-blocks here is the `HeadlessChrome` User-Agent
  token, not headless browsing.** A bare headless Chromium sending its
  default UA was refused 11 times out of 11 with a 5 KB WAF page; the same
  browser with an ordinary Chrome UA — which these engines build from the
  browser's own version — was never WAF-blocked. Headful remains the default
  on a narrower margin: 8/8 served against headless's 6/8.
- **A publication home page is refused, with the reason.** It carries 167 (or
  51) post IDS and no post data — no title, no author, no date. Rows built
  from it would hold a sku and 26 nulls while the run reported success.
- **A captcha solve buys nothing on this site.** Medium's refusal is
  Cloudflare's managed challenge, which publishes no sitekey and renders no
  iframe. Nothing is ever charged for it; the challenge is retried in a fresh
  browser context instead, which cleared all 9 of the 9 measured.
- **Both paid 2Captcha paths were run and are complete.** The Scraper API
  returned HTTP 200 on all four modes at $0.0005 a request, with rows
  identical to a local browser's — including the whole 2.3 MB archive-day
  payload in one request. The Scraping Browser returned 254 rows over two
  archive days, and **55 rows from an author page against a local browser's
  10**: that feed extends by scrolling, the scroll is refused from an
  ordinary address and is not refused from the Scraping Browser's exit.
- **`--fingerprint` works, and the five known fingerprint defects are all absent** —
  the user agent reaches the browser, the locale is derived by LANGUAGE
  (`jp` → `ja-JP`, not `jp-JP`), the timezone is applied, `--tags Windows`
  is accepted, and a 401 carries no key. One NEW defect of the same family
  was found and fixed: the on-disk fingerprint cache was keyed on the request
  parameters and not on the API key, so a bogus key returned a cached
  fingerprint and raised nothing. The same code is in every sibling repo and
  is unfixed there.
- **The Scraping Browser's auto-solve extension injects `cf-turnstile` into
  every page it serves** — counted 16 `chrome-extension://` references and 1
  `cf-turnstile` on a 403 KB page holding 60 stories. The extension-script
  filter keeps that classified as content rather than as a challenge; without
  it the run would have reported exit 3 on good data.
- **`reading_time_min`, `word_count` and `language` are null on a tag-feed
  row** and populated on an archive, author or story row, because a tag
  feed's payload does not contain them. That is the site, and `data_source`
  is the column that says so.
- **pyppeteer needs `--chromium-path`.** Its bundled Chromium is build
  117.0.5938.0, and since the User-Agent follows the browser's own version
  the engine truthfully announces `Chrome/117` — refused 3 times out of 3.
  Pointed at an installed Chrome it returned 53 rows on the first attempt.

[0.2.0]: https://github.com/2scraper/medium-scraper/releases/tag/v0.2.0
[0.1.0]: https://github.com/2scraper/medium-scraper/releases/tag/v0.1.0
