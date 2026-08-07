---
name: self-improve
description: Turn user corrections and workflow friction into lasting edits to a playbook or to AGENTS.md. Use when the user corrects an outcome — "too long", "that's not right", "don't do that again" — when a playbook step fails or produces friction, or when a task shape recurs with no playbook covering it.
---

# Self-Improve

Capability compounds the same way knowledge does: one reviewed edit at a time.

## Procedure

1. **Capture the lesson:** append a journal entry, kind `observation`, stating what
   happened, why the current behavior was wrong, and what should change — before changing
   anything. Append what actually changed, and where, to that same entry as you apply it.
   Playbooks carry no changelog of their own, so this entry is the only record that the
   behavior ever differed.

   **If it might have been about this one run, ask.** Phrasing usually settles it — "this
   one ran long" is a one-off, "keep briefings short" is a rule. When it genuinely could be
   either, ask in one sentence ("just this time, or from now on?") before editing. A passing
   remark that permanently rewrites a playbook cannot be undone.
2. **Pick the home.** Scope decides, not subject matter — ask how far the correction reaches:

   | Reaches | Home |
   | --- | --- |
   | Everything you produce — tone, length, formatting, what to escalate | `preferences.md`, under `## Working preferences` |
   | One procedure's output or steps | that playbook |
   | How the assistant operates at all — filing rules, guardrails, routing | `AGENTS.md` |

   Getting this wrong fails quietly in both directions. A global preference buried in one
   playbook won't apply to the others, and the user has to say it again. One playbook's quirk
   written into `preferences.md` is loaded into every session forever to serve a single task.
   When a correction genuinely spans two, take the narrower home and widen later.

   The choice also decides when it bites: `preferences.md` is read at every cold start, so an
   edit there lands next session across everything. A playbook edit lands the next time that
   playbook runs.
3. **When the change is structural, propose it first** — show the user the exact
   before/after text and wait. This is the only review the system has: there is no diff to
   read afterward and no revert if it was wrong. Preference changes skip this; see step 5.
4. **Check what depends on it.** Before removing or renaming anything in AGENTS.md, grep
   the tree for references to it — a rule deleted here can orphan a step over there. This
   step exists because a past trim of AGENTS.md silently orphaned a step in every
   playbook, and nothing caught it until an audit months later. **Adding, removing, or
   renaming a playbook means editing the AGENTS.md routing table in the same edit** — that
   table is the only inventory of playbooks, so a file missing from it is a capability the
   assistant no longer knows it has.
5. **Apply.** Which tier a change belongs to is about its *kind*, not its size or which file
   step 2 chose. Either way, edit the section in place; never rewrite a whole file to change
   part of it.

   - **Apply immediately, then say what changed.** Corrections to how output is shaped —
     length, tone, format, level of detail, what to include or leave out. These are
     preferences: the user already gave you the answer, and asking them to approve it is
     friction, not review. This holds for a `preferences.md` entry too, even though it
     reaches further than a playbook edit — the report is what makes it reviewable.
   - **Apply after approval.** Anything structural — adding or removing a step, changing
     what a playbook does, rewriting an operating rule, anything touching the routing table.
     These are the changes worth a round trip, and step 3 is where they get one.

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
