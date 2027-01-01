# Configuration, CLI and CI

## Project layout

```
your-project/
  features/               .feature and .saffron files
  test-plans/             test plans: what a person approved and answered → commit
  saffron.config.json
  saffron.extensions.json only with a helper or a plugin: the programs Saffron starts → commit
  .saffron/
    cache/                committed replay caches      → commit
    proposals/            pending AI proposals         → review, then gone
    history.jsonl         one line per run (trends)    → commit recommended
    accessibility.json    accepted accessibility problems → commit
    reports/              latest.html / latest.json (junit.xml with results.junit) → git-ignore
    artifacts/            screenshots and traces (latest run)  → git-ignore
    ci/                   CI runs viewed without importing     → ignored by its own .gitignore
    context/              the planner's notes from tickets     → git-ignore
    plan-shots/           the planner's pictures of the app    → git-ignore
```

## `saffron.config.json`

Every setting is optional. It stands at the top of the file or in a block
with those of its kind. The table below writes the block before the name:
`ai.maxCostUsd` is `{ "ai": { "maxCostUsd": 5 } }`.

Three of the blocks are new: `ai` (who records and heals, how carefully,
what it may cost), `results` (what is kept of a run) and `hooks` (the
commands around a run). Their 22 settings stood at the top before, and go
on working there. **Before you write one of the 22, decide where it goes.**
The first of these that is true decides:

1. **The file already has the setting**, at the top or in its block: change
   it where it stands. Never write it a second time: a setting at the top
   and in its block stops every command (exit 2).
2. **The project's saffron-ai is 1.8.4 or older** (`npx saffron --version`):
   write it at the top. That version passes over the three blocks with a
   warning, so a spending limit or a setup command in one does not count.
3. **The file has others of the 22 at the top, and none of the three
   blocks**: keep that form, and write it at the top.
4. Otherwise write it in its block.

If the file has one of the three blocks and saffron-ai is 1.8.4 or older,
tell the person: nothing in that block counts until saffron-ai is updated.

Two settings are newer and stand only in `ai`, whatever form the file has:
`ai.accounts` and `ai.models`. They need saffron-ai 1.8.6. Version 1.8.5
stops on them (exit 2), and 1.8.4 and older pass over the whole block and
record with Claude, so every machine and CI job is updated first. They
take the place of older settings: with `ai.accounts`, take `provider`,
`model` and `healModel` out of the file, from the top and from `ai`; with
`ai.models` alone, take `model` and `healModel` out. Beside each other they
stop every command.

**Whose accounts are they?** `ai.accounts` is for everyone who uses the
project. One person's own plan goes in that person's `.env` instead, as
`SAFFRON_PROVIDER=codex:plan,claude:plan`, and the file stays as it is: its
`provider` gives way, and its `model` and `healModel` stay with the provider
they were written for. `npx saffron status` shows the order that counts
(`status --json` shows only the file).

A setting that does not belong in one of these blocks stops every command
too. Easy to mix up:

- `strict` stands at the top (a yellow result exits 1).
  `ai.assertionPolicy`, which can have the value `"strict"`, says which
  checks may adapt.
- `workers` stands at the top (replays side by side, no AI).
  `ai.agentWorkers` is how many paid agent sessions run at once.
- `ai.provider` says whose agent records (`"claude"`), `ci.provider` where
  CI runs (`"github"`).
- `retries` stands at the top, in none of the three blocks.
- `hooks.hookTimeoutMs` keeps its whole name: `hooks.timeoutMs` is refused,
  as is any name in the three blocks that is not one of their settings.

To see where a setting stands, read the file. `npx saffron status --json`
lists each under its own name, without its block (`config.effective`), and
names in `config.loose` those at the top that have a block now.

**Never run `npx saffron config tidy` unasked.** It moves the settings at
the top into their blocks and so rewrites a committed file. No value
changes, and nobody has to do it. When a person wants it, every machine and
CI job that runs the tests needs a saffron-ai newer than 1.8.4 first, and so
does a Claude Code or Codex plugin pinned to a version. Then run it without
`--yes`: it prints the blocks, and with nobody to answer it writes nothing
and exits 2. Show the person what it printed, and run it with `--yes` only
after their yes.

