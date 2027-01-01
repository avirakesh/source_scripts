---
name: markdown-artifact-wrapping
description: Wraps new Markdown artifacts and newly added lines to 100 characters.
---
## Instructions

When creating or editing a Markdown artifact, whether in a file or a response:

1. **Wrap new content** to a maximum of 100 characters per line, preferring
   word boundaries.
2. **Limit changes in existing artifacts** to lines you add or modify. Do not
   rewrap unrelated pre-existing lines.
3. **Preserve Markdown semantics**. Keep code blocks, frontmatter, tables,
   links, URLs, and other syntax intact; leave content unchanged when
   wrapping would alter its meaning or validity.
4. **Review your output** before finishing and wrap any newly created or
   changed prose lines that exceed 100 characters when a safe wrapping
   point exists.

## Optional Pandoc wrapping

If `pandoc` is available as a tool, you can use it to automatically wrap lines
to 100 characters, for example:

```sh
pandoc file.md -t gfm --standalone --wrap=auto --columns=100 -o file.md
```

Include `--standalone` to preserve YAML frontmatter when the document has any.

**Caveat:** Pandoc rewrites and may normalize the entire document, including
unrelated existing content. For existing artifacts, use it only when the
resulting diff contains only the intended changes; otherwise wrap manually.
Review the result before keeping the changes.
