# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `src/remediation/issue.ts`, `src/scan/sources/oraAi.ts` (#77): the remediation issue body notes that ora.ai's
  score and findings are possibly mis-scoped for properties on a hosting-platform subdomain (`*.pages.dev`,
  `*.vercel.app`, `*.netlify.app`, `*.github.io`). Scores and finding statuses are unchanged.
- Licensed under Apache-2.0: `LICENSE`, the `license` field in both `package.json` files, and a README section.
- `scanOraAi(url, { fresh: true })` (#74): sends ora.ai's documented `force: true` field on
  `POST /api/scan`, so a scan right after a deploy runs live instead of returning a stored result
  from the freshness window. A complete 200 result is used directly; a 202 waits and reads
  `GET /api/score`; a 429 from the forced-scan budget falls back to the unforced scan. Opt-in;
  `scanProperty` is unchanged.

### Changed

- `.github/dependabot.yml`: version updates once a month instead of once a week, major versions included, one group for
  npm (root and `worker/`) and one for GitHub Actions. `@types/node` majors are now ignored in `worker/` too
- `AGENTS.md` is the only agent instruction file: the `CLAUDE.md` file that imported it is removed. Claude Code
  loads `AGENTS.md` by itself from 2.1.277 on, and from 2.1.281 on in sessions with telemetry off
- Node 24 only: the CI, Pages and scan workflows set up Node 24, and `engines.node` is `>=24.15` (was `>=22`); CONTRIBUTING updated. In the Pages workflow, `pages: write` and `id-token: write` move from the workflow level to the `deploy` job, the only job that uses them. `@types/node` moves from `^22.20.5` to `^24.19.2` to match the runtime, and the Dependabot note that holds back its major updates now names Node 24.
- `.github/dependabot.yml`: ignore `@types/node` major updates in the root npm entry, so the types
  stay on the Node 22 line the repo runs (engines `>=22`, setup-node 22); lift with the runtime bump.

### Fixed

- Scan PRs no longer leave their branch behind: after enabling auto-merge, the "Commit scan
  results" step waits for the merge (up to about 15 minutes) and deletes the branch itself,
  since neither `--delete-branch` with `--auto` nor the repo's delete-on-merge setting did. A
  scan PR still open from an earlier run (same repo, opened by the workflow's bot) is closed as
  superseded, and the workflow runs one at a time (`concurrency: scan`), so a run never adds a
  second open scan PR. Outcomes that keep a branch are written to the step summary; the job has
  a 30-minute timeout.
- `data/scans/agenthud-agui-a2ui.json`, `data/scans/qte77-github-io.json`: re-ran `make scan`
  after `qte77.github.io`'s agent-card was repointed at the agenthud Worker's new domain
  (qte77.github.io PR #63) — both checkpoints had still been citing the old workers.dev URL for
  the live A2A probe's `serviceUrl`/endpoint.
- Scan PRs can merge again: the "Commit scan results" step commits through the Git Data API with
  no custom author, so GitHub signs the commit. The old local `git commit` was unsigned, and the
  `required_signatures` ruleset kept PR #94 and earlier scan PRs blocked even with auto-merge on.

### Changed

- `contentSignal.bot-rules` remediation (`src/scan/sources/contentSignal.ts` and the
  `src/playbook.ts` template) now states the trade-off: allowing search/user agents clears the
  warning, while disallowing training crawlers enforces `ai-train=no` but lowers ora.ai's
  `robots-ai-policy-quality` score (#76).
- `README.md`: Status now says scan results land through a PR that needs a manual workflow-run
  approval, lists arc 0005 as complete, and documents `POLYFETCH_SCRAPE_DIR` next to
  `GITHUB_TOKEN`.
- `docs/plans/0002-readiness-dashboard.md`: closed (its last item was verified in arc 0003).
- `docs/plans/0004-crosswalk-accuracy-and-gaps.md`: new owner-gated row 8 for the four stuck
  weekly scan PRs (#67, #73, #78, #80); row 1's ora.ai follow-up now points at issue #75.
- `CONTRIBUTING.md`: removed a pointer to a lint row that no plan contains.
- `oraAi.ts` no longer drops ora.ai data (#75): crosswalked findings now carry ora.ai's
  `details`/`recommendation` text in their evidence, and every non-crosswalked check (id,
  status, score/maxScore, details, recommendation) plus the mapped count is persisted as the
  new optional `ScanRun.oraAiChecks`, so a score change can be explained from the scan file
  alone.
- `docs/plans/0004-crosswalk-accuracy-and-gaps.md`: merge/auth recipes in its loop and
  Watch-outs reworded to neutral outcomes (its status is still `open`, so these lines govern
  future sessions). `docs/plans/0001-scan-engine.md`, `0003-category-trend-indicator.md`, and
  `0005-a2a-agentcard-v1-migration.md` (all closed) each got a one-line banner marking them as
  historical records rather than current procedure; no other content in those three changed.

### Added

- `config/properties.json`: the scanned-property list moved out of `config/properties.ts` into a
  JSON config file, validated on load by `parseProperties()` (kebab-case unique `id`, http(s)
  `url`, non-empty `label`). Adding a property is now a config edit, not a code change; the
  three existing properties are unchanged (#3).
- `docs/architecture.md`: documented why `scan.yml`'s PRs sit with `CI`/`CodeQL` stuck in
  `action_required` until they expire (GitHub's 2026-06-11 policy requiring a human to approve
  workflow runs on `github-actions[bot]`-authored PRs before other workflows execute against
  them — not a repo misconfiguration, no opt-out found) and the fix (approve the pending run
  before merging, don't just `--admin` past it).
- `docs/plans/0003-category-trend-indicator.md`: closed the deferred patchright e2e
  verification gap — full local (real + synthetic history) and remote production checks
  across desktop/mobile/tablet × light/dark, zero console errors/network failures, correct
  ▲/▼ direction and color confirmed, no bugs found (PR #59).
- `.gitignore`: `.vitest/` and `worker/.vitest/` — vitest 5's own JSON-report output directory
  (new in v5, didn't exist under v4), noticed as an untracked directory after the vitest
  4.1.11→5.0.1 Dependabot bump (PRs #51/#52).
- Per-category trend indicator on dashboard cards (arc 0003, PR #49):
  `scripts/buildSite.ts` adds `categoryStatus: Record<Category, Status>` to `RunSummary` (worst
  status per category, backfilled retroactively for every historical revision on rebuild — no
  migration needed); `site/app.js`/`style.css` render a small ▲/▼ on a category badge only when
  its status changed since the previous run, colored via `.category-trend-up`/`-down`. No
  indicator when unchanged or fewer than 2 history points. See
  `docs/plans/0003-category-trend-indicator.md`'s "At arc close" note: shipped with a deferred
  real-browser verification gap (unit-tested and code-traced, not yet patchright-verified).
- `.github/dependabot.yml`: a dedicated `applies-to: security-updates` group per ecosystem
  (`npm-security`, `worker-npm-security`, `actions-security`), alongside the existing
  minor/patch version-update groups — security updates previously ignored those groups
  entirely (`update-types` has no effect on security updates, confirmed against GitHub's own
  docs) and opened one PR per CVE regardless. `.github/workflows/codeql.yml`: bumped
  `github/codeql-action` from v4.38.0 to v4.38.1 (PR #50).
- Crosswalk signal citation audit (arc 0004 rows 1-4, PR #53) — every scan signal citing an
  external spec/RFC/draft was verified at source; 4 were found stale and fixed:
  - `ai-catalog` (`wellKnown.ts`, `playbook.ts`): probes `/.well-known/ard.json` (the ARD spec's
    current v0.91 canonical path) first, falling back to the legacy
    `/.well-known/ai-catalog.json` on 404. Signal id unchanged.
  - `mcp-server-card` (`cloudflareMcp.ts`): doc comment now notes this check mirrors
    Cloudflare's `isitagentready.com` grading, not a shipped MCP spec — the real "MCP Server
    Card" concept (SEP-2127) is still Draft with an unresolved discovery mechanism.
  - `oauth-oidc-discovery` (`wellKnown.ts`): remediation text now attributes
    `/.well-known/openid-configuration` to OpenID Connect Discovery 1.0, not RFC 8414 (which
    defines a different default path).
  - `web-bot-auth` (`contentSignal.ts`, `playbook.ts`): citation updated from the expired
    `draft-meunier-*` individual drafts to the WG-adopted `draft-ietf-webbotauth-httpsig-protocol`.
  - See `docs/plans/0004-crosswalk-accuracy-and-gaps.md` for the full audit, including a
    still-open, higher-risk row (`a2a-agent-card`'s A2A v0.3.0→v1.0.0 schema drift) not yet fixed.
- `Makefile`: wraps this repo's npm/worker commands (`make help` lists them, grouped by
  section, mirroring the estate's `polyfetch-scrape/Makefile` convention); `make preview`
  builds and serves the dashboard locally in one step
- Dashboard cards now attribute the score/grade to ora.ai explicitly (a `via ora.ai ↗` link to
  `https://ora.ai/score/<url>`, with a tooltip distinguishing it from the category breakdown
  below), and label a fallback-computed score as `estimated` when ora.ai didn't return one —
  addresses real confusion where a passing overall badge didn't visually explain itself
  against a mostly-failing category breakdown
- `site/{index.html,style.css,app.js}`, `scripts/{buildSite.ts,buildSiteCli.ts}`,
  `.github/workflows/pages.yml` (arc 0002 — see
  `docs/plans/0002-readiness-dashboard.md`): a static GitHub Pages dashboard for scan results,
  deployed to `https://qte77.github.io/agent-readiness-kit/`. `scripts/buildSite.ts` is
  pure-logic (`summarizeScanRun`, `capHistory`), RED-first tested
  (`test/scripts/buildSite.test.ts`); `scripts/buildSiteCli.ts` is the config/wiring that walks
  git log per `data/scans/*.json` file to reconstruct trend history (capped at 52 entries),
  copies `site/` and the current scan snapshots into `site-dist/`, and writes a
  `data/index.json` manifest (a static page can't list a directory, and the property list is
  never hardcoded). The dashboard shows one card per property with score/grade, a
  threshold-colored status badge, the six-category pass/fail/warn/unknown breakdown, and an
  inline SVG sparkline; a client-side, display-only High/Mid/Low pass/warn/fail threshold
  preset persists via `localStorage`. EyeRest color tokens are vendored as plain CSS custom
  properties in `site/style.css`, cited to `qte77/qte77/brand/DESIGN.md` (same pattern
  `paperverse/ui/src/theme.css` already uses). New `npm run site:build` script;
  `.gitignore` adds `site-dist/`. Deviates from the plan's `git log --follow` spec — verified at
  source that `--follow`'s rename-detection heuristic misattributes an unrelated commit to a
  tracked property's history; uses a plain `git log --reverse` instead (see the plan doc's
  Status section for the full detail).
- `.github/workflows/codeql.yml`: CodeQL analysis (`javascript-typescript` + `actions`
  languages — this repo's workflow YAML included, not just its TS source) on push/PR to
  `main`, a weekly schedule, and `workflow_dispatch`. May also resolve the ruleset's
  `code_quality` gate that's been forcing an owner `--admin` merge on every bot-authored PR
  (see `docs/plans/0001-scan-engine.md`'s arc-close notes) — that gate ties to code scanning,
  which was `not-configured` on this repo; unconfirmed until the next bot-authored PR is
  tested
- `.github/dependabot.yml`: weekly dependency updates for the 3 real ecosystems in this repo
  (root `npm`, `worker/`'s `npm`, and `github-actions` — which also keeps this repo's
  SHA-pinned actions' trailing `# vX.Y.Z` comments current). Minor/patch updates are grouped
  per ecosystem into one PR; majors stay individual since they often need manual review
- `data/scans/{qte77-github-io,agenthud-agui-a2ui,sortmy-london}.json` (plan row 13): the
  first real scan run, seeded with real ora.ai/isitagentready.com findings for all 3
  properties via the merged `scan.yml` run (PR #27) — arc 0001 is complete, all 13 rows
  shipped

- `.github/workflows/scan.yml` (plan row 11): weekly-cron + `workflow_dispatch` scheduled
  scan job — checks out `qte77/polyfetch-scrape` and installs `uv` so `discoverSnapshot.ts`
  has something to call, builds, runs `npm run scan`, and commits any changed
  `data/scans/*.json` via a branch + PR + auto-merge (see Fixed below — a direct push doesn't
  clear the repo's ruleset). No new API secrets required (both ora.ai and isitagentready.com
  are key-less); `GITHUB_TOKEN` is wired via `env:`/`permissions:` only
- `src/main.ts` (plan row 9): CLI entrypoint — for every property in
  `config/properties.ts`'s `PROPERTIES`, runs the row-6 orchestrator, writes the resulting
  `ScanRun` to `data/scans/<propertyId>.json`, then files/updates a dedup-safe remediation
  issue against this repo (`{owner: "qte77", repo: "agent-readiness-kit"}`); per-property
  console output (score/grade, finding counts by status, checkpoint path, issue action); a
  missing `GITHUB_TOKEN` (or any other issue-upsert failure) logs a clear warning and moves
  on to the next property instead of crashing the run — an accepted local-run gap, not a
  bug. Added an `npm run scan` alias (`node dist/src/main.js`) and documented it in
  README.md/`.github/CONTRIBUTING.md`'s Development sections. Config/wiring — verified by
  effect: a real `npm run build && node dist/src/main.js` run against all 3 real
  `PROPERTIES` and real external APIs completed for every property, produced real ora.ai
  scores/grades and 27 findings per property across all 7 sources, and wrote real,
  non-placeholder `data/scans/*.json` content (not committed — seeding that data for real is
  row 13's job).
- `src/scan/orchestrator.ts` (plan row 6): `scanProperty(property): Promise<ScanRun>` runs
  all 7 `src/scan/sources/*.ts` modules concurrently (`Promise.all`) for one property,
  concatenates every source's `Finding[]` into `ScanRun.findings` with no cross-source dedup
  (`Finding.id` is already unique per source — see the plan's Design decision 3), and
  special-cases `scanOraAi`'s `{findings, score?, grade?}` return shape by also assigning its
  `score`/`grade` onto the assembled `ScanRun` (Design decision 1). Sets `propertyId`/`url`
  from the property config and `scannedAt` from `new Date().toISOString()`.
  `test/scan/orchestrator.test.ts` (8 new, 136 total passing), RED-first, all 7 sources
  mocked via `vi.mock` — no real network in this test.
- `src/scan/sources/isitAgentReady.ts`: row 4 of the plan — a single unauthenticated call to
  `POST https://isitagentready.com/api/scan` (`{ url }`, synchronous, no submit-then-poll,
  no API key/account/auth of any kind), superseding the originally-planned Cloudflare URL
  Scanner API before any code existed for it; emits exactly one `Trust`-category Finding
  (`isitAgentReady.agent-readiness-scan`) with status derived from the response's overall
  `level` (0-5: `pass` at 4-5, `warn` at 2-3, `fail` at 0-1) and the full `checks`/`level`/
  `levelName`/`scannedAt` response attached as evidence verbatim, without fanning the
  camelCase sub-checks out into per-signal Findings (see the plan's Design decision 2);
  returns a single `"unknown"`-status Finding on any network/parse failure, never throws.
  Also renames `src/types.ts`'s `SourceId` union member `"cloudflareUrlScanner"` to
  `"isitAgentReady"` (a free rename — nothing referenced the old literal yet).
  RED-first test suite (`test/scan/sources/isitAgentReady.test.ts`, 16 new assertions,
  111 total passing)
- `src/scan/sources/oraAi.ts` (plan row 3): two-phase `POST https://ora.ai/api/scan` then
  `GET https://ora.ai/api/score/<url>` scan source — the only source returning
  `{findings, score?, grade?}` instead of a bare `Finding[]`, since ora.ai is the sole
  producer of `ScanRun`-level score/grade. Registered check ids (7 of ora.ai's ~124 checks
  overlap the crosswalk) resolve via `assignCategory`; unregistered ids are silently
  skipped. ora.ai's live-verified `status` vocabulary (`pass`/`fail`/`warning`/`na`/`error`)
  maps onto this repo's `Status` union, with `na`/`error` treated as `unknown` rather than a
  guessed grade. A single injectable `sleep(settleDelayMs)` (default 45000ms) between the
  two calls matches architecture.md's observed "~45s" freshness window. Never throws: a 429
  or any other fetch/parse failure on either call collapses to one `unknown`-status Finding
  carrying `Retry-After` in evidence. Optional `oraAiApiKey` sent only as
  `Authorization: Bearer <key>`, never required. `test/scan/sources/oraAi.test.ts` (17 new,
  112 total passing), using a trimmed real response captured live against
  `https://qte77.github.io` as its main fixture
- `src/checkpoint.ts`: read/write `data/scans/<propertyId>.json`, round-tripping a `ScanRun`
  verbatim (`baseDir`-parameterized so tests never touch the real `data/scans/` directory)
- `src/playbook.ts`: `remediationFor(finding)` maps any `Finding` to concrete remediation text
  — source-supplied `remediation` wins, then a pass short-circuit, then a per-signal template
  table covering all 18 `src/scan/crosswalk.ts` signal ids (grounded in
  `agenthud-agui-a2ui/docs/agent-readiness.md` and verified specs: RFC 9727, RFC 9728, RFC
  9421 + web-bot-auth, DNS-AID, Cloudflare Content Signals, OIDC Discovery), then an honest
  generic fallback for unmatched ids
- `test/checkpoint.test.ts`, `test/playbook.test.ts`: RED-first TDD, 17 new assertions
  (30/30 total)
- `@types/node` devDependency + `"types": ["node"]` in `tsconfig.json`, needed once any module
  imports a `node:*` builtin
- `src/types.ts`, `src/scan/crosswalk.ts`: core domain types (`Finding`/`ScanRun`/`Category`/
  `Status`/`SourceId`) and the six-category crosswalk seeded from
  `agenthud-agui-a2ui/docs/agent-readiness.md`, plus `config/properties.ts` for the 3 target
  properties (`qte77.github.io`, `agenthud-agui-a2ui`, `sortmy.london`/`ldnmxx-hack`) — one
  passing TDD test suite (`test/types.test.ts`)
- `docs/architecture.md`: durable reference for the locked architecture decisions — GHA-only
  runtime, one committed JSON file per property as the trend record, the polyfetch-scrape
  dependency policy, dedup-safe remediation issue creation, the v1 scope boundary, and the
  read-only MCP worker design
- `docs/plans/0001-scan-engine.md`: the arc's plan, carrying the remaining-work table for scan
  sources, the GHA workflow, and the `worker/` MCP layer
- `README.md`: project overview, status, and development commands
- `.github/workflows/ci.yml`: row 10 of the plan — typecheck + test on every push to `main`,
  every PR, and manual dispatch
- `.github/workflows/tag-release.yaml` + `publish-release.yaml`: dormant bump→tag→release
  automation, adapted from `agenthud-agui-a2ui`'s pattern for this repo's root `package.json`
- `AGENTS.md`, `CLAUDE.md` (pointer to `AGENTS.md`), `.github/CONTRIBUTING.md`: behavioral
  rules, dev commands, and contributor workflow, modeled on `agenthud-agui-a2ui`'s conventions
- `src/scan/sources/discoverSnapshot.ts`: row 2 of the plan — polyfetch-scrape CLI env-borrow
  subprocess wrapper (`uv run --directory <dir> polyfetch discover <url> --json`, directory
  configurable via `POLYFETCH_SCRAPE_DIR`/option, never hardcoded); owns the `schema-type-breadth`
  Content signal scored from `json_ld_types` breadth, with `sitemaps`/`feeds`/`llms_txt` attached
  as auxiliary evidence for a future orchestrator cross-check — RED-first test suite
  (`test/scan/sources/discoverSnapshot.test.ts`)
- `src/scan/sources/wellKnown.ts` + `contentSignal.ts` (plan row 1): well-known-URI and
  robots.txt/content-negotiation scan sources covering all 15 signal ids the row owns
  (`agent-instruction`, `ai-catalog`, `agent-skills-index`, `api-catalog`, `auth-md`,
  `oauth-protected-resource`, `oauth-oidc-discovery`, `openapi-spec`,
  `dev-resource-discovery`, `dns-aid`, `content-signal`, `bot-rules`, `web-bot-auth`,
  `markdown-twins`, `markdown-negotiation`); `dns-aid` is always reported `"unknown"` with an
  explanatory note (no settled DNS agent-identity record format exists yet — see the module
  docstring); `test/scan/sources/wellKnown.test.ts` + `contentSignal.test.ts` (22 passing,
  RED-first, fake `fetch`/`node:dns/promises`)
- `src/remediation/github.ts`, `src/remediation/issue.ts`: row 8 of the plan — a minimal,
  zero-dependency GitHub REST client (native `fetch`, `process.env.GITHUB_TOKEN`) and the
  dedup-safe remediation-issue create/update logic it backs: search open issues by a fixed
  per-property title marker first, update the existing issue's body plus a changelog comment
  when found, create a new issue only when not found — never a silent duplicate or a stale
  reuse (see `docs/architecture.md`'s "Dedup-safe issue creation") — with unit tests covering
  both the found and not-found paths (`test/remediation/github.test.ts`,
  `test/remediation/issue.test.ts`)
- `src/scan/sources/cloudflareMcp.ts` + `mcpA2aProbe.ts`: row 5 of the plan — static
  presence/shape checks for `/.well-known/mcp/server-card.json` (`mcp-server-card` signal) and
  `/.well-known/agent-card.json` (`a2a-agent-card` signal), plus a live JSON-RPC 2.0
  `message/send` protocol probe against the agent card's declared endpoint that can upgrade or
  downgrade the static verdict — RED-first tests with a faked `fetch`, zero runtime dependencies
- `worker/` (row 12): a separate, thin, stateless, read-only Cloudflare Worker exposing scan
  results over MCP — `GET /.well-known/agent-card.json` and `POST /mcp` (via
  `@modelcontextprotocol/server`'s `createMcpHandler`, no Durable Object) with
  `get_latest_score`/`get_playbook`/`list_properties` tools, each reading
  `data/scans/<id>.json` off `raw.githubusercontent.com` and degrading gracefully to a
  `no-scan-data` response when the file doesn't exist yet; mirrors
  `agenthud-agui-a2ui/worker/`'s pattern; own `package.json`/lockfile/tsconfig (the "zero
  runtime dependencies" rule applies to the scan engine, not this subproject); 13 passing
  tests (`worker/test/`); verified live with `wrangler dev` against the real
  `raw.githubusercontent.com`. Also extends `.github/workflows/ci.yml` with a `worker` job.
- `vitest.config.ts` (root): excludes `worker/**` from the root test run — without it, `vitest
  run` at the repo root auto-discovers `worker/test/*.test.ts` too (found while adding
  `worker/`), which would break the root CI job since it never `npm ci`s inside `worker/`
- `worker/vitest.config.ts`: an explicit (even empty) config so Vitest's upward config search
  stops at `worker/` instead of picking up the root's `vitest.config.ts` — found via a red CI
  run on PR #14 (the worker job's `npm ci` never installs the root's `node_modules`, so
  resolving `vitest/config` from the root config failed there)

### Changed

- `docs/architecture.md`'s "Async scoring sources" decision was stale since row 4's key-less
  pivot (2026-09-17) — it still described Cloudflare URL Scanner's async polling, which was
  dropped before any code existed for it. Renamed to "External scoring sources" and rewritten:
  ora.ai's two-phase settle-and-fetch stays as-is; isitagentready.com is now correctly
  described as a single synchronous call, not async at all. Matching fix in
  `docs/plans/0001-scan-engine.md`'s locked-decisions mirror and arc-close notes
- Reworded `README.md`, `package.json`'s `description`, the GitHub repo's own About
  description, and the dashboard's subtitle: no longer claim scanning is exclusive to
  qte77-owned properties — the tool itself is generic, `config/properties.ts` just lists the
  currently-configured target set. Dashboard subtitle's category list now renders as its own
  line (`display: block`), staying on one line when the viewport is wide enough rather than
  wrapping into the sentence above it
- `CONTRIBUTING.md` moved from `.github/CONTRIBUTING.md` to the repo root (GitHub recognizes
  either location for the community-profile link; root is more discoverable); updated its own
  internal relative links plus the reference in `AGENTS.md`. `README.md` also rewritten:
  states current state plainly ("Live", not "early scaffold" — arc 0001 shipped a running
  weekly pipeline), adds a short "How it works" walkthrough of the scan → orchestrate →
  checkpoint → remediate pipeline, and points to the new `CONTRIBUTING.md` path
- `docs/plans/0001-scan-engine.md`: row 11's automated `data/scans/*.json` commit is
  **owner-gated, not fully unattended** — every scheduled `scan.yml` run's PR needs an owner
  `--admin` squash-merge, because the active ruleset stays `blocked` even with CI, CodeFactor,
  and a real owner approval all green (confirmed on PR #27: approval alone didn't clear it,
  only `--admin` did). Best-supported explanation is the ruleset's `code_quality` rule, tied
  to code scanning that's `not-configured` on this repo — not confirmed with certainty. An
  earlier version of this entry attributed the block to
  `require_extra_approval_for_unattributed_changes`; that theory was tested directly (a real
  owner approval was added to PR #27 and did not unblock the merge) and is now considered
  disproven, not just superseded.

### Fixed

- `scripts/buildSite.ts`'s `capHistory` now drops a consecutive duplicate `scannedAt` before
  capping — found live in the dashboard's sparkline data: two different commits (a later,
  unrelated commit whose tree happened to be byte-identical to an earlier one for a given
  `data/scans/<id>.json` path) both showed up in `git log -- <path>`'s walk, producing two
  history points for what was really one scan. Real scans always get a fresh, unique
  timestamp, so a shared `scannedAt` between adjacent points is never a second real run
- `site/style.css`: `.category-badge` set `color: var(--color-bg)` (intended as light text on
  a colored background) but never defined the matching `.category-badge.status-*` background
  rules that `.status-badge` has — so each category badge rendered with no background
  override at all, just the card's own `--color-surface`, making the text nearly invisible
  (light-on-light in light mode, light-on-dark-but-still-too-close in dark mode). Found via a
  real polyfetch-scrape/patchright screenshot pass (`http.server` locally, the live GH Pages
  deploy remotely; desktop/mobile/tablet × light/dark), not caught by the dashboard PR's
  code-review-only verification. Added the missing `.category-badge.status-pass/warn/fail/
  unknown` background rules, mirroring `.status-badge`'s existing pattern exactly
- `vitest.config.ts`: excludes `.claude/**` — this harness's per-agent worktrees live under
  `.claude/worktrees/<id>/` inside the repo root, and a concurrent worktree's own
  `worker/test/*.test.ts` was otherwise getting swept into the root's local test run,
  failing with an unrelated "Cannot find package 'zod'" error (found while running tests
  locally alongside an in-progress dispatched agent)
- `.github/workflows/scan.yml`: the "Commit scan results" step pushed directly to `main`,
  which a repository ruleset (added 2026-09-16, discovered via a live failed
  `workflow_dispatch` run on 2026-09-17) rejects outright (`GH013`: PR-only changes, a
  required `CodeFactor` status check, verified commit signatures — no bypass actors). Rewrote
  the step to branch, push, open a PR, and merge it (`gh pr merge --squash --auto
  --delete-branch`) instead; added `pull-requests: write` to the job's `permissions` and
  enabled `allow_auto_merge` on the repo
- `vitest.config.ts`: excludes `dist/**` (vitest v4's own `configDefaults.exclude` is just
  `node_modules`/`.git`, not `dist`). Found while verifying row 9's `npm run build && node
  dist/src/main.js`: this repo's `tsconfig.json` also compiles `test/**/*.ts` (needed for
  `tsc --noEmit` to typecheck the test suite), so a local `npm run build` left compiled test
  files at `dist/test/**/*.test.js` that a subsequent `npx vitest run` silently
  double-discovered and double-ran (136 tests became 272). Never surfaced in CI (the `check`
  job never runs `npm run build` before `npm test`), but pollutes any local run after a build.

### Changed

- `docs/plans/0001-scan-engine.md`: added `## External API contracts` and `## Design
  decisions` (rows 3/4/6) so rows 3 and 4 can dispatch in parallel again; resolved both of row
  3's prior open questions (ora.ai needs no API key; per-check data is available, 7 of 18
  crosswalk signals overlap exactly); pivoted row 4 off the originally-planned Cloudflare URL
  Scanner API onto isitagentready.com's own `POST /api/scan` (plain, unauthenticated,
  synchronous — live-verified against a real property), which drops row 11's Cloudflare
  secrets requirement entirely and makes rows 1–9 runnable end-to-end with zero secrets
  configured anywhere
- `docs/architecture.md`: worker section updated to reflect it's built/verified (was "not
  built yet"), plus the not-deployed decision and the `POLYFETCH_SCRAPE_DIR` env var
- `README.md`, `.github/CONTRIBUTING.md`: document `worker/`'s separate dev commands and
  `POLYFETCH_SCRAPE_DIR`, now that both exist
- `docs/plans/0001-scan-engine.md`: added a Watch-out recording the owner decision that
  `worker/` is not deployed to a live Cloudflare URL (no `wrangler deploy`) — built and
  verified locally only
- `docs/plans/0001-scan-engine.md`: restructured with a `## Status` opening section (what
  shipped, what's next, the loop, owner-gates, commands, watch-outs) and a `Depends on` column
  on the remaining-work table identifying which rows are parallel-worktree-safe
- `.gitignore`: added `MEMORY.md` (a Claude Code meta-artifact, not project content)
- `tsconfig.json`: added `"types": ["node"]` and `@types/node` devDependency so `fetch`, `URL`,
  `Response`/`Headers`/`RequestInit`, and `node:dns/promises` typecheck — needed by the first
  scan source modules (plan row 1); dev-only, no runtime dependency added
  (`docs/architecture.md`'s zero-runtime-dependency policy still holds)

### Removed

- A previously-tracked property was dropped from `config/properties.ts` — not an appropriate
  scan target for this public repo. Removed its committed scan-data file, its README mention,
  and its remediation-tracker issue; a full git history rewrite to purge all past traces of it
  is tracked separately, not done in this commit
- `docs/handoffs/0001-scan-engine.md` and the `docs/handoffs/` pattern — this project keeps one
  file per arc; onboarding content now lives in the plan's own `## Status` section