```json
{
  "baseURL": "https://stage.your-app.com",
  "features": "features",
  "browser": "chromium",
  "workers": 1,
  "retries": 1,
  "actionTimeoutMs": 5000,
  "pollIntervalMs": 100,
  "strict": false,
  "storageState": ".auth/state.json",
  "dataDir": "data",

  "ai": {
    "accounts": ["claude:plan"],
    "models": { "claude": "claude-sonnet-5" },
    "maxTurns": 100,
    "snapshotMode": "none",
    "reuseSteps": true,
    "verifyProposals": true,
    "assertionPolicy": "strict"
  },

  "results": {
    "trace": "retain-on-failure",
    "screenshot": "viewport"
  },

  "hooks": {
    "setup": "npm run seed",
    "teardown": "npm run clean"
  }
}
```

| Key | Meaning |
|---|---|
| `baseURL` | App under test; steps say "the login page", not full URLs |
| `features` | Folder of the `.feature` and `.saffron` files (default `features`) |
| `browser` | `chromium` / `chrome` / `msedge` / `firefox` / `webkit`: replay runs anywhere; recording and healing need one of the first three. `chrome` and `msedge` must be installed on the machine. A list runs the suite in each into one report (browser matrix; Chromium-family first) |
| `device` / `viewport` | A Playwright device profile (`"iPhone 15"`) and/or a `"WIDTHxHEIGHT"` size for every scenario; a desktop recording replays under it or fails at the step that differs |
| `workers` | Parallel replay workers; scenarios tagged `@serial` or `@serial:<name>` still run one at a time per name |
| `shardBy` | How `--shard` splits the suite: `"scenario"` (default) or `"file"` (each feature file on one machine) |
| `retries` | Extra attempts per action with backoff before a step fails and the agent heals (default 1). Not a scenario re-run; reports show a `retried ×N` chip |
| `actionTimeoutMs` | Budget for one action: Playwright's actionability wait and the deadline for a polled assertion (default 5000) |
| `pollIntervalMs` | How often a polled assertion re-checks the page inside that budget (default 100, minimum 10) |
| `strict` | Yellow (passed-with-adaptation) exits 1 until reviewed: cached-green-only CI |
| `storageState` | Playwright storage-state JSON so replays and the agent start authenticated (`npx playwright open --save-storage=.auth/state.json <url>`) |
| `sessions` | Per browser session (`As "buyer" ...`): `{ "buyer": { "storageState": ".auth/buyer.json" } }` starts that session signed in as its own person; others, and the default session, take `storageState` |
| `dataDir` | Folder of JSON and CSV files read by `{data:file.key}` tokens and by `Examples: {data:file}` (default `data`). Committed; not for secrets |
| `env` | The environment to use when a command names none; also lays `data/<file>.<env>.json` over `data/<file>.json`. `SAFFRON_ENV`, then `--env`, win over it. Required with `environments`, and one of them |
| `environments` | saffron-ai 1.8.6 and older ignore this and run on the top `baseURL` with the top `hooks`: check `npx saffron --version` first. Named environments: `{ "test": { "baseURL": "...", "hooks": { "setup": "..." } } }`, run with `--env test`. Each holds only what differs there (`baseURL`, `api` without `contract`, `db`, `capabilities`, `storageState`, `sessions`, `secrets`, `hooks`), over the top of the file. `.env.test` goes over `.env`. `setup`, `teardown` and `reset` run only where an environment lists them. Never point `hooks` at production, and add `.env.*` to `.gitignore`. What is not listed or missing in `.env.test` comes from `.env`, with a note only: create the file on every machine and in CI. A secret goes in `.env.<name>`, any other value that differs in `data/<file>.<name>.json`, which is committed. The MCP tools work on the one in `env`, or in `SAFFRON_ENV`: for another, use the command line with `--env`. One seed command for several reads `SAFFRON_ENV` or `SAFFRON_BASE_URL`. With an address in each environment, take the one at the top out. To keep scenarios that write data off production, give it `"capabilities": { "test-data": false }` and tag them `@requires:test-data`: they are refused there |
| `recordOn` | The one environment that records and heals (default: `env`). The others replay only, and are red where a recording is missing: record on this one |
| `timezone` | IANA zone (`"Europe/Berlin"`) the browser runs in and `{date...}` tokens count days in (default: the machine's) |
| `dateLocale` | Locale of month and weekday names in `{date...}` tokens that name none (default `en-US`) |
| `requirementTag` | Regular expression for the tags that name a requirement (default matches `@REQ-12`, `@WA-TC1`): what `saffron coverage` maps, and the requirement keys a test plan may name |
| `capabilities` | What this environment lacks, by name: `{ "issuer-redirect": false }`. A scenario tagged `@requires:issuer-redirect` is red there, blocked by the environment, never recorded or healed around it |
| `ai.accounts` | The AI accounts that record and heal, used from the top: `["claude:plan", "codex:plan", "codex:key"]`. When one runs out, the next takes over and the scenario at work starts again on it. One that is not ready here (its package is missing, signed out, no key set) is left out, and the run says so (the next one then works from the start): set each up as in "AI access" below, and check with `npx saffron login`, which exits 0 when one of them is ready. Claude's paid extra usage is used only when no other account is left. Each says who pays: `:plan` a subscription this machine is signed in to, `:key` an API key, billed per use, whose value stays in the environment or `.env`; `claude:cloud` is a company's Bedrock, Vertex or gateway. The names: `claude:plan`, `claude:key`, `claude:cloud`, `codex:plan`, `codex:key`, `antigravity:plan`, `cursor:plan`. **Never add a `:key` the person did not ask for: it costs them money.** A person's own order goes in their `.env` (`SAFFRON_PROVIDER`, as above). It wins over the file, and a real environment variable wins over `.env`. For one run: `--provider codex:plan,claude:plan` |
| `ai.models` | The model of each, by provider (`"claude"`) or by one account (`"codex:key"`), which wins: a name, or `{"record": ..., "heal": ...}`. Leave `heal` out: a cheaper one is not advised |
| `ai.provider` | One provider, by its own rule for who pays (a set `ANTHROPIC_API_KEY` is billed before a Claude login). Not beside `ai.accounts`. Whose agent records and heals, on its login on this machine: `claude` (default), `codex` (ChatGPT plan), `antigravity` (Google AI Pro/Ultra via the `agy` CLI, experimental), `cursor` (not yet verified live). Also `--provider`. Where CI runs is `ci.provider` |
| `ai.model` | Not beside `ai.accounts` or `ai.models`. Model in the provider's own names (unset: the provider's default). A `--provider` run on another provider ignores it |
| `ai.healModel` | Another model for heal sessions only. Leave it unset: a cheaper one is not advised, as a heal must understand what the whole scenario is for |
| `ai.antigravityApiKey` | `true`: Antigravity signs in with `GEMINI_API_KEY` even beside an agy login (default: a login wins) |
| `ai.maxTurns` | How many turns one agent session may take (default 100). One that reaches the limit unfinished is stopped, and its scenario is red with that reason. Look first at what the agent kept trying; raise it only for a very long scenario |
| `ai.snapshotMode` | `none` (default) or `full`: the agent is also shown what each click, or text sent with Enter, changed on the page. It costs more. Use it when the agent cannot find its way on a page that changes a lot. It does not help with a trace on, with several people or with several open tabs |
| `ai.agentWorkers` | Agent sessions (record, heal) that may run at once, each in its own browser (default 1; each is a paid session) |
| `ai.reuseSteps` | Seed new recordings from existing step recordings (default true), within one medium: an `@api` recording never seeds a browser step, nor the reverse, and a platform only its own |
| `ai.verifyProposals` | Proof-replay every recording zero-AI before filing (default true) |
| `ai.stabilityProofs` / `ai.rowProofs` | Extra proof replays of a new recording, 0 to 10 (default 0; a failure holds it as `unstable recording:`) / how many other Outline rows a recording is proved on before filing (default every row) |
| `ai.assertionPolicy` | `strict` (default) or `adaptable-mid`: checks in the middle may be adapted, or reached through a page the app added; the final assertion block is always strict |
| `ai.maxCostUsd` / `ai.maxAgentMinutes` / `ai.maxSessionMinutes` | Budgets: start no new agent session once the run's AI cost or time reaches the limit (the rest is red, blocked by the budget; no other of `ai.accounts` takes over) / end one session that has gone on that long. A session with no price (a provider that reports none, a session stopped before it finished) is not counted: the totals say "plus N sessions with no price reported" (`unpricedSessions`), so limit time too; a stopped session whose provider reports tokens only at the end adds "tokens incomplete for N stopped sessions" (`tokensIncompleteSessions`). Also `--max-cost`, `--max-agent-minutes`, `--max-session-minutes` |
| `results.trace` | `off` (default), `on` or `retain-on-failure`: keep an execution trace per scenario (unset, `verify` still keeps a red scenario's; writing `off` stops that); `saffron trace` opens it as a replay with the page inspectable at every step (on a device: the screen after each action; `results.video` records the device's screen) |
| `results.video` | `off` (default), `on` or `retain-on-failure`: keep a video of each scenario's run, `video.webm` beside its screenshots (a device scenario: `video.mp4`, the device's screen); also `--video` |
| `results.screenshot` | Screenshot of the failing tab when a step fails: `viewport` (default), `full-page`, `off`. Shown in the report; paths in `latest.json` under `evidence`; files in `.saffron/artifacts/` (git-ignore it) |
| `results.junit` | `false` (default), `true` or a path that ends in `.xml`: the results as a JUnit XML file too, for a CI service to show; `true` writes `.saffron/reports/junit.xml`. Update every machine, CI and the plugin first: 1.8.5 to 1.8.8 stop at it, and 1.8.4 and older ignore it and write no file. The Saffron report is always written. Red is a failure, a scenario that was not run an error, yellow a pass that names its proposal (a failure with `strict`). A path outside `.saffron/reports/` needs a line in `.gitignore`. It goes only in `results`, never at the top |
| `hooks.setup` / `hooks.teardown` | shell command or list, run once before / after the run in the project root (seed and clean test data). With `environments`, only those an environment lists in its own `hooks` run, `hooks.reset` too. Failed setup: exit 2, nothing runs. Teardown always runs. They receive `SAFFRON_BASE_URL` and `SAFFRON_ENV`. `--no-hooks` skips them; `hooks.hookTimeoutMs` bounds each. A hook's output goes through Saffron and it sees no terminal: send a background process's output to a file (`server > server.log 2>&1 &`) |
| `hooks.reset` | shell command or list run before each fresh execution a recording or a proof opens (never before an ordinary replay), so a scenario that writes data starts each attempt from the same state; gets `SAFFRON_SCENARIO`, `SAFFRON_FEATURE` and `SAFFRON_RESET_FOR` (`recording` or `proof`). With it, recordings run one at a time |
| `hooks.hookTimeoutMs` | How long one hook command may take, in milliseconds (default 300000, five minutes). Then it is stopped and counts as failed |
| `api` | The API under test: `{"baseURL": ..., "contract": "api/openapi.json", "transcript": "on-failure"}`. `baseURL` is where API steps' relative paths go (unset: the run's `baseURL`); `contract` is the pinned OpenAPI 3 document schema checks validate against (`saffron api pin` writes it), and a change to it, or to which file it names, makes the recordings checked against it stale; `transcript` keeps each scenario's requests and responses for the report and `saffron trace`: `"on-failure"` (default), `"on"` or `"off"` (statuses and timings only); `services` names more APIs, each `{"baseURL": ..., "contract": ..., "headers": {"X-Api-Key": "{env:NAME}"}}`, which a request names instead of a host (`--api-url name=<url>` points one elsewhere for a run). A program Saffron starts is not named here but in `saffron.extensions.json` ([helpers and plugins](helpers.md)). A key Saffron does not read under `api` or a service is refused. See [API tests](api.md) |
| `db` | The database that database steps check and seed (PostgreSQL, MySQL, SQL Server, Oracle, SQLite, MariaDB, CockroachDB, MongoDB, DynamoDB or Firestore, by the URL's scheme; `npm install node-sql-parser` and `pg`, `mysql2`, `mssql` or `oracledb@6` for a SQL engine, none for SQLite's driver, or `mongodb`, `@aws-sdk/client-dynamodb` or `@google-cloud/firestore@7` alone): `{"url": "{env:DATABASE_URL}", "writes": false, "allow": ["shop_test"]}`. `url` must be an `{env:...}` reference; `writes` (default `false`) lets `Given` and `When` steps insert and update; `allow` lists the hosts or database names a write may go to (one match is enough); `timeout` (default 3000 ms) is how long a check reads again, and a "not in the database" check must hold that long; `cleanup` is `"all"` (default: delete inserts, put updated rows back), `"inserts"` or `"none"`. When a renamed table or column breaks a check's query, the agent may heal the query, never its values, its expected rows or its row count. `redactColumns` lists columns whose values the recording agent never sees; several databases go under `databases` by name, each with these settings, and a step names the one it reads ("in the orders database"). |
| `mobile` | The devices and apps `@mobile` scenarios run on (preview): `{"ios": {"bundleId": ..., "device": "iPhone 17", "app": ...}, "android": {"bundleId": ..., "device": "Pixel_9_Pro", "app": "app-debug.apk"}}` (`"devices": [...]` in place of `device` runs a platform's scenarios on several devices at once, with `workers`), plus `platforms`, `actionTimeoutMs`, `readyTimeoutMs`, `scrollLimit`; `saffron init --mobile` writes it. `ios`, `android` or `platforms` at the top level is refused: they go inside `mobile`. Until a device is set up, run the browser suite with `--filter "not @mobile"`. See [Native app tests](mobile.md) |
| `accessibility` | Accessibility checks: `scan` (default `false`; also `--a11y`) checks every page the scenarios pass through, `failTests` `"never"`, `"steps"` (default: only a `Then` that checks for it may fail) or `"always"`, `standard` (`"wcag22aa"`), `exclude` (CSS selectors no check looks at), `advice` (default `false`: adds advice on headings, page regions and table headers, beyond WCAG, to the report's Accessibility view; it does nothing without `scan` or `--a11y`, fails nothing, and is not in `saffron a11y --check`). Known problems are in `.saffron/accessibility.json`, committed, written by `saffron a11y accept` |
| `transport` | How to reach a browser or API that is not on this machine: `browser.cdpEndpoint` (records and replays) or `browser.wsEndpoint` (replays only), `api.proxy`, `api.ignoreHTTPSErrors`, `api.headers` (sent to every API under `api` and `api.services`, so ask the person before you name another host there to let a link with a key in it through: it gets these headers too), or a `module` deciding them at run time |
| `ci` | Where `saffron runs` and `import --run` find CI runs: `{"provider": "github" \| "azure", "organization": ..., "project": ...}`. Unset, an Azure Repos remote means Azure Pipelines (through `az`), anything else GitHub Actions (through `gh`). `organization` and `project` are for a GitHub repository built by Azure Pipelines. `cacheRuns` and `cacheMB` cap the runs viewed into `.saffron/ci/` (default 10 and 1024) |
| `secrets` | `{ "origins": ["https://login.example.com"] }`: sign-in origins (an SSO provider's pages) where the recording agent may type an `{env:...}` value, besides the base URL's origin, the APIs' and those the scenario writes; each a scheme and a host with no path |
| `explore` | `{ "hosts": ["https://login.example.com"], "readOnly": true }`: the planner's browser (`explore_*` tools of `saffron mcp`). `hosts`: origins it may visit besides the base URL's, each a scheme and a host with no path. `readOnly`: block every request but GET, HEAD and OPTIONS; without it the browser has full access and submits forms for real (dev, test or staging only) |

## CLI

| Command | Purpose |
|---|---|
| `saffron run [paths] [--filter <tag expression>] [--no-agent] [--plan [--json]] [--rerecord] [--strict] [--no-hooks] [--no-verify] [--no-reuse] [--env name] [--base-url u] [--api-url [name=]u] [--max-cost usd] [--max-agent-minutes m] [--max-session-minutes m] [--stability-proofs n] [--browser b[,b...]] [--device name] [--viewport WxH] [--workers n] [--agent-workers n] [--shard i/n] [--shard-by scenario\|file] [--platform ios\|android] [--provider p] [--model m] [--heal-model m] [--headed] [--trace mode] [--video mode] [--a11y \| --no-a11y]` | Run; cached replay, agent on misses/failures. A path takes a line (`features/x.saffron:12`, any line inside the scenario; an Examples row's line runs that row) or a name (`features/x.saffron:Successful login`, `:Roles (example 2)`), in quotes when it is digits alone (`'features/x.saffron:"2024"'` or `features/x.saffron:\"2024\"`, so the shell keeps them); a line or name no scenario owns exits 2. `--filter` takes tags or an expression (`"@e2e and not @wip"`). `--plan` prints what the run would replay, record or refuse and the agent sessions it needs, and stops (a browser scenario counts once per browser, `@api` and `@mobile` once). `--rerecord` records the selected scenarios afresh. `--shard 2/4` runs one part of the suite on one CI machine and writes `shard-2-of-4.json` instead of `latest.json`, with the job's `--platform` or `--browser` after it (`shard-1-of-1-ios.json`): match `shard-*.json`; `--trace retain-on-failure` keeps an execution trace of each scenario that is not green; `--platform ios` runs `@mobile` scenarios on one platform |
| `saffron diff [files...] [--json] [--html [file.html]]` | What each pending proposal changes in the committed recording, action by action, with its notes per step, each row's proof, and the feature edits `accept --with-feature-edit` would apply; `--html` writes a review page (`.saffron/reports/review.html`) |
| `saffron eject [files...] [-o dir] [--force] [--json]` | Write the committed recordings as Playwright Test specs you own (default `playwright/`), never looser than replay, the written checks of accessibility, of the keyboard focus and of an accessible name, description or error message included, but not the scan, the focus order or advice; `@mobile` scenarios as Mobilewright Test specs in `mobilewright/`, one per feature and platform; run those with `npx mobilewright test` after installing `@mobilewright/test@1.0.0` and `mobilewright@1.0.0` (eject writes `mobilewright.config.ts` when there is none, and writes it again while unedited); what has no faithful form (an `@mobile` scenario with an API or database step, several people or a cloud device, or one a run refuses, MongoDB, DynamoDB or Firestore database steps (the SQL engines export as real driver calls), a pending or stale recording, a check that compares or adds up amounts, an answer to a page's request that the pinned contract describes, when it is changed or made up with a value known only at the run) is a `test.fixme` with the reason. The specs do not run `setup`, `teardown` or `reset`. Playwright starts the helpers and plugins they call, and there these get the whole environment, not only what `env` names. Set `retries: 0` for them in your Playwright config (eject warns otherwise: a retry sends a scenario's writes again); a kept spec edited since eject wrote it is listed and its tests count as not written (`--force` replaces it). The specs and `saffron-helpers.ts` stay as the version that wrote them: after updating `saffron-ai`, a project that keeps exported tests gets its fixes (what a failure's message masks, how a check looks again after a reload) only when eject runs again, and a helper file edited since is kept too. Exit 1 when no test could be exported (each would be a `test.fixme`, or there is none); a kept spec's tests count by what eject would have written |
| `saffron plugin add <package> [--as name] [--yes]` | Name an installed plugin in `saffron.extensions.json`: shows what it starts and which variables it may read, and asks. `--yes` only after a person's yes ([Helpers and plugins](helpers.md)) |
| `saffron plugin check [folder]` | For who makes a plugin: checks the package, and starts its program once |
| `saffron coverage [--json] [--write] [--base ref [--markdown] [--fail-on-loss]]` | Requirement tags (`requirementTag`) mapped to scenarios, their recorded checks and last verdict; `--write` saves `.saffron/coverage.json` (commit it: it is `verify`'s baseline); `--base origin/main` lists scenarios removed, requirements uncovered and checks weakened, `--fail-on-loss` exits 1 on any. `--markdown` and `--fail-on-loss` without `--base` exit 2 |
| `saffron trace [scenario] [--port n] [--no-open] [--step n] [--explain] [--page [n] [--element e]] [--json] [--run startedAt]` | Open the execution replay of a scenario from the last run (scenario name, feature path or `feature:scenario`, `feature:scenario@browser` after a browser matrix; default: every traced scenario in one replay, opening on a red one, else a yellow one); `--step` opens it on a step; `--explain` prints the facts of a failure, with no AI, and `--page` the page after a step (or one element of it), each as data with `--json`; `--json` alone prints the parsed trace; `--run` opens it only while the last run is that one; `--run <CI run id>` replays a CI run's traces from `.saffron/ci/` instead, view only (no Accept or Reject) |
| `saffron accept [file[#revision]... \| --all] [--include-unverified] [--include-imported] [--include-flagged categories] [--with-feature-edit] [--propagate] [--step-set name]` | Promote proposals (`--all` skips ones that are UNVERIFIED or not checked unless `--include-unverified`, ones imported from a CI run unless `--include-imported`, ones held by a note unless `--include-flagged` names each of its notes (`insensitive-check,behavior-change`; never a healed database check), and says what it left out; and an Outline proposal that fails a row; a named file is accepted as before); `#revision` (from `status --json`) refuses a proposal replaced since it was listed; `--step-set "Sign in"` files only that StepSet's proved steps and leaves the proposal pending (from a device's proposal, for that platform only); `--with-feature-edit` rewrites adapted steps in the feature file; `--propagate` applies a heal's locator fix to every cache using that locator |
| `saffron reject [file[#revision]... \| --all]` | Discard proposals |
| `saffron prune [--yes] [--check] [--json]` | List recordings no scenario owns any more; `--yes` deletes them, `--check` exits 1 for CI |
| `saffron a11y [--check] [--json]` | The accessibility problems the last run found, each with its element, its place and the fix. `--check`: exit 1 on a new one, or when a written check did not hold or could not finish (whatever `failTests` says), else 2 when not everything was looked at. `accept` and `prune` change the list of known ones and are a person's to run |
| `saffron status [--json]` | Project overview: files and scenarios with cache state, tags, pending proposals, last run, history, vocabulary health, effective config, and how many settings stand at the top that have a block now |
| `saffron config tidy [--yes]` | Moves those settings of `saffron.config.json` into their blocks: shows them, asks, writes. A person's to run, or to agree to ([when](#saffronconfigjson)) |
| `saffron steps [search] [--json] [--snippets]` | The step vocabulary with recorded/divergent/unrecorded badges |
| `saffron plan [area] [--json]` | The test plans in `test-plans/`: each scenario, whether a person approved it, its oracle, its test and whether that is recorded, and the two comments to put above a test. No AI, no run. Exit 2 for an area with no plan |
| `saffron author <prose-file> [-o file] [--provider p] [--model m]` | Draft a `.saffron` file (one AI call, no browser) from plain-paragraph requirements, or from the approved scenarios of a test plan (`test-plans/<area>.md`) that have no test yet, in the project's vocabulary. Exit 2 when the plan has none approved or cannot be read, 1 when the output file exists or the draft does not parse (kept as `<name>.saffron.draft` with the reason) |
| `saffron login [provider]` | Check that a provider can record and heal here and list what is missing; `saffron login cursor` also runs Cursor's one-time sign-in, `saffron login antigravity` also allows Saffron's tools in agy; with `ai.accounts` and no name it says of each account whether it is ready and who pays |
| `saffron mcp` / `saffron lsp` | MCP tools for AI assistants (`search_steps`, `list_step_sets`, `project_status`, `run_plan`, `api_contract`, `verify`, `explain_failure`, `trace_page`, and Saffron Planner's `explore_*`, a browser that submits forms for real, and `save_test_plan`) / language server for editors |
| `saffron ui [--port n] [--no-open]` | Run and review in a local page, for people, not agents |
| `saffron api pin <source> [--out file] [--service name]` | Pin the API contract: fetch an OpenAPI 3 document from a Swagger UI page, a document URL or a file, and write it as JSON (default `api/openapi.json`, or `api/<name>.json` with `--service`). Add it to the config as `api.contract`, or as `api.services.<name>.contract` |
| `saffron init [--examples] [--agents list] [--mobile] [--no-planner]` | Install this skill and Saffron Planner (its skill and two agents; `--no-planner` leaves them out) into the project's agent directories, register MCP, add an AGENTS.md block, scaffold config; `--examples` adds the Saucedemo example suite; `--mobile` adds the `mobile` block, an `@mobile` example and Mobile MCP |
| `saffron report [--merge [paths]] \| --run <id> [--provider p] [--allow-fork] [--max-download MB] [--json \| --panel] \| [--markdown] [--comment [number]] [--title name]` | Open the latest HTML report; `--markdown` prints the last run as Markdown, for `$GITHUB_STEP_SUMMARY`; `--comment` keeps it as one comment on a GitHub pull request (`gh`, with `GH_TOKEN: ${{ github.token }}` and the job's `permissions` `contents: read` and `pull-requests: write`; give the step `if: always()`, or a red run leaves the earlier comment standing; the number is known in a pull request's own build), after `--merge` in a split run; both exit 0 whatever the run came to, 2 when this build's run wrote no report; `--title` gives each job of a matrix its own comment; `--merge` combines a complete set of shard reports into `latest.json`, `latest.html` and one history line; every shard must have run the same suite against the same base URL and APIs, in the same browser, with the same `--env`, `--device` and `--viewport` (exit 2 otherwise: merge one environment at a time); a CI run's iOS and Android jobs merge into one run, each platform's shards complete on their own, a browser or API scenario both ran counted once and red when either was; it exits as run does: 2 when a shard's `setup` failed, else 1 on a red (or a pending review with `strict` on), else 2 when a shard's `teardown` failed. `--run` views a CI run's results without importing: downloaded once into `.saffron/ci/` (newest 10 runs and 1 GB unless `ci.cacheRuns` and `ci.cacheMB` say otherwise), checked like an import, proposals judged importable or not with the reason, nothing filed. No bundle exits 0 with `reasonKind` `running`, `expired` or `none`; over `--max-download` exits 2 with `kind: "too-large"` and `sizeBytes`. `saffron import --run` reuses the download. `--panel` prints the run's results as the one HTML page the editors' CI results panel shows |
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
(allows Saffron's tools in agy's settings). A Codex or Antigravity login wins over a key. With `ai.accounts`, only what each account says is used:
`claude:plan` never takes a key, so where only a key is set, as in CI, set
`SAFFRON_PROVIDER=claude:key` in that job. A Gemini API key goes with
`"provider": "antigravity"` alone. Cursor: `npm i -D @cursor/sdk`
and `npx saffron login cursor`. `npx saffron login` lists what is missing.
Replay-only runs (`--no-agent`) need none: that is the normal CI mode once
caches are committed. With no `ai.models` or `ai.model` configured the provider's default
model is used; set one to pin it, for heals too. On a Claude
subscription login the report shows the 5-hour plan window used and the
API-equivalent dollars; on a key it shows what was billed; Codex,
Antigravity and Cursor report tokens only.

## IDE integration

The VS Code extension and the JetBrains plugin add right-click Run on
`.saffron` files, a Saffron panel (feature files, tags, proposals to
accept or reject, vocabulary health, config), which reads `saffron status
--json`, and the suite's quality dashboard in the editor. Nothing there is
required for agents; the CLI is the same surface.

saffron-ai ships a schema for each settings file, `saffron.schema.json` and
`saffron.extensions.schema.json`: every setting with its place, its values
and its default, for the installed version. From version 1.0.0, Saffron for
VS Code and for JetBrains complete and check the two files by them. For another editor, name
the schema in the file:
`"$schema": "./node_modules/saffron-ai/saffron.schema.json"`.

## Recommended CI

```bash
npx playwright install chromium
npx saffron run --no-agent --strict     # replay committed caches; no AI, no surprises
```

This runs accessibility tests (`@accessibility-test`) with the others, and a
violation fails it. Only the drawing of the focus order needs a job of its own
(`--filter @accessibility-test`), and `npx saffron a11y --check` after the run
is for a status of its own, or for what `--a11y` finds along the way. It reads the
report of that run (`.saffron/reports/latest.json`, not in git), so it goes in the same
job, also after a red run (GitHub Actions: `if: ${{ !cancelled() }}`). A red scenario
that stopped early gives exit code 2, as not everything was looked at.

To show the results on a GitHub pull request:

```yaml
permissions:
  contents: read
  pull-requests: write     # or GitHub refuses the comment
steps:
  # Install, and `npx saffron run --no-agent --strict`, as above.
  - name: Show the results
    if: always()           # after a red run too
    env:
      GH_TOKEN: ${{ github.token }}
    run: npx --no saffron report --markdown --comment >> "$GITHUB_STEP_SUMMARY"
```

A job that runs only `@api` scenarios (`--filter @api`) starts no browser,
so it can skip `npx playwright install`.

Record new scenarios on developer machines. A CI job that may heal (it
has the provider's login or key) runs without `--no-agent`, and its heals
travel to the reviewer as a bundle, never lost with the CI workspace. With
`ai.accounts` in the settings file, that step needs `SAFFRON_PROVIDER: claude:key`
in its `env:`, beside the key:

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
