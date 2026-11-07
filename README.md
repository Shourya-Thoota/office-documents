# Office Documents

An agent skill for creating, editing, converting, and validating PDF, Word (.docx), and PowerPoint (.pptx) files — with reliable structure, typography, pagination, working TOCs, and slide storytelling. It owns file construction and the quality bar, so the content stays whatever the research or writing skill produced.

**By [Vibhav Thoota](https://github.com/Shourya-Thoota) / [Pansophy LLC](https://github.com/Shourya-Thoota).**

## What it does

- **One requested format, one deliverable.** No unsolicited DOCX companion to a PDF, no PDF of every report. Unspecified document requests stay Markdown.
- **Per-format workflows.** Dedicated workflow, structure, and style contracts for each format: PDF (with export-path guidance), Word, and PowerPoint (structure before outlining, style before designing).
- **One visual profile per file.** Explicit user or brand styling first, a supplied profile second, the format's fallback last — never a mix of competing defaults.
- **Verified output.** Every page or slide is rendered and inspected before delivery: clipping, overflow, blank pages, orphaned headings, table breaks, missing glyphs (including CJK), contrast, TOC/page-number agreement, and working links and bookmarks. Failures are fixed and re-rendered, and unavailable renderers are reported rather than papered over.

## When to use it

Use when the user requests or attaches PDF, DOCX, or PPTX. Not for choosing a file format the user didn't ask for, and not for the research or prose content itself.

## What's inside

```
SKILL.md                    # Contract and format routing
references/pdf/             # workflow, structure, style, source guide, output guide
references/docx/            # workflow, structure, style, source guide
references/pptx/            # workflow, structure, style
```

## Install

This is an [Agent Skill](https://agentskills.io) (a `SKILL.md` package). Clone it into your agent's skills directory:

```bash
git clone https://github.com/Shourya-Thoota/office-documents ~/.claude/skills/office-documents
```

Works with any agent that supports the Agent Skills format (Claude Code, Perplexity Computer, and others). File construction uses your agent's built-in office tooling where available; this skill sets the conventions and the verification bar.

## License

[MIT](LICENSE) — Copyright (c) 2026 Pansophy LLC.
