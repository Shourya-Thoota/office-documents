# Structure Contract for PDF Documents

## Reference Source

- **Type**: Instruction-only (derived from formal report and business document conventions)
- **Applies to**: Reports, proposals, whitepapers, manuals, briefs, and formal documents

## Document Section Hierarchy

### Standard Section Order

```
Front Matter
├── Cover Page
├── Title Page (if separate from cover)
├── Document Control / Version History (optional)
├── Table of Contents
├── List of Figures (if ≥3 figures)
├── List of Tables (if ≥3 tables)
├── Executive Summary (optional for short docs; required for >10 pages)
└── Introduction / Purpose

Body Matter
├── Main Sections (H2 level)
│   ├── Subsections (H3 level)
│   │   └── Sub-subsections (H4 level)
│   └── [Tables, Figures, Callouts]
└── Cross-references between sections

Back Matter
├── Conclusions / Recommendations
├── Appendices (A, B, C...)
├── Glossary (optional)
├── References / Bibliography
└── Index (optional, for long documents)
```

### Section Break Rules

- **Cover page**: No page number
- **Front matter**: Roman numerals (i, ii, iii...)
- **Body**: Arabic numerals (1, 2, 3...), starting at 1
- **Appendices**: Letter suffix (A-1, A-2, B-1...) or continue Arabic numerals
- **New sections**: Start on a new page when they represent major topic shifts
- **Landscape pages**: Use section breaks for wide tables/charts; return to portrait after

## Heading Levels and Semantics

| Level | Semantic Role | Example |
|-------|--------------|---------|
| H1 | Document title (once, on cover) | "Annual Market Analysis 2024" |
| H2 | Major sections / chapters | "1. Market Overview", "2. Competitive Landscape" |
| H3 | Subsections within chapters | "2.1 Key Competitors", "2.2 Market Share" |
| H4 | Detailed subsections | "2.1.1 Regional Breakdown" |
| H5+ | Avoid if possible; restructure content instead | — |

### Heading Numbering

- Use unnumbered headings by default. Apply decimal numbering only when the user or a required document convention requests it.
- Appendices: A, A.1, A.1.1 or Appendix A, Appendix B
- Do not skip levels (no H2 directly to H4)
- All H2s appear in Table of Contents; H3s optional for short documents

## Table Structure

### Standard Table Fields

| Element | Required | Description |
|---------|----------|-------------|
| Table number | Yes | "Table N" (sequential) |
| Caption | Yes | Brief description above or below table |
| Header row | Yes | Column labels, bold, background tint |
| Data rows | Yes | Content, alternating row colors optional |
| Footer/notes | Optional | Footnotes, source citations |
| Units | Yes | In column headers or noted in caption |

### Table Numbering and Captions

- Number sequentially: Table 1, Table 2, Table 3...
- Caption placement: Above table (business/academic) or below (journal style); be consistent
- Format: "Table N. Caption text." (bold number, regular caption)
- Source note: Below table, italic, 8 pt: "Source: ..."

## Figure Structure

### Standard Figure Fields

| Element | Required | Description |
|---------|----------|-------------|
| Figure number | Yes | "Figure N" (sequential) |
| Caption | Yes | Brief description |
| Image/chart | Yes | The visual content |
| Source credit | Optional | Attribution for third-party images |

### Figure Numbering and Captions

- Number sequentially: Figure 1, Figure 2, Figure 3...
- Caption placement: Below figure
- Format: "Figure N. Caption text." (bold number, regular caption)
- Source: Below caption, italic, 8 pt: "Source: ..." or "Data: ..."

## Exhibit Numbering

When both figures and tables are present, use separate numbering streams:
- Figures: Figure 1, Figure 2...
- Tables: Table 1, Table 2...
- Alternatively, unified "Exhibit N" numbering: Exhibit 1 (figure), Exhibit 2 (table)...

Choose one approach and apply consistently throughout the document.

