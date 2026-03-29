# Funnel Automation Serving and Fallback

Last reviewed: 2026-03-26

Funnel consumers need a clear fallback path because many flows expose a single visible partner result and cannot fail open in the same way as broader chart experiences.

## Implication

The serving path should be designed around a single decisive return, with explicit handling for:

- missing model response
- invalid returned partner
- context not ready for automation
- protected test-mode behavior
