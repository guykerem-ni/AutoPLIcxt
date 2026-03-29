# Auto PLI Context Harness

`auto_pli_cxt` is the feature-scoped context repository for the Auto PLI product.

Auto PLI is a shared data-science model capability applied across chart, marketplace, and funnel experiences. This repository is the PM-facing context harness around that model and its applications.

## Why this repo exists

- preserve working knowledge without relying on one PM or Slack archaeology
- make formal truth and historical observations easy to find
- keep a single-feature context repo small, grep-friendly, and agent-friendly
- support progressive ingest of docs and tacit knowledge into a coherent repository

## What belongs here

- product intent, scope, and success framing
- PM-readable model explanations
- per-use-case requirements and integration context
- observations about how the work unfolded over time
- links to canonical engineering, DS, analytics, and operational systems

## What does not belong here

- application code
- training pipelines
- live production config duplicated from another system of record

## Start here

1. [INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/INDEX.md)
2. [product.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/product.md)
3. [model/INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/model/INDEX.md)
4. [requirements/INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/requirements/INDEX.md)
5. [integrations/INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/integrations/INDEX.md)
6. [observations/INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/observations/INDEX.md)
7. [AGENTS.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/AGENTS.md)

## Operating principles

- One source of truth per question.
- If two docs disagree, resolve it by updating the canonical doc and preserving the historical signal in `observations/`.
- `INDEX.md` is canonical navigation.
- Observations complement formal artifacts; they do not silently replace them.
- Living docs should carry a visible review date.

## Ingestion model

This repo is designed to be fed progressively. Use the repo-local `ingest-context` skill to classify new material, update the right canonical files, register touched indexes, and surface contradictions instead of creating duplicate truth.
