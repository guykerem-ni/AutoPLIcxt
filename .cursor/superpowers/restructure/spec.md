# Auto PLI Context Restructure Spec

## Goal

Restructure the repository so PMs can answer three classes of questions quickly:

1. How does the model work?
2. How is the model applied in a specific use case?
3. How did the product and operating model evolve over time?

## Constraints

- keep the repo small and document-focused
- increase granularity by one level
- prefer small focused docs even if it means more files
- keep fewer than five documents per folder
- remove deferred top-level areas for now
- move repo-operational superpowers material out of the product-facing top-level docs area

## Approved structure

- top-level canonical areas: `model/`, `requirements/`, `integrations/`, `observations/`, `resources/`
- `product.md` becomes a charter and taxonomy doc
- `model/` becomes canonical shared model truth
- `requirements/` becomes per-use-case product truth
- `integrations/` becomes per-use-case implementation and contract truth
- `observations/` becomes chaptered history and signals
- `.cursor/superpowers/` holds repo-operational specs and plans

## Split rules

- shared model logic leaves use-case docs and moves to `model/`
- use-case-specific scope, guardrails, and open questions move to `requirements/<use-case>/`
- use-case-specific event, serving, and ownership details move to `integrations/<use-case>/`
- cross-cutting history moves to chaptered observation docs

## Deferred

- `decisions/`
- `research/`
- `rollout/`
- meeting-specific folders
