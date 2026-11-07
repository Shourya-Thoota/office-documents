# Output Format Guide

## PDF Output

PDF is the output when expressly requested or when editing a PDF input. Unspecified-format research and document tasks remain Markdown; do not load this export workflow merely because the content could become a PDF.

### When to Choose PDF

- Final distribution to readers who will not edit
- Print-ready documents
- Preserving exact visual layout across devices
- Documents with complex formatting, charts, or precise typography
- Archival or compliance documents

### PDF Production Checklist

- [ ] Fonts embedded (verify in PDF properties)
- [ ] Bookmarks generated from heading hierarchy
- [ ] Tagged for accessibility (screen reader support)
- [ ] Links are clickable and point to correct targets
- [ ] Page numbers match Table of Contents
- [ ] Images compressed appropriately (quality vs. file size)
- [ ] Metadata set: Title, Author, Subject, Keywords
- [ ] No visible rendering artifacts or font substitution issues

### PDF Metadata

Set document properties:
- **Title**: Document title
- **Author**: Author or organization name
- **Subject**: Brief description
- **Keywords**: Relevant search terms
- **Creator**: Tool or workflow used

## DOCX Output

DOCX is supported as an editable intermediate format.

### When to Choose DOCX

- User needs to edit or modify content after generation
- Collaborative review with track changes
- Document will undergo multiple revision cycles
- Content will be repurposed into other formats later

### DOCX Production Checklist

- [ ] Paragraph styles used consistently (not direct formatting)
- [ ] Heading styles map to correct outline levels
- [ ] Table of Contents auto-updates from styles
- [ ] Header/footer linked to correct sections
- [ ] Page breaks use section breaks where formatting changes
- [ ] Tables use table styles with consistent formatting
- [ ] Images are anchored inline or with clear positioning
- [ ] No compatibility mode warnings when opened in modern Word

### DOCX Style Mapping

| PDF Style | DOCX Style | Notes |
|-----------|------------|-------|
| H1 | Title | Document title only |
| H2 | Heading 1 | Major sections |
| H3 | Heading 2 | Subsections |
| H4 | Heading 3 | Sub-subsections |
| Body | Normal | Base body text |
| Caption | Caption | Figure/table captions |
| Footnote | Footnote Text | Small bottom text |
| Header | Header | Top of page |
| Footer | Footer | Bottom of page |

## PPTX Output

PPTX is supported when document content must be presented as slides.

### When to Choose PPTX

- Content will be presented in a meeting or conference
- Visual storytelling with minimal text per slide
- Speaker notes needed
- Charts and diagrams need animation or progressive reveal

### PPTX Production Checklist

- [ ] Title slide contains document title, author, date
- [ ] Section dividers separate major topics
- [ ] Body slides follow 6x6 rule (≤6 bullets, ≤6 words each)
- [ ] Charts are large enough to be readable from a distance
- [ ] Consistent master slide layout across all slides
- [ ] Speaker notes contain talking points and details
- [ ] Footer shows slide number and document title
- [ ] Color contrast sufficient for projection (darker backgrounds often work better)

### Slide Structure Mapping

| Document Section | Slide Equivalent |
|-----------------|------------------|
| Cover page | Title slide |
| Table of Contents | Agenda / overview slide |
| Executive Summary | Summary slide (3–4 key points) |
| H2 sections | Section divider slides |
| H3 subsections | Content slides |
| Tables | Simplified table slides or chart slides |
| Figures | Full-slide image/chart slides |
| Conclusions | Takeaway / call-to-action slide |
| Appendices | Backup / reference slides |

## Format Conversion Notes

### DOCX → PDF

- Use print-to-PDF or export function
- Verify page breaks and image positions after conversion
- Check that embedded fonts carry through
- TOC hyperlinks should remain active

### DOCX → PPTX

- Not a direct conversion; requires content restructuring
- Extract key points from paragraphs into bullet slides
- Convert detailed tables into simplified visuals
- Move supporting details to speaker notes

### PDF → Other Formats

- PDF to DOCX: Use conversion tools; expect to reformat tables and fix paragraph flow
- PDF to PPTX: Extract images and text; rebuild as presentation
- Prefer working from source (DOCX) when edits are needed
