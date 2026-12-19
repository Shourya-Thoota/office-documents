# Style Contract — Professional DOCX Documents

## Overview

This contract defines the visual design system for professional Word documents. It is derived from evaluated output screenshots showing a clean, modern, minimalist aesthetic with strong typographic hierarchy.

## Color Palette

| Role | Color | Hex | Usage |
|---|---|---|---|
| Heading Text | Dark Charcoal | `#2D3748` | All headings (H1, H2, H3) |
| Body Text | Medium Gray | `#4A5568` | Paragraphs, list items, captions |
| Table Header BG | Light Gray | `#E2E8F0` | Header row background |
| Table Border | Medium Gray | `#A0AEC0` | Top and bottom table borders |
| Accent/Link | Slate Blue | `#3182CE` | Hyperlinks, optional accents |
| Cover Subtitle | Cool Gray | `#718096` | Subtitle, author, date on cover |

## Typography

### Font Families

- **Headings**: Sans-serif, bold. CJK-capable preferred (e.g., Calibri, Microsoft YaHei, PingFang SC, Noto Sans CJK SC).
- **Body**: Sans-serif or serif, regular. CJK-capable preferred (e.g., Calibri, SimSun, Noto Serif CJK SC).
- **Monospace**: Consolas or similar for code/captions.

### Type Scale

| Element | Size | Weight | Color | Spacing |
|---|---|---|---|---|
| Cover Title | 28–32 pt | Bold | `#2D3748` | Centered, large margin above |
| Cover Subtitle | 14–16 pt | Regular | `#718096` | Centered, below title |
| Cover Meta | 12 pt | Regular | `#718096` | Centered, below subtitle |
| Heading 1 | 20–24 pt | Bold | `#2D3748` | 24 pt before, 12 pt after |
| Heading 2 | 16–18 pt | Bold | `#2D3748` | 18 pt before, 10 pt after |
| Heading 3 | 14 pt | Bold | `#2D3748` | 12 pt before, 8 pt after |
| Body Text | 11–12 pt | Regular | `#4A5568` | 6 pt after paragraph |
| List Item | 11–12 pt | Regular | `#4A5568` | 3 pt after item |
| Table Text | 10–11 pt | Regular | `#4A5568` | Cell padding 4–6 pt |
| Caption | 10 pt | Regular | `#718096` | Centered, 6 pt above table |
| Header | 9–10 pt | Regular | `#718096` | Right-aligned |
| Footer/Page # | 9–10 pt | Regular | `#718096` | Centered or right-aligned |
| TOC Entry L1 | 12 pt | Bold | `#2D3748` | 6 pt before |
| TOC Entry L2 | 11 pt | Regular | `#4A5568` | 3 pt before, indented |
| TOC Entry L3 | 11 pt | Regular | `#4A5568` | 3 pt before, further indented |

## Page Layout

- **Paper**: A4 (210 × 297 mm) or US Letter (8.5 × 11 in).
- **Margins**: 2.5 cm (1 inch) on all sides.
- **Orientation**: Portrait.
- **Line spacing**: 1.15–1.5 for body text; single for tables and captions.

## Cover Page

- Vertically centered content.
- Title: largest type, bold, dark charcoal.
- Subtitle: smaller, cool gray, regular weight.
- Author and date: smallest, cool gray, regular weight.
- No header or footer on the cover page.
- No page number.

## Table of Contents Page

- Heading: "Table of Contents" in Heading 1 style.
- Entries: Native TOC field, dotted leaders to page numbers.
- Level 1 entries: bold.
- Level 2+ entries: regular, indented.
- No header on this page (optional) or a minimal header.

## Headers and Footers

- **Cover**: None.
- **TOC**: None or minimal.
- **Body**: Running header (document title) right-aligned; page number centered or right-aligned in footer.
- Use section breaks to achieve different header/footer behavior across document parts.

## Tables

- Top border: 2 pt, medium gray.
- Bottom border: 2 pt, medium gray.
- Header row: light gray background (`#E2E8F0`), bold text.
- Data rows: no background, bottom border 0.5 pt light gray.
- Cell padding: 6 pt top/bottom, 8 pt left/right.
- Caption below table: centered, "Table N: Description" format.

## Lists

- **Bullet lists**: Solid round bullet (●), indented 0.75 cm.
- **Numbered lists**: Arabic numerals (1., 2., 3.), indented 0.75 cm.
- **Critical**: Numbered lists must always start at 1. Set the list level starting number explicitly to 1 in the multilevel list definition.
- Spacing: 3 pt after each item, 6 pt before first item.

## Special Elements

- **Page breaks**: Insert before each new main section (Heading 1) if it improves readability.
- **Section breaks (Next Page)**: Required between Cover → TOC and TOC → Body to allow independent page numbering and header/footer settings.
