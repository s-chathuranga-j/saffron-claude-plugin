# Saffron syntax cheat sheet

A `.feature` file runs as it is. `.saffron` files go further: `StepSet:`,
several people per scenario (`As "name"`), `{data:...}` outlines and
everything below.

## Steps

```gherkin
# action (healable)
Given I am on the login page
When I enter "standard_user" in the username field
And I click the "Log in" button
# assertion (never healed)
Then I should see the products page
But I should not see an error banner
```

Spell the headers and step keywords exactly: `Feature:`, `Scenario:`,
`Scenario Outline:`, `Examples:`, `Background:`, `StepSet:`, and each step
keyword followed by one space. Gherkin reads a line it does not know as the
description above it, so `scenario:` in lower case, `Scenario :`, `Scenario
Outline:` with two spaces, `Scenario Name` with no colon, `场景：` with a
full-width colon, `场景1:` numbered before its colon (write `场景: 1 ...`), a tag
typed with a full-width `＠`, a tab or an invisible character after `Given` or
inside it, two spaces inside a keyword of several words (`Gegeben sei`), or
`stepset` would drop the scenario or the step from the run without a word,
even with a single step or `*` steps under the header. Saffron refuses such a
file instead, naming the line, with each invisible character shown as its
escape (`\u200B`). A header a letter or two off (`Senario: Buy`) is refused
with the keyword meant. Write headers and steps with no Markdown around them,
and headers with a plain colon: `**Scenario:** Buy`, `## Scenario: Buy`,
`Scenario; Buy`, and `- Given a cart` under any of them are refused. So is `-
Given a cart`, or `- [ ] Given a cart`, right under `Background:`. An item
there that reads as a sentence is only warned of, and does not run: take out
its list mark and any Markdown. Under a `Scenario:`, `StepSet:` or `Fixture:`,
a list above the first plain step is dropped without a word, and a scenario
with no other step is red, as it "has no steps": never write steps as a list,
or with Markdown. A header in other words (`Test case: Buy`) over a single
step is only warned of, as it may be a note, and so is `## Scenario: Buy`
among a block's own steps: read what the run warns of, and start the line with
`Scenario:`, or, for a note, end the first with a full stop and start the
second with one `#`. Some are neither refused nor warned of, as they look like
prose (`Test case: Buy` over `*` steps, or ending in a full stop): check that
the run lists every scenario. A Background with steps needs a scenario in its
file; StepSets and a Fixture do not count. Write one Background per feature or
Rule, before its scenarios: a second one is refused, and one under a scenario
with no steps runs in that scenario alone, which the run warns of only where
the header is bare, with no name and no other words under it. Number a header
after its colon (`Scenario: 1 Buy`, `Fixture: 1 Signed in`). Under a numbered
label (`Scenario 1: ...`) write a list with `-`, not `*`. Prose stays prose in
a Feature's description: a line may start with "When" or "and", and `* item`
bullets may follow a line like `Example usage:`. In a scenario's own
description, a line that starts with `Given`, `When`, `Then`, `And`, `But` or
`*` is a step, and one that starts with `Example:` is a new scenario: start
with another word, and a list with `-`.
Start no description line with a word one slip from Given, When or Then (`Teen
accounts ...`; `The` is fine), and no two lines of a Feature's description with step
keywords. In Chinese and Japanese, write no label with a full-width colon
(`背景：...`) in a description that has a line starting with a step keyword
(`当前...` starts with `当`).

`And`/`But` inherit action-vs-assertion from the preceding step. The
trailing block of assertions is always strict; under the opt-in
`adaptable-mid` policy only mid-scenario checkpoints may be adapted, or
reached through a page the app added. Before the last checks, add the
new page as a step of its own.

A check on the page's address is recorded the way the step says it: that
the URL contains a value (`Then the URL contains "/orders"`, the default),
that it no longer holds one (`Then the URL no longer holds the login
token`), or that its path is exactly one (`Then I am on the /account path
exactly`, its query and fragment aside). Write "no longer" or "exactly"
only when you mean it: the recorder refuses a check the step's words do
not name. A containment check reads its value as a whole part of the URL
and outside the query, unless the value names one (`?`, `=`, `&`).

