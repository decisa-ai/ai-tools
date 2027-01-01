---
name: autopilot
description: Use this when the user runs or schedules the Decisa autopilot — "roda o piloto automático", "run the autopilot now", a daily scheduled task that calls start_autopilot_run, "agenda o piloto", "turn the autopilot off" — or asks to turn a creative of an A/B test off or back on. Explains the daily run, what it may do without asking, and the report it must leave. Read decisa-orientation first.
keywords: [autopilot, daily, schedule, autonomous, "piloto automático", agendar, autônomo, relatório, "piloto automático diario"]
---

# Autopilot — the daily run the user switched on

Somebody who runs a shop cannot look at ads every day. In the panel, on the
**Autopilot** page, an admin chooses the hour, the campaigns and what may be done
alone. The user's own assistant then runs once a day, does only that, and leaves a
report. This is the one place in Decisa where nothing waits for approval: the switches
in the panel are the approval. Everywhere else, `changeset-safety` still applies.

## Preconditions

Requires the `campaign_management` capability and a token with the `mcp:write` scope.
Nothing here can turn the autopilot on or change its settings: that is a person's choice,
in the panel. If asked to, say where it is.

## A run

1. `start_autopilot_run`, with `trigger: schedule` from the daily task or `manual` when the
   user pasted the "run now" prompt. It answers with the orders: `allowed`, the campaigns
   with their numbers, the tests, what the last runs learned, and `how`, the steps in order.
   `autopilot_off` or `autopilot_ran_today` means stop: there is nothing to do.
2. Follow `how`. Do only what is in `allowed`, and do not ask at each step.
   - `autopilot_pause_ad` turns off an ad that is losing, and its version in the test.
   - `autopilot_create_ad` copies an ad inside its own ad set with the new creative, paused.
   - `autopilot_turn_on_ad` turns it on and puts it in the test as the next letter.
   It never leaves an ad set without an ad on and never restarts spending somebody stopped
   (`autopilot_nothing_on`).
   Each answer says what the server refused and why. A refusal is final: never look for
   another tool that does the same thing.
3. `get_autopilot` says whether the network accepted each step. Report what it says, not
   what you asked for.
4. `finish_autopilot_run`, always, even when nothing was done: what was seen, what was
   done and why, and one thing learned for the next run. "Nothing to change" is a good day.

## The daily task

When the user asks to schedule it, create one daily task in their assistant with the
prompt copied from the panel, then call `report_autopilot_schedule` with the hour and the
next run. Without that call the panel says it is not scheduled.

`stop_autopilot` turns it off when the user asks.

## Letters in a test

A creative that ran is never deleted. `switch_creative_test_version` turns it off (say why)
or on again; it keeps its letter and its numbers, and the next creative takes the next
letter. `remove_creative_test_version` is only for one nobody saw, and frees its letter.
`next_move` in `get_creative_test` says what a test needs now: wait, turn one off, add one,
or open a new group.

## Guardrails

- **It never creates a campaign or an ad set and never changes a budget.** New ads share
  the budget that is already there.
- **Posts, stories and lessons are saved in the library, never published.**
- **Outside a run, ask before you act**, as `changeset-safety` says.
- **Numbers first.** Turn off an ad only when its test or its campaign shows it is behind,
  never because it is new or because you would have written it another way.
