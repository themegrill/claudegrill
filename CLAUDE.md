# claudegrill — orientation

Read this before changing anything in this repo.

## What this is

An AI-assisted QA platform for ThemeGrill's seven WordPress products (ColorMag,
Zakra, BlockArt, Magazine Blocks, User Registration & Membership, Everest Forms,
Masteriyo). It packages a QA loop — diff, boot WordPress, drive it with
Playwright, assess risk, report — into four entry points.

It is **one shared repo**. Product repos get a ~15-line caller workflow and a
knowledge file. Nothing is installed into them.

## Layout

```
.claude-plugin/
  marketplace.json       this repo IS the private plugin marketplace
plugins/claudegrill/   the installable plugin — everything the skills need
  .claude-plugin/plugin.json
  skills/                the judgement layer — one skill per entry point
    setup/               one-command onboarding for a product; resumable
    wp-coding-standards/ the house PHP standard; reference, invoked by write-fix
    write-fix/           the only skill that writes product source
    verify-fix/          local: verify the change in the working tree
    pr-qa-review/        CI: review a PR, post one comment
    full-test/           manual: whole-product sweep, fans out to CI
    regression-sweep/    the sweep body, invoked per shard
    knowledge-init/      draft a product's knowledge file
    write-spec/          verified finding -> a scenario in the FEATURE's spec
    rewrite-spec/        migrate old bug-centric specs into feature specs
  standards/
    wp-coding-standards.md  the house PHP standard; a DOCUMENT, read by write-fix
  scripts/               the deterministic layer — Node, zero dependencies
    setup-product.mjs    the deterministic half of `setup`: status + idempotent writes
    detect-product.mjs   identify the product from source -> JSON
    license.mjs          pro licences: status/activate/seed/check-all
    sync-secrets.mjs     per-repo secrets, because org secrets fail on Free
    scan-secrets.mjs     refuse to let a licence key become tracked content
    install-git-hook.mjs install the pre-commit half of that guard
    file-issue.mjs       a verified finding -> a GitHub issue, capped and deduped
    boot-wp.mjs          disposable WordPress, product mounted live
    run-suite.mjs        run the product's own Playwright suite -> JSON
    suite-index.mjs      what the suite covers, and what it does NOT
    spec-equivalence.mjs did a migration lose a guard, a scenario or a tier?
    report-suite.mjs     a run -> PR comment, step summary, self-contained HTML
    ingest-docs.mjs      docs site -> intent layer + area list (REST or sitemap)
    ingest-testsuite.mjs an existing Selenium/Robot suite -> specification
    estimate-cost.mjs    spend model, incl. the coverage projection
    lib/                 shared: qa-home, platform, spec-parse, suite-manifest,
                         affected, diagnose (the failure triage table)
      license/           registry (+ redaction), edd, freemius adapters
  licenses.json          the pro registry. Structure tracked, KEYS NEVER.
  templates/             CI workflow callers `setup-product.mjs` renders per product
  mu-plugins/            QA-only, mounted into the disposable site, never shipped
    tgqa-license.php     puts a licence where WordPress can see it
    tgqa-probe.php       reports what the booted site ACTUALLY believes
  hooks/
    hooks.json           Stop hook registration
    spec-guard.mjs       UNREGISTERED: used to queue a spec on every unspecced change
  blueprints/            seeded WordPress state for theme / plugin testing
packages/core/           shared spec helpers — the suite layer
knowledge/               templates and starter knowledge files
examples/                a spec in the house style, to copy into a product repo
.github/workflows/       reusable workflows + per-product caller examples
```

**[SUITE.md](SUITE.md) is the contract between this platform and a product's own
Playwright suite.** A product declares itself with `.themegrill-qa/suite.json`;
absent that file, everything degrades gracefully to the pre-suite behaviour.

Scripts and blueprints live **inside** the plugin because Claude Code copies a
plugin into its own cache, and a copied plugin cannot reach files outside its
directory. Anything a skill needs must travel with it.

**[PRO.md](PRO.md) covers the pro tier** — the four-product licensing inventory
(two Freemius, two EDD), per-repo secrets, and the safety rules
around unlimited lifetime keys. Read it before touching anything under
`scripts/lib/license/`.

**[CONVENTIONS.md](CONVENTIONS.md) governs every spec.** Read it before writing
one. Eleven rules, drawn from a WordPress plugin suite that had already settled
them in practice, adapted for a catalogue that is part themes and part plugins.
Rule 11 is the newest and the one that decides where coverage goes: **a spec file
is a feature, and an issue key is metadata on a scenario, never the identity of
a file.**

## Invariants — do not break these

These are load-bearing. Changing one is a design decision, not a refactor.

1. **Scripts are deterministic; skills hold judgement.** Booting, mounting,
   detecting, seeding, ingesting: plain Node, free, reproducible. Only genuinely
   ambiguous work goes in a skill. When a skill's behaviour becomes predictable,
   move it into a script — that direction, never the reverse.

2. **`detect-product.mjs` emits JSON and nothing else.** Every consumer reads that
   contract. Add fields freely; never change or remove one.

3. **The environment is reachable only through `boot-wp.mjs --engine`.** No skill
   or workflow may start WordPress by another route. New environments are new
   branches in that one file.

4b. **A pull request runs only what its diff maps to, and nothing when it maps
   to nothing.** `pr-scope.mjs` gates every expensive step — Composer, pnpm,
   Chromium, Playground — so an out-of-scope PR costs seconds, not minutes. This
   REPLACED the older rule that an unmapped file forces the full tier: that
   fallback turned one push into three full Playground runs and ~90 metered
   minutes. The trade is real and deliberate — an unmapped file now ships
   unchecked — so the unmapped files are printed in the run summary on every PR
   that has them. A visible gap gets an `area_paths` entry; a hidden one does
   not. Non-PR runs are unscoped: a manual dispatch means somebody asked for
   everything.

4. **Nothing has write authority it does not need.** The PR runner comments; it
   never approves, merges, commits or pushes. The sweep files issues only when a
   human passes `--file-tickets`, capped at five, labelled `needs-triage` and
   never assigned, milestoned or put on a board. Only the aggregate job holds
   `issues: write`; the shards hold nothing. Nothing in this repo runs on a
   schedule at all: QA write the specs and ask for the suite with
   `@claudegrill suite`, and there is no cron and no core-release watcher.

   **The tracker is GitHub Issues, in each product's own repo.** ThemeGrill moved
   off Jira, so `file-issue.mjs` is the single filing path and no skill carries an
   Atlassian tool any more. That move also deleted a credential: filing runs on
   the workflow's built-in `GITHUB_TOKEN` rather than an org-wide Rovo token with
   write access to everything, handed to an unattended agent.

   Two rules that used to be prompt text are now arithmetic, which is the real
   reason the script exists rather than a `gh issue create` call in a skill: the
   five-per-run cap is enforced by counting a `qa-run:<id>` label, and dedup is
   enforced by a fingerprint marker written into every issue body. Do not route
   around it with a bare `gh issue create`.

   Pre-GitHub Jira keys in `@guards` (`CMAG-741`) stay exactly as written — they
   are the honest record of why a scenario exists. `areasGuarding()` matches both
   forms, so a fix branch finds its guard either way.

5. **A finding requires reproduction twice plus cited evidence.** The six-part
   gate in `regression-sweep` is the reason this is trusted. Do not relax it, and
   do not let any agent report a defect it only saw once. The sixth part — *is a
   green spec already guarding this?* — exists because a deterministic check
   disagreeing with an agent's single observation is nearly always the agent.

6. **Knowledge files live in the product repo** at `.themegrill-qa/knowledge.md`,
   so the PR that renames an option updates its description in the same commit.
   `detect-product.mjs` checks that path first.

7. **Never edit product source to make a check pass.** `write-fix` is the one
   skill that writes product source, and it writes the *fix* — it is forbidden
   from touching code again in response to a failing check, because a fix
   adjusted until the check goes green is the check testing itself. Every other
   skill verifies and does not fix. `write-spec` is bound by this too — if a
   product needs an owned selector to be testable, that is a reviewed PR by a
   human, not a side effect.

8b. **`@pro` never passes without a verified licence.** A `@pro` run either has a
   licence that resolved to VALID — checked through the booted site's own probe,
   not assumed — or it fails with `licence not active`, exit 2. It does not skip
   quietly and it does not pass. A pro suite that silently exercised the free
   code path reports coverage that does not exist, which is the same lie as the
   green check that meant nothing. `@unlicensed` is the other end of that axis
   and needs its own site, booted without `--license`. See PRO.md and SUITE.md §2b.

8. **Every test carries a tier tag, and CI runs only `@fresh`.** A `@demo` spec
   needs the product's demo content imported and cannot run on a runner, so it
   must never gate a PR. **An untagged test counts as `@demo`** — the
   conservative reading, because assuming otherwise turns a green CI run into a
   lie. See `SUITE.md` §2.

9. **Specs select on markup we own, never on theme or third-party class names.**
   Borrowed from `wpmake22/post-purchase-hub`, which states the reason exactly: a
   spec reaching for a theme's class names passes on the theme it was written
   against and fails on every other one, which is the opposite of the point.
   - **Plugins:** own data attributes, `data-<prefix>-*` (post-purchase-hub uses
     `data-pph-*`). Add them to plugin-rendered markup as needed.
   - **Themes:** semantic selectors first — `getByRole`, `getByLabel`, headings,
     landmarks — because the markup *is* the product and much of what a theme
     renders is WooCommerce or block output we cannot annotate. Reserve owned
     data attributes for theme-specific chrome: header layouts, footer columns,
     customizer-driven regions.

