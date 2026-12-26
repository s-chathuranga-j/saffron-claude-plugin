# Configuration, CLI and CI

## Project layout

```
your-project/
  features/               .feature and .saffron files
  test-plans/             test plans: what a person approved and answered → commit
  saffron.config.json
  .saffron/
    cache/                committed replay caches      → commit
    proposals/            pending AI proposals         → review, then gone
    history.jsonl         one line per run (trends)    → commit recommended
    accessibility.json    accepted accessibility problems → commit
    reports/              latest.html / latest.json    → git-ignore
    artifacts/            screenshots and traces (latest run)  → git-ignore
    ci/                   CI runs viewed without importing     → ignored by its own .gitignore
    context/              the planner's notes from tickets     → git-ignore
    plan-shots/           the planner's pictures of the app    → git-ignore
```

## `saffron.config.json`

```json
{
  "baseURL": "https://stage.your-app.com",
  "features": "features",
  "dataDir": "data",
  "actionTimeoutMs": 5000,
  "pollIntervalMs": 100,
  "retries": 1,
  "screenshot": "viewport",
  "trace": "retain-on-failure",
  "provider": "claude",
  "model": "claude-sonnet-5",
  "healModel": "claude-haiku-4-5",
  "maxTurns": 100,
  "storageState": ".auth/state.json",
  "strict": false,
  "assertionPolicy": "strict",
  "verifyProposals": true,
  "reuseSteps": true,
  "snapshotMode": "none",
  "browser": "chromium",
  "workers": 1
}
```

