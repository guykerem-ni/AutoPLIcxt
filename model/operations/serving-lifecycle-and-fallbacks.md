# Serving Lifecycle and Fallbacks

Last reviewed: 2026-03-26

## End-to-end flow

1. A surface resolves a result or audience context.
2. The model receives the relevant context and constraints.
3. A decision is returned or derived for the consumer.
4. The surface renders the chosen outcome.
5. Monitoring and attribution capture what happened.

## Fallback expectation

Consumers should handle cases where:

- the model response is unavailable
- the returned partner is not renderable
- the context is incomplete
- the allowed set has been fully constrained away

Each use-case integration doc should state the concrete fallback behavior for that surface.