10. **A spec file is a feature; an issue key is metadata.** Coverage is organised by
   what the product does, not by what has broken — `CONVENTIONS.md` rule 11. A
   verified finding does NOT imply a new spec file, and does not even imply a new
   test: `write-spec` identifies the feature, reads the scenarios already in its
   spec, and may legitimately answer `reused`. Two findings describing one
   user-visible behaviour get one scenario carrying both keys in `@guards`. This
   is load-bearing rather than tidiness: `areas_uncovered` decides where agent
   budget goes, and it means nothing unless the axis it counts describes features.
   ColorMag shows the drift it guards against — 18 spec files, 23 tests, 17 files
   holding a single test, several named after tickets.

## Releasing the plugin — and one warning you must not "fix"

`plugin.json` deliberately carries **no `version` field**, and it must stay that
way. Verified against the plugin reference: **a version in `plugin.json` wins
over the marketplace entry's**, and setting it pins the plugin so users only get
updates when that field is bumped. Release control belongs in
`.claude-plugin/marketplace.json`, where the org's managed settings point.

**And do not add a `hooks` field to `plugin.json`.** The standard
`hooks/hooks.json` is discovered automatically; referencing it from the manifest
as well registers it twice and fails the **entire plugin load** — the plugin
installs, reports `✘ failed to load` with "Duplicate hooks file detected", and
contributes no skills at all. Confirmed on CLI 2.1.246. `manifest.hooks` is only
for *additional* hook files. This cost a release: 0.2.0 shipped broken.

So `claude plugin validate ./plugins/claudegrill` will **always** print:

```
⚠ version: No version specified. Consider adding a version following semver
```

**That warning is expected and correct. Do not silence it by adding a version to
`plugin.json`** — doing so moves release control to a file nobody bumps, and the
symptom is developers silently running a months-old copy of the skills.

To ship an update: edit, commit, bump `version` in `.claude-plugin/marketplace.json`,
push. With `autoUpdate: true` in the org's `extraKnownMarketplaces`, developers
pick it up within the hour or at next launch. Forget the bump and nobody gets it.

Note also that plugin skills are **namespaced**: installed as a plugin the entry
points are `/claudegrill:verify-fix`, not `/verify-fix`. A clone-installed copy
in `~/.claude/skills` is unnamespaced *and wins over the plugin's copy*, so the
two must not coexist on one machine.

## Where work lives — the three-layer memory

This is the shape of the whole platform, and the reason the suite layer exists.

| Layer | Remembers | Where | Re-checked by |
|---|---|---|---|
| `knowledge.md` | how the product is *meant* to work | product repo | reading it |
| findings ledger `.jsonl` | every confirmed finding, fingerprinted | product repo | reading it |
| `tests/e2e/**` | the bug, frozen as a deterministic assertion | product repo | the runner |
| agent exploration | anything not yet in the three above | — | **an agent, every run** |

**Work moves downward through those layers, never upward.**

Something the agent discovered becomes a spec. Something a spec proved becomes a
line in the knowledge file. Nothing that is already a spec goes back to being
explored — that is what `suite-index.mjs`'s `areas_uncovered` is for, and why
every skill reads it before deriving missions.

A verified finding that does not become a spec is a finding that has to be
rediscovered on every run, by an agent, forever. That is the reason for every
decision in the suite layer.

## Conventions

- **Everything is Node, with no dependencies.** ThemeGrill develops on Windows
  laptops and MacBooks, so nothing may require WSL, Python, a package install, or
  Docker (except the optional `wp-env` engine). Only `node`, `git` and `npx`.
  A new script is `.mjs` in `scripts/`, standard library only. If you find
  yourself wanting a dependency, that is a signal to simplify the script.
- **Windows is a first-class target, not an afterthought.** Concretely: join
  paths with `path.join`, spawn with `shell: true` and `npx.cmd` on `win32`, kill
  process trees with `taskkill /T` rather than a bare PID, create directory links
  as junctions so no elevation is needed, and strip `\r` when parsing files.
- Path resolution: derive locations from `import.meta.url`, and honour
  `THEMEGRILL_QA_HOME` when set. Never assume the working directory.
- Workflows: reusable (`workflow_call`) here, thin callers in product repos.
- Runs are scoped, not exhaustive — path filters, a triage step, draft-PR
  skipping, `cancel-in-progress`, Sonnet by default, Chromium only.
- Comments explain *why*, not *what*. The what is readable from the code.

## Build state

**Verified working**

- `detect-product.mjs` — theme and plugin headers, invocation two directories
  down, Jira key from branch name, pro-companion detection, knowledge-file
  precedence, clean non-zero exit on a non-WordPress directory
- `ingest-docs.mjs --rest` — against a mock built from ColorMag's live API: 11
  categories, correct counts, parent/child labelling, and an article tagged with
  both a parent and a child category filed under the child
- `ingest-testsuite.mjs` — Robot sections/tags/documentation/assertions, Python
  test functions with multiline typed signatures and raw docstrings, area
  derivation, tag facet-vs-feature inventory
- `estimate-cost.mjs` — agrees with the previous implementation to the cent
- `boot-wp.mjs` — Playground auto-mount and blueprint loading confirmed; the
  readiness check correctly *rejects* the 502s Playground emits while failing,
  and prints the blocked-network hint
