# Model Scope and Surface Map

Last reviewed: 2026-03-26

## Summary

Auto PLI is the shared data-science model capability that determines partner order for an Automation PLI under business constraints.

In the currently ingested corpus, chart automation, marketplace automation, and funnel automation are best understood as applications of the same model family rather than unrelated products.

## Shared model role

Across surfaces, the model is used to:

- estimate expected EPV for the active Automation PLI context
- recommend partner order or constrained exposure for that context
- respect constraints around budget pacing and valid eligibility
- keep partner exposure from becoming unstable
- preserve or improve EPV while operating within business limits

## Application surfaces

| Surface | Current role |
|---------|--------------|
| Chart automation | First implementation of Auto PLI in ordered chart experiences with audience-linked automation setup |
| Marketplace automation | Applies the model to marketplace result and PLI contexts with budget pacing needs |
| Funnel automation | Applies the model to funnel-result contexts to help control partner budget spend, often with a single visible partner slot |

## Important framing

- The model is shared.
- The applications differ in interface, context resolution, and operating model.
- PM-facing docs should therefore separate shared model truth from per-surface requirements and integrations.
