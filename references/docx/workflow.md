# Word workflow (formerly professional-docx)

1. Confirm DOCX is requested or the input is a Word document. PDF-only work uses `../pdf/workflow.md` without an extra DOCX deliverable.
2. Read `source-guide.md` for native document mechanics and `structure_contract.md` for structure.
3. Pick one profile per the hub; `style_contract.md` is the general fallback. Do not mix table-header colors, palettes, covers, or font defaults.
4. Build native headings, list definitions, tables, section/page breaks, and headers/footers. Restart new ordered lists at 1. Use glyph-complete fonts with CJK fallback where relevant.
5. For long documents insert one `TOC \o "1-3" \h \z \u` field based on heading styles. Refresh its cached result through a capable renderer and enable update on open. No static duplicate entries, fabricated page numbers, or "right-click to update" instructions.
6. Validate each section, then render and inspect the whole file: page numbers, TOC targets, headings, glyphs, table splits, list restarts, covers, and header/footer section linkage. Correct and rerender.

Body numbering may start at 1 or continue front matter; choose one scheme and make the TOC match. If rendering or TOC refresh is unavailable, report it rather than claiming validation passed.

Example: "Make this handoff a Word document" uses the handoff's content and profile with native Word mechanics. "Write a short memo" does not automatically create a DOCX.
