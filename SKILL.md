---
name: office-documents
description: "Create, edit, convert, and validate PDF, Word (DOCX), and PowerPoint (PPTX) files with reliable structure, typography, pagination, TOCs, and slide storytelling. Use when the user requests or attaches one of these formats; not for choosing a file format the user didn't ask for or for research content itself."
metadata:
  version: "1.0.0"
---

# Office documents

One skill for PDF, Word, and PowerPoint production. Former pdf-document, professional-docx, and pptx-creator guidance is built in; do not load or reinstall them.

## Contract

Produce the format the user requested or attached. Unspecified document requests stay Markdown. One requested format means one deliverable: no unsolicited DOCX companion to a PDF, no PDF of every report.

Own file construction, not content. Research synthesis stays with deep-research-report; UI specifications with anti-slop-design's specification mode; prose quality with humanizer. Convert finished content without rewriting verified claims or starting another research loop. Use the built-in office skill's tooling for file construction and rendering where helpful; this skill sets the conventions and quality bar.

Choose one visual profile: explicit user/brand first, then a profile supplied by the content lead, then the format's fallback `style_contract.md`. Never mix blue-gray, research-blue, and Anti-Slop coral defaults. Use unnumbered headings unless the user or a required convention asks for numbering. Keep real citations and URLs in the file.

## Formats

| Format | Read |
|---|---|
| PDF | `references/pdf/workflow.md`, then `references/pdf/output_guide.md` for the export path; `structure_contract.md`, `style_contract.md`, `source-guide.md` in that folder as needed |
| Word | `references/docx/workflow.md`, then `references/docx/source-guide.md` and `structure_contract.md`; `style_contract.md` only as the fallback profile |
| PowerPoint | `references/pptx/workflow.md`; its `structure_contract.md` before outlining and `style_contract.md` before designing |

For a PDF built through Word, follow the Word workflow for the intermediate; the intermediate is not an extra deliverable. A slide summary of a report is PowerPoint work only when requested.

## Verification

Render and inspect every page or slide before delivery: clipping, overflow, blank pages, orphaned headings, table breaks, missing glyphs (including CJK), contrast, and legibility. Check that TOC entries and page numbers match the final pagination, links and bookmarks work, and no placeholder text remains. Fix and rerender failures.

If an exporter, renderer, or font is unavailable, report the affected check and offer a supported alternative. Never relabel a file as another format or claim validation, accessibility, or TOC refresh that did not run.
