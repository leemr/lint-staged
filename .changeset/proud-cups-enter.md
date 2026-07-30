---
'lint-staged': patch
---

When completing a merge, _lint-staged_ now skips files that are unchanged from the branch being merged.

Technically, files are only included if there are staged changes against both `HEAD` and `MERGE_HEAD`.
