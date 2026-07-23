# AGENTS.md — Highlight Converter

## Project Overview
Converts book/article highlights from KOReader Markdown export format into structured study notes with YAML frontmatter, course linking, and timestamp preservation.

## Setup Commands
- `./md2org.sh highlights.md` — Convert to Org-mode format
- `./highlight-to-note.sh highlights.md "Course Name"` — Convert to Markdown notes

## Input Format
Markdown files with:
1. Title line (`# Book Title`)
2. Author line
3. Chapter headings (`## Chapter Name`)
4. Timestamped highlights (`### Page X @ Date`)
5. Highlight text (plain lines)

## Output
- Org-mode: `.org` file with `#+title:`, `#+author:`, section structure
- Markdown: `.md` file with YAML frontmatter, blockquoted highlights, course link

## Testing
- Test with `example.md` input file
- Verify output has correct frontmatter
- Check timestamps preserved in output
- Confirm course linking works in generated notes

## Integration
Part of the COME STUDIARE study toolkit. Generated notes feed into the Quartz knowledge graph at `study-notes` repo.
