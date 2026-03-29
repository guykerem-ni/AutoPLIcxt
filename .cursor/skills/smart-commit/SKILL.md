---
name: smart-commit
description: Reviews all changes, groups them by area, and creates logical commits with memory-friendly messages (subject + body). Use when user says "commit", "commit my changes", "commit these", "save and commit", or wants to checkpoint work. Produces commit history that supports weekly wrap-ups, context lineage tools (e.g. Augment), and institutional knowledge preservation.
---

# Smart Commit (Auto PLI Context)

Reviews changes, batches them by **canonical area** in this repository, and creates one commit per logical group with indicative messages. No scripts to run — the agent runs git and composes messages.

Follow [AGENTS.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/AGENTS.md) for what belongs where. Ignore gitignored paths (including `desk/`).

**Downstream**: Commit history supports weekly wrap-ups and context-lineage tools (e.g. Augment). Rich messages preserve institutional knowledge. If you use a weekly-wrap-up workflow (for example from `agents_lab`), history from this repo can feed those summaries when you aggregate across repos.

## When to Use

- User says "commit", "commit my changes", "commit these", "save and commit"
- User wants to checkpoint work
- Before ending a session or switching context

## Workflow

### 0. Pull First

Before reviewing or committing, pull recent changes to avoid conflicts and keep history linear:

```bash
git pull --rebase
```

If `--rebase` causes issues (e.g. complex merge history), fall back to `git pull`. Resolve conflicts before proceeding.

### 1. Gather Changes

Run from the **auto_pli_cxt repository root**:

```bash
git status
git diff --stat
git diff --cached --stat
git ls-files --others --exclude-standard
```

Read key diffs if needed to understand what changed (especially for commit messages). Ignore gitignored paths (`desk/`, editor noise, etc.).

### 2. Group by Area

Assign each changed file to a **commit group**. One commit per group. Use this repo’s layout:

| Group | Path pattern | Commit message prefix |
|-------|--------------|------------------------|
| Artifacts | `artifacts/` (requirements, model, integrations) | `context: update artifacts — <topic>` |
| Decisions | `decisions/` | `context: update decisions — <topic>` |
| Observations | `observations/` | `context: update observations — <topic>` |
| Research | `research/` | `context: update research — <topic>` |
| Rollout | `rollout/` | `context: update rollout — <topic>` |
| Meetings | `meetings/` | `context: update meetings — <topic>` |
| Resources | `resources/` (docs, decks, screenshots) | `context: update resources — <topic>` |
| Docs | `docs/` | `docs: update <topic>` |
| Repo navigation / product | Root `README.md`, `INDEX.md`, `product.md`, `stakeholders.md`, `AGENTS.md` | `docs: update repo <or product> navigation` |
| Chore | `.gitignore`, other tooling-only root files | `chore: update <area>` |
| Cursor | `.cursor/`, `.vscode/` | `chore: update cursor config` |

**Rules**:

- **One group per canonical root** in a batch (e.g. all `artifacts/*` touching the same theme → often one commit; split into separate commits for `artifacts/requirements/` vs `artifacts/integrations/` only when changes are unrelated and large).
- **Do not** mix unrelated roots in one commit (e.g. do not combine `rollout/` and `decisions/` unless the user explicitly asks for a single squashed commit).
- **INDEX files**: Include `artifacts/INDEX.md`, `decisions/INDEX.md`, etc. in the commit for that area. Root [INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/INDEX.md) goes with the primary content change; if only indexes moved, use `docs: update indexes`.
- **Skills**: Changes under `.cursor/skills/<name>/` are part of the **Cursor** group unless the user asks to commit “skills only” — then subject like `chore: update <name> cursor skill`.

### 3. Build Commit Messages

Use **subject + body** format. The subject is scannable; the body carries context for memory, retrieval, and weekly wrap-ups.

**Format** (Chris Beams / Augment-style):

- **Subject**: Imperative, ≤50 chars, no period. What this commit does.
- **Body**: 1–3 lines. Why, what changed, key terms. Wrap at ~72 chars.

**Content principles** (memory-friendly):

- **Why**: What problem or decision drove this change.
- **What**: Key artifacts, outcomes, or scope.
- **Terms**: Domain keywords for retrieval (e.g. "PLI", "marketplace funnel", "chart automation").

**Templates by group**:

| Group | Subject | Body (when useful) |
|-------|---------|---------------------|
| Artifacts | `context: update artifacts — <topic>` | Why / what requirement or integration changed. Terms: product areas. |
| Decisions | `context: update decisions — <topic>` | Decision summary, alternatives considered. |
| Observations | `context: update observations — <topic>` | What happened, signal captured. |
| Research | `context: update research — <topic>` | Question answered, sources or conclusion. |
| Rollout | `context: update rollout — <topic>` | Audience, phase, comms. |
| Resources | `context: update resources — <topic>` | What was added (deck, doc, screenshot set). |
| Docs | `docs: update <topic>` | Convention or glossary change. |
| Chore | `chore: update <area>` | Tooling or ignore rules. |

When the change is trivial (typo, single file), a subject-only message is fine.

**Memory check**: Would someone reading this commit in two weeks understand what work was done and why? If not, add a body.

### 4. Execute Commits

For each group, in a sensible order (e.g. chore/config first, then docs, then context areas):

```bash
git add <files in group>
git commit -m "<subject>" -m "<body>"
```

Use a single `-m` when no body is needed. Use two `-m` arguments when the body adds context.

If a group has no changes, skip. Use `git add <path>` for a directory when every file in that path belongs to the group.

### 5. Push

After all commits succeed:

```bash
git push
```

If there was nothing to commit, skip push.

### 6. Confirm

Summarize what was committed and pushed, e.g. "Committed and pushed 3 changes: artifacts, observations, cursor skills."

## Edge Cases

- **Nothing to commit**: Say so and skip push.
- **Single file**: One commit; message reflects that file’s area.
- **Deletions**: Same group as the deleted path’s area.
- **Large diff**: Use `--stat` and sample diffs; still capture why/what/terms in the body.
- **User scopes**: "commit artifacts only" → only paths under `artifacts/`.
- **Binary assets** (e.g. `.pptx` under `resources/decks/`): Same grouping as resources; message should name the artifact or theme.

## Quick Reference

| User says | Action |
|-----------|--------|
| "commit" | Review, group, commit all |
| "commit my changes" / "commit these" / "save and commit" | Same |
| "commit artifacts only" (etc.) | Scope to that tree only |

## Examples

**Example 1 — artifacts + index**

Changes: `artifacts/requirements/foo.md`, `artifacts/INDEX.md`

→ 1 commit:  
Subject: `context: update artifacts — marketplace PLI requirements`  
Body: `Align requirements doc with funnel integration outline. Updates artifact index.`

**Example 2 — skill + cursor**

Changes: `.cursor/skills/ingest-context/SKILL.md`

→ 1 commit:  
Subject: `chore: update ingest-context cursor skill`  
Body: `Clarify classification table and index update expectations.`

**Example 3 — trivial**

One typo in `docs/glossary.md`

→ 1 commit: `docs: fix glossary typo` (no body).
