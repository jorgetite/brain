---
name: self-improve
description: Turn user corrections and workflow friction into reviewed edits to a playbook or to AGENTS.md. Use when the user corrects an outcome, when a playbook step fails or produces friction, or when a task shape recurs with no playbook covering it.
---

# Self-Improve

Capability compounds the same way knowledge does: one reviewed edit at a time.

## Procedure

1. **Capture the lesson:** append a journal entry, kind `observation`, stating what
   happened, why the current behavior was wrong, and what should change (`distill: no`
   — the change lands in the playbook itself, not the wiki).
2. **Propose the change** to the relevant playbook or to `AGENTS.md`: show the
   user the exact before/after text. Proposing before applying is the only review this
   system has — there is no diff to read afterward and no revert if it was wrong.
3. **Check what depends on it.** Before removing or renaming anything in AGENTS.md, grep
   the tree for references to it — a rule deleted here can orphan a step over there. This
   step exists because a past trim of AGENTS.md silently orphaned a step in every
   playbook, and nothing caught it until an audit months later. **Adding, removing, or
   renaming a playbook means editing the AGENTS.md routing table in the same edit** — that
   table is the only inventory of playbooks, so a file missing from it is a capability the
   assistant no longer knows it has.
4. **Apply** after approval — or immediately for trivial wording fixes. Edit the section
   in place; never rewrite a whole file to change part of it.
5. **Record:** append what was actually changed — which file, which section, and why — to
   the step 1 journal entry. Playbooks carry no changelog of their own, so that entry is
   the only record that the behavior ever differed.

## Notes

- AGENTS.md is in scope: the operating manual evolves the same way.
- Never edit behavior only in conversation; if it isn't in a file, it doesn't persist.
- Superseding an old rule: strike it in the same edit that adds the new one, and say so in
  the journal entry. Two contradictory rules left standing is worse than either alone.
- Playbooks are scripts, not knowledge. Their frontmatter is the Skill standard — `name`
  and `description`, nothing else. No `type`, no `tags`, no `timestamp`, no `# History`:
  those are OKF, and OKF stops at `wiki/`.
- A playbook's `description` says what it does *and when to use it*, so it must agree with
  that playbook's row in the AGENTS.md routing table. Changing one means changing both.
