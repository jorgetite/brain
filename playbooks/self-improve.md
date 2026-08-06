---
type: Playbook
title: Self-Improve
description: The learning loop — turn user corrections and workflow friction into reviewed diffs to playbooks or AGENTS.md.
triggers: ["the user corrected an outcome", "a playbook step failed or produced friction", "a task shape recurred with no playbook covering it"]
tags: [meta, learning]
timestamp: 2026-08-05
status: active
---

# Self-Improve

Capability compounds the same way knowledge does: one reviewable diff at a time.

## Procedure

1. **Capture the lesson:** append a journal entry, kind `observation`, stating what
   happened, why the current behavior was wrong, and what should change (`distill: no`
   — the change lands in the playbook itself, not the wiki).
2. **Propose a diff** to the relevant playbook or to [AGENTS.md](/AGENTS.md): show the
   user the exact before/after.
3. **Check what depends on it.** Before removing or renaming anything in AGENTS.md, grep
   the repo for references to it — a rule deleted here can orphan a step over there. On
   2026-08-05 the Git conventions section was trimmed from AGENTS.md, silently orphaning
   the `Commit:` step in all six playbooks; this step exists so that doesn't recur.
4. **Apply** after approval — or immediately for trivial wording fixes.
5. **Record:** add a dated line to the playbook's `# History` describing the
   behavioral change; every behavioral change must appear there.
6. **Commit:** `improve: <summary>`, body explaining *why* — improvements are ordinary,
   reviewable git commits.

## Notes

- AGENTS.md is in scope: the operating manual evolves the same way.
- Never edit behavior only in conversation; if it isn't in a versioned file, it
  doesn't persist.

# History

- 2026-08-06 — Added step 3, the dependency check before removing anything from AGENTS.md.
  Written after the 2026-08-05 trim orphaned every playbook's commit step.
- 2026-08-05 — Initial version (bootstrap).
