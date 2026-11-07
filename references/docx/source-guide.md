
# Professional DOCX Document Skill

## Reference & Output Policy

| Attribute | Value |
|---|---|
| **Reference Source Type** | Uploaded artifact (DOCX) — no longer available; style and structure contracts derived from evaluated output screenshots and judge feedback |
| **Reference Artifact Type** | DOCX |
| **Reference File Type** | DOCX |
| **Supported Outputs** | DOCX, PDF |
| **Default Output** | DOCX |

## Role

Produce structured, editable Word documents when DOCX is requested or attached. Do not require a `.docx` companion for unrelated Markdown or PDF tasks.

## Core Principles

1. **Native Document Model** — Documents must be fully editable in Microsoft Word / WPS / LibreOffice. Use native DOCX features: heading styles, TOC fields, page breaks, section breaks, headers/footers, and list numbering.
2. **Heading-Driven TOC** — The Table of Contents must be generated from Heading 1–3 styles via a native TOC field, not typed manually. TOC page numbers must match actual rendered page numbers exactly.
3. **Correct List Numbering** — All numbered lists must start at 1. Never produce lists that start at 0 or any other offset.
4. **Per-Section Validation** — Validate each structural element (cover, TOC, sections, lists, tables) immediately after creation before proceeding.

## Workflow

```
Phase 1: DESIGN
    → Plan all sections, heading hierarchy, page breaks, and special elements
      (cover, TOC, tables, lists) before building.

Phase 2: CREATE & VALIDATE (Per-Section Loop)
    For each section:
        1. Build the section (content, styles, breaks)
        2. Save document
        3. Verify heading styles are correctly applied
        4. Verify page numbering is continuous and correct
        5. Fix ALL structural issues before creating the next section

Phase 3: FINAL VALIDATION
    → Open the DOCX in a renderer and verify:
      - TOC page numbers match actual page numbers
      - All numbered lists start at 1
      - Headers/footers appear on correct pages
      - Tables and lists render correctly
    → If any defect is found, fix and re-validate

Phase 4: DELIVER
    → Only deliver files that passed all validations.
```

## Critical Structural Rules

### Table of Contents (TOC)

1. **Native TOC Field Only** — Use Word's built-in TOC field (`{ TOC \o "1-3" \h \z \u }`), never type entries manually.
2. **Heading Linkage** — TOC must be linked to Heading 1, Heading 2, and Heading 3 paragraph styles. Do not rely on direct formatting.
3. **Page Number Alignment** — TOC page numbers must match the actual document page numbers after rendering. Common fixes:
   - Start page numbering from 1 on the first content page (Introduction) by inserting a section break before it and resetting page numbering.
   - Ensure the TOC field is updated (right-click → Update Field → Update Entire Table) after all content is finalized.
   - If the cover page is page 1 and TOC is page 2, the Introduction should be page 3; the TOC must reflect this.
4. **Placement** — TOC appears on its own page immediately after the cover page, before the Introduction.

### Page Numbering

1. **Section Breaks** — Use section breaks (Next Page) to separate: Cover → TOC → Body Content.
2. **Restart Numbering** — In the body content section, restart page numbering at 1 so that the Introduction starts on page 1 (or 3 if counting cover + TOC).
3. **Consistency** — Whatever scheme is chosen, the TOC page numbers must exactly match the rendered output.

### List Numbering

1. **Start at 1** — Every numbered list must begin with 1. This is non-negotiable.
2. **Native List Definitions** — Use Word's native multilevel list definitions. Set the starting number to 1 explicitly.
3. **No Continuation** — A new list after a heading or paragraph must restart at 1, not continue from a previous list.
4. **List Level 1** — The first item in any numbered list at level 1 must display as `1.`, never `0.`.

### Headers and Footers

1. **Different First Page** — Enable "Different First Page" for the cover page so it has no header/footer.
2. **Running Header** — From the Introduction onward, include a running header (e.g., document title, section name) aligned to the right.
3. **Page Numbers** — Place page numbers in the footer, centered or right-aligned. Ensure they reflect the correct page numbering scheme.

## Style Contract

See `style_contract.md` for the complete visual design system.

Quick summary:
- **Color palette**: Dark charcoal (`#2D3748`) for headings, medium gray (`#4A5568`) for body text, light gray (`#E2E8F0`) for table headers.
- **Typography**: Clean sans-serif for headings, readable serif or sans-serif for body. CJK-capable font required.
- **Cover page**: Centered vertically, large title, subtitle, author, date.
- **Whitespace**: Generous margins (2.5 cm / 1 inch), paragraph spacing after headings.
- **Tables**: Top and bottom border, header row with light gray background, clean cell padding.

## Structure Contract

See `structure_contract.md` for the complete document architecture rules.

Quick summary:
- **Cover Page** — Title, subtitle, author, date; no page number; no header.
- **Table of Contents** — Auto-generated from headings; on its own page.
- **Body Sections** — Heading 1 for main sections, Heading 2 for subsections, Heading 3 if needed.
- **Tables** — Numbered captions below (`Table N: Description`).
- **Lists** — Bullet lists for unordered items; numbered lists for sequential items (must start at 1).

## Typography & CJK Support

- **Primary assumption**: Content may include Chinese/CJK text unless explicitly Latin-only.
- **Font strategy**: Use a CJK-capable font family consistently across all textual elements (body, headings, tables, captions, headers, footers, TOC). If the target environment lacks the preferred font, substitute with a visually similar CJK-compatible alternative.
- **Heading font**: Bold, clean sans-serif (e.g., Calibri, Microsoft YaHei, PingFang SC).
- **Body font**: Regular weight, readable (e.g., Calibri, SimSun, Noto Sans CJK).
- **Fallback chain**: Always specify a fallback that supports CJK glyphs.

## Forbidden Patterns

| Pattern | Why Forbidden |
|---|---|
| Manual TOC entries | Breaks when content changes; use native TOC field |
| Lists starting at 0 | Violates standard document conventions |
| Hard page numbers in TOC | Will become incorrect when content shifts |
| Placeholder text | "TBD", "Pending", "Manual entry required" |
| Mismatched heading styles and TOC levels | TOC will not populate correctly |
| No section breaks before TOC/body | Causes incorrect page numbering and header/footer behavior |
