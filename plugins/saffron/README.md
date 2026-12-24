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
  `run_plan`, `api_contract` and `verify`, so Claude reuses your recorded
  wordings, knows what is cached, pending review and tagged, sees what a
  run would record before it spends anything, writes API steps for the
  operations your pinned OpenAPI contract has, and verifies its own
  changes at zero AI against your reviewed coverage map.
- **The Saffron agent skill**: reuse the vocabulary, keep `Then` steps
  sacred, secrets as `{env:VAR}` and shared values as `{data:...}`,
  StepSets, several people in one scenario (`As "buyer"`), API tests
  (`@api`) against a pinned OpenAPI contract, database checks and seeds,
  native app tests on a simulator or emulator (`@mobile`, preview),
  accessibility checks in Saffron's own words (beta), the run → review →
  accept workflow, and reviewing a heal made in CI.
- **Saffron Planner** (the `saffron-planner` skill and its two agents): ask
  "Here is the ticket CART-1. Explore the cart page and plan the test
  cases", or start it with `/saffron:saffron-planner`. It reads the ticket,
  explores the running app and writes a test plan for you to approve.

## Install

```
/plugin marketplace add s-chathuranga-j/saffron-claude-plugin
/plugin install saffron@saffron
```

The language server and MCP server run `saffron-ai` through `npx`,
pinned to the version this plugin was built from; the first start
downloads it. Recording and healing need the project's AI provider
signed in as usual (`npx saffron run`); the plugin itself needs nothing.
In a project that uses the plugin, run `npx saffron init --no-mcp --agents agents`
so neither the MCP server nor the Saffron skill is installed twice.

### Codex

```
codex plugin marketplace add s-chathuranga-j/saffron-claude-plugin
codex plugin add saffron@saffron
```

Codex gets the MCP server and the skills; its plugins have no language
server slot and carry no agents. For Saffron Planner run
`npx saffron init --no-mcp --agents agents` in the project, which installs
its two agents.

## Requirements and data handling

Requires Node.js 22.12 or later. The first server start downloads the
pinned Saffron package from npm. The MCP server reads the current
project's scenario files, vocabulary, configuration, cache and report
metadata. These can contain personal data supplied by the project.
The MCP tools do not record tests or send project data to a hosted
Saffron service. One tool, `verify`, replays scenarios against the app
under test with no AI, as `saffron run --no-agent` does, and so runs the
project's `setup` and `teardown` commands.

The authoring skill can run Saffron to record or heal tests. Those runs
require Playwright browsers and a configured AI provider, and can send
scenario instructions and browser content to that provider through its
client: Claude, Codex, Cursor or Antigravity, depending on project
configuration. AI usage is charged to your own account. Cached replay
uses no AI calls. Treat test inputs and browser content accordingly.

Saffron stores recordings, proposals and reports on your machine under
`.saffron/` until you delete them. Use `{env:VAR}` for secrets in scenario
files. Saffron does not operate a hosted data store for this plugin;
your AI provider's retention terms apply to data it receives.
This developer tool is not intended specifically for users under 18.

## License

Free to install and use, including commercially, under the
[Saffron Free Use License v1.1](LICENSE). The tests, caches, reports and
other files Saffron produces from your work are yours. You may edit and
share the skill and the files `saffron init` adds to your project, and the
helper files `saffron eject` writes as part of that project. You may not
modify or redistribute Saffron itself. AI calls run on your own
credentials, so any charges are on your account.

## Source

Built from the `claude-plugin/` folder of the Saffron runner.

- [Documentation](https://saffron-ai.io/docs)
- [Privacy](https://github.com/s-chathuranga-j/saffron-claude-plugin/blob/main/plugins/saffron/README.md#requirements-and-data-handling)
- [Terms of service](https://github.com/s-chathuranga-j/saffron-claude-plugin/blob/main/plugins/saffron/LICENSE)
- [Support](https://github.com/s-chathuranga-j/saffron-community/issues)
