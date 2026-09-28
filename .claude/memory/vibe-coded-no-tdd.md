---
name: vibe-coded-no-tdd
description: dotdevresume is vibe-coded; user reviews the localhost result, not the code. TDD and rubber-duck-only rules from ~/CLAUDE.md are waived here.
metadata:
  type: feedback
---

For this project, skip the TDD requirement and write the implementation directly.

**Why:** User said (2026-09-28) "ignore tdd guidelines. This project is almost ENTIRELY vibe coded. I'm barely looking at the code, only the resulting localhost deployment." There is no test runner in package.json.

**How to apply:** Build features directly, verify with `bunx astro build --outDir <scratchpad>` (keeps `dist/` untouched) and tell the user what to eyeball on localhost. Still ask before any git operation, and still flag public-repo content risks (repo is PUBLIC).
