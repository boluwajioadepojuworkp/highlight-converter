# AGENTS.md — Highlight Converter

## Repository Layout
- `md2org.sh` — Shell script converting Markdown highlights to Org-mode format.
- `highlight-to-note.sh` — Shell script converting highlights to Markdown study notes with YAML frontmatter.
- `example.md` — Sample input file demonstrating expected format.
- `example.org` — Sample output file showing Org-mode result.

## Building and Testing
```bash
# Test Org-mode conversion
./md2org.sh example.md
diff example.org <expected_output>  # Verify output matches

# Test Markdown note conversion
./highlight-to-note.sh example.md "Test Course"
# Verify output has YAML frontmatter, blockquoted highlights, course link
```

## General Guidance
- Input format: Markdown files with title line, author line, chapter headings (`##`), timestamped highlights (`### Page X @ Date`), and plain highlight text.
- Output: Either Org-mode (`.org`) or Markdown (`.md`) with preserved timestamps.
- This tool bridges reading and note-taking. Converted highlights are a review aid, not final notes. Retrieval practice must follow.
- Part of the COME STUDIARE study toolkit. Generated notes feed into the Quartz knowledge graph.

## Commit Messages
- Follow the [Chris Beams](http://chris.beams.io/posts/git-commit-style/) style.
- Every commit should answer: what changed and why.

## Review Checklist
- Script runs without errors on provided example.
- Output has correct frontmatter format.
- Timestamps are preserved in output.
- Course linking syntax is valid for the target knowledge graph system.