- `boot-wp.mjs` against a real ColorMag checkout on Windows: mounted correctly,
  `theme-test.json` ran to completion, and the resulting site served the real
  page (confirmed via a cookie-aware request — `<title>QA Test Site …</title>`,
  the blueprint's own `setSiteOptions` value). Two real bugs found and fixed in
  the process — both were Windows/portability bugs, not test-environment
  artifacts:
  - `spawn(npx.cmd, {shell:true})` doesn't auto-quote array args for `.cmd`
    files, so any mount path containing a space (`Local Sites`, `Program
    Files`, …) broke `--path=`. Fixed with a `shellQuote()` helper.
  - `theme-test.json` hardcoded `sidebar-1` (a `_s`-starter-theme convention).
    ColorMag registers `colormag_right_sidebar` etc. and the widget-seed step
    failed outright. Fixed to discover the first registered sidebar at runtime.
- `run-suite.mjs` against a **real Playwright 1.62.1 suite** — a fixture theme
  with a manifest, a two-line config, and specs across two tiers and three
  areas. Confirmed: tier filtering (`fresh` 4, `demo` 2, `all` 6 on that
  fixture), area filtering, the untagged-means-demo rule, all three exit codes
  (0 pass / 1 tests failed / 2 harness broken — install failure, missing runner
  binary, timeout, malformed manifest, no base URL), the one-JSON-line stdout
  contract, and repo-relative attachment paths
- **Playwright's grep semantics, checked rather than assumed** (1.62.1): two
  `--grep` flags do *not* and-together, the second wins — so tier+area uses one
  pattern with two lookaheads, confirmed to intersect correctly.
  `--grep-invert` composes with `--grep`, which is what makes the demo tier
  expressible
- `suite-index.mjs` against the same fixture, including a deliberately mangled
  spec file: it degrades rather than crashing, and its test count agrees
  **exactly** with `playwright test --list` (9 in 3 files)
- `spec-guard.mjs` across six cases: clean tree, source-only, source+spec,
  a second run on the same branch, a non-WordPress git repo, a directory that
  is not a repo, and a missing stdin payload. Silent in every case but
  source-only
- `estimate-cost.mjs` still reproduces its three previous baselines byte for
  byte with no new flags passed
- **`run-suite.mjs` and `suite-index.mjs` against ColorMag's REAL suite**, not the
  fixture. `suite-index.mjs`: 18 spec files, 23 tests, 19 fresh / 4 demo, the
  real Jira guards map (CMAG-734, MZB-742, CMAG-733, …), and clean hygiene —
  zero incomplete docblocks, zero untagged tiers. `run-suite.mjs --tier fresh`:
  19 passed, 1 skipped, exit 0, ~47s against a Local site. The manifest's own
  `command` (a pnpm + `--config=tests/e2e/playwright.config.ts` invocation) and
  the JSON report parse both survived contact, including a config with a setup
  project and a named `colormag` project
- **Area filtering against that real suite**: `--area header` 6, `--area
  header,global` 11 (the OR, not the intersection), full fresh 20
- **The `.env.local` precedence**: base URL resolved from
  `.themegrill-qa/.env.local` with no `--base-url` passed, and the file
  confirmed gitignored in ColorMag
- **`--json` quiet mode**: one line of stdout, **zero bytes of stderr**, the
  runner's own output diverted to a log file. Before the fix it was ~2.5KB of
  Playwright progress going straight into the calling agent's context — `--json`
  was parsed and then never used
- **One live CI run happened**, historically: `wp-core-watch.yml` executed and
  pushed `f6dea3d chore: WordPress 7.1 swept` as `themegrill-qa-bot`. That
  workflow has since been **deleted** — the team runs no scheduled QA — so no
  surviving CI path in this repo has ever run
- **`file-issue.mjs`, every path except the two that write.** Repo resolution in
  all four precedence orders (`--repo` > `suite.json` `issue_repo` >
  `GITHUB_REPOSITORY` > git remote); text and fingerprint search live against
  `themegrill/colormag`; `view` on a real issue, with and without a leading `#`;
  the `--json` contract at **zero bytes of stderr** on every branch; and all four
  refusals — missing `--confirm` (exit 1, `dry_run`, nothing created), unknown
  severity, missing body file, search with no term. `create` and `comment` were
  deliberately not run: opening an issue is outward-facing.

  Two things checked rather than assumed, and both changed the design:
  - **`gh issue create` fails outright on a label that does not exist**, and it
    would fail at the END of a sweep that has already spent its whole budget. The
    labels are created up front instead, and "already exists" is a success.
  - **ColorMag already has an AI triage pipeline filing issues** from support
    conversations, under `bug-report` and `bug-report-triage`. Found by searching
    the live repo, not by reading anything in this codebase. The QA labels are
    deliberately distinct (`automated-qa`, `needs-triage`) so the two sources stay
    tellable apart — a sweep finding and a customer report need different triage.

- **Branch-key extraction across both trackers**, eleven branch shapes: `#310`,
  `issue-88`, `gh-42` and the bare `fix/123-` convention all resolve; `CMAG-741`
  still resolves as a Jira key; `release/4.0.1`, `main` and `chore/update-deps`
  resolve to neither. `fix/2-column-layout` reads as issue 2 — a real ambiguity
  in the bare form, documented at the regex, and harmless because a wrong number
  produces a 404 on lookup rather than a wrong fix.

- **`areasGuarding()` against both key formats**, ten cases: an old Jira key
  matches case-insensitively, `#123` matches a `123` guard and vice versa, `#456`
  matches a `themegrill/colormag#456` guard, and a branch carrying both keys
  finds the areas of both.

- `claude plugin validate` passes on both the plugin and the marketplace
- All YAML and JSON parses; every `.mjs` passes `node --check`

- **`boot-wp.mjs` end to end, on macOS, with the JSON handoff.** Three bugs were
  found and fixed getting here, and the second is the one that had blocked this
  for the whole project:
  - **Mount used the directory basename, not the slug.** `--path` auto-mounts at
    `themes/<basename>`; the blueprint activates `<slug>`. They agree only when
    the checkout directory is named after the product. CI checks out to
    `product/`, so a real `suite.yml` run died on blueprint step #2 with "Theme
    not found". Fixed with `--no-auto-mount` plus an explicit slug-built
    `--mount`, confirmed by booting the real theme from a directory named
    `product` and watching it land at `themes/colormag`.
  - **`waitForServer` could never have succeeded, on any platform.** Playground's
    `--login` makes `/` answer 302 with cookies and `Location: /` — a redirect to
    itself that only terminates once the client sends the cookies back. A bare
    `fetch(url, {redirect:"follow"})` keeps no cookies, so it bounced until
    Node's redirect limit threw and the `catch` swallowed it as "not listening".
    Diagnosed against a live site: cookieless `curl` looped, `curl -L -c jar -b
    jar` returned 200 and 71KB of correct markup from the same server at the same
    moment. **The earlier Windows report was this bug, not a platform issue and
    not the SQLite `lockWholeFile` warnings it was provisionally blamed on.**
    `waitForServer` now carries a cookie jar and follows redirects by hand:
    ready in 664ms against a site the old code polled for 600s and never saw.
  - **The blueprint was not idempotent.** `wp term create` errors with "A term
    with the name provided already exists" on any re-boot of a cached site —
    the common path, since Playground keeps the site directory between boots.
    Replaced with a `term_exists` guard; a second boot now runs clean.

- **A green check meant nothing until now.** A live `suite.yml` run on ColorMag
  PR #297 reported "QA suite — passed, 0 passed · 0 failed · 0s" and a green tick,
  on a product with 20 `@fresh` specs. `ok` was computed as `failed === 0`, which
  is trivially true when nothing ran. **Zero tests is now exit 2**, reported as a
  broken harness. Any required check built on the old behaviour was decorative.

- **Diff-scoped CI**, via `area_paths` in the manifest and `run-suite.mjs
  --since`. Verified against ColorMag's real branch: a source-only CMAG-741 diff
  narrows to `content, header, activation, rtl`; a harness change forces the full
  tier with that stated as the reason; a docs-only diff runs nothing; an unmapped
  source file forces the full tier. The safety rule is that silence costs runner
  time, never coverage.

- **The failure report — `report-suite.mjs`, `lib/diagnose.mjs`, and the evidence
  `run-suite.mjs` used to throw away.** Before this, the PR comment printed a
  path and a title while the JSON it read already carried the error, the
  attachments and the retry count; and `--reporter=json` on the CLI silently
  replaced the product's reporters, so `product/playwright-report/**` — a path
  `suite.yml` had been uploading since it was written — never existed.

  Verified against **ColorMag's real suite on a Local site**, not a fixture:
  - `--reporter=json,html` and `--trace=retain-on-failure` are accepted by
    ColorMag's real config (a pnpm invocation with a setup project and a named
    project). `--tier fresh --area header`: 6 passed, exit 0, and an HTML report
    written where none was written before. **stderr stayed at exactly 0 bytes**,
    so the `--json` cost contract survives.
  - A **real failure with real evidence**, forced by pointing ColorMag's header
    specs at a different local site — no product source touched. Two screenshots
    and a 1.1 MB trace captured, both screenshots inlined into the report, and the
    rendered page shows WordPress rejecting the login, which is the actual cause.
  - All six verdict branches × three formats — pass, fail, `ran_nothing`, no
    manifest, `scope.mode: "none"`, harness-broken — 18 combinations, no throw. A
    *missing* `suite.json` still reports "could not run" rather than crashing.
  - The comment byte budget: a synthetic 40-failure run renders at 58 543 bytes,
    under GitHub's 65 536 ceiling, truncating the failure list while keeping the
    coverage note and the footer.
  - The HTML in **both themes, with zero console errors and zero external
    requests** — checked by intercepting every request, not by reading the source.

  Two things were checked rather than assumed, and one of them corrected the
  design:
  - Playwright supplies `error.location` and `error.snippet` for **assertion**
    failures and **omits both for a bare test timeout**, which has no assertion
    site. Confirmed on 1.62.1 against both shapes. The report falls back to the
    spec's opening line, which is all the old comment ever had.
  - The Expected/Received wording **varies by matcher** — `Expected:` for
    `toBeVisible`, `Expected length:` for `toHaveLength`. The first
    implementation pinned to `Expected:` and silently dropped the diff for every
    other matcher; it now matches a run of consecutive Expected/Received lines.

- **The whole pro licence path, end to end on macOS against real Playground
  boots.** Four things were checked rather than assumed and three of them
  corrected the design:
  - **`WP_ENVIRONMENT_TYPE = "local"` verified from inside the booted site**, not
    inferred from the blueprint step having been written. `tgqa-probe.php`
    reports `wp_get_environment_type()` back over HTTP and `boot-wp.mjs` warns if
    it is anything else.
  - **Playground answers requests while later blueprint steps are still
    applying.** The first probe of a `--with-pro colormag-pro` boot returned
    `active_theme: "colormag"` — the FREE theme — and a probe seconds later,
    against the same running site, correctly said `colormag-pro`. Reporting the
    first answer would have been a value that looks like an observation and is
    actually a race. The blueprint's last step now writes a per-boot token to
    `tgqa_boot_complete` and the probe waits for it; `settled: false` is reported
    explicitly rather than hidden.
  - **`plugins_loaded` is too early for a theme-delivered pro product.** ColorMag
    Pro is a standalone THEME, and a theme's `functions.php` runs on
    `setup_theme`, after `plugins_loaded`. The seeder hooked only there produced
    `pro gate unavailable: FS_ThemeGrill not loaded` with the pro theme correctly
    active. It now tries `plugins_loaded`, `after_setup_theme` and `init` in turn,
    and only the last is allowed to conclude "not attempted".
  - **EDD's `check_license` omits `error` entirely** — confirmed against the real
    wpeverest.com store. The adapter keyed its verdict off `error`, so a `check`
    of a bad key came back "unknown", routing a genuinely invalid licence to the
    harness owner as a suspected store outage. `license` is authoritative now.

  Confirmed working with a deliberately invalid key: seeder staged, mu-plugins
  copied, Freemius reached through `FS_ThemeGrill::freemius()`, `opt_in` attempted
  and correctly rejected, state `invalid`, `pro gate: FALSE`, and
  `run-suite.mjs --pro` refusing with `licence not active — pro features not
  under test (state: invalid; pro gate: FALSE)`, exit 2. Every branch of that
  chain except the `valid` outcome itself.

- **`scan-secrets.mjs` across all three of its checks**, in a throwaway repo: a
  literal key from the environment found in a tracked file and reported REDACTED,
  a structural `sk_…` match, a licence-shaped assignment, and a placeholder
  (`your-key-here`) correctly ignored. `sync-secrets.mjs` fails clearly on an
  unauthenticated `gh`.