| Key | Meaning |
|---|---|
| `dataDir` | Folder of JSON and CSV files read by `{data:file.key}` tokens and by `Examples: {data:file}` (default `data`). Committed; not for secrets |
| `baseURL` | App under test; steps say "the login page", not full URLs |
| `storageState` | Playwright storage-state JSON so replays and the agent start authenticated (`npx playwright open --save-storage=.auth/state.json <url>`) |
| `sessions` | Per browser session (`As "buyer" ...`): `{ "buyer": { "storageState": ".auth/buyer.json" } }` starts that session signed in as its own person; others, and the default session, take `storageState` |
| `actionTimeoutMs` | Budget for one action: Playwright's actionability wait and the deadline for a polled assertion (default 5000) |
| `pollIntervalMs` | How often a polled assertion re-checks the page inside that budget (default 100, minimum 10) |
| `screenshot` | Screenshot of the failing tab when a step fails: `viewport` (default), `full-page`, `off`. Shown in the report; paths in `latest.json` under `evidence`; files in `.saffron/artifacts/` (git-ignore it) |
| `retries` | Extra attempts per action with backoff before a step fails and the agent heals (default 1). Not a scenario re-run; reports show a `retried ×N` chip |
| `strict` | Yellow (passed-with-adaptation) exits 1 until reviewed: cached-green-only CI |
| `assertionPolicy` | `strict` (default) or `adaptable-mid`; the final assertion block is always strict |
| `verifyProposals` | Proof-replay every recording zero-AI before filing (default true) |
| `reuseSteps` | Seed new recordings from existing step recordings (default true), within one medium: an `@api` recording never seeds a browser step, nor the reverse, and a platform only its own |
| `snapshotMode` | `none` (default) or `full`: the agent is also shown what each click, or text sent with Enter, changed on the page. It costs more. Use it when the agent cannot find its way on a page that changes a lot. It does not help with a trace on, with several people or with several open tabs |
| `setup` / `teardown` | shell command or list, run once before / after the run in the project root (seed and clean test data). Failed setup: exit 2, nothing runs. Teardown always runs. They receive `SAFFRON_BASE_URL` and `SAFFRON_ENV`. `--no-hooks` skips them; `hookTimeoutMs` (default 300000) bounds each. A hook's output goes through Saffron and it sees no terminal: send a background process's output to a file (`server > server.log 2>&1 &`) |
| `reset` | shell command or list run before each fresh execution a recording or a proof opens (never before an ordinary replay), so a scenario that writes data starts each attempt from the same state; gets `SAFFRON_SCENARIO`, `SAFFRON_FEATURE` and `SAFFRON_RESET_FOR` (`recording` or `proof`). With it, recordings run one at a time |
| `capabilities` | What this environment lacks, by name: `{ "issuer-redirect": false }`. A scenario tagged `@requires:issuer-redirect` is red there, blocked by the environment, never recorded or healed around it |
| `requirementTag` | Regular expression for the tags that name a requirement (default matches `@REQ-12`, `@WA-TC1`): what `saffron coverage` maps, and the requirement keys a test plan may name |
| `stabilityProofs` / `rowProofs` | Extra proof replays of a new recording, 0 to 10 (default 0; a failure holds it as `unstable recording:`) / how many other Outline rows a recording is proved on before filing (default every row) |
| `maxCostUsd` / `maxAgentMinutes` / `maxSessionMinutes` | Budgets: start no new agent session once the run's AI cost or time reaches the limit (the rest is red, blocked by the budget) / end one session that has gone on that long. A session with no price (a provider that reports none, a session stopped before it finished) is not counted: the totals say "plus N sessions with no price reported" (`unpricedSessions`), so limit time too; a stopped session whose provider reports tokens only at the end adds "tokens incomplete for N stopped sessions" (`tokensIncompleteSessions`). Also `--max-cost`, `--max-agent-minutes`, `--max-session-minutes` |
| `env` | Data environment: lays `data/<file>.<env>.json` over `data/<file>.json`; `SAFFRON_ENV`, then `--env`, win over it |
| `transport` | How to reach a browser or API that is not on this machine: `browser.cdpEndpoint` (records and replays) or `browser.wsEndpoint` (replays only), `api.proxy`, `api.ignoreHTTPSErrors`, `api.headers`, or a `module` deciding them at run time |
| `accessibility` | Accessibility checks (beta): `scan` (default `false`; also `--a11y`) checks every page the scenarios pass through, `failTests` `"never"`, `"steps"` (default: only a `Then` that checks for it may fail) or `"always"`, `standard` (`"wcag22aa"`), `exclude` (CSS selectors no check looks at). Known problems are in `.saffron/accessibility.json`, committed, written by `saffron a11y accept` |
| `trace` | `off` (default), `on` or `retain-on-failure`: keep an execution trace per scenario (unset, `verify` still keeps a red scenario's; writing `off` stops that); `saffron trace` opens it as a replay with the page inspectable at every step (on a device: the screen after each action; `video` records the device's screen) |
| `video` | `off` (default), `on` or `retain-on-failure`: keep a video of each scenario's run, `video.webm` beside its screenshots (a device scenario: `video.mp4`, the device's screen); also `--video` |
| `browser` | `chromium` / `chrome` / `msedge` / `firefox` / `webkit`: replay runs anywhere; recording and healing need one of the first three. `chrome` and `msedge` must be installed on the machine. A list runs the suite in each into one report (browser matrix; Chromium-family first) |
| `device` / `viewport` | A Playwright device profile (`"iPhone 15"`) and/or a `"WIDTHxHEIGHT"` size for every scenario; a desktop recording replays under it or fails at the step that differs |
| `timezone` | IANA zone (`"Europe/Berlin"`) the browser runs in and `{date...}` tokens count days in (default: the machine's) |
| `dateLocale` | Locale of month and weekday names in `{date...}` tokens that name none (default `en-US`) |
| `workers` | Parallel replay workers; scenarios tagged `@serial` or `@serial:<name>` still run one at a time per name |
| `agentWorkers` | Agent sessions (record, heal) that may run at once, each in its own browser (default 1; each is a paid session) |
| `shardBy` | How `--shard` splits the suite: `"scenario"` (default) or `"file"` (each feature file on one machine) |
| `provider` | Whose agent records and heals, on its login on this machine: `claude` (default), `codex` (ChatGPT plan), `antigravity` (Google AI Pro/Ultra via the `agy` CLI, experimental), `cursor` (not yet verified live). Also `--provider` |
| `model` | Model in the provider's own names (unset: the provider's default). A `--provider` run on another provider ignores it |
| `healModel` | Cheaper model for heal sessions only |
| `antigravityApiKey` | `true`: Antigravity signs in with `GEMINI_API_KEY` even beside an agy login (default: a login wins) |
| `explore` | `{ "hosts": ["https://login.example.com"], "readOnly": true }`: the planner's browser (`explore_*` tools of `saffron mcp`). `hosts`: origins it may visit besides the base URL's, each a scheme and a host with no path. `readOnly`: block every request but GET, HEAD and OPTIONS; without it the browser has full access and submits forms for real (dev, test or staging only) |
| `secrets` | `{ "origins": ["https://login.example.com"] }`: sign-in origins (an SSO provider's pages) where the recording agent may type an `{env:...}` value, besides the base URL's origin, the APIs' and those the scenario writes; each a scheme and a host with no path |
| `ci` | Where `saffron runs` and `import --run` find CI runs: `{"provider": "github" \| "azure", "organization": ..., "project": ...}`. Unset, an Azure Repos remote means Azure Pipelines (through `az`), anything else GitHub Actions (through `gh`). `organization` and `project` are for a GitHub repository built by Azure Pipelines. `cacheRuns` and `cacheMB` cap the runs viewed into `.saffron/ci/` (default 10 and 1024) |
| `db` | The database that database steps check and seed (PostgreSQL, MySQL, SQL Server, Oracle, SQLite, MariaDB, CockroachDB, MongoDB, DynamoDB or Firestore, by the URL's scheme; `npm install node-sql-parser` and `pg`, `mysql2`, `mssql` or `oracledb@6` for a SQL engine, none for SQLite's driver, or `mongodb`, `@aws-sdk/client-dynamodb` or `@google-cloud/firestore@7` alone): `{"url": "{env:DATABASE_URL}", "writes": false, "allow": ["shop_test"]}`. `url` must be an `{env:...}` reference; `writes` (default `false`) lets `Given` and `When` steps insert and update; `allow` lists the hosts or database names a write may go to (one match is enough); `timeout` (default 3000 ms) is how long a check reads again, and a "not in the database" check must hold that long; `cleanup` is `"all"` (default: delete inserts, put updated rows back), `"inserts"` or `"none"`. When a renamed table or column breaks a check's query, the agent may heal the query, never its values, its expected rows or its row count. `redactColumns` lists columns whose values the recording agent never sees; several databases go under `databases` by name, each with these settings, and a step names the one it reads ("in the orders database"). |
| `mobile` | The devices and apps `@mobile` scenarios run on (preview): `{"ios": {"bundleId": ..., "device": "iPhone 17", "app": ...}, "android": {"bundleId": ..., "device": "Pixel_9_Pro", "app": "app-debug.apk"}}` (`"devices": [...]` in place of `device` runs a platform's scenarios on several devices at once, with `workers`), plus `platforms`, `actionTimeoutMs`, `readyTimeoutMs`, `scrollLimit`; `saffron init --mobile` writes it. `ios`, `android` or `platforms` at the top level is refused: they go inside `mobile`. Until a device is set up, run the browser suite with `--filter "not @mobile"`. See [Native app tests](mobile.md) |
| `api` | The API under test: `{"baseURL": ..., "contract": "api/openapi.json", "transcript": "on-failure"}`. `baseURL` is where API steps' relative paths go (unset: the run's `baseURL`); `contract` is the pinned OpenAPI 3 document schema checks validate against (`saffron api pin` writes it), and a change to it, or to which file it names, makes the recordings checked against it stale; `transcript` keeps each scenario's requests and responses for the report and `saffron trace`: `"on-failure"` (default), `"on"` or `"off"` (statuses and timings only); `services` names more APIs, each `{"baseURL": ..., "contract": ...}`, which a request names instead of a host (`--api-url name=<url>` points one elsewhere for a run). A key Saffron does not read under `api` or a service is refused. See [API tests](api.md) |

## CLI

| Command | Purpose |
|---|---|
| `saffron run [paths] [--filter <tag expression>] [--no-agent] [--plan [--json]] [--rerecord] [--strict] [--no-hooks] [--no-verify] [--no-reuse] [--env name] [--base-url u] [--api-url [name=]u] [--max-cost usd] [--max-agent-minutes m] [--max-session-minutes m] [--stability-proofs n] [--browser b[,b...]] [--device name] [--viewport WxH] [--workers n] [--agent-workers n] [--shard i/n] [--shard-by scenario\|file] [--platform ios\|android] [--provider p] [--model m] [--heal-model m] [--headed] [--trace mode] [--video mode] [--a11y \| --no-a11y]` | Run; cached replay, agent on misses/failures. A path takes a line (`features/x.saffron:12`, any line inside the scenario; an Examples row's line runs that row) or a name (`features/x.saffron:Successful login`, `:Roles (example 2)`), in quotes when it is digits alone (`'features/x.saffron:"2024"'` or `features/x.saffron:\"2024\"`, so the shell keeps them); a line or name no scenario owns exits 2. `--filter` takes tags or an expression (`"@e2e and not @wip"`). `--plan` prints what the run would replay, record or refuse and the agent sessions it needs, and stops (a browser scenario counts once per browser, `@api` and `@mobile` once). `--rerecord` records the selected scenarios afresh. `--shard 2/4` runs one part of the suite on one CI machine and writes `shard-2-of-4.json` instead of `latest.json`, with the job's `--platform` or `--browser` after it (`shard-1-of-1-ios.json`): match `shard-*.json`; `--trace retain-on-failure` keeps an execution trace of each scenario that is not green; `--platform ios` runs `@mobile` scenarios on one platform |
| `saffron diff [files...] [--json] [--html [file.html]]` | What each pending proposal changes in the committed recording, action by action, with its notes per step, each row's proof, and the feature edits `accept --with-feature-edit` would apply; `--html` writes a review page (`.saffron/reports/review.html`) |
| `saffron eject [files...] [-o dir] [--force] [--json]` | Write the committed recordings as Playwright Test specs you own (default `playwright/`), never looser than replay; `@mobile` scenarios as Mobilewright Test specs in `mobilewright/`, one per feature and platform; run those with `npx mobilewright test` after installing `@mobilewright/test@1.0.0` and `mobilewright@1.0.0` (eject writes `mobilewright.config.ts` when there is none, and writes it again while unedited); what has no faithful form (an `@mobile` scenario with an API or database step, several people or a cloud device, or one a run refuses, MongoDB, DynamoDB or Firestore database steps (the SQL engines export as real driver calls), a pending or stale recording, a check that compares or adds up amounts) is a `test.fixme` with the reason. The specs do not run `setup`, `teardown` or `reset`. Set `retries: 0` for them in your Playwright config (eject warns otherwise: a retry sends a scenario's writes again); a kept spec edited since eject wrote it is listed and its tests count as not written (`--force` replaces it). The specs and `saffron-helpers.ts` stay as the version that wrote them: after updating `saffron-ai`, a project that keeps exported tests gets its fixes (what a failure's message masks, how a check looks again after a reload) only when eject runs again, and a helper file edited since is kept too. Exit 1 when no test could be exported (each would be a `test.fixme`, or there is none); a kept spec's tests count by what eject would have written |
| `saffron coverage [--json] [--write] [--base ref [--markdown] [--fail-on-loss]]` | Requirement tags (`requirementTag`) mapped to scenarios, their recorded checks and last verdict; `--write` saves `.saffron/coverage.json` (commit it: it is `verify`'s baseline); `--base origin/main` lists scenarios removed, requirements uncovered and checks weakened, `--fail-on-loss` exits 1 on any. `--markdown` and `--fail-on-loss` without `--base` exit 2 |
| `saffron trace [scenario] [--port n] [--no-open] [--step n] [--explain] [--page [n] [--element e]] [--json] [--run startedAt]` | Open the execution replay of a scenario from the last run (scenario name, feature path or `feature:scenario`, `feature:scenario@browser` after a browser matrix; default: every traced scenario in one replay, opening on a red one, else a yellow one); `--step` opens it on a step; `--explain` prints the facts of a failure, with no AI, and `--page` the page after a step (or one element of it), each as data with `--json`; `--json` alone prints the parsed trace; `--run` opens it only while the last run is that one; `--run <CI run id>` replays a CI run's traces from `.saffron/ci/` instead, view only (no Accept or Reject) |
| `saffron accept [file[#revision]... \| --all] [--include-unverified] [--include-imported] [--include-flagged categories] [--with-feature-edit] [--propagate] [--step-set name]` | Promote proposals (`--all` skips ones that are UNVERIFIED or not checked unless `--include-unverified`, ones imported from a CI run unless `--include-imported`, ones held by a note unless `--include-flagged` names each of its notes (`insensitive-check,behavior-change`; never a healed database check), and says what it left out; and an Outline proposal that fails a row; a named file is accepted as before); `#revision` (from `status --json`) refuses a proposal replaced since it was listed; `--step-set "Sign in"` files only that StepSet's proved steps and leaves the proposal pending (from a device's proposal, for that platform only); `--with-feature-edit` rewrites adapted steps in the feature file; `--propagate` applies a heal's locator fix to every cache using that locator |
| `saffron reject [file[#revision]... \| --all]` | Discard proposals |
| `saffron prune [--yes] [--check] [--json]` | List recordings no scenario owns any more; `--yes` deletes them, `--check` exits 1 for CI |
| `saffron a11y [--check] [--json]` | The accessibility problems the last run found, each with its element, its place and the fix. `--check`: exit 1 on a new one, 2 when not everything was looked at. `accept` and `prune` change the list of known ones and are a person's to run |
| `saffron status [--json]` | Project overview: files and scenarios with cache state, tags, pending proposals, last run, history, vocabulary health, effective config |
| `saffron steps [search] [--json] [--snippets]` | The step vocabulary with recorded/divergent/unrecorded badges |
| `saffron plan [area] [--json]` | The test plans in `test-plans/`: each scenario, whether a person approved it, its oracle, its test and whether that is recorded, and the two comments to put above a test. No AI, no run. Exit 2 for an area with no plan |
| `saffron author <prose-file> [-o file] [--provider p] [--model m]` | Draft a `.saffron` file (one AI call, no browser) from plain-paragraph requirements, or from the approved scenarios of a test plan (`test-plans/<area>.md`) that have no test yet, in the project's vocabulary. Exit 2 when the plan has none approved or cannot be read, 1 when the output file exists or the draft does not parse (kept as `<name>.saffron.draft` with the reason) |
| `saffron login [provider]` | Check that a provider can record and heal here and list what is missing; `saffron login cursor` also runs Cursor's one-time sign-in, `saffron login antigravity` also allows Saffron's tools in agy |
| `saffron mcp` / `saffron lsp` | MCP tools for AI assistants (`search_steps`, `list_step_sets`, `project_status`, `run_plan`, `api_contract`, `verify`, `explain_failure`, `trace_page`, and Saffron Planner's `explore_*`, a browser that submits forms for real, and `save_test_plan`) / language server for editors |
| `saffron ui [--port n] [--no-open]` | Run and review in a local page, for people, not agents |
| `saffron api pin <source> [--out file] [--service name]` | Pin the API contract: fetch an OpenAPI 3 document from a Swagger UI page, a document URL or a file, and write it as JSON (default `api/openapi.json`, or `api/<name>.json` with `--service`). Add it to the config as `api.contract`, or as `api.services.<name>.contract` |
| `saffron init [--examples] [--agents list] [--mobile] [--no-planner]` | Install this skill and Saffron Planner (its skill and two agents; `--no-planner` leaves them out) into the project's agent directories, register MCP, add an AGENTS.md block, scaffold config; `--examples` adds the Saucedemo example suite; `--mobile` adds the `mobile` block, an `@mobile` example and Mobile MCP |
| `saffron report [--merge [paths]] \| --run <id> [--provider p] [--allow-fork] [--max-download MB] [--json \| --panel]` | Open the latest HTML report; `--merge` combines a complete set of shard reports into `latest.json`, `latest.html` and one history line; every shard must have run the same suite against the same base URL and APIs, in the same browser, with the same `--env`, `--device` and `--viewport` (exit 2 otherwise: merge one environment at a time); a CI run's iOS and Android jobs merge into one run, each platform's shards complete on their own, a browser or API scenario both ran counted once and red when either was; it exits as run does: 2 when a shard's `setup` failed, else 1 on a red (or a pending review with `strict` on), else 2 when a shard's `teardown` failed. `--run` views a CI run's results without importing: downloaded once into `.saffron/ci/` (newest 10 runs and 1 GB unless `ci.cacheRuns` and `ci.cacheMB` say otherwise), checked like an import, proposals judged importable or not with the reason, nothing filed. No bundle exits 0 with `reasonKind` `running`, `expired` or `none`; over `--max-download` exits 2 with `kind: "too-large"` and `sizeBytes`. `saffron import --run` reuses the download. `--panel` prints the run's results as the one HTML page the editors' CI results panel shows |
| `saffron dashboard [--stdout] [--no-open]` | The suite's quality from the run history (failing and for how long, flaky, repeatedly healed, never run, slowest, trends, per tag); writes and opens `.saffron/reports/dashboard.html`, `--stdout` prints it |
| `saffron export [-o file] [--branch name [--base branch]] [--report-only]` | Pack the pending proposals, the run's report, screenshots and traces into one bundle (default `.saffron/reports/saffron-bundle.zip`). `--report-only` writes a summary instead (report and screenshots only, `saffron-summary.zip`): upload it as a `saffron-summary*` artifact on every run so any run's results can be viewed; a run that left only summaries has nothing to import. In CI write it with `--out <file outside .saffron>` and upload that file as an artifact (`upload-artifact` skips hidden folders). `--branch` also pushes the proposals as a new branch and opens a draft pull request (GitHub through `gh`, Azure DevOps through `az`); exit 1 only when the branch is pushed but the pull request could not be opened |
| `saffron runs [--branch b] [--limit n] [--provider github\|azure] [--json]` | The branch's CI runs, with how many of each run's proposals are pending here; exit 2 when `gh` or `az` is missing or signed out |
| `saffron import <bundles...> \| --run <id> [--allow-fork] [--overwrite] [--allow-unknown-repository] [--json]` | Bring a CI run's bundle (a file, a folder holding `saffron-bundle*.zip` or `saffron-summary*.zip`, or an http(s) URL) into this checkout: its proposals (each checked against the files here), report and traces. Shards are merged by the same rules as `report --merge`, a partial set included. `--run` refuses a run a fork's pull request started unless `--allow-fork`. Then `saffron diff`, and `saffron accept <file>` (or `--all --include-imported`). Exit 1 when a proposal was not imported, 2 when the bundle was refused |

Exit codes: 0 green/yellow, 1 red (or yellow with `--strict`), 2 usage /
preflight (e.g. a missing `{env:VAR}`, a failed `setup` or `teardown`, two
scenarios sharing a recording, a scenario named like another's Examples
row) or any expected failure, printed as one line (`SAFFRON_DEBUG=1` shows
the stack). A run stopped by Ctrl-C writes the report of what finished,
marked interrupted, and exits 130 (SIGTERM 143, SIGHUP 129).

## AI access

Recording and healing need the configured provider's login on the machine,
or its API key. Claude (default): `ANTHROPIC_API_KEY`, or a Claude Code login. Codex: a
ChatGPT-plan `npx @openai/codex login`, or `CODEX_API_KEY` (or `OPENAI_API_KEY`), plus `npm i -D "@openai/codex-sdk@>=0.158.0"`. Antigravity:
Google's `agy` CLI, signed in once or with `GEMINI_API_KEY`, then `npx saffron login antigravity`
(allows Saffron's tools in agy's settings). A Codex or Antigravity login wins over a key. Cursor: `npm i -D @cursor/sdk`
and `npx saffron login cursor`. `npx saffron login` lists what is missing.
Replay-only runs (`--no-agent`) need none: that is the normal CI mode once
caches are committed. With no `model` configured the provider's default
model is used; set `model` (and `healModel`) to pin one. On a Claude
subscription login the report shows the 5-hour plan window used and the
API-equivalent dollars; on a key it shows what was billed; Codex,
Antigravity and Cursor report tokens only.

## IDE integration

The VS Code extension and the JetBrains plugin add right-click Run on
`.saffron` files, a Saffron panel (feature files, tags, proposals to
accept or reject, vocabulary health, config), which reads `saffron status
--json`, and the suite's quality dashboard in the editor. Nothing there is
required for agents; the CLI is the same surface.

## Recommended CI

```bash
npx playwright install chromium
npx saffron run --no-agent --strict     # replay committed caches; no AI, no surprises
```

A job that runs only `@api` scenarios (`--filter @api`) starts no browser,
so it can skip `npx playwright install`.

Record new scenarios on developer machines. A CI job that may heal (it
has the provider's login or key) runs without `--no-agent`, and its heals
travel to the reviewer as a bundle, never lost with the CI workspace:

```yaml
# GitHub Actions
- run: npx saffron run --strict
- name: Saffron bundle
  if: failure()
  run: npx saffron export --out saffron-bundle.zip
- uses: actions/upload-artifact@v4
  if: failure()
  with:
    name: saffron-bundle
    path: saffron-bundle.zip
    overwrite: true    # a re-run replaces the bundle
```

Azure Pipelines is the same: `saffron export --out
$(Build.ArtifactStagingDirectory)/saffron-bundle.zip`, then publish it as
the `saffron-bundle-$(System.JobAttempt)` artifact (the attempt in the
name, so a re-run does not collide). Keep the artifact name starting with
`saffron-bundle`: that is what `saffron import --run` and both editors'
CI runs views download. Upload a file outside `.saffron/` (`--out`), as
`upload-artifact` leaves hidden folders out.

On the reviewer's checkout: `npx saffron runs`, then `npx saffron import
--run <id>`, then `saffron diff`, `saffron accept` and commit
`.saffron/cache/`. For review in a pull request instead, add `--branch
saffron/heal-<run id>-<attempt>` to the export step: CI pushes the proposals (not
the caches) as a branch and opens a draft pull request whose description
says how to accept them; it needs a token that may push and open pull
requests.

## Reading a report

Per scenario: status, duration, AI calls and tokens (including prompt
cache reads/writes: the real bill), adaptation narrative, cache diff and
suggested feature edit for yellows, and a mark where the page has changed
since the recording. Trends vs. the previous run and 20-run sparklines come from
`.saffron/history.jsonl`; **chronic** scenarios (healing repeatedly) are
flagged: re-record those instead of paying for heals again.