## Scenario Outlines

One cache serves every row: `<param>` placeholders stay in the cache and
resolve per row at replay. Two exceptions: a recording bound to its row
(a row value it cannot write as `<param>`) refuses the other rows with
guidance, and a row whose value needs it (a blank first row) records
once more. See [Test data](https://saffron-ai.io/docs/test-data).

```gherkin
Scenario Outline: Failed login shows an error
  When I enter "<username>" in the username field
  And I enter "<password>" in the password field
  And I click the "Log in" button
  Then I should see the error message "<message>"

  Examples:
    | username | password | message                    |
    | locked   | secret   | This user has been locked. |
    | standard | wrong    | Wrong username or password |
```

A `<name>` within an edit or two of a column (a misspelt `<rol>` beside
`| role |`) is a parse error naming the columns; other tags, such as
`"<script>"` or `List<String>`, stay literal. An Outline with no Examples
whose steps use a placeholder is refused (add Examples or use
`Scenario:`), and so is an Examples block with no table
(`Examples: data:roles`; the file form is `Examples: {data:roles}`) or a
header row with no rows under it.
An Outline's rows go by `<name> (example N)`: a scenario of that name, or
one whose name spells it with other punctuation (`Dup example 1`), stops
every run of the project with exit 2, naming both, so name it otherwise.
One recording serves all of an Outline's rows, so give its Examples
tables the same columns (or write an Outline per table): a row whose
table lacks a column the recording reads is refused.

A row value that a step does not name as `<column>` ties the recording to
its row, dates and times included. The other rows are then red, and the
message names the column: write `<column>` in every step that reads it.

## Data tables

**2-column = key/value.** Values record as `<table:key>` references:
edit the values and replay stays free; change a key and the step
honestly re-records.

```gherkin
When I enter the following credentials
  | username | premium_user |
  | password | secret2      |
```

**Wider = records** (header row + one row per record). Cells record as
`<table:1:firstName>`, `<table:2:email>` (1-based rows). Editing any cell
replays at zero tokens; adding/removing rows or renaming headers re-records.

```gherkin
When I add the following guests
  | firstName | email          | city   |
  | Alice     | alice@test.com | Oslo   |
  | Bob       | bob@test.com   | Bergen |
```

## Doc strings

Content records as `<docstring>`; rewording replays at zero tokens. A later
assertion on that content follows the edit too ("the saved note should
be shown").

```gherkin
When I leave a note
  """
  Please deliver after 5pm.
  """
Then the saved note should be shown
```

## Secrets: `{env:VAR}`

```gherkin
When I enter "{env:ADMIN_USER}" in the username field
And I enter "{env:ADMIN_PASSWORD}" in the password field
```

Resolved from the environment (or a git-ignored `.env`; real env wins) at
replay. Caches, proposals, reports and history contain only the token;
a missing variable fails fast by name.

## Test data: `{data:...}`

Values that several scenarios share (accounts, names, enum values) live in
JSON files under `data/`, not in the feature file. Committed, so never
secrets.

```json
// data/users.json
{ "admin": { "email": "admin@test.com" }, "roles": ["Admin", "Editor", "Viewer"] }
```

```gherkin
When I sign in as {data:users.admin.email}
Then the role filter should list every {data:users.roles}
```

- A reference is the file name without `.json`, then a dotted path; a number
  picks a list entry (`{data:users.roles.0}`).
- The recording stores the token and replay reads the file: editing a value
  changes the next replay at zero tokens. A recording that still spells out
  the OLD value goes stale and records again.
- `every {data:list}` in a `Then` step records ONE assertion that names the
  list; replay checks each value, so adding one to the file needs no
  re-record. Every listed value must be present; extras like "All" are fine.
- A missing file or key stops the run before a browser opens, by name.
- Per environment: `data/users.staging.json` is laid over `data/users.json`
  with `--env staging` (or `SAFFRON_ENV`, or `"env"` in the config).
  Named `environments` give each its address, `.env.<name>` and settings
  too (config.md).

### Examples from a file (`.saffron` only)

```gherkin
Scenario Outline: Role sees its menu
  Given I sign in as <role>
  Then I should see the <menu> menu

  Examples: {data:roles}
```

Reads `data/roles.csv` (header row = placeholder names; every row gives every column, with a trailing comma for an empty last value) or a JSON list of
records (a nested list or object is its JSON; a record missing a field another record has is refused: write `"field": ""` to leave it empty). One recording, one zero-token replay per row; adding a row records
nothing, unless the recording is bound to its row (the row is refused
with guidance) or the row's value needs one more recording. A placeholder with no column is a parse error naming both.

### Unique per run: `{unique:name}`

```gherkin
When I register as user-{unique:id}@test.com
Then the welcome banner should greet user-{unique:id}@test.com
```

New on every run, the same within one run, so a later step can find what an
earlier step created and reruns do not collide with leftovers.
`{unique:name}` is 10 lowercase letters and digits; `{unique:name:digits}`
is 9 digits.

## Dates and dynamic values

- Say the intent: "select a check-in date 1 day from today" → recorded
  as `{date+1}`; stays valid every day. Formats: `{date}`, `{date-3}`,
  `{date+1:DD.MM.YYYY}`, `{date+7:MMM D, YYYY}` (Oct 24, 2026), and with
  a locale `{date+7:ddd, D. MMM:de-DE}` (Sa., 24. Okt.). Fields: `YYYY`
  `YY` `MMMM` `MMM` `MM` `M` `DD` `D` `dddd` `ddd`. Names default to
  `dateLocale` in the config, else en-US.
- A displayed range is one token: `{date+7 - +9:MMM D, YYYY}` is "Oct 24 -
  26, 2026" (and "Oct 30 - Nov 1, 2026" across a month): the text between
  the offsets is the separator, the second offset keeps its sign, shared
  month and year are written once. Two tokens write both days in full.
  Write the day picked and the range checked as tokens: they resolve on
  one clock, so no setup script is needed.
- A date written out (step text, table, doc string, `{data:...}`,
  `{env:...}`) is entered as written on every run. In an Outline, each
  Examples row's `{date+N}` cell, in any format, gives that row its own day.
- A text check passes only on text the page shows, so "should be shown"
  means visible. Hidden, fully transparent and off-screen text never counts,
  such as a closed menu or a screen-reader-only label. Text further down the
  page does count, and so does text drawn by the stylesheet, faded text and
  text behind an open dialog. When a dialog may cover the page, check the
  dialog too. The same holds for "not shown" checks.
- A "should differ" check does not count a value the page failed to fill in,
  such as `Order #undefined` or `NaN`, as a change.
- Capture and compare displayed values instead of literals. A capture's
  name is letters, digits, `-` and `_` only (`before`, `booking-number`):
  a later step reads it as `{captured:name}`, and the recording tools
  refuse a name with a space or a dot.

```gherkin
When I record the displayed total as "before"
And I record the nightly rate as "night"
And I add another night
Then "before" should differ from the displayed total
And the displayed total should be "before" plus "night"
And the total should match "NOK [\d,]+"
And the "Book" link should point to "/booking"
```

## Requests by name

Saffron performs these steps itself: no agent, zero tokens, never healed.
Write them in exactly these words, in a browser scenario.

```gherkin
Background:
  Given these requests:
    | name        | request          |
    | load cart   | GET /api/cart    |
    | place order | POST /api/orders |
  And I open the shop

Scenario: An order is placed once
  When I open the cart
  And I wait for the "load cart" request
  And I place the order
  Then the "place order" request should have answered 201
  And the "place order" request should have been sent once
  And the "place order" request should have been sent with:
    | /quantity | 2    |
    | /sku      | LAMP |
```

- Also `should have been sent`, `... twice`, `... 3 times`, and
  `should not have been sent`. A status is a number or `2xx`.
- Name requests above the step that makes the page send them. A name that a
  scenario does not use is fine, so name them in the `Background:`.
- A request used once needs no name: `the "POST /api/orders" request ...`.
- An address is a method and a path on the app's own site, or a whole
  `https://` address. `*` stands for one part of a path. The query counts
  only when written. An `Examples` column may fill a part of it, the status
  and the values, never a name or a word of the step.
- For GraphQL, add an `operation` column to the table.
- In the table of fields, `2` is a number and `"2"` is text; in a form or a
  query every value is text.
- What counts: every request since the step that named it, or since the
  scenario began for an address. The status is the latest request's.
  `should have been sent with:` holds when one of them carried the fields,
  and says nothing of fields it does not list.
- `once` and `should not have been sent` look when the page has settled, and
  half a second longer. A second request that comes later is not seen: put
  the count last, after a check of what the page then shows.
- Checks already wait for what the page sends or loads. Add a wait (`When I
  wait for the "load cart" request`) only where a step needs the answer
  before it can start.
- The app's own site is `baseURL`'s, on any port or subdomain. Another site
  needs its whole address, with `https://` or `http://`.
- A phrase with a name nobody gave is refused before any session, and so is
  other wording about a request that has a name. The plain prose below is
  the agent's to record: never mix the two for one check.
- `should not have been sent` passes for a misspelt address too. Its
  recording is held for a person's review (`insensitive check:`): say so, and
  ask them to compare the address with the app before they accept it.
- With several people, a wait, a check and an answer belong to the browser of
  the step's person: `As "Ann" the "place order" request ...`. Names hold for
  all of them.
- Not in an `@api` or `@mobile` scenario, nor in a `Fixture:`.

### Answers the scenario decides

To test what the app does when a request fails, is slow or brings other data.
Saffron performs these too; the server is not asked, except where said.

```gherkin
Given the "place order" request fails with 503
Given the first "place order" request fails with 503
Given the "place order" request gets no answer
Given the "load cart" request is held
When the "load cart" request is released
Given the "load cart" request is mocked with "data/answers/empty-cart.json"
Given the "load cart" request is mocked with 404 and "data/answers/none.json"
Given the "place order" request is mocked with 201:
  """
  { "id": "ORD-1" }
  """
Given the real "load cart" answer is changed:
  | /total          | 0          |
  | /items/0/status | "SOLD_OUT" |
```

- A whole scenario reads so: decide, act, check, and act again where needed.

  ```gherkin
  Scenario: A second press places the order
    Given the first "place order" request fails with 503
    When I place the order
    Then I should see "Please try again"
    When I place the order
    Then I should see "Thank you"
  ```

- For "the service is down", use `fails with 503`; `gets no answer` is a lost
  connection.
- A held request goes on once it is released: to the server, or to the answer
  an earlier step decided for it. For "fails, then works" use `the first ...`,
  written twice to fail two times: different answers are given in the order
  they are written. Without a release it
  waits until the scenario ends.
- A request that is answered here counts in `should have been sent` like any
  other. One that reaches the server after `the first ...` or a release is
  real: tag the scenario `@side-effects` as for any real write.
- Write it above the step that makes the page send the request: often above
  the step that opens the page. It holds until the scenario ends or a later
  step decides otherwise. Once every `the first ...` is used, the next
  request reaches the server, or gets the answer an earlier step decided.
- One that is never used is red, so a misspelt address never passes. Only in
  a `Background:` may a scenario leave it unused.
- Then check what the page shows. The status of an answer that the scenario
  made up is refused as a check: it holds whatever the app does.
  `should have been sent` and its other forms are fine.
- `fails with` takes 4xx or 5xx, and a body under it after a colon. A mock
  takes 2xx, 4xx or 5xx. No redirects.
- Prefer `the real ... answer is changed:` over a mock for a request that
  reads: the server answers, and only those fields change. It is refused for
  one that writes.
- With a pinned contract, a body the API could never answer is refused.
  Without one, tell your user that nothing confirms the body of an error or
  of a request that writes.
- For a request that reads, a new recording is also replayed once with the
  server's own answer. A 2xx JSON mock with other fields, or one where the
  server fails, is held for a person's review (`mock differs:`): correct the
  mock, or tell your user that the server fails. They can accept it by file
  where that server is not built yet. A scenario that passes with the real
  answer too is held as `insensitive check:`: check what the page shows only
  with the made-up one.
- A mock's file name may hold an `Examples` column: `"data/<case>.json"`.
- Never put a secret in a body: `{env:...}` is refused there.
- Do not add one to make a failing test pass, or because the server is down.

## Network-aware steps (no keywords, plain prose)

```gherkin
When I place the order and wait for the order API to return 201
And I wait until the job status API reports "READY"
# assertion, never healed
Then the order request should have returned 201
```

A wait also counts an answer that came while the click was still going, so
"click and wait" is safe. Prefer it over any fixed wait.

These watch the requests the page makes. A step that sends a request
itself ("When I create a customer through the API") is an API step: see
[API tests](api.md).

JSON response fields support typed equality and presence checks:

```gherkin
Then the POST response from "/api/order" should have status 201 and JSON field "status" equal to the string "CREATED"
And that response's JSON field "id" should be present
And that response's JSON field "error" should be absent
```

A step can say that a field:

- equals a value: name the type when it is not text ("the number 3",
  "true", "null");
- is present or absent (a null field is present), or is not a value;
- matches a pattern, or is at least or at most a number;
- is a list of a given size, a list that holds an entry wherever it
  stands, or a list whose every entry passes a check (an empty list fails).

Take the expected value from the requirement, never from the response you
saw. Put the check right after the step that triggers the request, before
the next action on the page. An `Examples` column can give an expected
value, never the name of a field.

## Page furniture

```gherkin
# alert/confirm/prompt
When I click "Clear workspace" and confirm the dialog
When I upload the file "examples/sample.txt" as the attachment
When I drag the task card onto the done column
# inside an iframe: just interact
When I enter "Great tool" in the feedback comment and send it
Then the feedback widget should show "Thanks for: Great tool"
# a click that downloads a file
When I add the stay to my Apple Calendar
Then the calendar file should contain "DTSTART;VALUE=DATE:{date+7:YYYYMMDD}"
```

Upload paths resolve from the project root. Links that open new
tabs are followed automatically. A download is waited for and kept with
the run's artifacts, and a `Then` step can check the file's text (UTF-8
text up to 5 MB); write a date in it as a `{date+N:FORMAT}` token, never
as today's value.

A red that says an iframe `has not loaded` means the check could not look
inside it. In Chromium and WebKit an iframe with `loading="lazy"` that is
out of view holds up a "not shown" check, a message watched for, and a
"shown" check whose text is not on the page at its first look. Bring it
into view in an earlier step. A browser recording holds no scrolling, so
"I scroll to the adverts" may record nothing: name an action on something
beside the iframe (`When I hover over the page footer`), which scrolls to
it on every replay. An iframe whose server never answers has no such way
out: fix the app or the test environment.

## Tabs (plain prose, no keyword)

```gherkin
# opens a new tab: replay follows it
When I click the "Open preview" link
# asserted on the new tab
Then the preview should show "Draft 3"
When I switch back to the first tab
And I close the preview tab
When I open a new tab at the admin page
```

Replay opens, switches and closes the same tabs in the same order. Say which
tab in the step ("the first tab", "the preview tab"), so that the recording
is clear. In `saffron diff`, tabs are counted from 0.
When the steps after the click keep working on the page clicked, the
recording switches back to it, so replay runs them there, not on the new
tab. A tab no step's action opened (a page timer, a popup long after its
click) is not followed.

## Several people: `As "name"` (browser sessions)

```gherkin
Given As "seller" I am on the orders page
# the buyer's own browser
When As "buyer" I order the blue lamp
Then As "seller" I see an order for the blue lamp
# still the seller
And the order is marked new
```

A step starting `As "name"` runs in that person's browser session: a
browser context with its own cookies, storage, login and tabs. The
session carries over to the following steps until another `As "..."`;
steps before the first one run in the default session, and `As "default"`
goes back to it. Names are case-sensitive, and one name written in two
cases in a scenario (`As "Admin"`, then `As "admin"`) is refused: write
each name the same way everywhere, `sessions` entries included. Each session keeps
its page while another one acts. Give a session its own login with
`"sessions": { "buyer": { "storageState": ".auth/buyer.json" } }` in
`saffron.config.json`; a session without an entry starts from the
top-level `storageState`, and the run warns when two such people would
start as the same user. Keep the `As "..."` when rewording a step: it
decides where that step and the ones after it run. A recording is reused
only in its own session (named or carried over); a session taken from an
Examples column (`As "<who>"`) is never reused across rows.

When every scenario of a browser feature needs the same sign-in, make it
once in a `Fixture:` block (`.saffron` files only, one per feature, above
the first scenario, no Examples, may invoke StepSets):

```gherkin
  Fixture: Signed in as the buyer
    Given I open the sign-in page
    When I sign in as "{env:BUYER}" with "{env:BUYER_PASSWORD}"
    Then I see my account page
```

It runs once before the feature's scenarios, each of which starts in its
own browser with the cookies and storage it left, so leave the sign-in
steps out of them and out of the `Background`, which stands above it. It
must end in a `Then` only a signed-in person's page passes, or the file is
refused. The page each person ends on is opened again after each scenario, in a
new browser, and the scenario is red where that last `Then` no longer holds:
end on a page that can always be opened and shows it without a click ("When I
open my account", "Then I see my account details"), never on a message shown
once or on data the scenarios change. Sign several people in with `As "buyer"` and `As "seller"`, each
ending in a `Then` of their own, and write the names the same way in the
scenarios. A scenario that
signs out on the server signs the others out: put it in a feature of its
own. Where the app allows one sign-in per person, give each feature a person
of its own. `@api` and `@mobile` scenarios cannot stand behind a browser fixture.

In an `@mobile` scenario each person acts on a device of their own (a
free one from `mobile.<platform>.devices`, with the app installed fresh
on it), so list as many devices as the scenario has people; a check runs
on its own person's device only.

## StepSets (`.saffron` only)

```gherkin
Feature: Checkout

StepSet: Complete guest information
    Given I am on the guest information page
    When I enter guest name "Ann"
    And I click the continue button
    Then I am not on the guest information page

Scenario: Checkout happy path
    Given I am on the cart page
    StepSet Complete guest information
    Then I am on the checkout page
```

| Form | Syntax | Notes |
|---|---|---|
| Define | `StepSet: <name>` | Colon, like `Scenario:`; steps indented below |
| Invoke | `StepSet <name>` | No colon; a line of its own anywhere among steps (`When StepSet Login` is refused) |

- A set's steps are recorded and reused like ordinary steps. Editing a set
  makes every caller record again, mostly from steps already recorded. A
  heal that rewords a step changes the set, so every caller follows.
- Names project-wide unique (also catches the colon typo at an
  invocation). Sets may contain tables, doc strings and `<param>`
  placeholders; no nesting; a set never runs standalone.
- Shared flows go in `features/shared.steps.saffron`, a sets-only
  library file with a `Feature:` header and no scenarios.
- Assertions inside a set are checkpoints mid-scenario and part of the
  strict final block when the set is invoked last.

## Tags

```gherkin
@smoke @checkout
Scenario: ...
```

`saffron run --filter @smoke`. `--filter` takes a tag expression:
`and`, `or`, `not` and parentheses, with `and` binding tighter than `or`
(`--filter "@e2e and not @wip"`, `--filter "(@smoke or @sanity) and not
@flaky"`). A comma, `|`, a space or a repeated `--filter` between plain
tags means `or`; once `and`, `not` or a parenthesis appears, join every
tag with `and` or `or`. The `@` may be left out. A comma always
separates (a tag holding one cannot be named), and `&&`, `!` and `~` are
refused: the operators are the words. In the file, part tags with spaces
(`@smoke @slow`); one that ends in a comma is refused.

Tags that change how a scenario runs:

| Tag | Effect |
|-----|--------|
| `@api` | An HTTP API test, with no browser ([API tests](api.md)) |
| `@mobile` | A native app test on an iOS simulator and an Android emulator, one recording each ([Native app tests](mobile.md), preview) |
| `@ios`, `@android` | Beside `@mobile`: the scenario runs on that platform only |
| `@side-effects` | It changes the app's data; `run_plan` counts how often it runs |
| `@serial` | Never runs at the same time as another `@serial` scenario |
| `@serial:<name>` | Never runs at the same time as another scenario with that name (`@serial:rooms`); any case, and commas give several (`@serial:rooms,users`) |
| `@requires:<name>` | Not run where `capabilities` in `saffron.config.json` sets that name to `false` (`"issuer-redirect": false`): red, blocked by the environment, naming it, and never recorded or healed around it |
| `@accessibility-test` | An accessibility test, in the browser: runs with the others. With a filter for this tag alone, Saffron also presses Tab through its page and draws the order |
| `@REQ-12` (matching `requirementTag`) | The requirement the scenario covers: `saffron coverage` maps it, and `verify` reports one left uncovered |

`@serial` holds across workers, the record and heal phases, a heal's proof
replays of an Outline's other rows, and `--shard` (one name's scenarios go to
one machine). `saffron eject` writes `workers: 1` into the Playwright config it
creates for such a suite. Tag the scenarios that share data the app keeps
(one account, one booking slot) instead of running the whole suite with
`--workers 1`.

## A complete file

How the pieces fit in one project. The shared sign-in lives in a
sets-only library file:

```gherkin
# features/shared.steps.saffron
Feature: Shared steps

StepSet: Sign in as admin
    Given I am on the sign-in page
    When I enter "{data:users.admin.email}" in the email field
    And I enter "{env:ADMIN_PASSWORD}" in the password field
    And I click the "Sign in" button
    Then I should see the dashboard
```

```gherkin
# features/orders.saffron
Feature: Orders

  Background:
    Given I open the application
    And I accept cookies if prompted

  @smoke @orders
  Scenario: Admin cancels a new order
    StepSet Sign in as admin
    When I open the orders page
    And I filter the orders by status "New"
    And I record the first order number as "order"
    And I cancel the first order and confirm the dialog
    Then "order" should be shown with status "Cancelled"
    And I should not see an error banner

  @orders
  Scenario: Admin adds a note to an order
    StepSet Sign in as admin
    When I open the first order
    And I add the note
      """
      Customer asked for delivery after 5pm.
      """
    Then the saved note should be shown

  @smoke
  Scenario Outline: Each role sees its own menu
    Given I sign in as a <role> user
    Then I should see the "<menu>" menu

    Examples: {data:roles}
```

`data/users.json` holds `{"admin": {"email": "admin@shop.test"}}` and
`data/roles.csv` has a `role,menu` header with one row per role;
`ADMIN_PASSWORD` comes from the environment or a git-ignored `.env`.
What each part buys:

- **Background** holds only what every scenario needs; anything that
  differs per scenario belongs in the scenario.
- **The StepSet** signs in identically everywhere, so it records once
  and every caller replays it.
- **Captured values** (`record ... as "order"`) instead of a literal
  order number, which changes every run.
- **The doc string** records as `<docstring>`: reword the note and
  replay stays free.
- **The outline** records once on the first row; every other row, and
  every row added to `roles.csv` later, replays at zero tokens (unless
  the recording is bound to its row, see
  [Test data](https://saffron-ai.io/docs/test-data)).
- **Each scenario ends in its `Then` block**, the strict verdict that is
  never healed. The one exception: a database check whose query fails
  after a schema change may have its query healed; its binds, expected
  rows and row count never change (see [Database steps](database.md)).
