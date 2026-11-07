
# PDF Document Skill

Use these production details only for an explicit PDF task. The current hub governs format routing and visual-profile precedence; do not propagate this reference's PDF-first defaults to unrelated content tasks.

## Reference Source

- **Source type**: Instruction-only (no concrete artifact uploaded)
- **Reference artifact type**: N/A
- **Reference File Type**: PDF
- **Style contract**: Derived from professional document design best practices (see `style_contract.md`)
- **Structure contract**: Derived from formal report and business document conventions (see `structure_contract.md`)

## Supported Outputs

| Format | Support | Notes |
|--------|---------|-------|
| PDF    | Explicit request | Optimized for print and digital distribution |
| DOCX   | Yes     | Editable intermediate; useful when the user needs to modify content later |
| PPTX   | Yes     | For document content that must be presented as slides |

**Output selection**:
1. If the user explicitly requests a format, use that format.
2. For an explicitly requested presentation, use the slide specialist.
3. For explicitly requested Word editing, use the Word specialist.
4. Otherwise retain Markdown when the requested format is unspecified.

## Workflow

### Step 1: Determine Output Format

Apply the default output selection rules above. Confirm with the user if the use case is ambiguous.

### Step 2: Gather Requirements

Collect the following before building:

- **Document type**: report, proposal, whitepaper, memo, brief, manual, etc.
- **Page size**: A4 (default) or US Letter
- **Language/script**: primarily Latin, CJK, or mixed (affects font strategy)
- **Brand requirements**: colors, logo, existing templates
- **Length**: approximate page count or word count
- **Sections**: required sections (cover, TOC, executive summary, appendices, etc.)
- **Visual elements**: tables, charts, figures, callout boxes needed
- **Distribution**: print, digital, or both

### Step 3: Apply Style Contract

Read `style_contract.md` and apply the typography system, color palette, spacing rules, and visual treatment appropriate for the document type and audience.

### Step 4: Apply Structure Contract

Read `structure_contract.md` and build the document skeleton with correct section hierarchy, heading levels, page breaks, and navigational aids.

### Step 5: Build Content

- Draft content section by section, maintaining consistent tone and terminology
- Insert tables, figures, and charts with captions
- Apply callout boxes for key takeaways, warnings, or highlights
- Ensure all cross-references and numbered elements (figures, tables, sections) are consistent

### Step 6: Add Front Matter and Back Matter

- **Cover page**: title, subtitle, author/organization, date, document version
- **Table of Contents**: auto-generated from heading hierarchy
- **List of Figures / List of Tables**: if the document contains more than 3 figures or tables
- **Headers and footers**: document title, section name, page numbers
- **Back matter**: references, appendices, glossary if needed

### Step 7: Quality Check

Verify before delivery:

1. No placeholder text remains (`[Title]`, `TODO`, `Insert here`, etc.)
2. All pages have consistent margins and alignment
3. Page numbers are continuous and correctly formatted
4. Table of contents matches actual section headings and page numbers
5. All figures and tables are numbered sequentially and have captions
6. Color contrast meets accessibility standards (WCAG AA minimum)
7. Font embedding is confirmed for non-standard typefaces
8. For CJK content: all characters render correctly, no tofu or fallback gaps
9. Cover page text contrasts visibly with its background
10. No widows/orphans at page breaks (single lines isolated)

## Font Strategy

### CJK-Compatible Typography

Assume mixed English and CJK content unless the task explicitly guarantees Latin-only output.

- **Primary CJK font**: Noto Sans CJK SC (or equivalent: Source Han Sans, PingFang SC, Microsoft YaHei)
- **Primary Latin font**: Inter, Helvetica Neue, or Arial (clean sans-serif for body)
- **Heading font**: Same family as body, heavier weight (Bold/SemiBold)
- **Monospace**: Noto Sans Mono or Consolas (for code, data tables)

### Latin-Only Typography

When CJK support is explicitly not needed:

- **Body**: Georgia, Merriweather, or Cambria (serif, 11–12 pt) for long-form reading; Inter or Helvetica (sans-serif, 11 pt) for business documents
- **Headings**: Same family as body, Bold weight, sized hierarchically
- **Emphasis**: Bold for strong emphasis, italics for terms and titles; avoid underlines

### Font Rules

- Use at most two font families per document: one for body/headings, one for code/monospace
- Maintain consistent font assignment across all elements: body, headings, tables, captions, headers, footers, cover text, chart labels
- Embed all non-system fonts in the final PDF to prevent substitution

## Color Palette

### Default Professional Palette

