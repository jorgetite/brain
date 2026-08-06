---
type: Playbook
title: Self-Improve
description: The learning loop — turn user corrections and workflow friction into reviewed edits to playbooks or AGENTS.md.
triggers: ["the user corrected an outcome", "a playbook step failed or produced friction", "a task shape recurred with no playbook covering it"]
tags: [meta, learning]
timestamp: 2026-08-05
status: active
---

# Self-Improve

Capability compounds the same way knowledge does: one reviewed edit at a time.

## Procedure

1. **Capture the lesson:** append a journal entry, kind `observation`, stating what
   happened, why the current behavior was wrong, and what should change (`distill: no`
   — the change lands in the playbook itself, not the wiki).
2. **Propose the change** to the relevant playbook or to [AGENTS.md](/AGENTS.md): show the
   user the exact before/after text. Proposing before applying is the only review this
   system has — there is no diff to read afterward and no revert if it was wrong.
3. **Check what depends on it.** Before removing or renaming anything in AGENTS.md, grep
   the tree for references to it — a rule deleted here can orphan a step over there. This
   step exists because a past trim of AGENTS.md silently orphaned a step in every
   playbook, and nothing caught it until an audit months later.
4. **Apply** after approval — or immediately for trivial wording fixes. Edit the section
   in place; never rewrite a whole file to change part of it.
5. **Record:** add a dated line to the edited file's `# History` describing the behavioral
   change and why. Every behavioral change must appear there — that line is the only
   record that the behavior ever differed.

## Notes

- AGENTS.md is in scope: the operating manual evolves the same way.
- Never edit behavior only in conversation; if it isn't in a file, it doesn't persist.
- Superseding an old rule: strike it in the same edit that adds the new one, and say so in
  `# History`. Two contradictory rules left standing is worse than either alone.

# History

- 2026-08-06 — Dropped the commit step and the "versioned file" framing: the assistant does
  not use version control, so `# History` lines and [log.md](/wiki/log.md) are the whole record.
  Strengthened step 2 (propose before applying) and step 4 (edit in place) accordingly.
- 2026-08-06 — Added step 3, the dependency check before removing anything from AGENTS.md,
  after a trim orphaned a step in every playbook.
- 2026-08-05 — Initial version (bootstrap).
