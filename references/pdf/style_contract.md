# Style Contract for PDF Documents

## Reference Source

- **Type**: Instruction-only (derived from professional document design best practices)
- **Primary domain**: Business reports, whitepapers, proposals, formal documents
- **Visual character**: Clean, professional, low-saturation, high readability

## Typography System

### Typeface Philosophy

Use a maximum of two font families per document:
- One family for body text and headings (serif for long-form authority, sans-serif for modern business)
- One family for code, data, and monospace needs

### Heading Hierarchy

| Level | Size | Weight | Case | Spacing Before | Spacing After | Color |
|-------|------|--------|------|----------------|---------------|-------|
| H1 (Title) | 24–28 pt | Bold | Title Case | 0 pt | 18 pt | Primary |
| H2 (Section) | 16–18 pt | Bold | Title Case | 18 pt | 12 pt | Primary |
| H3 (Subsection) | 13–14 pt | Bold | Sentence case | 14 pt | 8 pt | Dark |
| H4 (Sub-subsection) | 11–12 pt | SemiBold | Sentence case | 12 pt | 6 pt | Dark |
| Body | 11 pt | Regular | Sentence case | 0 pt | 6 pt | Dark |
| Caption | 9 pt | Regular | Sentence case | 6 pt | 6 pt | Light |
| Footnote | 8 pt | Regular | Sentence case | 0 pt | 3 pt | Light |
| Header/Footer | 8–9 pt | Regular | Title Case | 0 pt | 0 pt | Light |

### Body Text Specifications

- **Font size**: 11 pt (minimum 10 pt for dense reports)
- **Line height**: 1.15–1.5x (1.5x for long-form reading; 1.15x for dense business docs)
- **Paragraph spacing**: 6 pt after (do not use blank lines)
- **Alignment**: Left-aligned (ragged right); avoid full justification unless hyphenation is tuned
- **Measure**: 55–85 characters per line (optimal: ~65)

### Emphasis Rules

- **Strong emphasis**: Bold
- **Terms, titles, foreign words**: Italics
- **Avoid**: Underlines (resemble hyperlinks), ALL CAPS for body text, bold+italic combined

## Color Palette

### Default Professional Palette (Blue-Gray)

| Role | Hex | RGB | Usage |
|------|-----|-----|-------|
| Primary | #1a365d | rgb(26, 54, 93) | H1, H2, cover title, key accents |
| Dark | #2d3748 | rgb(45, 55, 72) | Body text, H3, H4 |
| Light | #718096 | rgb(113, 128, 150) | Captions, footnotes, headers, secondary text |
| Accent | #3182ce | rgb(49, 130, 206) | Links, callout borders, chart primary, highlights |
| Background | #f7fafc | rgb(247, 250, 252) | Callout bg, table alt rows, sidebar bg |
| Border | #e2e8f0 | rgb(226, 232, 240) | Table borders, dividers, callout borders |
| White | #ffffff | rgb(255, 255, 255) | Page background |
| Black | #000000 | rgb(0, 0, 0) | Avoid pure black for body; use Dark instead |

### Alternative Palettes

When a different mood is required, rotate the hue while keeping saturation low:

- **Teal**: Primary #134e4a, Accent #0d9488
- **Slate**: Primary #1e293b, Accent #475569
- **Indigo**: Primary #312e81, Accent #4f46e5
- **Emerald**: Primary #064e3b, Accent #059669

### Accessibility Requirements

- Normal text contrast: minimum 4.5:1 against background
- Large text contrast: minimum 3:1 against background
- Never rely on color alone; pair with labels, patterns, or icons

## Spacing and Layout

### Page Grid

- **Page size**: A4 (210 x 297 mm) default; US Letter (8.5 x 11 in) on request
- **Margins**: 25 mm top, 25 mm bottom, 20 mm left, 20 mm right
- **Gutter**: additional 5 mm for bound documents

### Vertical Rhythm

Maintain consistent spacing using a base unit of 6 pt:
- Paragraph spacing: 6 pt after
- Heading spacing: multiples of 6 pt (12 pt, 18 pt)
- List item spacing: 3 pt after each item
- Table cell padding: 6 pt vertical, 8 pt horizontal