Use a low-saturation, single-hue palette unless brand colors are provided:

| Role | Hex | Usage |
|------|-----|-------|
| Primary | #1a365d | Headings, key accents, cover title |
| Dark | #2d3748 | Body text, table text |
| Light | #718096 | Captions, footnotes, secondary text |
| Accent | #3182ce | Links, callout borders, chart primary color |
| Background | #f7fafc | Callout backgrounds, table alternating rows |
| Border | #e2e8f0 | Table borders, dividers, callout borders |

### Accessibility

- Minimum contrast ratio: 4.5:1 for normal text, 3:1 for large text (WCAG AA)
- Never rely on color alone to convey meaning; add labels, icons, or patterns

## Cover Page Design

The cover page must feel like a distinct visual space, not just a larger first paragraph:

- Use a generated or designed background (gradient, geometric pattern, or solid block)
- Title: largest type on the page, bold, primary color
- Subtitle: smaller, lighter weight, dark color
- Author/organization and date: small, light color, bottom-aligned
- Generous whitespace; content centered or left-aligned with strong margin

## Header / Footer Rules

- **Header**: document title (left) or section name (right); small size (8–9 pt), light color
- **Footer**: page number centered or right-aligned; small size (8–9 pt)
- **First page**: typically no header/footer (cover page)
- **Section breaks**: restart page numbering for front matter (Roman numerals) and body (Arabic numerals)

## Cross-References and Numbering

- Sections: auto-numbered (1, 1.1, 1.1.1)
- Figures: "Figure N. Caption text" (sequential across document)
- Tables: "Table N. Caption text" (sequential across document)
- Equations: "(N)" if present
- All numbered elements must be referenced in text before they appear

## Asset Guidelines

### Images and Figures

- Resolution: minimum 150 DPI for screen, 300 DPI for print
- Format: PNG for diagrams/illustrations, JPEG for photographs
- Captions: placed below figures, 9 pt, light color
- Alt text: descriptive, conveying the insight not just the appearance

### Tables

- Header row: bold, light background (#f7fafc)
- Body rows: alternating white/light background for readability
- Borders: thin horizontal lines only (no vertical borders for clean style)
- Alignment: text left-aligned, numbers right-aligned, headers centered
- Cell padding: adequate for readability; do not clip text
- Repeat header row on new pages for long tables

### Charts

- Use clean, minimal chart design (no 3D effects, minimal gridlines)
- Color series derived from the document palette
- Data labels directly on or near data points when feasible
- Chart title and caption below the chart

## Page Layout Defaults

| Parameter | Default |
|-----------|---------|
| Page size | A4 (210 x 297 mm) |
| Orientation | Portrait |
| Margins | 25 mm top/bottom, 20 mm left/right |
| Body font size | 11 pt |
| Line spacing | 1.15–1.5x |
| Paragraph spacing | 6 pt after |

For wide tables or landscape charts: insert section break, switch to landscape, return to portrait afterward.

## Multi-Format Consistency

When producing PDF, DOCX, or PPTX from the same source:

- Preserve identical section hierarchy and heading levels across formats
- Maintain the same exhibit numbering (figures, tables) across formats
- Keep color palette and font family consistent
- Adapt layouts to format strengths: PDF for print fidelity, DOCX for editability, PPTX for presentation flow

## Output-Specific Notes

### PDF Output

- Embed all fonts
- Generate bookmarks from heading hierarchy
- Tag PDF for accessibility (screen reader support)
- Compress images without visible quality loss
- Verify links are live if the PDF contains hyperlinks

### DOCX Output

- Use paragraph styles, not direct formatting
- Enable automatic Table of Contents updates
- Use style-defined spacing, not blank lines
- Set up headers/footers via section breaks

### PPTX Output

- One section = one slide group (not necessarily 1:1 with document sections)
- Title slide = cover page content
- Body slides: heading + bullet points or heading + visual
- Keep text minimal per slide; move details to speaker notes or appendix

## CJK-Specific Guidance

- Use a CJK-capable font consistently across all document elements
- Set document language to `zh-CN`, `zh-TW`, `ja-JP`, or `ko-KR` as appropriate
- Allow increased line height (1.6–1.8x) for CJK readability
- Ensure proper character spacing; avoid overly tight tracking
- Test rendering of CJK punctuation (full-width commas, periods, brackets)

## Error Handling

- If font embedding fails: substitute with a system CJK font and note in delivery
- If images fail to load: use placeholder text with description, do not leave empty frames
- If page breaks cause isolated headings: apply "keep with next" or adjust spacing
- If TOC page numbers drift: update fields before final export
