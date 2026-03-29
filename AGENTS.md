# Auto PLI Context Agent Instructions

This file is the agent README for this repository. Read it early.

## Scope

- This repo holds product context for Auto PLI only.
- This repo does not own production code or DS implementation details beyond business-readable summaries and links.
- Formal truth lives in `model/`, `requirements/`, `integrations/`, and committed supporting docs.
- Historical development and signal capture live in `observations/`.

## Navigation order

1. [README.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/README.md)
2. [INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/INDEX.md)
3. [product.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/product.md)
4. [model/INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/model/INDEX.md)
5. [requirements/INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/requirements/INDEX.md)
6. [integrations/INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/integrations/INDEX.md)
7. [observations/INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/observations/INDEX.md)

Then drill into:

- [observations/context-log.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/observations/context-log.md)

## Desk vs committed context

- `desk/` is local scratch only and is gitignored.
- Committed context belongs under the canonical roots in this repo.
- Never link from committed docs into `desk/`.

## Source-of-truth rules

- `model/` answers how the shared Auto PLI model works.
- `requirements/` answers use-case-specific product questions.
- `integrations/` answers use-case-specific interface and implementation-context questions.
- `observations/` captures what happened, chronology, stakeholder reactions, and context that may not belong in a formal artifact.
- If observations conflict with formal truth, update the canonical doc and preserve the conflicting history in `observations/`.
- Do not create multiple files that answer the same question unless one is explicitly archival or historical.

## Ingest workflow

Use the repo-local skill at `.cursor/skills/ingest-context/SKILL.md` when the user asks to ingest material or provides new context.

Note: the original seed suggested a different repo-specific skill name. This repository intentionally uses `ingest-context` because that name was chosen explicitly during bootstrap. The behavior remains repository-specific.

The ingest job is not append-only. It must:

1. classify the incoming material
2. choose the correct canonical destination
3. update an existing file when the topic already exists
4. create a new file only when the content introduces a new context unit
5. update the relevant indexes
6. surface contradictions explicitly

## Directory mapping

- `model/` for shared model explanation, controls, and operations
- `requirements/` for use-case-specific product truth
- `integrations/` for use-case-specific interfaces, data, and serving context
- `observations/context-log.md` for rolling chronology
- `observations/notes/` for focused notes that should not bloat the main log
- `resources/screenshots/` for visual evidence

## Required hygiene

- Update [INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/INDEX.md) when adding or moving any meaningful file.
- Update subdirectory index files when their area changes.
- Keep docs concise and grep-friendly.
- Link out to external systems of record instead of copying large or volatile material.

## Quality bar

Each doc should have one clear job. Favor current state, target state, assumptions, and explicit open questions over generic filler. If a file cannot justify why it exists separately from another file, merge it instead of keeping parallel context.

## Precedence

When instructions conflict:

1. system and developer instructions
2. this repository's `AGENTS.md`
3. `README.md` and `INDEX.md`