- **A real cross-product defect, found by the mechanism this tier exists for.**
  ColorMag free's `header-logo-sizing-regression` spec (the CMAG-650 guard)
  **passes with free ColorMag alone and fails with ColorMag Pro active** —
  reproduced on two independent boots with a passing free-only control.
  Mechanism, cited: `colormag/assets/sass/base/elements/_header_builder.scss:138`
  applies `flex-basis: 30%` only under `&.cm-header-col--has-multiple`, with a
  comment naming the CMAG-650 regression;
  `colormag-pro/assets/sass/base/elements/_header_builder.scss:115` applies it
  **unconditionally**. ColorMag Pro carries the pre-fix version of the rule, so
  the lone-logo squeeze is still live there. This is exactly the "installing pro
  breaks a free feature" class, and nothing but the `free-with-pro` job could
  have found it.

- **The product's own pro gate returning TRUE on a real licensed site**, which
  every other part of the pro tier assumes and none had observed. Against
  `test-colormag.local` with ColorMag Pro active and its licence activated by
  hand in wp-admin, the probe answered `pro: {checked: true, active: true,
  expression: "FS_ThemeGrill::freemius()->can_use_premium_code()"}`.

  It also corrected the gate. That same response carried `license: null` —
  `tgqa_license_state` is written only by the seeder, so a site licensed by hand
  has none, and the old rule (`state !== "valid"` → refuse) would have rejected
  the one site a developer verifying a pro fix actually has. The product's own
  gate now outranks that bookkeeping, which is a stronger check rather than a
  weaker one: it asks the product instead of trusting a file we wrote.

- **`run-suite.mjs` installing the probe itself** on a local site it did not
  boot, deriving `wp-content/mu-plugins` from the product root and `pro_check`
  from the registry. Verified on the real site: auto-install, gate pass
  (`pro_gate: true` with `state: "not attempted"`), removal of every file it
  wrote on both the success and the `cannotRun` path, `TGQA_KEEP_PROBE` holding
  them, a remote base URL refused rather than written to, and an unresolvable
  gate (`--pro zakra-pro`) still refusing with `FS_ZakraTheme not loaded`.

- **The first real `pro-suite.yml` run, and the two bugs it exposed.** It failed
  with `licence state: not attempted · product pro gate: unknown`, which reads
  exactly like a bad licence key and was not one — the secret was set and valid.
  Both signals meant the same thing: `FS_ThemeGrill` was never defined in the
  booted site.

  The cause was a **git submodule**. `colormag-pro/freemius` is a gitlink (mode
  160000) pointing at the public `Freemius/wordpress-sdk`, and no workflow passed
  `submodules: recursive` to `actions/checkout`. The directory was therefore
  empty in CI, and the failure is silent **by design**:
  `FS_ThemeGrill::init()` guards the require with `file_exists`, adds an
  `admin_notices` callback nobody sees, and returns null. So the theme activated,
  the class existed, `freemius()` existed — and returned null. All three
  checkouts now use `submodules: recursive`.

  A first diagnosis blamed `vendor/` and `composer install`, which every product
  also gitignores and no workflow ran. That was a real gap and both workflows now
  install PHP dependencies — but it was **not** this bug: `FS_ThemeGrill` is
  declared in the theme's own `functions.php`, not in the Composer package.

  The second bug is why it cost a round trip: `pro-suite.yml`'s verify step
  tested `licensed != "valid"` and nothing else, so it reported "check the store
  and the secret" for a failure that had nothing to do with either. It now
  separates four outcomes — probe silent, gate TRUE, gate FALSE, gate
  unevaluable — and the product's own gate outranks the seeder's bookkeeping,
  matching `run-suite.mjs`. All six branches tested against synthetic
  `boot.json` fixtures, including "licence valid but gate unevaluable", which
  passes with a warning rather than failing.

  The third bug was the one that made the second round trip necessary: the probe
  knew the answer all along — `pro.reason` said `no Freemius instance` — and
  `boot-wp.mjs` threw it away instead of putting it in `boot.json`. It is now
  carried through as `probe.pro_reason` and printed in the failure summary. A
  diagnostic that reports *that* something failed without *why* is worth very
  little; this one cost two runs.

- **The pro CI tier running end to end.** After the submodule fix, run #4 on
  colormag-pro reported `free-with-pro` **passed** (6m18s) and `unlicensed`
  **passed** (2m49s) — the first genuinely meaningful green CI jobs this repo has
  produced. Diff scoping and dependency caching both worked: the scope resolved
  to 7 areas from 51 changed files, with the 9 unmapped files listed in the
  summary.

  `pro` still fails, and for the reason SETUP-COLORMAG.md already documents about
  the free tier: **the specs are too slow on Playground.** 18 `@pro` specs
  exceeded the 8-minute run ceiling. The measured penalty is 47s local vs 291s on
  Playground for the free tier, and CLAUDE.md's own record says seven Customizer
  specs time out on 20s `wp.customize.state("saved")` waits under WASM PHP. Pro's
  specs concentrate in the same areas and have never been validated there.

  That failure was also **undiagnosable**: a whole-run ceiling kills the process
  tree and reports nothing, so the log said time ran out and not which spec ate
  it. `run-suite.mjs` now takes `--test-timeout-ms` (a ceiling on ONE test) and
  `--max-failures`, both wired into the workflows at 90s and 5. A hanging spec
  now fails and is named in the report instead of killing the run. Verified
  against ColorMag Pro's real suite: with a 1.5s ceiling the run finished in 3.4s
  with the offending test named, rather than hanging.

