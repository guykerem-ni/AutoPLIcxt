# Funnel Automation Data and Events

Last reviewed: 2026-03-26

## Recurring needs

- result or step-winner identifiers
- PLI and variant identifiers
- site, vertical, segment, device, and geo where relevant
- attribution context for downstream conversion signals
- low-lag data when conversion caps are involved

## Frequently referenced fields

- `STEP_WINNER_ID`
- `STEP_WINNER_PLI_ID`
- `STEP_WINNER_PLI_VAR_ID`
- partner shown
- timestamp
- device
- geo

## Table and event expectations

- result context should be emitted at funnel completion or equivalent result time
- the needed fields should be available in analytical tables such as `chart_funnel`
- attribution events must preserve enough context for both pacing and evaluation
