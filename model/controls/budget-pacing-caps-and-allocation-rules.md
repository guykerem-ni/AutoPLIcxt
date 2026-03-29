# Budget Pacing, Caps, and Allocation Rules

Last reviewed: 2026-03-26

## Shared principles

Across the ingested corpus, budget handling repeatedly includes:

- monthly budget targets
- pacing spend through the month instead of burning it early
- comparing actual versus plan and adjusting exposure
- cap enforcement when a budget limit is reached
- optional min-budget handling for priority partners
- using automation to reduce manual pacing work while improving budget reliability

## Common patterns

- daily or near-daily pacing plans
- smoothing so partner exposure does not swing sharply
- jumpstart or fixed-position logic early in the month
- re-entry behavior tied to the next cycle or budget updates
- special handling when conversion-based caps are needed instead of pure click-share pacing

## Specific patterns seen in the source corpus

- max budget is treated as a hard limit, not a target
- min budget is sometimes reserved for priority partners only
- the first days of the month may use fixed positions to jumpstart the model
- budget settings may live on business systems such as Salesforce
- some use cases need daily and monthly conversion caps rather than pure exposure pacing

## Known constraints

- lagged conversions complicate pacing
- manual changes can disrupt budget logic
- too many hard constraints can break pure optimization