- **The `synchronize` drift that actually showed up on a bill — and why it
  costs $0 now regardless of which caller drifts.** `qa-pro.yml` in
  `user-registration-pro` re-added `synchronize` to `on.pull_request.types`,
  which both `suite.yml` and `pro-suite.yml` explicitly document callers must
  drop. Every push to release PR #1572 re-ran the full pro suite — 15+ full
  runs in two days, themegrill org Actions billing going from $0/day to
  ~$5.4/day. Found via the org bill, not via anything in this repo, and
  reported as [claudegrill#5](https://github.com/themegrill/claudegrill/issues/5).
  The repo's own file was already hand-fixed 12 minutes after the issue was
  filed; what was still missing was anything that stops it recurring, since
  `qa-pro.yml`/`qa-suite.yml` are copied into each product repo individually
  with no central version lock — two repos had already disagreed on this exact
  line before this fix.

  Two changes, checked against real fixtures and the three live callers:
  - **A cost backstop in the reusable workflows themselves**, not just the
    callers. `suite.yml`'s `suite` job and `pro-suite.yml`'s `gate` job now
    allow-list `pull_request` events to `opened`/`reopened`/`ready_for_review`
    in their job-level `if:`; anything else (`synchronize` included) is a
    skipped job — $0, no runner started — regardless of what any caller's own
    `on:` block says. This is centralised on purpose: it protects every
    current and future pro repo without needing every copy of the caller file
    to be correct.
  - **`setup-product.mjs check-workflow`**, a new read-only action: reads an
    existing `qa-pro.yml`/`qa-suite.yml`, strips comment lines (the header
    prose itself contains the string `pull_request_target` as a warning, which
    a naive substring scan flagged as the violation — caught by testing against
    the templates themselves, not assumed), and flags `synchronize` in
    `pull_request.types` or any use of `pull_request_target`. Verified against
    five fixtures (clean `qa-suite.yml`, clean `qa-pro.yml`, both with
    `synchronize` added, and one with `pull_request_target`) plus a live pull of
    all three real pro-repo callers (colormag-pro, user-registration-pro,
    zakra-pro) — all three report `clean: true` today. This is Option A from
    the issue: drift found on request, before a bill, rather than after one.

  Not done: Option D (surfacing runner-minutes somewhere more visible than the
  org billing page) — the per-job "Report elapsed minutes" step already
  reports to the run summary, but nothing rolls that up across runs or repos.

- **boot-wp.mjs's own downloads were invisible and uncached, on top of
  everything the existing pnpm/Playwright cache already covers — found by
  reading a real `npx` install on this machine, not by guessing.** The
  existing cache step only ever covered the PRODUCT's dependencies. What
  `npx --yes @wp-playground/cli@latest` pulls in on a cold runner was never
  measured until now:
  - `@php-wasm/*`, which the CLI bundles PHP.wasm binaries for every supported
    PHP version through, is **~300MB** on disk — measured directly (`du -sh`
    across every `.wasm` file under a real `@wp-playground` install), not
    estimated.
  - Playground has its OWN persistent download cache, `~/.wordpress-playground`
    — found by reading `@wp-playground/cli` v3.1.53's source (`We()`: `existsSync(n)
    || download(...)`, keyed on `<version>.zip`) and then confirmed on disk: a
    real `7.1.zip` (37MB) sitting there from a previous local boot. On a
    developer's machine this already makes every boot after the first free;
    on a GitHub Actions runner, which starts empty every job, it has never
    once been reused.
  - `~/.wordpress-playground/sites/<hash>` is a THIRD thing living at that same
    path and must NOT be cached: it is the extracted, booted WordPress tree
    itself, keyed by mount config and reused across boots with the same key —
    the exact mechanism behind the blueprint-idempotency bug recorded above
    (`wp term create` failing "already exists" on a second boot of a cached
    site). Caching it in CI would let a stale site from one PR's run leak into
    another's, which is the opposite of what a disposable boot is for.
    Confirmed by inspecting real `sites/` entries on disk: full `wp-admin`/
    `wp-includes`/`wp-config.php` trees, not download artefacts.

  Two changes:
  - `@wp-playground/cli` is now pinned (`3.1.53`) instead of `@latest`, for the
    same reason `@playwright/test` is pinned elsewhere in this repo: `@latest`
    means CI silently starts running a different Playground release the day
    one ships, and it is also what makes a cache key meaningless — a key
    cannot promise it matches what was actually resolved when the resolution
    itself floats.
  - Both workflows gained a second `actions/cache` step, keyed on
    `boot-wp.mjs`'s own hash rather than the product's lockfile (a different
    invalidation lifecycle), covering `~/.npm/_cacache` and
    `~/.wordpress-playground` with `sites/` excluded via a `!` glob.

  **Not verified**: no live CI run has happened, so the cache-hit path — a
  second run reusing what a first run saved — is unproven. What IS verified:
  the pinned version resolves and runs via `npx` (confirmed locally), both
  workflow files parse, and every path/exclusion above was read from real
  source and real directories on disk, not assumed. The `!` exclusion glob
  inside a multi-line `path:` is a documented `@actions/glob` pattern but has
  not been observed working inside an actual `actions/cache` run in this repo.

- **Three faults in this repo's own cost controls, found by them failing.**
  Worth recording because each one turned a diagnosable failure into an opaque
  one:
  - **Two ceilings that contradicted each other.** `max_failures 5` x
    `test_timeout_ms 90s` = 450s against a 480s run ceiling, leaving 30s for
    passing specs — so `--max-failures` could essentially never stop a run before
    the wall did. Rebalanced to 3 x 45s (135s, 345s of headroom), and
    `run-suite.mjs` now warns when the product of the two crowds the run ceiling.
  - **`say()` is a no-op under `--json`,** which is the only mode CI uses. The
    warning above was therefore invisible in the one place it mattered. Anything
    a caller must act on now travels in the JSON as `warnings[]`.
  - **A killed run reported nothing.** Playwright writes its JSON report only at
    the end, so a timeout produced "time ran out" and no more — while its `list`
    reporter had been streaming per-spec progress into the log the whole time.
    The timeout path now reads that tail and names `last_spec`, the spec that was
    still running when the kill arrived.

- **`--engine wp-env` cannot run the pro tier, and must not be offered as the
  fix for Playground's slowness.** The wp-env branch of `boot-wp.mjs` ignores
  `proMounts` entirely, never calls `stageMuPlugins()`, and emits no `probe_url`,
  no `licensed` and no `probe` object. Switching `pro-suite.yml` to it would fail
  at "Verify the licence resolved" with `pro code not loaded`, because there
  would be no probe to ask. Teaching that branch to mount pro and stage the
  mu-plugins is real work and is the prerequisite for any escape from
  Playground's 6.2x penalty.

- **Why the pro job kept hitting its ceiling — the arithmetic, not a guess.**
  18 `@pro` specs run strictly serially (`workers: 1`, forced by the shared
  `theme_mods` row) against an environment measured at 6.2x native. That is ~6
  minutes of irreducible work against an 8-minute ceiling, and the ceiling also
  contained a **redundant `pnpm install`**: the workflow's own step runs the
  manifest's install command, and `--install` then made `run-suite.mjs` run it
  again inside the timed window. `--install` is gone from both workflows.

  The three-job matrix also paid ~2m10s of fixed setup three times for **two**
  real environments — `pro` and `free-with-pro` boot identically, only
  `unlicensed` differs. `run_unlicensed` now defaults to **false**: it spent
  2m49s to run one spec, nearly all of it setup.

- **Why ColorMag Pro's specs cost ~60s each, measured from a real run's log.**
  Not hanging, not failing — eight specs completed and every one PASSED, at
  1.0-1.1m apiece. Each does: seed 3-5 posts with a featured image over REST,
  `customizer.open()`, `publishControls()` (click #save, await admin-ajax, await
  `saved` state), load the front end, assert — and then teardown **re-opens the
  Customizer and republishes to restore**, so every test pays that round trip
  TWICE. `grid-columns.spec.ts` repeats the whole cycle three times to vary one
  integer.

  `--test-timeout-ms` cannot cap this: every one of those specs calls
  `test.setTimeout(120_000)` in its body, and a body-level setTimeout always
  beats the CLI `--timeout`. There is no flag that overrides it, so the per-test
  ceiling is best-effort and a spec can opt out.

- **`tgqa-theme-mod.php`, and the constraint it had to respect.** ColorMag free
  snapshots theme mods by shelling out to `mysql`; pro's config documents that
  this cannot work on Playground (PHP-WASM, SQLite, no mysql binary) and is
  exactly why its fixture restores through the Customizer UI instead. HTTP is the
  one channel every engine has, so the new mu-plugin gets the fast path back
  without giving up Playground. Verified against the real site: read **52ms**,
  set-with-previous **23ms**, against a Customizer load+publish of roughly thirty
  seconds. The absent sentinel round-trips correctly, so a restore removes a key
  that never existed rather than leaving a row that would shadow
  `get_theme_mod()`'s default. Staged by `boot-wp.mjs` and installed by
  `run-suite.mjs` alongside the probe, sharing its token.

  It does **not** replace Customizer specs. The `*-three-way` specs assert that
  control, preview and front end agree — there the round trip IS the subject.

- **The fast path proved on a real spec.** `grid-columns.spec.ts` rewritten to
  set theme mods over `tgqa-theme-mod.php` instead of driving the Customizer.
  Same seeding, same assertions, `test.setTimeout(120_000)` removed because the
  reprieve was only ever for the round trip. Like-for-like on the same site:
  **41.5s -> 10.5s, 6/6 passing both ways** — 4x. At the measured 6.2x Playground
  penalty that is ~4.3 min -> ~1.1 min in CI, and projects the whole pro tier
  from ~14 min to ~3.5, inside its 8-minute ceiling.

  Two bugs surfaced on the way, both worth keeping in mind:
  - `resolvedProbeUrl` was captured BEFORE `installProbe()` could set it, so the
    URL was always null on precisely the local path the fast lane serves.
  - `env.ts`'s `licenceState()` carried the same fault `run-suite.mjs` had:
    `state === 'valid' && gate.active` demands the seeder's bookkeeping, which a
    site licensed by hand in wp-admin never has. It now asks the product's own
    gate first and falls back to the licence row only when the gate cannot be
    evaluated. A gate reporting FALSE still fails, always.

- **Four spec files converted to the fast path, measured.** `grid-columns`,
  `blog-layout-image-position`, `excerpt-length-and-read-more` and
  `transparent-header` now set theme mods over HTTP instead of driving the
  Customizer. Full `@pro` set on the local site: **20/21 passing in 82.4s**,
  3.9s/test. The one failure — "Blog Layout 1 Style 2 mirrors it" — was checked
  against the ORIGINAL file and fails identically there, so it is pre-existing
  and not caused by the conversion. Projected on Playground: ~24s/test, so a
  12-test scoped CI run is ~4.8 min against an 8-minute ceiling.

  Only the proven shape was converted — `customizer.open()` immediately followed
  by `publishControls()`. Four files use `open({ control })` + `publishControl()`
  instead (`scroll-to-top`, `breadcrumb`, `reading-progress-bar`,
  `dynamic-css-empty-declarations`); passing a control id to `open()` plausibly
  asserts that the control EXISTS in the Customizer UI, and converting them
  blindly would delete that check silently. They need reading individually.

- **`progressFromLog` undercounted every slow test.** Playwright prints `(1.1m)`
  for anything over a minute and the duration regex matched only `ms|s`, so the
  timeout that had completed eight tests reported "got through 2". Minutes are
  now parsed.

- **The Customizer teardown was half the pro tier's cost, and it is gone.**
  `pro.ts`'s `customizer` fixture restored by re-opening the Customizer and
  republishing, so every Customizer spec paid the round trip TWICE. That is why
  `reading-progress-bar` burned 90s against a 45s ceiling in CI: 45s for the
  test, 45s more tearing down. It now snapshots the mods over
  `tgqa-theme-mod.php` before the first publish and posts them back in one
  request, **verified by reading them back** and falling through to the
  Customizer path if the read-back disagrees or the endpoint is absent.
  Measured on the real site: full `@pro` tier **82.4s → 66s** from the teardown
  alone, zero fallbacks.

- **`color-switcher.spec.ts` converted, and proved by mutation.** It was one of
  the two CI failures. Both its publishes were `publishControls()` — the shape
  already proven convertible — so placement now goes over HTTP: **63.7s and
  failing in CI, 7.2s locally before, 1.2s after.** The Customizer's ability to
  save `colormag_header_builder` is still covered by `off-canvas-drawer` and
  `off-canvas-escape-after-search`, which drive the same setting through the UI.
  Proved it can still fail: with the placement mutated to `[]` it fails on the
  **assertion** ("must render its checkbox"), not a timeout, and passes when
  restored. Full tier after both changes: **21 tests, 20 passed, 55.2s**, the one
  failure being the pre-existing Style 2 layout bug, which also fails locally.

- **`themeMod.get()`**, because a nested setting has to be read before it can be
  modified — `colormag_header_builder` holds every header element's placement at
  once and writing a fragment wipes the rest. Returns `null` for a mod with no
  row rather than inventing a default.

- **Spec-level PR scoping — `run-suite.mjs --spec`.** Area scoping over-selects:
  PR #303 changed 28 files, mapped to 4 areas, and ran **18 tests** — while
  `pr-scope.mjs` had already computed the 6 spec files the diff touched and
  **both workflows threw that list away**, writing only `run`/`areas`/`ok`/
  `reason` to `GITHUB_OUTPUT`. `--spec` takes repo-relative paths as escaped
  positional Playwright filters and **composes with `--tier` and `--pro`**
  (unlike `--grep`, which replaces them). Verified against ColorMag Pro's real
  config: exactly the named files run, the `setup` project still runs so
  `storageState` still exists, and a stale path reports `ran_nothing` (exit 2)
  rather than passing on zero tests.

- **`pr-scope.mjs` now recommends a `mode`, and refuses to narrow when it must
  not.** `mode: "specs"` requires BOTH that the diff changed spec files — a
  source-only diff falls back to areas, or a fix pushed without a spec would run
  nothing — AND that no harness file changed, since a changed fixture can break
  any spec. All five branches exercised in a throwaway repo: source+spec →
  specs, +harness → areas, source-only → areas, spec-only → specs, docs-only →
  nothing. Against the real PR #303 branch it correctly answers **`areas`**,
  because that diff touches `tests/e2e/fixtures/`.

  `scope: specs` is opt-in on both workflows and defaults off. The trade is
  stated in the input's own description and printed in the run summary on every
  narrowed run: a spec in a touched area that the branch did not edit does not
  run. Both workflows' embedded summary scripts were extracted and run against
  fixtures for all four branches, including "pr-scope said specs but the caller
  asked for changed", which must fall back to areas — it does.

- **The run ceiling is 30 minutes and the job ceiling is 40.** `timeout_ms`
  480000 → 1800000 on both workflows; `timeout-minutes` 15 → 40 on both run jobs.
  The two must never be equal: the job ceiling kills the process tree and reports
  nothing, while `run-suite.mjs`'s own ceiling stops the run and still names the
  spec that was executing. Equal ceilings race, and the useless one can win —
  which is exactly what made the first pro run undiagnosable.

  This reverses an earlier deliberate constraint, at the team's instruction. The
  reasoning behind that constraint still holds and is worth keeping in view:
  minutes are metered per minute USED, so a raised ceiling costs nothing until a
  run needs it — but a ceiling high enough to hide a runaway stops reporting one.
  The scoping work above is what keeps ordinary runs at a few minutes; the
  ceiling is now only a backstop.

  **`test_timeout_ms` was deliberately NOT raised.** The CI failures never
  reached it: `color-switcher` died on the fixture's hard-coded 30s
  `wp.customize.state('saved')` wait, which no CLI flag reaches, and several
  specs call `test.setTimeout()` in their body, which always beats `--timeout`.
  Raising it makes a hang cost more without making anything pass. The
  `3 × 45s = 135s` rebalance recorded earlier is now moot rather than wrong:
  headroom went from 345s to 1665s.

- **The PR comment rewritten for a reader, not a runner.** It led with
  `Expected: true / Received: false` about a misplaced image, and with "the
  product did something different from what the spec asserts" — true of every
  failure, useful for none. Playwright's error text is two things joined: the
  sentence the SPEC AUTHOR wrote into the assertion, then the matcher's own
  output. `plainProblem()` takes the first and splits it into **What should
  happen** / **What happened instead**; timeouts, which have no assertion site
  and so no message, are rendered as "ran out of time after 45 seconds" rather
  than a stack. Diagnosis lines, the raw matcher output and the code frame moved
  into a collapsed *Technical detail*; the coverage breakdown left the comment
  entirely for `qa-report.html`, and the download moved to the bottom.

  One bug found by rendering it: the stack-frame stripper was `/\s+at\s+[^\n]*$/`,
  which matched the word "at" in prose and silently ate the rest of the author's
  sentence — "…beside the text at 1440px. Measured image y=277…" rendered as
  "…beside the text", losing the condition AND the measurement. It is now
  line-anchored and requires a `:line:col`. All five verdict branches x three
  formats re-rendered without throwing, against the real failing run's own JSON.

  GitHub serves artifacts only as `.zip` and will not render an HTML file
  attached to a comment, so the readable report cannot be linked directly. That
  is why the comment now carries the explanation itself and the archive is the
  deep dive rather than the destination.

- **The free product repo is not always public, and `pro-suite.yml` assumed it
  was.** Both zakra-pro jobs (run 33743814030) died in 1m3s at "Retrieving the
  default branch name" with `Not Found — .../repos#get-a-repository`, read from
  the run log: the step is the FREE checkout, not the pro one and not the
  reusable workflow. `themegrill/zakra` is **private** (ColorMag is not), the
  step passed no `token:`, and `secrets.GITHUB_TOKEN` reaches only the
  repository it runs in. With `ref` empty, checkout asks the API for the default
  branch first, so the 404 arrives before any clone and names neither repo.

  GitHub's own suggested fix — a `permissions:` block — is wrong and worth
  recording as wrong: permissions widen a token **within** its repository and
  never across repositories. The free checkout now takes
  `QA_REPO_TOKEN || GITHUB_TOKEN`, and a preflight step ahead of it says which
  of the two cases it is (token absent vs. token present but insufficient)
  instead of leaving a 404 that reads like a missing workflow. `QA_REPO_TOKEN`
  therefore now exists for the *free product* repo; claudegrill being public
  had made its original purpose moot.

- **Magazine Blocks Pro and BlockArt Blocks Pro, and the FOURTH `pro_check`
  shape they needed.** Both publish their Freemius instance as a plain global
  function — `magazine_blocks_pro_freemius()`, `blockart_pro_freemius()` — not
  the `Class::method` accessor ColorMag and Zakra use. Before this, both rows
  fell through every pattern in the two mu-plugins to "no recognised pro_check
  expression", the gate reported unevaluable, and `pro-suite.yml` **passes an
  unevaluable gate with a warning** when the licence resolved. A `@pro` run that
  never checked its licence looks exactly like one that did — invariant 8b
  defeated by a config shape nobody had matched.

  Ten cases run against both mu-plugins with a stubbed Freemius: gate TRUE, gate
  FALSE, accessor returning `false`, accessor returning `null`, undefined
  function, and the three pre-existing shapes still matching unchanged. The
  `is_object()` guard was **proved load-bearing by mutation**: removed, an
  accessor that returns `false` fatals on `false->can_use_premium_code()` inside
  the probe endpoint — so the probe would 500 and CI would report "the probe did
  not answer", the least legible failure the pro tier has. Both accessors really
  can return `false`: each catches `Freemius_Exception` and caches it in a global.

- **`activate_plugin()`'s error is no longer discarded, because these two
  products are the first that can trigger it.** Both declare `Requires
  Plugins`, and since WordPress 6.5 activation is refused with a
  `plugin_missing_dependencies` WP_Error when the named free plugin is inactive.
  The blueprint step threw that return value away, so the pro plugin was simply
  absent and the only downstream symptom was a pro gate reading FALSE — which is
  precisely what a bad licence key looks like, and the same misdirection the
  Freemius-submodule bug cost two CI rounds to. It is now recorded per mount in
  `tgqa_pro_activation`, reported by the probe, carried into `boot.json`, and
  `pro-suite.yml` has a fifth verify branch that names it ahead of both licence
  diagnoses.

  Verified by lifting the generated PHP out of `boot-wp.mjs` and running it
  against a stubbed WordPress — the string-building in the file, not a copy of
  it: refusal recorded, success recorded, no-plugin-header recorded, and the
  header scan picking `blockart-pro.php` over a headerless `uninstall.php` in a
  directory named `blockart-blocks-pro`, which is the case that would have
  silently failed to activate under the old `<slug>/<slug>.php` derivation. The
  verify step was extracted from the workflow and run against eight synthetic
  `boot.json` fixtures, including the ordering rule that a gate reporting TRUE
  still outranks an activation error.

- **The licence fan-out matches the registry exactly.** All seven `key_env`
  values in `licenses.json` have a line in `pro-suite.yml`, with nothing extra —
  checked mechanically rather than by eye, since that list is hand-maintained and
  a missing row presents as a product that cannot licence anything.

**Not verified**

- **The comment-only, QA-led flow.** Developers write no specs; QA run `write-spec`
  and ask for the suite with `@claudegrill suite`. Changed together: both
  reusable workflows skip every `pull_request` event in the job `if`, a new
  `require_spec` input (default false) turns the no-spec refusal off, the caller
  templates drop `pull_request`, `write-spec` takes context -> asks -> diffs
  against the base, `verify-fix` and `write-fix` stop invoking `write-spec`, and
  the `spec-guard` Stop hook is unregistered. Only parsing and the
  `check-workflow` fixtures were exercised. No live run has happened, so three
  things are assumptions: that the job `if` skips a `pull_request` event as
  intended, that `write-spec`'s ask-then-fallback behaves as written, and that
  `claude plugin` loads a `hooks.json` with an empty `hooks` object (validate
  passed). Callers pinned to an older claudegrill ref keep the old behaviour
  until bumped.
- **`@claudegrill suite` — the comment trigger on `suite.yml` and
  `pro-suite.yml`.** Both shipped callers dropped `synchronize` to stop a full
  boot per push, so both suites now run when a PR opens and again on that one
  command. Each workflow resolves the PR itself: a comment payload has no head
  SHA or base branch, and checkout would otherwise test the default branch.
  Each refuses fork PRs, because a comment run holds secrets, the licence key
  included. In `pro-suite.yml` the `gate` job resolves the PR once and passes
  the result to the matrix as job outputs, and a separate `answer` job reacts
  once for all modes. The new shell steps were lifted from the YAML and run
  against a stubbed `gh`. Nothing has run live, so four things are still
  assumptions:
  - the job-level `if` gates
  - reactions working with only `pull-requests: write`
  - `author_association` reading `MEMBER` for someone whose org membership is
    private
  - a matrix job's outputs reaching `answer` from whichever leg reports them
  Existing product callers are not rewritten, because `setup-product.mjs`
  skips an existing workflow unless `--force`.

- **Magazine Blocks Pro and BlockArt Blocks Pro have never been booted.** Every
  claim above is from source reading plus stubbed harnesses; no site has mounted
  either plugin. Neither can be booted alone — `Requires Plugins` means a
  free-caller boot dies on activation — so the first real run has to be
  `pro-suite.yml` with the free plugin checked out alongside. `composer install`
  in the pro checkout is a hard prerequisite for Magazine Blocks Pro (Freemius
  arrives via Composer, and `magazine-blocks-pro.php:33` requires
  `vendor/autoload.php` unconditionally).

- **`scope: specs` in a real run.** Every piece is proved locally and the
  workflows parse, but no CI run has used it: the callers still pin an older
  claudegrill SHA and neither passes `scope: specs`.
- **Whether the remaining nine Customizer-driving specs fit the ceiling.** Three
  are `*-three-way` and must keep the round trip — it is their subject. The
  other six (`breadcrumb`, `reading-progress-bar`, `scroll-to-top`,
  `dynamic-css-empty-declarations`, and the two `off-canvas` ones) still pay one
  ~30s publish each on Playground against the fixture's hard-coded 30s wait, so
  they remain marginal there. Note also that the Playground penalty is NOT all
  Customizer: `grid-columns` is already on the fast path and still costs ~22s per
  test in CI against 1.8s locally, which is seeding and page loads under WASM.

- **`license.mjs check-all` against the stores with real keys.** The product-side
  half of the `valid` branch is now proved (see the probe result under Verified),
  but the store-side half — EDD and Freemius answering `valid` for a real key —
  still has not run.
- **Anything about Everest Forms Pro.** Its repo is not on any machine used here;
  the registry row is deliberately incomplete and `license.mjs` refuses to act on
  it. See PRO.md §1.
- **Zakra Pro and User Registration Pro mounted and booted.** Only ColorMag Pro
  was exercised end to end. Zakra Pro is the interesting one: a companion PLUGIN
  to a free THEME, so the free theme must stay active alongside it — a mounting
  shape nothing has tested.
- **Every pro CI path.** `pro-suite.yml` parses and every command in it has been
  run by hand, but no run has happened. It no longer needs a GitHub App (see
  PRO.md §4.3), and with claudegrill public the cross-repo checkout blocker is
  gone too, so the only thing left is to let it run.
- **`sync-secrets.mjs --confirm` against real repos**, and `--audit` against
  them. Only the unauthenticated-`gh` failure path has been exercised.
- **The `@unlicensed` job.** The spec is written and the workflow mode exists;
  no run has booted pro without `--license` and executed it.
- **Reliable Playground readiness detection on Windows.** The site above
  genuinely works, but `waitForServer()`'s own polling never once got a
  qualifying response across 600 one-second attempts (600s budget), seeing
  `502` on its very last check — while a manual cookie-aware request against
  the same running site, around the same time, got a clean `200`. Playground
  reports "Ready! … (6 workers)"; the log also carries repeated
  `lockWholeFile: unlock failed` warnings against the SQLite database files,
  which is the likely link — worker-level inconsistency, not overall
  slowness. `@wp-playground/cli --help` exposes no worker-count flag to
  reduce that contention, so there's no client-side knob to pull from
  `boot-wp.mjs`. Raising the timeout (180s → 600s, both confirmed too short at
  least once) does not fix this — it's not a matter of waiting longer.
  Next step if this keeps blocking real use: reproduce against
  `@wp-playground/cli` directly (no wrapper) to confirm it's upstream, and
  either file it there or fall back to `--engine wp-env` by default on
  Windows.
- **The report's CI wiring.** `suite.yml` now generates `qa-report.html`, uploads
  it, and passes `steps.upload.outputs.artifact-url` into the comment — which is
  why the upload step moved *above* the comment step. Every command in those
  steps has been run by hand against a mocked-up CI workspace, and the workflow
  parses; but the artifact URL is a value only a real run produces, so **the
  link in the comment is unproven** until the checkout blocker below is lifted.
  If `artifact-url` ever arrives empty the comment degrades to naming the run
  instead, which is handled but also untested.

- **A green CI run.** `pro-suite.yml` HAS now run live on colormag-pro
  (run 99464739372) and failed at licence verification. Root cause found and
  fixed, see Verified below; a passing run has still not happened.
  `suite.yml`, `pr-qa.yml` and `pr-command.yml` have not run at all, and there is a known
  blocker in front of them: **`claudegrill` is a private repo and
  `secrets.GITHUB_TOKEN` cannot check it out from another repository.** Every
  reusable workflow's "Check out shared QA tooling" step fails with a 404 that
  reads as if the repo does not exist. They now take an optional
  `QA_REPO_TOKEN`; that it works is untested. Two org-level settings also have to
  be right — the token itself, and claudegrill's Settings > Actions > Access
  allowing organisation repos to call its reusable workflows. Making the repo
  public removes all of it, and also removes the per-developer git-access
  requirement for the plugin install.
- **ColorMag's `@fresh` tier does not actually pass on a clean Playground site.**
  This is the finding that matters most right now. Against the developer's Local
  site: 19 passed, 1 skipped. Against a freshly booted Playground site with the
  same specs: **11 passed, 9 failed**. The failures are not random — they cluster:
  - seven Customizer specs time out on `page.waitForFunction` after 20s, waiting
    on `wp.customize.state("saved")`. Playground runs the Customizer's React app
    under WASM PHP and it is slower than the wait allows
  - the roles spec fails at `rest_cookie_invalid_nonce` creating its subscriber
  - the mobile-menu spec cannot find its "Dropdown Parent" link, because the
    blueprint seeds a different menu than the Local site has
  - the CMAG-741 spec exceeds its 120s test timeout

  So those specs are tagged `@fresh` but were validated against a Local site with
  content. Under `SUITE.md` §2 that tag is a promise they do not keep, and CI
  would be red on all nine. Either the blueprint has to seed what they need, the
  Customizer waits have to tolerate WASM speeds, or those specs are `@demo` and
  the fresh tier is much smaller than it looks. **Do not turn on the required
  check until this is resolved** — a required check that is red on arrival is one
  nobody ever turns green.

- **The feature layer — `suite-index.mjs`'s `features`, `features_by_area` and
  `feature_hygiene`, plus rule 11 and the `write-spec` rewrite around them.**
  Checked against ColorMag's REAL 18-file suite rather than a fixture: all 19
  pre-existing payload fields byte-identical to the previous version, stderr
  identical, and the scenario count summing exactly to `tests` (23). The four
  `write-spec` decision branches were walked on that real data — REUSE found the
  Escape-key scenario by behaviour and the `guards` map agreed; ADD identified the
  padding spec as the owner with no viewport scenario in it; NEW FILE fell out of
  `features_by_area.widgets` being empty on a declared, uncovered area; NONE has no
  target by construction.

  Eleven assertions against a purpose-built fixture theme, including the cases
  that would have been silent: a **mangled** spec file and a **zero-byte** one both
  still appear as features with empty `scenarios` (answering "which spec owns
  this?" with "none" because a file failed to parse is exactly when an agent
  writes a duplicate), `fresh` per feature excluding `fixme` and `@demo`, one
  scenario carrying two keys, and an issue-named file flagged while a
  behaviour-named one is not.

  The index also reported the drift the rule exists for, unprompted: **17 of
  ColorMag's 18 spec files hold a single scenario**, and `header-logo-sizing-regression`
  is flagged as issue-named. ColorMag's only `@footer` spec is `@demo`, so that
  area has no CI coverage at all — consistent with `fresh_by_area`, which omits it.

- **`spec-equivalence.mjs`, the gate `rewrite-spec` depends on.** Seven cases in a
  throwaway fixture, each a way a migration loses coverage while the suite stays
  green: a `@guards` key dropped during a merge, a scenario left behind, a
  scenario demoted out of `@fresh`, a scenario turned `fixme`, an area left with
  no runnable coverage, plus the clean migration (3 files -> 2, nothing lost) and
  a declared merge. All three error exits (no suite, missing baseline, bad flag)
  and `--json` at **zero bytes of stderr**.

  `--merged` exists because of a failure the first version had: a legitimate merge
  could never go green, which trains a reader to ignore the gate. It now passes
  only when the migration NAMES the title it folded away — and a `--merged` flag
  naming a title that did not disappear is reported rather than accepted, since a
  flag copied from a previous run is how a real loss gets waved past. Verified
  that a declared merge still fails if a key went with it.

- **`rewrite-spec`, and what the plugin's skill list costs.** The surface was cut
  to four skills and then restored at the team's instruction, so the net change is
  one addition: `rewrite-spec`, the migration entry point. Worth keeping from the
  exercise, because it is measured rather than guessed —
  `claude plugin details claudegrill@themegrill` prints a component inventory and a
  token projection, and on the installed 1.5.0 copy nine skills cost **~695
  always-on tokens in every session**, of which `wp-coding-standards` alone is
  **~320**: it carries the longest description in the plugin, which is what makes
  it a good trigger and an expensive thing to keep loaded. If that always-on cost
  ever needs cutting, that single skill is where nearly half of it is, and the
  cheapest version is to make it a document `write-fix` reads rather than a skill —
  but note `write-fix` Step 0 invokes it **by name**, so moving the file without
  repointing Step 0 breaks the one skill that writes product source.

  The same command is how to check what is actually loaded after an auto-update:
  it should now report `Skills (10)`.

- **`run-suite.mjs --boot` and `--install`.** The script is now proved against
  ColorMag's real suite, but only against an already-running Local site. `--boot`
  handing off from `boot-wp.mjs` is still untested and blocked behind task 1;
  `--install` has never run against ColorMag's pnpm lockfile, because
  `node_modules` was already present. Manifest *inference* also remains
  untested — ColorMag declares every field, so no branch of it was exercised.
- **`spec-guard.mjs` wired as an actual plugin hook.** The script is verified by
  invoking it directly with a Stop-shaped payload; that Claude Code loads
  `hooks/hooks.json` and fires it on `Stop` is not. Two things to know when
  testing it: `Stop` fires at the end of **every turn**, not once per session,
  which is why the dedup-by-branch matters; and on exit 0 a hook's **stderr goes
  to the debug log, not to the user**, so the one-line nudge is visible under
  `claude --debug` and the mechanism that actually reaches a human is the
  committed queue file plus the PR-comment nudge.
- **The `write-spec` proof gate end to end.** No spec has been generated,
  stashed against broken code, and committed by it yet. This is now the gate for
  **two** mechanisms rather than one: the rewritten skill's REUSE and EXTEND paths
  both lean on it (a reused scenario must be shown to fail on the broken code, or
  the finding is credited as guarded when it is not), and neither has run.
- **Any real run of `rewrite-spec`.** Its gate is proved against fixtures and its
  plan is mechanical, but no spec file has actually been moved by it. ColorMag is
  the obvious first target — 17 of 18 files hold a single scenario — and the first
  run should take ONE feature, almost certainly the header: five `@header` specs
  spread across `accessibility/`, `customizer/` and `demo-importer/`, which is
  exactly the shape the skill exists for. Needs a running site, since Step 2 and
  Step 5 both run the suite.
- **Any real run of the rewritten `write-spec`.** The lookup it depends on is
  proved against real data and the decision table was walked by hand, but no
  finding has gone through the skill end to end — the deciding step is agent
  judgement, which is invariant 1 working as intended and also the part a fixture
  cannot check. The developer's Local site was stopped during this work (502 from
  Local's router) and Playground would confound the result, since ColorMag's
  `@fresh` tier is 11/20 there.
- `ingest-docs.mjs` against the real docs sites.
- **`file-issue.mjs create` and `comment` against a real repo.** Every read path
  is proved live against `themegrill/colormag` — repo resolution in all four
  precedence orders, text search, fingerprint search, `view` with and without a
  leading `#`, the JSON contract at zero bytes of stderr, and all four refusal
  branches (no `--confirm`, unknown severity, missing body file, missing search
  term). The two paths that WRITE have deliberately not been run: creating an
  issue is outward-facing and needed the team's say-so first. What that leaves
  unproven is the label auto-creation, the `qa-run:` cap arithmetic against a
  real label, and the duplicate refusal firing on a marker this script wrote.
- Every `TODO` in `knowledge/colormag.md` and `knowledge/zakra.md` — those are
  inferred, not confirmed, and a wrong line there produces confidently wrong QA.

## Next tasks, in order

1. **Unblock CI: `QA_REPO_TOKEN`, or make this repo public.** Nothing in the CI
   tier can run until the reusable workflows can check this repo out. The
   cheapest fix is making `claudegrill` public — there is nothing secret in it,
   ColorMag is already public, and it also removes the per-developer git-access
   requirement for the plugin install. Otherwise: an org secret plus
   Settings > Actions > Access on this repo.
2. **Make `boot-wp.mjs` work end to end** on a machine with network access. Fix
   whatever the blueprint gets wrong. Everything that needs a *disposable* site
   is still behind this — `run-suite.mjs --boot`, and `suite.yml` on a runner.
   Local development no longer is: `.env.local` points the suite at the
   developer's own site, which is how ColorMag was proved.
3. **First real `suite.yml` run** on an existing ColorMag PR. It needs no API
   key and can fail for free, so it is the right first CI target. Push the
   caller change that adds `QA_REPO_TOKEN` and that push is the trigger.
4. **Prove the `write-spec` gate once, by hand — and make it the first run of the
   rewritten skill.** CMAG-741 is the obvious candidate: the fix is on
   `fix/cmag-741-related-posts-random-offset` and nothing guards it. Confirm the
   spec fails against the stashed code with an *assertion* failure rather than a
   timeout. If that gate does not hold, every spec this platform generates is
   decorative.

   Needs the developer's Local site running; it was stopped while the feature
   layer was built, which is why this is still open. CMAG-741 is a `content`-area
   finding, so the run also exercises the lookup on an area that has four feature
   specs — it should land as ADD or EXTEND, not as a new file, and if it insists
   on a new file that is the first thing to read the report for.
5. **Migrate one ColorMag feature with `/claudegrill:rewrite-spec`** — the header
   is the candidate: five `@header` scenarios in three unrelated directories, one
   of them flagged issue-named. It needs a running site and it is the cheapest
   test of whether the equivalence gate is usable in practice rather than only
   correct. Do it before filling the ten uncovered areas, so the new specs land
   beside a migrated example rather than the old shape.
6. **Run `/verify-fix` on 3+ already-hand-verified ColorMag fixes** and compare
   verdicts. Still the cheapest test of whether the approach works, and it now
   exercises the diff-scoped Step 3.5 and the `write-spec` handoff.
7. **Resolve the knowledge-file TODOs** for ColorMag with a maintainer. These
   matter more than they did: `suite-index.mjs` derives `areas_uncovered` from
   the knowledge file's critical-flows list, and it currently reports **10 of 16
   areas with no `@fresh` coverage at all** — customization, demo-import, faq,
   footer, get-started, how-to, rtl, upgrade, widgets, woocommerce. A wrong area
   list sends the whole budget to the wrong place.
8. **Fill those ten uncovered areas.** Under the no-AI-on-PR model the suite is
   the only automated safety net, so an area with no specs is an area where a
   regression ships unnoticed. This is now the main body of work, and it is the
   thing the cost projection assumes is happening.
9. **Port the existing spec harness, do not invent one.**
   `wpmake22/post-purchase-hub` already has a working Playwright suite with
   settled conventions: wp-env, two projects (desktop 1440×900, mobile 375×812),
   per-theme visual snapshots, owned-selector rule, and a full unit /
   integration / e2e pyramid. Extract `tests/e2e/utils/` into `packages/core`
   and adopt its conventions rather than designing new ones. Transpose the
   matrix for themes — one theme × N plugins, not one plugin × N themes.
10. **Snapshot diff triage** — the agent's best-fitting job in the whole system,
   and one of the few left under the no-AI-on-PR model. Six themes × two
   viewports × N specs is a large snapshot set, and `--update-snapshots` makes
   rubber-stamping a real regression as easy as accepting an intended restyle.
   Classifying those diffs has no good non-AI answer.

**Done:** spec generation (`write-spec`, `suite-index.mjs`, `spec-guard`), and
pointing `run-suite.mjs` at ColorMag's real suite — previously tasks 6 and 2.
What remains of the first is proving its gate against a real fix (task 4):
the mechanism existing and the mechanism working are different claims.

**Deliberately dropped:** inverting the PR default so the agent reviews only
HIGH-risk diffs. The team decided to remove AI from the PR path entirely, and
later that developers write no specs: QA analyse the change, run `write-spec`
with context (or let it ask, or fall back to the branch's diff against its base),
push the specs to the PR and comment `@claudegrill suite`. That comment is the
only thing that starts CI on a PR, with no API key. The release lead runs the whole
product with `pnpm test:e2e`. `pr-qa.yml` and
`pr-command.yml` stay in the repo, unused, for a product whose suite is still
too thin to trust.

Deliberately **not** on the list: a dashboard (GitHub already is one),
a vector database, a custom agent framework, merge authority, or a healer allowed
to change assertions.

## Two things worth knowing

**Playground is not a real server.** PHP-WASM with SQLite: no MySQL-specific SQL,
no real cron, no outbound mail. The skills switch to `wp-env` when a diff touches
those, but check which engine a run actually used before trusting a green result.

**Doc drift is an output, not a bug.** If the docs promise a control the product
lacks, either the docs are stale (customers are reading them) or the feature
regressed. Report it as `DOC DRIFT: <url> says X, product does Y` and let a human
decide which side is wrong.