### White Space Principles

- Generous margins create authority and readability
- Separate sections with whitespace, not just lines
- Group related content; separate distinct sections
- Avoid cramming content to save pages

## Visual Elements

### Tables

- **Header row**: Bold text, light background (#f7fafc), bottom border in Primary
- **Body rows**: Alternating white and light background
- **Borders**: Horizontal lines only (no vertical borders for clean style); 0.5 pt, Border color
- **Alignment**: Text left, numbers right, headers centered over numbers
- **Cell padding**: 6 pt vertical, 8 pt horizontal minimum
- **Text wrapping**: Enable; allow cells to grow vertically

### Callout Boxes

- **Background**: #f7fafc (light tint)
- **Left border**: 3 pt solid Accent color
- **Padding**: 12 pt all sides
- **Text**: Body size, Dark color
- **Title (optional)**: Bold, Accent color, above body text
- **Types**:
  - Info: Accent border
  - Warning: #d69e2e (amber) border
  - Success: #38a169 (green) border
  - Danger: #e53e3e (red) border

### Figures and Images

- **Resolution**: 150 DPI minimum (screen), 300 DPI (print)
- **Caption**: Below figure, 9 pt, Light color, "Figure N. Description"
- **Alt text**: Descriptive, conveying insight
- **Placement**: Inline with text reference; avoid floating without anchor

### Charts

- **Style**: Minimal, flat, no 3D
- **Gridlines**: Light gray, minimal
- **Data labels**: On or near data points
- **Legend**: Below or right of chart
- **Colors**: Derived from palette; primary, then secondary, then light variations
- **Chart types**:
  - Trends: line chart
  - Comparisons: bar chart (vertical for few categories, horizontal for many)
  - Composition: stacked bar or pie (only for simple 2–3 part compositions)
  - Correlation: scatter plot

## Cover Page Design

### Layout

- **Background**: Generated gradient, geometric pattern, or solid color block; must contrast with text
- **Title**: Centered or left-aligned, 28–36 pt, Bold, Primary or White (if on dark bg)
- **Subtitle**: Below title, 14–16 pt, Regular, Light or White
- **Author/Organization**: Bottom third, 11 pt, Light or White
- **Date**: Below author, 11 pt, Light or White
- **Version**: Small, bottom-right or bottom-left, 9 pt

### Background Generation

When a cover background is needed, generate original artwork:
- Use SVG or HTML/CSS with geometric shapes, gradients, or abstract patterns
- Colors must derive from the document palette
- Avoid generic stock imagery; prefer abstract, brand-aligned designs
- Ensure text contrast meets WCAG AA (4.5:1 minimum)

## Header and Footer Design

- **Header**: Document title (left-aligned) or section name (right-aligned); 8–9 pt; Light color; thin bottom border optional
- **Footer**: Page number centered or right-aligned; 8–9 pt; Light color
- **First page**: No header/footer (cover page)
- **Section transitions**: May change header text; may restart page numbering

## Section Dividers

For major section breaks (optional):
- Full-width thin line (0.5 pt, Border color) + section number and title
- Or: new page with large section number (48–72 pt, very light gray) as background watermark + section title

## Lists

- **Bulleted**: Solid circle (•) for level 1, dash (–) for level 2, hollow circle (○) for level 3
- **Numbered**: Arabic numerals (1., 2.) for level 1, letters (a., b.) for level 2, Roman numerals (i., ii.) for level 3
- **Spacing**: 3 pt after each item; 6 pt before/after list block
- **Indentation**: Consistent with body text indent rules

## Link Styling

- **Color**: Accent (#3182ce)
- **Underline**: Yes for digital documents; no for print documents (show URL in parentheses instead)
- **Visited**: Same as unvisited (avoid purple in professional docs)

## Print-Specific Considerations

- Ensure all colors convert well to grayscale
- Avoid light gray text below #a0aec0 (becomes unreadable when printed)
- Provide adequate bleed if document requires professional printing
- Test page breaks to avoid awkward splits in tables, figures, and callouts