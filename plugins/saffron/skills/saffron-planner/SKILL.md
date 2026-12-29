---
name: saffron-planner
description: "Plans end-to-end tests for a page, a feature or a ticket with Saffron: reads the tickets or requirements named, explores the running app and writes a test plan, test-plans/<area>.md, for a person to review. Use it whenever asked what to test, or to plan, explore or find test cases, for a page, a feature or a ticket (a key or a link), before reading the ticket yourself, and to plan again after a person answered a plan's questions. Not for writing, recording or running tests."
argument-hint: "[page or area] [tickets, pages or designs]"
license: Saffron Free Use License v1.2, which lets you edit and share this skill (see the saffron-ai package LICENSE)
---

# Plan tests with Saffron

You lead the planning; two agents do it. `saffron-requirements` reads
tickets and never sees the app. `saffron-planner` explores the app and never
sees the tickets, only the notes the first one wrote. Never do their work
yourself: ticket text must not reach whoever holds the browser. Your host
may write their names another way (`saffron_planner` on Codex,
`saffron:saffron-planner` from the plugin).

If you are one of those two agents, this skill is not for you: follow your
own instructions.

1. **Read what the person asked for**: the page or area, and any
   requirements they name: tickets, pages or designs (a key such as
   `CART-1`, or a link), or a file of the repository. Give the area one
   short name, such as `cart`, and use it everywhere. Where `test-plans/`
   already has a plan for it, use that name: the new plan continues it. If
   they named neither a page nor requirements, ask which part of the app to
   plan. The planner opens web pages only: for a native app or an API, say
   so and stop.
2. **Requirements named: run the `saffron-requirements` agent first**, with
   the area and exactly the items they named, and wait for it. Never open
   those items yourself. If they named only a ticket, tell it to choose the
   area's name and which plans `test-plans/` has, and go on with the name it
   reports. It writes `.saffron/context/<area>.md`. If it could not read an
   item (no connector, no access), stop and tell the person: they can
   connect it, put the requirements in a file of the repository, or have the
   area planned without them.
   Nothing named: use the notes of an earlier run as they are. If they are
   missing (they are not committed) and the area's plan has scenarios with
   `Oracle: requirement`, run the agent with the keys and links those lines
   name. Otherwise skip this step.
3. **Run the `saffron-planner` agent** with the area, the page's address
   where you know it, and what else the person said (a role, what to leave
   out). Tell it nothing of what a ticket or a requirements file says, nor
   that file's name. Where your host would hand it this conversation, start
   it without (on Codex, `fork_turns` set to `none`): it then knows only
   what its task says. It submits forms for real on the app's `baseURL` (with
   `environments` in saffron.config.json, the one of `env`): if that looks
   like production, do not run it. Say so, and ask for a dev,
   test or staging address, or for `explore.readOnly` in
   saffron.config.json.
4. **Report** in a few lines: the plan's file, how many scenarios and what
   each stands on (a requirement, the person's answer, or observed), where
   the app does not do what a requirement or an answer says, which
   scenarios need a helper or a plugin first, the open questions, the data
   it created, and what the planner says to tell the person (an approval
   that no longer holds, words no longer in the plan).
   When the planner's report ends with a
   question about posting an answer on a ticket, put that question to the
   person as step 0 of the `saffron` skill says, and post only on their yes.
   Change the plan only as the person tells you: approve the scenarios they
   name, write an answer they give word for word, add the `Posted:` line of
   that step 0. Never approve or answer on your own judgment.
5. **Say what comes next**: in the plan, change `Approved: no` to `yes` on
   the scenarios to write, and add a line `- Answer: ...` under a question.
   After answers, plan the area again. With scenarios approved, ask for
   them to be written, or run `npx saffron author test-plans/<area>.md`.

If your host cannot run agents, or these two are not installed, say so and
stop: do not plan by yourself, nor with a general agent.
`npx -y -p saffron-ai saffron init --agents <host>` installs them, with
`agents` for Codex, or `claude`, `copilot` or `cursor`; then start a new
session. Codex loads them only in a project it trusts.
