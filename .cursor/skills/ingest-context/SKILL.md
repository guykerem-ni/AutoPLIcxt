---
name: ingest-context
description: Use when the user says /ingest-context, "ingest this", "add this to Auto PLI context", or provides files, pasted content, screenshots, or notes that should be incorporated into this repository's canonical knowledge base.
---

# Ingest Context for Auto PLI

This skill ingests new material into the `auto_pli_cxt` repository.

The goal is not to accumulate files. The goal is to maintain a coherent, low-duplication, low-contradiction working knowledge base for the Auto PLI product.

Always follow [AGENTS.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/AGENTS.md) for repository rules and [INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/INDEX.md) for canonical navigation.

This skill is repository-specific even though its name is generic. Use this repository's paths and rules, not the lab's multi-project layout.

## Workflow

### 1. Receive

- Accept source material as paths, pasted text, screenshots, links, or user summaries.
- Read the material before deciding where it belongs.
- If the material is a shortcut format that cannot be read directly, ask for an export or pasted content.

### 2. Classify

Route the material by its primary job:

| Type | Place under | Signals |
|------|-------------|---------|
| Shared model behavior, assumptions, controls | `model/` | PM-readable DS summaries, guardrails, objective logic |
| Use-case-specific requirements, scope, acceptance | `requirements/` | numbered requirements, stories, scope definitions |
| Use-case-specific integrations and touchpoints | `integrations/` | systems, surfaces, data interfaces, contracts |
| Historical notes and chronology | `observations/context-log.md` or `observations/notes/` | what happened, signals, tried X, rollout friction |
| Screenshot or diagram | `resources/screenshots/` | visual evidence |

If both a formal artifact and an observation are needed, split them. Put the formal truth in the formal location and preserve the historical note in `observations/`.

### 3. Reconcile before creating

Before creating a new file:

1. Search the repo for the same topic.
2. Identify the current canonical file for that question.
3. Decide whether the new material:
   - updates the existing canonical file
   - belongs as a dated observation about the same topic
   - introduces a genuinely new context unit that deserves its own file

Default to updating existing canonical files over creating near-duplicates.

### 4. Handle contradictions explicitly

If incoming material contradicts an existing canonical doc:

- do not leave both versions standing as if they are equally current
- do not hide the conflict in an observation only
- either update the canonical file with the new agreed truth or mark the ambiguity explicitly in the relevant open-questions or observations area
- if the contradiction is unresolved, document the conflict explicitly and note what needs confirmation

### 5. Place and name

- Use lowercase, hyphenated filenames.
- Prefer one clear job per file.
- Use dated filenames for time-bound notes.
- Keep files small enough to read quickly.
- Add stable IDs to formal requirements when those records are created or normalized.

Naming guidance:

- screenshots: `resources/screenshots/YYYY-MM-DDTHHmmss-topic.ext`
- focused observation notes: `observations/notes/YYYY-MM-DD-topic.md`

### 6. Update indexes and navigation

When you add or materially change content:

- update [INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/INDEX.md) if the change affects top-level navigation
- update [model/INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/model/INDEX.md), [requirements/INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/requirements/INDEX.md), or [integrations/INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/integrations/INDEX.md) when those areas change
- update [observations/INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/observations/INDEX.md) when the history, signals, or notes structure changes

### 7. Confirm the repository state

After ingesting:

- summarize which files were created or updated
- state whether any contradictions were resolved or deferred into open questions
- call out any areas where the repo still lacks enough information for a clean reconciliation

## Repository doctrine

- One source of truth per question.
- Historical evidence is valuable, but it does not replace canonical truth.
- Duplicate files are a smell. Merge, supersede, or archive instead of letting parallel truths accumulate.
- If a file has no distinct job, fold it into the file that already owns the topic.
