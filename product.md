# Auto PLI Product Context

Last reviewed: 2026-03-26

## Product charter

Auto PLI is a data-science model that automates partner order in Automation PLIs to optimize earnings per visit (EPV).

In the currently ingested corpus, it is best understood as a shared model capability applied through multiple product surfaces.

## Shared product problem

Manual or static ordering does not scale, requires substantial manual work, leaves revenue on the table, and fails to fully utilize partner budgets.

## Shared product framing

The model estimates expected EPV for the active Automation PLI context and recommends the ideal partner order inside product and business constraints. This repository documents that model, the way it is applied in specific surfaces, and the history of how that scope evolved.

An Automation PLI is defined in xBox for a specific audience, which can include region, device, specific segments, and campaigns.

Automation PLIs can also include fixed positions that let operators manually override the model so specific partners appear in specific positions a defined percentage of the time.

## Surface taxonomy

| Surface | Role |
|---------|------|
| Chart automation | First implementation of the model in chart experiences, combining audience-linked configuration with partner ordering |
| Marketplace automation | Applies the model to marketplace result flows and budget-constrained partner exposure |
| Funnel automation | Applies the model to funnel-result contexts where automation helps control partner budget spend through the month |

## What this repo should answer

- how the shared model works
- how each use case applies the model
- how the product and operating understanding evolved over time

## What this repo should not duplicate

- training implementation details already owned elsewhere
- production configuration
- code-level ownership docs that belong in engineering systems of record
