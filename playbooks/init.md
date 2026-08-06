---
name: init
description: Personalize a fresh copy of the template — interview the user for identity, domain, and mission, fill the placeholders, and seed their profile concept. Use on the first-ever session, when the fields under `## Assistant Identity` are still unfilled placeholders, or when the user asks to set up the brain.
---

# Init

Turn a fresh copy of the template into *this user's* brain. Run once, as the first
operation after copying the tree and wiring up the harness. Every other playbook depends on
the context this one establishes — a briefing with nothing to enrich from is just a
calendar dump.

Takes the user, in conversation. There is no other input.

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

2. **Fill the placeholders.** They live in exactly two files:
   - `AGENTS.md`, under `## Assistant Identity`: `{{mission}}`. Keep that block to its few
     lines — it loads every session, so detail belongs in the wiki, not there.
   - `preferences.md`: `{{name}}`, `{{role}}`, `{{priorities}}`, `{{preferences}}`.

   The domain from the interview has no placeholder of its own — it belongs in the profile
   concept (step 3), not in the manual.

3. **Seed the user's profile concept** at `wiki/people/<name>.md`, `type: Person` — role,
   responsibilities, working preferences, and what they care about, under
   `# Current understanding`. This is the concept `playbooks/morning-briefing.md` step 3
   and `playbooks/meeting-prep.md` step 2 read for context. Regenerate
   `wiki/people/index.md`.

4. **Seed what the interview named.** For each significant project, client, or colleague:
   a concept with frontmatter, a `# Current understanding` line, and a dated `# History`
   line citing the interview (`per user, <date>`). Stubs are fine — broken links mark
   knowledge not yet written. Regenerate each affected `index.md`.

5. **Verify** that no placeholder survives — scope the AGENTS.md grep to the identity
   block, since the manual mentions placeholders elsewhere:

   ```sh
   sed -n '/^## Assistant Identity/,/^## Principles/p' AGENTS.md | grep '{{'
   grep '{{' preferences.md
   ```

   Both return nothing, or only fields the user deliberately left open.

6. **Record.** Journal entry, kind `action`, `distill: no` (the knowledge already landed in
   the wiki); entry in `wiki/log.md` naming the concepts seeded.

## Notes

- Re-running is not the normal path. When the domain or mission genuinely changes, that is
  a `playbooks/self-improve.md` edit to `## Assistant Identity`, recorded in the
  journal — not a fresh init.
- Identity is the *why*; the rest of AGENTS.md is the *how*. Resist letting procedure leak
  into `## Assistant Identity`.