## Cross-Reference Rules

- **Internal references**: "...as shown in Figure 3" or "...see Section 2.1"
- **Page references**: "...detailed in Appendix A (page 45)"
- **Hyperlinks**: In PDF, link cross-references to target locations
- **Consistency**: Every numbered element must be referenced in text before or near its appearance

## Page Break and Flow Rules

- **Keep with next**: Headings must stay with the paragraph that follows them
- **Keep lines together**: Avoid splitting short paragraphs (≤3 lines) across pages
- **Widow/orphan control**: Minimum 2 lines at page top/bottom
- **Table breaks**: Repeat header row on new pages; avoid splitting a table within 2 rows of its start/end
- **Figure placement**: Keep figure with its caption and introductory paragraph; if too large, place on next page

## Header and Footer Content Rules

### Header

- **Odd pages**: Document title (left), section name (right)
- **Even pages**: Section name (left), document title (right)
- **First page of section**: May omit header for clean section start

### Footer

- **Page numbers**: Centered or right-aligned
- **Front matter**: Roman numerals (i, ii, iii...)
- **Body**: Arabic numerals (1, 2, 3...)
- **Total pages**: "Page N of M" optional

## Executive Summary Structure

For documents >10 pages or with decision-maker audience:

- **Length**: 1 page maximum (≈250–400 words)
- **Content**: Purpose, key findings, conclusions, recommendations
- **Style**: Standalone; reader should understand the document without reading further
- **Placement**: After TOC, before Introduction
- **Heading**: "Executive Summary" (H2, unnumbered or numbered as part of front matter)

## Appendix Structure

- **Lettered**: Appendix A, Appendix B, Appendix C...
- **Titled**: "Appendix A: Detailed Methodology"
- **TOC inclusion**: Listed in Table of Contents
- **Pagination**: Continue from body or restart; be consistent
- **Content**: Supporting data, detailed calculations, raw results, glossary, reference materials

## Document Control (Optional)

For versioned or collaborative documents:

| Field | Description |
|-------|-------------|
| Version | e.g., 1.0, 1.1, 2.0 |
| Date | Publication or revision date |
| Author | Primary author or team |
| Reviewer | Approver or reviewer name |
| Status | Draft, Review, Final, Archived |
| Change summary | Brief description of changes in this version |

## Front Matter Page Numbering

| Page | Number | Format |
|------|--------|--------|
| Cover | None | — |
| Title page (if separate) | None | — |
| Document control | i | Roman |
| TOC | ii | Roman |
| List of figures | iii | Roman |
| List of tables | iv | Roman |
| Executive summary | v | Roman |
| Introduction / first body page | 1 | Arabic |

## Content Flow Patterns

### Argumentative / Recommendation Document

1. Executive Summary (recommendation up front)
2. Problem Statement / Context
3. Options Analysis
4. Recommendation
5. Implementation Plan
6. Risks and Mitigations
7. Budget / Resource Requirements
8. Conclusion

### Analytical / Research Report

1. Executive Summary
2. Introduction and Objectives
3. Methodology
4. Findings / Results (with data, tables, figures)
5. Analysis / Discussion
6. Conclusions
7. Recommendations
8. Limitations
9. References
10. Appendices

### Proposal Document

1. Cover Letter / Executive Summary
2. Understanding of Requirements
3. Proposed Solution
4. Approach / Methodology
5. Team / Qualifications
6. Timeline / Milestones
7. Pricing / Budget
8. Terms and Conditions
9. Appendices

## Accessibility Structure

- **Semantic headings**: Use true heading levels, not styled paragraphs
- **Alt text**: All images, charts, and figures
- **Table headers**: Mark header rows for screen readers
- **Reading order**: Logical flow matching visual layout
- **Language tag**: Set document language (en-US, zh-CN, etc.)
- **Bookmarks**: Generate from heading hierarchy for PDF navigation
