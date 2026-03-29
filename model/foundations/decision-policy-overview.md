# Decision Policy Overview

Last reviewed: 2026-03-26

## What the model decides

The model estimates expected EPV for a given Automation PLI context and determines the preferred partner exposure decision for that context.

Depending on the surface, that decision may be expressed as:

- a sorted order
- a selected top partner
- a weighted or constrained exposure recommendation
- a show, hide, or fixed-position outcome inside a PLI configuration

## Inputs to the decision

The ingested corpus consistently points to these input classes:

- audience or result context
- current Automation PLI or variant context
- partner budgets and budget state
- business validity constraints
- recent performance and attribution signals
- operational overrides or fixed-position rules

## Expected outputs

PMs should expect the model to output a decision that can be consumed by a surface, not just an abstract score. The consumer may need metadata for observability, explanation, or fallback handling.
