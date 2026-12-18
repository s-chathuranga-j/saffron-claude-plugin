# Native app tests (`@mobile`, preview)

A feature tagged `@mobile` drives a native app on an iOS simulator, an
Android emulator, an Android phone, an iPhone, or a real device leased from
a device cloud. The agent records each platform once
(`<scenario>.ios.json`, `<scenario>.android.json`), every later run
replays it at zero tokens, and `Then` steps are never healed, as for
browser scenarios.

## Before writing

1. The project needs Mobilewright (`npm install --save-dev --save-exact
   mobilewright@1.0.0`) and a `mobile` block in `saffron.config.json`;
   `npx saffron init --mobile` writes one. Each platform names the app's
   `bundleId`, the `device` (or several, `devices`) and, for Android, the
   `app` (the APK). An Android phone is named by its adb serial; an iPhone
   by its name or UDID, with `app` its signed `.ipa` and Mobilewright's agent
   installed on it once (the run prints the command); iOS keeps an app's
   keychain across the reinstall each scenario starts with, so an app that
   keeps a login there clears it when started with `SAFFRON_FRESH_INSTALL=1`
   in its environment (Saffron sets it after each reinstall). A `cloud` block in
   place of `device` (`{ "provider": "saucelabs", "device": "iPhone 1[56]" }`)
   leases a device from Mobile Next Cloud, BrowserStack, Sauce Labs, TestMu
   AI or TestingBot; its driver is installed in the project and its
   credentials are in the environment, never in the config.
2. Boot the simulator or the emulator before a run. A recording made on a
   simulator replays on an iPhone or a cloud device of the platform: one
   recording per platform.
3. Look at the screen with the Mobile MCP tools `init --mobile` registers
   (`mobile-mcp`) to find each control's label and accessibility
   identifier. They are for looking only: Saffron records through its own
   tools. Installed in the project (`npm install --save-dev --save-exact
   @mobilenext/mobile-mcp@1.0.19`), Mobile MCP also gives the recording
   agent the device's logs to read, never to act with.

## Writing steps

- A browser test of a phone-sized page is no app test: tag it
  `@mobile-view`, never `@mobile`. An app test is tagged `@mobile`, never
  `@mobile-view`, which runs in the browser.
- Tag the feature or the scenario `@mobile`. Add `@ios` or `@android` only
  for a scenario that exists on one platform (Face ID, a back button). The
  same step text runs on both platforms; never write a platform's control
  names into a step that runs on both.
- Name what the user sees: a button's label, a field's label, a heading.
  Two elements that fit a step are a red, never the first of them, so name
  the screen or the list when a label repeats. A row is named by its own
  accessibility identifier or label: a row with neither cannot scope a
  control inside it ("the price in the Coffee row" is refused there), so
  give the row an identifier.
- A count or an "every" check names its list ("the menu lists 200 items"):
  the runner scrolls that list to its end and counts every item, two side
  by side in a grid as two. A count of only some items names what they
  show ("2 orders show Pending"). A list check is red while another app
  is in front, and a list of alike rows (with a floating button or a
  pinned header among them) is red as rows that cannot be told apart:
  give each row a test id or a text of its own.
- A list that scrolls sideways (a carousel, full-width cards one at a
  time included), or a wide list whose items on screen stand in one row,
  is refused for counts, each and absence:
  check a total the screen shows, or count through an API or database
  step.
- A field's value is compared exactly, whitespace kept, as in the
  browser: "AB  12" is not "AB 12".
- A drag and drop names what is dragged and where it is dropped ("When I
  drag the card to Done"); both must be on screen.
- A link that opens another app is checked by naming the app in front
  ("Then Safari opens", "Then the system settings are in front"); any
  other check is red while another app is in front.
- In an Outline, a step that taps, checks, unchecks or drags by a row's value
  names its column, as in the browser.
- Secrets go in `{env:NAME}` as in a browser scenario; a typed secret never
  reaches the recording, the report or the trace.
- API and database steps work inside a mobile scenario.
- A web page inside the app (a web view) is written like any screen: name
  its links, fields and buttons as they read. There are no CSS selectors or
  URL checks there; check what a link leads to by what the next page shows.
  On Android a web field is told apart by its HTML `id`, so give the
  page's fields one.
- A crash is the app's defect: never write a step that works around it.
  The red says the app crashed and keeps its crash report.

## Refused before the run

A scenario tagged both `@mobile` and `@api`, a `Fixture:` in front of a
mobile scenario, an Outline whose rows (an Examples block's tags) disagree on
`@mobile`, `@ios` or `@android`, a platform the config does not set up,
and a scenario with more people (`As "..."`) than the platform has
devices.

Several people in one device scenario: start a step with `As "name"`, as
in a browser scenario. Each person acts on a device of their own, a free
one from `mobile.<platform>.devices` (the steps before the first `As
"..."` count as one), with the app installed fresh
on it. List as many devices as people; a cloud block leases one. Write
each person's checks as theirs: a check runs on that person's device
only.

`saffron eject` writes `@mobile` scenarios as Mobilewright Test specs, one
per feature and platform in `mobilewright/`, whose steps replay through a
bundled copy of Saffron's mobile replayer, as strict as replay, with
`mobilewright.config.ts` when the project has none. Run them with
`npm install --save-dev --save-exact @mobilewright/test@1.0.0
mobilewright@1.0.0` and `npx mobilewright test`. `{data:...}` and
`{env:...}` values are read when a test runs (`SAFFRON_ENV`, `.env`), and
a data value the recording still writes out that changed since recording
fails the test at its start. A scenario with an API or database step,
several people or a cloud device, or one a run refuses, is a `test.fixme`
for now. Eject again after changing `saffron.config.json`, or the data
file an Outline's `Examples: {data:...}` reads (its tests fail until
then); eject removes a spec whose scenarios
run elsewhere now, and only names one whose scenario is gone.

`@ios` or `@android` without `@mobile` is a browser tag, as before: such a
scenario runs in the browser (the run prints a note).

## Limits worth knowing

- A transparent control, or one under an opaque cover, reads as visible.
- A check must hold in two reads of the screen in a row, so a message shown
  for an instant fails it: check what the app shows once it settles.
- "Not shown" is red when the words stand inside a longer text on screen, so
  name words only the message you mean holds.
- Android does not report whether a control is enabled: enabled and
  disabled checks are refused while recording there, so write them only for
  `@ios`, or check what enabling changes.
- "Not shown" holds for the screen now, or within a list for the whole list.
  Within a section that is not a list it is refused: check the screen, or
  the data with an API or database step.
- iOS is slower: about half a second a tap.
- A web view is read through the accessibility tree only: an element the
  page gives no name, text or `id` cannot be told apart from its like.
- Flutter: plain widgets read without `Semantics`, and
  `Semantics(identifier: ...)` is the test id; an icon button needs a
  tooltip, a painted control a `Semantics` label. On iOS a Flutter list
  counts as a native one; on Android it shows as no list, so counts and
  "not in the list" checks there are red: check the screen or the data. On
  Android record and replay on the same kind of build (debug or release).
