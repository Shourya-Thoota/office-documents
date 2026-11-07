# PowerPoint workflow (formerly pptx-creator)

Create professional PowerPoint presentations. The final artifact must be a `.pptx` file written to the user's requested output path (default: `/home/user/workspace/`).

## Reference Source

- **Reference type**: Instruction-only (no concrete SOTA artifact provided)
- **Reference artifact type**: N/A
- **Reference File Type**: PPTX
- **Supported outputs**: PPTX
- **Default output**: PPTX

## Pre-Flight Checklist

Before creating any slides, confirm:

1. **Input source identified**
   - If user provided a document (DOCX, PDF, etc.), extract its text content first
   - If user provided raw text/outline, use it directly
   - If user provided only a topic, research and outline before building
2. **Output path confirmed** — default to `/home/user/workspace/[topic].pptx` if not specified
3. **Audience and purpose clarified** — who will view this and what action should they take?

## Core Workflow

Follow these steps in order. Do not skip steps.

### Step 1: Analyze Input

- Read and understand all provided source material
- Identify the core message, key data points, and narrative arc
- If source is a DOCX/PDF, extract text preserving section hierarchy

### Step 2: Define Storyline

Choose the narrative framework that fits:

| Framework | Use When |
|-----------|----------|
| **Pyramid Principle** | Recommendations, executive decks, persuasion |
| **SCR** | Problem-solving, diagnostic narratives |
| **Chronological/Process** | Roadmaps, timelines, training |
| **Compare/Contrast** | Options evaluation, competitive analysis |
| **Pitch Structure** | Investor pitches, partnerships |

### Step 3: Build the Outline (Ghost Deck)

1. Write every slide title as a **complete sentence** (action title) stating the takeaway
2. Read titles in sequence — they must tell a coherent story alone
3. Verify each slide makes exactly **one point**
4. Assign slide types: Title, Executive Summary, Section Divider, Content, Chart, Comparison, Process, Recommendations, Appendix

### Step 4: Design Slides

For each slide, apply the style contract (`style_contract.md`) and structure contract (`structure_contract.md`).

Key rules:
- One message per slide
- Action titles only (no topic labels)
- Maximum 6 lines of body text per slide
- Maximum 6 words per line
- One primary visual element per slide (chart, table, or diagram)

### Step 5: Build the PPTX File

Use any available tools and techniques to assemble the `.pptx` file:

1. Create the presentation file at the confirmed output path
2. Apply a slide master with consistent fonts, colors, and layouts
3. Build each slide according to the outline and design rules
4. Insert charts, tables, and images as specified
5. Add slide numbers (all slides except title)
6. Add source lines to data slides

### Step 6: Validate and Deliver

Run the quality checklist from `structure_contract.md` before delivery.

Verify:
- [ ] File opens without errors
- [ ] All slides render correctly
- [ ] No placeholder text remains
- [ ] Fonts are readable and consistent
- [ ] Charts have labels and legends
- [ ] Slide numbers are present
- [ ] Source lines included on data slides
- [ ] Color contrast is sufficient

## Output Policy

- **Primary output**: PPTX file only
- Write the final file to the user-specified path or `/home/user/workspace/`
- Do not output intermediate formats (markdown, text) as final deliverables
- When user provides existing content, preserve the core message while improving structure and visuals

## Reference Files

Read these files at the appropriate stage:

| Stage | File | Purpose |
|-------|------|---------|
| Before designing | `style_contract.md` | Visual design rules (typography, color, layout) |
| Before outlining | `structure_contract.md` | Structural rules, slide types, narrative frameworks |

## CJK Typography

When content includes Chinese, Japanese, or Korean text:

- Use a CJK-capable sans-serif font consistently across all text (e.g., Microsoft YaHei, Noto Sans CJK, PingFang SC)
- Increase minimum font sizes by ~20% for CJK characters
- Verify bold rendering is supported by the chosen font
- Maintain the same style hierarchy as Latin reference (weight contrast, sizing)
