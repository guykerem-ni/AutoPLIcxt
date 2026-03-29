# Entities and Audience Key

Last reviewed: 2026-03-26

## Shared entities

The source corpus repeatedly refers to these shared entities:

- partner
- product list item or PLI
- PLI variant
- result or step winner
- audience
- site
- vertical
- segment

## Working audience model

Automation PLIs are defined for a specific audience. The current working direction is that audience resolution is closely tied to result context and PLI context, with broader fields layered in as needed.

The ingested source material repeatedly points to this pattern:

- a result or step winner is the core anchor
- the active PLI or PLI variant refines that context
- broader profile or traffic attributes such as region, device, segment, and campaign may be layered in when business logic requires them

## Current canonical stance

- there is not yet one fully settled audience key across all applications
- result-linked context is central in funnel and marketplace use cases
- audience definitions should be explicit enough that operators can understand and verify which traffic is being grouped together

## Repeated candidate fields

- `STEP_WINNER_ID` or equivalent result identifier
- PLI ID
- PLI variant ID
- site
- vertical
- segment
- device
- geo
- campaign or source-join style traffic discriminator

## Remaining gap

This document should be refined as more canonical material is ingested on audience definition and segmentation precedence.
