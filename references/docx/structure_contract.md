# Structure Contract — Professional DOCX Documents

## Overview

This contract defines the document architecture, section hierarchy, and native DOCX field behavior required for professional documents. It addresses the specific structural defects identified in judge feedback: incorrect TOC page numbers and list numbering starting at 0.

## Document Section Hierarchy

```
Document
├── Cover Page (no page number, no header/footer)
├── Table of Contents (optional page number, optional header)
└── Body Content
    ├── Introduction (Heading 1)
    ├── Section One (Heading 1)
    │   ├── Subsection A (Heading 2)
    │   └── Subsection B (Heading 2)
    │       └── Table 1 (with caption)
    ├── Section Two (Heading 1)
    │   └── Subsection C (Heading 2)
    │       └── Numbered List (must start at 1)
    └── Conclusion (Heading 1)
```

## Section Break Rules

1. **Cover → TOC**: Insert a **Next Page Section Break** after the cover page.
2. **TOC → Body**: Insert a **Next Page Section Break** after the TOC page.
3. **Body → Body**: Optional Next Page Section Break before each Heading 1 if starting new sections on new pages is desired.
4. **Purpose**: Section breaks allow independent control of:
   - Page numbering restart
   - Header/footer visibility (Different First Page / Different Odd & Even Pages)
   - Margins and orientation

## Page Numbering Architecture

### Recommended Scheme (TOC-aligned)

| Page | Content | Number Display | Number Value |
|---|---|---|---|
| 1 | Cover | None | — |
| 2 | Table of Contents | None or roman (i) | — |
| 3 | Introduction | 1 | Start at 1 |
| 4+ | Subsequent sections | 2, 3, 4... | Continue |

### Critical Requirements

1. The TOC field must reflect the **actual rendered page numbers**.
2. If the Introduction is on physical page 3, the TOC must show "Introduction .......... 3", not "1".
3. To achieve this:
   - Use a section break before the Introduction.
   - In that section, set **Page Number Format** → **Start at: 1**.
   - The TOC will automatically pick up the correct page numbers because it reads from the heading positions.
4. After finalizing content, always **Update Entire Table** on the TOC field.

### Alternative Scheme (Continuous)

| Page | Content | Number Display |
|---|---|---|
| 1 | Cover | None |
| 2 | Table of Contents | 2 |
| 3 | Introduction | 3 |
| 4+ | Subsequent | 4, 5... |

In this scheme, page numbers run continuously but are hidden on the cover. The TOC shows the actual page numbers (2, 3, 4...). This is also valid as long as TOC and rendered pages match.

## Heading Style Mapping

| Style | Used For | TOC Level | Page Break Before |
|---|---|---|---|
| Title | Cover page title only | Not in TOC | — |
| Heading 1 | Main sections | Level 1 | Optional |
| Heading 2 | Subsections | Level 2 | No |
| Heading 3 | Sub-subsections | Level 3 | No |
| Normal | Body text, lists | Not in TOC | No |
| Caption | Table/image captions | Not in TOC | No |

### Heading Style Definition Rules

1. **Heading 1**: Must be based on Normal, with Bold, larger font size, and paragraph spacing before.
2. **Heading 2**: Must be based on Normal, with Bold, medium font size, and paragraph spacing before.
3. **Heading 3**: Must be based on Normal, with Bold, regular font size, and paragraph spacing before.
4. All headings must have **Outline Level** set correctly (Level 1, 2, or 3) so the TOC field can discover them.

## Table of Contents (TOC) Field Rules

### Field Code

```
{ TOC \o "1-3" \h \z \u }
```

- `\o "1-3"` — Include Heading 1 through Heading 3.
- `\h` — Hyperlink entries to their headings.
- `\z` — Hide page numbers in Web Layout view.
- `\u` — Use paragraph outline levels.

### TOC Update Procedure

1. Build all document content first.
2. Apply all heading styles correctly.
3. Insert the TOC field on the TOC page.
4. **Right-click the TOC → Update Field → Update Entire Table**.
5. Verify each entry's page number against the actual document.
6. If any mismatch is found, check:
   - Are heading styles correctly applied?
   - Are section breaks and page numbering correctly configured?
   - Is the TOC field reading the right outline levels?

### TOC Page Number Alignment

- Use **tab leaders** (dots) between entry text and page number.
- Page numbers must be right-aligned at the right margin.
- Tab stop position: right-aligned at (page width - right margin - left margin).

## List Numbering Architecture

### Multilevel List Definition

Define a native multilevel list with these settings:

**Level 1 (Numbered Lists)**
- Number format: `1.`, `2.`, `3.` ...
- Start at: **1** (explicitly set, never 0)
- Number style: Arabic numerals
- Position: Aligned at 0 cm, indent at 0.75 cm
- Restart: Always restart after a higher level or after a Normal paragraph

**Level 2 (Nested Numbered)**
- Number format: `1.1`, `1.2`, `1.3` ...
- Start at: 1
- Position: Aligned at 0.75 cm, indent at 1.5 cm

**Level 3 (Nested Numbered)**
- Number format: `1.1.1`, `1.1.2` ...
- Start at: 1
- Position: Aligned at 1.5 cm, indent at 2.25 cm

### Critical Rules

1. **Start at 1**: Every new numbered list at Level 1 must begin with 1.
2. **No continuation**: A Heading 2 followed by a numbered list must start a new list at 1, not continue from a previous list.
3. **Link to styles**: Link Level 1 to "List Number", Level 2 to "List Number 2", etc., for consistent application.

## Table Structure

### Table Placement

- Tables appear immediately after the paragraph that references them.
- Caption appears below the table.

### Caption Format

```
Table {SEQ Table}: {Description}
```

- Use a sequence field (`SEQ Table`) for auto-numbering.
- Centered, 10 pt, gray color.

### Table Cell Content

- Header row: Bold, light gray background.
- Data rows: Regular, no background.
- Long text: Enable word wrap; do not allow overflow.

## Cross-Reference and Numbering Systems

| Element | Numbering Method | Example |
|---|---|---|
| Sections | Heading styles + TOC | "1. Introduction" |
| Tables | SEQ field | "Table 1: Example Data" |
| Figures | SEQ field | "Figure 1: Chart" |
| Page numbers | Native page number field | "3" |

## Header/Footer Section Mapping

| Section | Header | Footer | Page Numbers |
|---|---|---|---|
| Cover | None | None | Hidden |
| TOC | Optional (minimal) | Optional | Optional (hidden or roman) |
| Body | Running header (title) | Page number | Arabic, starting at 1 or continuing |

## Validation Checklist

Before delivering any DOCX file, verify:

- [ ] Cover page has no header, footer, or page number.
- [ ] TOC field is present and updated (Update Entire Table).
- [ ] TOC page numbers match actual rendered page numbers.
- [ ] All Heading 1–3 styles are correctly mapped to TOC levels 1–3.
- [ ] All numbered lists start at 1 (check every list in the document).
- [ ] Headers appear on body pages, not on cover/TOC.
- [ ] Page numbers are continuous and correctly formatted.
- [ ] Tables have proper borders, header row styling, and captions.
- [ ] No placeholder text ("TBD", "Pending") remains in the document.
