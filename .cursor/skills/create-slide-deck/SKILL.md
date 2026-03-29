---
name: create-slide-deck
description: Use when the user wants to create a slide deck, presentation, or Marp deck. Creates a structured Marp markdown deck with frontmatter, styling, and exports to HTML/PPTX. Aligned with the NI Slides Template (New NI Slides Template.pptx).
---

# Create Slide Deck

Create a presentation slide deck using the Marp markdown format. **Styling aligns with the NI Slides Template** (colors, fonts). **No section header slides** — go straight from agenda to content.

This skill lives in `auto_pli_cxt`. Follow [AGENTS.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/AGENTS.md) for desk vs committed context: draft Marp sources and exports in `desk/presentations/`; when a deck should be versioned, move it under `resources/decks/` (or `rollout/` if it is rollout-facing) and update [INDEX.md](/Users/guy.kerem/Documents/GitHub/auto_pli_cxt/INDEX.md) or the relevant area index.

## Arguments
- `$ARGUMENTS` - Optional topic hint for the deck

## Phase 1: Interview

Before generating anything, interview the user by asking these questions **one at a time**, waiting for each answer before proceeding to the next. Use `AskUserQuestion` for each question.

**Question 1 — Goal & Topic:**
Ask: "What's this presentation about? What should the audience walk away knowing or being able to do?"

**Question 2 — Audience:**
Ask: "Who's the audience? (e.g., engineering team, executives, external clients, conference attendees)"

**Question 3 — Key Points:**
Ask: "What are the key points or sections you want to cover? List the main ideas, even if rough."
- If the user provides files, URLs, or references, read/fetch them thoroughly before continuing.

**Question 4 — Data & Demos:**
Ask: "Any specific data, code examples, diagrams, or demos to include? Do you have these ready, or should I create them?"

**Question 5 — Constraints:**
Ask: "Any constraints? Think: target number of slides, time limit for the talk, things to avoid, or specific branding requirements."
- If the user says "NI branding", "NI template", or "NI slides", confirm that the default styling already matches the New NI Slides Template.

After collecting all answers, briefly summarize what you understood and ask for confirmation before proceeding.

## Phase 2: Generate the Deck

You are creating a Marp slide deck in the `desk/presentations/` directory (create it if needed). Follow the structure and conventions below exactly.

---

## FRONTMATTER

Every deck starts with this exact frontmatter:

```yaml
---
marp: true
theme: default
paginate: true
size: 16:9
---
```

---

## CSS STYLE BLOCK

Immediately after the frontmatter, include a `<style>` block with:

