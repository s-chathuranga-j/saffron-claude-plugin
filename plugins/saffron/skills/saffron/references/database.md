# Database steps (beta)

A step can check what the database holds, or seed the data a scenario
starts from. You write it in plain words and never write a query: the
recording agent reads the schema, writes the query and records it with the
step's values, and every later run replays it at zero tokens. Database
steps work in browser, `@api` and `@mobile` scenarios alike.

## Setup

```json
{
  "db": { "url": "{env:DATABASE_URL}", "writes": false, "allow": ["shop_test"], "timeout": 3000, "cleanup": "all" }
}
```

The start of the URL names the engine. Install its driver in the project,
and `node-sql-parser` beside it for the first seven:

| Engine | `db.url` | Driver |
|---|---|---|
| PostgreSQL | `postgres://` | `pg` |
| CockroachDB | `cockroachdb://` | `pg` |
| MySQL | `mysql://` | `mysql2` |
| MariaDB | `mariadb://` | `mysql2` |
| SQL Server | `mssql://` | `mssql` |
| Oracle | `oracle://` | `oracledb@6` |
| SQLite | `sqlite:path/to/app.db`, a file that is there | none: Node has it built in |
| MongoDB | `mongodb://` | `mongodb` |
| DynamoDB | `dynamodb://<region>`, or `dynamodb://<host>:<port>` for DynamoDB Local | `@aws-sdk/client-dynamodb` |
| Firestore | `firestore://<project-id>`, or `firestore://<host>:<port>/<project-id>` for the emulator | `@google-cloud/firestore@7` |

- `url` must be an `{env:...}` reference: the connection string and its
  password never sit in a file, and never reach a recording, a proposal,
  a report, a trace or the agent. Write the host and the database in the
  URL itself: a `?host=` parameter, or no host, is refused for writes. AWS
  and Google credentials come from the environment, never the URL.
- `writes` (default `false`) lets `Given` and `When` steps seed data.
- `allow` lists where a write may go. One match is enough, so `localhost`
  allows every database on the machine: name the database instead. Each is
  a host or a database name, a SQLite
  file's name or path, a DynamoDB region or local host, a Firestore project
  id or emulator host. A write anywhere else is refused before it runs.
- `timeout` (milliseconds, default 3000) is how long a check reads again.
- `cleanup` (default `"all"`) is what is undone when a scenario ends.
- `redactColumns` lists columns (or document fields), by name in any case,
  whose values the recording agent does not see. Replay still compares the
  real values. A view that renames such a column can still show it.
- Give Saffron its own database user on a test database.

Several databases go under `databases`, by name, each with the settings
above; settings of one database beside `databases` are refused:

```json
{
  "db": { "databases": {
    "default": { "url": "{env:DATABASE_URL}", "writes": true, "allow": ["shop_test"] },
    "orders": { "url": "{env:ORDERS_DB_URL}", "redactColumns": ["card_number"] }
  } }
}
```

