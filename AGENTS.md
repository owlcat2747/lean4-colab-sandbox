# Repository conventions

## File formatting and line endings

- Follow the root .gitattributes and .editorconfig files.
- Use LF line endings for text files unless an explicit
  file-specific rule requires otherwise.
- Do not perform repository-wide line-ending conversions.
- Do not rewrite entire files merely to change line endings.
- Preserve existing file encodings and formatting.
- Avoid unrelated formatting changes in functional commits.
- Before committing, inspect unexpectedly large diffs.
- When a diff looks suspicious, use:
  git diff --ignore-cr-at-eol
  to investigate possible line-ending differences.