1. **Base font** — Montserrat (NI template font), with system fallbacks
2. **Base font sizes** for section, table, blockquote, pre
3. **Header styles** for breadcrumb navigation (gray text, NI accent red for active section)
4. **Title slide** — NI red gradient
5. **Content slide background** — cream (#FFF7E7) to match NI template
6. **Footer bar** — NI gradient bar at bottom of content slides

### NI template color palette (from New NI Slides Template.pptx):
- **Title slide**: Red gradient `#FD193A` → `#FD5B73` (accent4)
- **Content background**: Cream `#FFF7E7` (lt1)
- **Body text**: Dark gray `#2D2D2D` (dk2)
- **Accent red**: `#FE4A64` (accent1) — bullets, active breadcrumb
- **Accent green**: `#16CA92` (accent2)
- **Accent orange**: `#FF680D` (accent3)
- **Accent blue**: `#4756FF` (accent5)
- **Accent yellow**: `#FEC101` (accent6)
- **Footer bar gradient**: `#FEC200` → `#FF0000` → `#FF4A64`

### Template:

```html
<style>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;500;600;700;800&display=swap');

section {
  font-family: 'Montserrat', -apple-system, BlinkMacSystemFont, sans-serif;
  font-size: 22px;
  color: #2D2D2D;
  position: relative;
}
section:not(.title-slide) {
  background: #FFF7E7;
}
table {
  font-size: 18px;
}
blockquote {
  font-size: 22px;
  border-left-color: #FE4A64;
}
pre {
  font-size: 16px;
}
header {
  font-size: 14px;
  font-weight: 300;
  color: #6E7191;
}
header strong {
  color: #FE4A64;
}
footer {
  color: #6E7191;
  font-size: 12px;
}
section::after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 8px;
  background: linear-gradient(90deg, #FEC200 0%, #FF0000 50%, #FF4A64 100%);
}
section.title-slide::after {
  display: none;
}
section.title-slide {
  background: linear-gradient(135deg, #FD193A 0%, #FD5B73 100%);
}
section.title-slide {
  --h1-color: #fff;
  --heading-strong-color: #fff;
  --fgColor-default: rgba(255, 255, 255, 0.95);
  --fgColor-muted: rgba(255, 255, 255, 0.8);
  color: white;
}
</style>
```

---

## SLIDE STRUCTURE

The deck follows this exact order. **Do not create section header slides** (e.g. "Part 1: Context" full-bleed dividers). Go directly from agenda to content.

### 1. Title Slide
```markdown
<!-- _class: lead title-slide -->

# Main Title
## Subtitle

**Key detail 1**: value
**Key detail 2**: value
**Date**: Month Year
```

### 2. Questions / Goals slide
List 3-5 questions the deck will answer, as a numbered list with bold lead-ins.

### 3. Agenda slide
Uses cream background (content style). No `title-slide` class.
```markdown
# Agenda

### Section 1: Name
Short description

### Section 2: Name
Short description

### Section 3: Name
Short description
```

### 4. Content slides (no section dividers)

Content slides flow directly after the agenda. Use optional breadcrumb headers to show structure:
```markdown
<!-- header: "**Active section** > Other section" -->

# Slide title

Content here
```

The breadcrumb shows where you are in the deck. The active section is wrapped in `**bold**`. Omit breadcrumbs for short decks if not needed.

### 5. Final Slides
End with summary/takeaway slides.

---

## FORMATTING RULES

1. **Sentence case for all headings** — only capitalize the first letter and proper nouns (e.g., "Get started in 5 minutes", not "Get Started in 5 Minutes"). Breadcrumb headers follow the same rule
2. **No trailing periods** on bullets, text lines, or table cells
3. **Single dash** (`-`) for parenthetical separators, not double dash (`--`)
4. **Backticks** for program names, file names, and technical identifiers (not bold)
5. **Bold** for emphasis on key phrases and findings
6. **Tables** for data comparisons - keep them concise
7. **Blockquotes** (`>`) for key callouts or distinctions
8. **One idea per slide** - if a slide is getting dense, split it into two
9. Keep bullet lists to 3-5 items max per slide
10. No parenthetical notes in the slide body unless absolutely necessary

---

## EXPORTING

After writing the deck, export to both HTML and PPTX:

```bash
npx @marp-team/marp-cli@latest --no-stdin FILENAME.md -o FILENAME.html
npx @marp-team/marp-cli@latest --no-stdin --pptx FILENAME.md -o FILENAME.pptx
```

Always use `--no-stdin` to prevent marp from hanging on stdin.

**PPTX + NI template:** For full NI brand alignment in PowerPoint/Google Slides, open the exported PPTX and apply the **New NI Slides Template** (or use Format → Slide Layout → choose the NI layouts). The Marp CSS already matches NI colors and fonts; applying the template ensures exact layout, footer bar, and embedded fonts.

---

## EDITABLE PPTX EXPORT (OPTIONAL)

If the user asks for editable PPTX (text that can be edited in PowerPoint or Google Slides), run these additional steps. This requires LibreOffice and python-pptx to be installed.

```bash
# PPTX - editable text (experimental, requires LibreOffice)
npx @marp-team/marp-cli@latest --no-stdin --pptx --pptx-editable --allow-local-files FILENAME.md -o FILENAME-editable.pptx
python3 -c "
from pptx import Presentation
from pptx.util import Emu
prs = Presentation('FILENAME-editable.pptx')
margin = Emu(747720)
for slide in prs.slides:
    for shape in slide.shapes:
        if shape.has_text_frame and shape.shape_type == 17:
            tf = shape.text_frame
            if not tf.text.strip() or tf.text.strip().isdigit():
                continue
            font_size = None
            if tf.paragraphs and tf.paragraphs[0].runs:
                font_size = tf.paragraphs[0].runs[0].font.size
            if not font_size:
                continue
            new_width = prs.slide_width - margin - shape.left
            if new_width > shape.width:
                shape.width = new_width
            min_height = int(font_size * 1.4) * 2
            if shape.height < min_height:
                shape.height = min_height
            tf.word_wrap = True
prs.save('FILENAME-editable.pptx')
"
```

Notes:
- `--allow-local-files` needed for local images
- `--pptx-editable` requires LibreOffice installed
- The python-pptx post-processing fixes text box sizing issues from LibreOffice conversion
- Always use `--no-stdin` to prevent marp from hanging on stdin
