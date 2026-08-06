---
type: Playbook
title: Self-Improve
description: The learning loop — turn user corrections and workflow friction into reviewed diffs to playbooks or AGENTS.md.
tags: [meta, learning]
timestamp: 2026-08-05
status: active
---

# Self-Improve

Trigger: the user corrected an outcome, or a playbook step failed or produced friction.

## Procedure

1. **Capture the lesson:** append a journal entry, kind `observation`, stating what
   happened, why the current behavior was wrong, and what should change (`distill: no`
   — the change lands in the playbook itself, not the wiki).
2. **Propose a diff** to the relevant playbook or to [AGENTS.md](/AGENTS.md): show the
   user the exact before/after.
3. **Apply** after approval — or immediately for trivial wording fixes.
4. **Record:** add a dated line to the playbook's `# History` describing the
   behavioral change; every behavioral change must appear there.
5. **Commit:** `improve: <summary>`, body explaining *why* — improvements are ordinary,
   reviewable git commits.

## Notes

- AGENTS.md is in scope: the operating manual evolves the same way.
- Never edit behavior only in conversation; if it isn't in a versioned file, it
  doesn't persist.

# History

- 2026-08-05 — Initial version (bootstrap).
