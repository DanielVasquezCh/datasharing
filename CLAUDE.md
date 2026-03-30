# CLAUDE.md — AI Assistant Guide for `datasharing`

## Repository Overview

This is a **documentation-only repository** containing a single guide: `README.md`. The guide is titled *"How to share data with a statistician"* and was created by [Jeff Leek](http://biostat.jhsph.edu/~jleek/) of the Leek Group at Johns Hopkins.

**There is no source code, build system, test suite, or package configuration.** The entire project is a single Markdown file.

---

## Repository Structure

```
datasharing/
├── README.md      # The entire guide (190 lines of Markdown)
└── CLAUDE.md      # This file
```

---

## Purpose & Content

The guide teaches non-statisticians how to prepare and share data effectively. It defines a four-part data package:

1. **Raw data** — unmodified, in its original form
2. **Tidy data set** — restructured following Hadley Wickham's tidy data principles
3. **Code book** — variable descriptions, units, and study design notes
4. **Instruction list/script** — reproducible steps from raw → tidy data

Key content areas in `README.md`:
- What constitutes "raw" data and why it matters
- Tidy data principles (one variable per column, one observation per row, one table per variable type, linking columns across tables)
- Code book format and variable coding conventions (continuous, ordinal, categorical, missing, censored)
- Why reproducibility matters and how to document data processing steps
- What collaborators should expect from analysts in return

---

## Development Workflow

### Branching
- **`master`** — the primary/stable branch
- Feature/fix branches are created per contribution and merged via pull request

### Making Changes
This repository uses a simple PR-based contribution workflow:
1. Fork or branch from `master`
2. Edit `README.md` directly
3. Open a pull request with a clear description of the change

### No Build Step
There is no compilation, linting, formatting check, or test suite. Changes are purely textual edits to Markdown.

---

## Conventions

### Markdown Style
- Top-level heading uses `===` underline style (not `#`)
- Section headings use `===` underline for H2, `###` for H3
- Numbered lists use `1.` for all items (Markdown auto-increments)
- Bullet lists use `*`
- Inline code uses backtick fencing: `` `variableName` ``
- External links use inline syntax: `[text](url)`

### Content Conventions
- Write for a **non-statistician audience** — avoid jargon without explanation
- Use concrete examples (the genomics/RNA-seq example is the established reference case)
- Encode all guidance as actionable steps, not abstract principles
- Missing values should always be `NA` — document this consistently
- Categorical and ordinal variables must be stored as text, never as numeric codes
- Every piece of information about observations must be stored as text (not cell formatting, color, etc.)

### Tone
- Practical, direct, and collegial
- Avoid academic hedging — state recommendations clearly
- Short paragraphs; use numbered or bulleted lists for sequential or enumerable items

---

## Contributor Attribution

When adding meaningful content (not just typo fixes), add yourself to the **Contributors** section at the bottom of `README.md`:

```markdown
* [Your Name](url) - Brief description of contribution.
```

---

## What AI Assistants Should and Should Not Do

### Do
- Fix typos, grammatical errors, and broken links
- Clarify ambiguous wording while preserving the original meaning and tone
- Update links that have gone stale (with verified replacements)
- Add new examples that are consistent with the existing genomics/RNA-seq style

### Do Not
- Add new top-level sections without strong justification — the guide is intentionally concise
- Change terminology (e.g., "tidy data", "code book", "instruction list") — these are established terms in the field
- Add code examples or programming content unless they are brief illustrative pseudocode
- Convert the guide into a technical reference — it is a practical communication guide
- Introduce formatting that diverges from the existing Markdown style (e.g., switching from `*` bullets to `-`)

---

## Key External References

- [Tidy Data paper (Hadley Wickham)](http://vita.had.co.nz/papers/tidy-data.pdf) — foundational reference for the tidy data section
- [Tidy Data video](http://vimeo.com/33727555) — companion video
- [Leek Group](http://biostat.jhsph.edu/~jleek/) — originating research group
