---
'lint-staged': minor
---

_Lint-staged_ now accepts a `--show-titles` command-line flag. It labels each glob group with the `title` of its JavaScript function task, so that the output reads as task names instead of glob patterns. The pattern is still shown after the title, because a group that matched no files needs to show what it looked for. Use `--show-titles=only` to replace the pattern by the title instead. Without the flag the output is unchanged.