A step names the database it reads in its own words ("in the orders
database", "the orders db"), never by an Examples column. A step that names
none uses the one named `default`, or the only one.

## Wording the steps

```gherkin
Scenario: A new customer is saved
  Given a customer "ann-{unique:c}@example.test" on the "basic" tier
  When I upgrade "ann-{unique:c}@example.test" to "gold" on the account page
  Then the customer "ann-{unique:c}@example.test" should be on the "gold" tier in the database
  And no refund should exist in the database for "ann-{unique:c}@example.test"
```

- Name the database in a check (`in the database`), and name the record
  by a value the scenario wrote: the step's own text, an Examples column,
  a `{unique:...}` value, or a value an earlier step kept. A check that
  names nothing ("a customer exists") would pass on rows any earlier run
  left behind, and is refused while recording.
- A value spelled in the step is the same every run. Where the check must
  prove this run saved the row, use a `{unique:...}` value or an id an
  earlier step kept.
- Say what should be stored, never how to query it. Check a column the
  table holds: "should be on the "gold" tier", not "should be valid".
- On DynamoDB name the item by the value of its key, or of an index's key
  (there is no scan): "the order "A-{unique:o}" of customer
  "ann@example.test"". A check that an item is not there needs the table's
  own key. On Firestore name the document by its id or a field's value.
- Seed with `{unique:...}` values where a column is unique: parallel
  workers and proof replays each write their own.
- A seed `Given` states the data, not how to insert it. Seed only what the
  app gives no way to set; a `When` that the app performs goes through the
  app.
- A value kept from a seeded row under a credential's name (`api_token`) is
  masked like a secret, and never sent to a host that is not under test.
- A `Fixture:` block may seed the database: its rows stay until the run's
  scenarios are done, then are undone as `cleanup` says.
- In an Outline, write an amount as a plain number (`12.50`, `1250`). A
  cell in another notation (`12,50`, `12,- €`, `(12,50)`) binds the
  recording to its row, and the other rows are refused.

How a check waits:

- That a row is there: passes as soon as it is, within `timeout`.
- That a row is not there: must hold for the whole `timeout`, so a row
  written late fails it.
- That a row goes away ("should eventually be gone", "is eventually
  deleted", "should no longer exist", "is no longer in the database"):
  waits up to `timeout` for it to go, then passes.
- A step that says both waits for the first part, then holds the second to
  the end of `timeout`.

How values compare:

- "Should differ" compares numbers as numbers: `12.50` does not differ from
  `12.5`, nor an amount written `€12.50`, `12,50 Euro` or `$1,234.50` from
  the same amount. A code with a leading zero (`01234`) is text. Where the
  text itself matters (a version `1.10`), the recorded check needs
  `"type": "string"`, as its failure says.
- Dates, timestamps, very large whole numbers and decimals read as text,
  dates in UTC (`2026-11-07`, `2026-11-07 09:00:00+00` on PostgreSQL), the
  same on every machine. SQL Server and Oracle read a decimal as a number.
- SQLite and Oracle keep a boolean as `1` or `0`; on the others a boolean
  column takes `true` or `false`, never a number.
- An empty text is `NULL` on Oracle.

## Review the recording

In `saffron diff`, a seed reads `run INSERT ... with [...]` (or `run UPDATE
...`) and a check reads `expect the rows of SELECT ... with [...] to have
...`. `$1`, `$2` in the query stand for the values in the list after `with`.
MongoDB, DynamoDB and Firestore show one JSON command instead. Before
accepting, look that:

- it reads the table and column the step means, in the database the step
  names;
- each value is written as the step writes it (`<email>`, `{unique:c}`,
  `{captured:order}`), never as the value of the recording run;
- the checks say what the step says, such as the number of rows and the
  column's value.

On a SQL database a check reads in a transaction that is rolled back, so it
changes nothing. The run report and `saffron trace` show each check's query,
row count and first five rows, with secrets masked.

## Refused, and what to do

| Refused | Do this |
|---|---|
| A check that names no value the scenario wrote | Name the record in the step |
| A write under a `Then` | Move it to a `Given` or `When` |
| A write with `writes` off, or to a database not in `allow` | Ask the person: both settings are theirs to change |
| Changing rows the scenario did not name | Name the record in the step |
| Deleting rows, or changing the schema | Leave it to `cleanup`, or to the project's `hooks.setup` and `hooks.teardown` |
| A write to a table with no primary key, or a changed primary key | Seed that data in `hooks.setup`, or a person sets `cleanup` to `"none"` |

Each write is one plain `INSERT`, or one `UPDATE` of the rows the step
names, in the project's own database. A step can hold several writes. On
MySQL, MariaDB, SQL Server and Oracle, an `INSERT` that leaves an
auto-numbered key to the database writes one row. The recorder also refuses
a query that could pass whatever the database holds, or that does more than
read or write those rows. Its message says what to change: reword the step,
or record it again. Where a column must be empty, say so in the step.

A "not in the database" check is red, not green, when it could only pass by
mistake, such as on a misspelt field, a collection that is not there or a
value of another type. The message names the cause. On DynamoDB and
Firestore, null finds a field held as null, never a missing one, so say
"missing or empty" where both are right.

On MongoDB an update names an item of a list by its number
(`items.0.qty`), a projection names whole fields, and a new document holds
nested fields as nested objects.

## Cleanup

When a scenario ends, green or red (and at Ctrl-C or SIGTERM), Saffron undoes its
writes, the latest first, by primary key and nothing else:

| `cleanup` | Inserts | Updates |
|---|---|---|
| `"all"` (default) | deleted | changed columns put back as they were before the step |
| `"inserts"` | deleted | left |
| `"none"` | left | left, for debugging |

- A row deleted by cleanup takes the rows its `ON DELETE CASCADE` names
  with it.
- A row cleanup cannot undo is named on the console and in the run report,
  beside its scenario, and the verdict stands.
- A killed run (SIGKILL, out of memory) undoes nothing, and rows a database
  trigger writes are never undone: sweep them in `hooks.teardown`.
- `run --plan` lists a write that `cleanup` keeps as a side effect.

## The one Then that may be healed

A `Then` is never healed, with one exception. When a database check's query
fails because the schema changed (a table or column gone, a type that no
longer fits), the agent may heal the query itself: its table,
columns and joins. Its values, its expected rows and its row count never
change, and it must compare each value as before. Any other heal is
refused, and the step stays red.

- The healed check must hold on the live data and again on a replay.
  The step is then reported healed, and the proposal shows the old and the
  new query.
- A person reviews it: `accept --all` leaves out a healed check, and a
  heal that adds or changes a database write. Each is accepted by its file
  name.
- Not healed, so record it again: a check that expects no rows, a count
  of 0, a count from an Outline column, a field that must not be there, and
  every check on MongoDB, DynamoDB and Firestore.
- A query that runs and finds other rows is plain red, and no agent is
  started.

## Limits

- `saffron eject` writes MongoDB, DynamoDB and Firestore steps as
  `test.fixme`; SQL steps export as real driver calls.
- A recording replays only on the engine it was made on: record again after
  a change of engine.
- Oracle: a table or column whose name was created in quotes cannot be
  used.
- DynamoDB and Firestore: a write never replaces an item or a document that
  is already there. Both are tested on their emulators only, not yet on the
  live services.

More: https://saffron-ai.io/docs/database-steps
