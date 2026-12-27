# Saffron for Claude Code

One plugin gives Claude Code everything it needs to write and maintain
[Saffron](https://saffron-ai.io) tests well:

- **Language server** for `.saffron` and `.feature` files: Claude sees
  diagnostics after each edit (unknown or duplicate StepSet names, a set
  name missing the keyword, two scenarios that would share a recording, a
  scenario named like another's Examples row, near-duplicate wordings),
  and gets completion
  with recorded / divergent / unrecorded badges, StepSet and `{env:VAR}`
  go-to-definition, and hover.
- **MCP server** with `search_steps`, `list_step_sets`, `project_status`,
  `run_plan`, `api_contract`, `verify`, `explain_failure` and `trace_page`,
  so Claude reuses your recorded
  wordings, knows what is cached, pending review and tagged, sees what a
  run would record before it spends anything, writes API steps for the
  operations your pinned OpenAPI contract has, and verifies its own
  changes at zero AI against your reviewed coverage map. When a scenario is
  red, it reads what happened from the run already made. It also gives
  Saffron Planner its browser (`explore_*`) and saves its plans
  (`save_test_plan`).
- **The Saffron agent skill**: reuse the vocabulary, keep `Then` steps
  sacred, secrets as `{env:VAR}` and shared values as `{data:...}`,
  StepSets, several people in one scenario (`As "buyer"`), API tests
  (`@api`) against a pinned OpenAPI contract, database checks and seeds,
  message queues and other systems through a helper or a plugin
  (`saffron.extensions.json`, beta),
  native app tests on a simulator or emulator (`@mobile`, preview),
  accessibility checks in Saffron's own words (beta), the run → review →
  accept workflow, and reviewing a heal made in CI.
- **Saffron Planner** (the `saffron-planner` skill and its two agents): ask
  "Here is the ticket CART-1. Explore the cart page and plan the test
  cases", or start it with `/saffron:saffron-planner`. It reads the ticket
  (live Jira, Linear and Figma items are not yet verified), explores the
  running app and writes a test plan for you to approve. It submits forms
  for real, so point it only at dev, test or staging, never production.

## Install

```
/plugin marketplace add s-chathuranga-j/saffron-claude-plugin
/plugin install saffron@saffron
```

To update it, open `/plugin`, Marketplaces, saffron and choose Update
marketplace, then start a new session. Claude Code does this by itself
only when you turn on auto-update there.

The language server and MCP server run `saffron-ai` through `npx`,
pinned to the version this plugin was built from; the first start
downloads it. The plugin itself needs no sign-in. The `npx saffron`
commands below need the package in the project
(`npm install --save-dev saffron-ai`), and recording and healing need the
project's AI provider signed in as usual (`npx saffron run`). In a project
that uses the plugin, run `npx saffron init --no-mcp --agents agents` so
neither the MCP server nor the skills and agents are installed twice.

### Codex

```
codex plugin marketplace add s-chathuranga-j/saffron-claude-plugin
codex plugin add saffron@saffron
```

Codex gets the MCP server and the skills; its plugins have no language
server slot and carry no agents. For Saffron Planner run
`npx saffron init --no-mcp --agents agents` in the project, which installs
its two agents, then trust the project and start a new session. Codex then
lists each skill twice, as `saffron` and `saffron:saffron`; either works.
Saffron Planner has been tried live in Claude Code only so far.

## Requirements and data handling

Requires Node.js 22.12 or later. Saffron Planner explores your app in
Playwright's Chromium: install it once with
`npx -y -p saffron-ai@1.8.5 playwright install chromium`, which takes the
build this plugin's server uses. In a project with another version of
Playwright of its own, run the command `explore_start` gives instead. The
first server start downloads the
pinned Saffron package from npm. The MCP server reads the current
project's scenario files, vocabulary, configuration, cache and report
metadata. These can contain personal data supplied by the project.
The MCP tools do not record tests or send project data to a hosted
Saffron service.

`explain_failure` and `trace_page` read the traces and requests of runs
already made: the page's text, console lines, request addresses and errors.
Your coding agent's model reads what they answer, with password fields and the
project's secrets masked
([the guide](https://saffron-ai.io/docs/execution-replay) lists the limits).
Given a CI run's id, they download that run's results to your machine through
your own `gh` or `az`.

Two kinds of tool use the app under test, neither with AI of its own:

- `verify` replays scenarios against it, as `saffron run --no-agent` does,
  and so runs the project's `setup` and `teardown` commands, and starts the
  programs that `saffron.extensions.json` names.
- The `explore_*` tools, which Saffron Planner uses, open it in headless
  Chromium on your machine with full access: a form they submit changes
  data there. Point `baseURL` only at dev, test or staging, never
  production, or set `explore.readOnly`. What they show, page text and
  pictures, is read by your coding agent's model, with password fields and
  the project's secrets masked
  ([the guide](https://saffron-ai.io/docs/planner-agent) lists the limits).

The `saffron-requirements` agent reads the tickets, pages and designs you
name for a plan through your coding agent's own connections, so its model
reads them too.

The authoring skill can run Saffron to record or heal tests. Those runs
require Playwright browsers and a configured AI provider, and can send
scenario instructions and browser content to that provider through its
client: Claude, Codex, Cursor or Antigravity, depending on project
configuration. AI usage is charged to your own account. Cached replay
uses no AI calls. Treat test inputs and browser content accordingly.

Saffron stores recordings, proposals, reports, the planner's notes from
your tickets and its pictures on your machine under `.saffron/`, and test
plans in `test-plans/`, until you delete them. Use `{env:VAR}` for secrets
in scenario files. Saffron does not operate a hosted data store for this
plugin; your AI provider's retention terms apply to data it receives.
This developer tool is not intended specifically for users under 18.

## License

Free to install and use, including commercially, under the
[Saffron Free Use License v1.2](LICENSE). The tests, caches, reports and
other files Saffron produces from your work are yours. You may edit and
share the skill and the files `saffron init` adds to your project, and the
helper files `saffron eject` writes as part of that project. You may not
modify or redistribute Saffron itself. AI calls run on your own
credentials, so any charges are on your account.

## Links

- [Documentation](https://saffron-ai.io/docs)
- [Privacy](https://github.com/s-chathuranga-j/saffron-claude-plugin/blob/main/plugins/saffron/README.md#requirements-and-data-handling)
- [Terms of service](https://github.com/s-chathuranga-j/saffron-claude-plugin/blob/main/plugins/saffron/LICENSE)
- [Support](https://github.com/s-chathuranga-j/saffron-community/issues)
