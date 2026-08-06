---
type: Playbook
title: Init
description: Personalize a fresh brain — interview the user for identity, domain, and mission, fill the Purpose section, and seed their profile concept.
triggers: ["the AGENTS.md Purpose section is still unfilled placeholders", "first-ever session", "the user asks to set up or personalize the brain"]
inputs: the user, in conversation
tags: [meta, bootstrap]
timestamp: 2026-08-06
status: active
---

# Init

Turn a domain-neutral bundle into *this user's* brain. Run once. Every other playbook
depends on the context this one establishes — a briefing with nothing to enrich from is
just a calendar dump.

## Procedure

1. **Interview the user.** Ask; never invent — the prime directive forbids laundering
   guesses into the wiki, and this is the one file whose every claim comes from the user
   directly. Cover:
   - name and role;
   - **domain** — the one area of responsibility this brain covers;
   - **mission** — one sentence on what the brain is for;
   - current priorities, and what "a good week" looks like;
   - the people, projects, and clients that come up most;
   - working preferences: cadence, tone, level of detail, what to escalate vs. batch.

   Ask in one pass, not one question at a time. Anything the user declines to answer stays
   a `{{placeholder}}` — an honest gap beats a plausible invention.

2. **Fill `## Purpose` in [AGENTS.md](/AGENTS.md).** Replace `{{user}}`, `{{role}}`,
   `{{domain}}`, `{{mission}}`, `{{priorities}}`, `{{preferences}}`. Keep it to the
   section's ~6 lines: it loads every session, so detail belongs in the wiki, not here.

3. **Seed the user's profile concept** at `wiki/people/<name>.md`, `type: Person` — role,
   responsibilities, working preferences, and what they care about, under
   `# Current understanding`. This is the concept
   [morning-briefing](/playbooks/morning-briefing.md) step 3 and
   [meeting-prep](/playbooks/meeting-prep.md) step 2 read for context. Regenerate
   [wiki/people/index.md](/wiki/people/index.md).

4. **Seed what the interview named.** For each significant project, client, or colleague:
   a concept with frontmatter, a `# Current understanding` line, and a dated `# History`
   line citing the interview (`per user, <date>`). Stubs are fine — broken links mark
   knowledge not yet written. Regenerate each affected `index.md`.

5. **Verify** that no placeholder survives in the section — scope the grep to `## Purpose`,
   since the manual mentions placeholders elsewhere:

   ```sh
   sed -n '/^## Purpose/,/^## Bootstrap/p' AGENTS.md | grep '{{'
   ```

   Returns nothing, or only fields the user deliberately left open.

6. **Record.** Journal entry, kind `action`, `distill: no` (the knowledge already landed in
   the wiki); entry in [log.md](/log.md).

7. **Commit:** `init: personalize brain`, body naming the concepts seeded.

## Notes

- Re-running is not the normal path. When the domain or mission genuinely changes, that is
  a [self-improve](/playbooks/self-improve.md) diff to `## Purpose` with a `# History`
  line — not a fresh init.
- Purpose is the *why*; the rest of AGENTS.md is the *how*. Resist letting procedure leak
  into `## Purpose`.

# History

- 2026-08-06 — Initial version. Added to close the gap that no playbook defined the
  brain's purpose or seeded the user's own context.
