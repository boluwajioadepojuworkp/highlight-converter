# Highlight Converter

A utility for converting book and article highlights into structured study notes compatible with knowledge graph systems. Accepts Markdown-formatted highlights exported from KOReader or similar e-reader software and produces formatted Markdown notes with YAML frontmatter, course linking, and timestamp preservation.

## Rationale

Highlighting alone produces an illusion of mastery without contributing to long-term retention. This tool serves as a bridge between the consumption phase (reading) and the production phase (writing notes from memory). Converted highlights should be treated as a review aid, not as final notes — the actual learning occurs during retrieval practice.

## Usage

```bash
# Convert to Org-mode format
./md2org.sh highlights.md

# Convert to Markdown study notes
./tools/highlight-to-note.sh highlights.md "Course Name"
```

## Input Format

Markdown files produced by KOReader's export feature. The converter expects a title line, author line, chapter headings, and timestamped highlights.

## Output

A Markdown file with YAML frontmatter, blockquoted highlights organized by chapter, preserved timestamps, and a reminder to perform retrieval practice on the material.

## Integration

This tool is part of a larger study methodology that combines spaced repetition, retrieval practice, and networked note-taking. See the companion [knowledge graph system](https://github.com/boluwajioadepojuworkp/study-notes) for the complete workflow.

## License

MIT
