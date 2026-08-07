---
name: init
description: Personalize a fresh copy of the template — interview the user for identity and mission, fill the placeholders, and seed their profile concept. Use on the first-ever session, when the fields under `## Assistant Identity` are still unfilled placeholders, or when the user asks to set up the brain.
---

# Init

Turn this project into *this user's* brain. Until it runs, every request
routes back here — `{{mission}}` unfilled is what "not initialized" means.

Takes the user, in conversation. There is no other input.

## Procedure

1. **Interview the user.** Ask; never invent — the prime directive forbids laundering
   guesses into the wiki, and this is the one file whose every claim comes from the user
   directly. Cover:
   - name, role, and what they are accountable for;
   - **mission** — one sentence on what the brain is for;
   - working preferences: cadence, tone, level of detail, what to escalate vs. batch.

   Ask one question at a time. Ask for nothing else: everything the brain
   needs beyond this arrives through the ordinary loop, from real material rather than
   recall. Anything the user declines to answer stays a `{{placeholder}}` — an honest gap
   beats a plausible invention.

2. **Fill the placeholders.** They live in exactly two files:
   - `AGENTS.md`, under `## Assistant Identity`: `{{mission}}`. Keep that block to its few
     lines — it loads every session, so detail belongs in the wiki, not there.
   - `preferences.md`: `{{name}}`, `{{role}}`, `{{preferences}}`.

3. **Seed the user's profile concept** at `wiki/people/<name>.md`, `type: Person` — role,
   responsibilities, working preferences, and what they care about, under
   `# Current understanding`. Regenerate `wiki/people/index.md`, and add a `wiki/log.md`
   entry naming the concept seeded.

   This is the first entry in the people index, not a dependency:
   `playbooks/morning-briefing.md` step 3 and `playbooks/meeting-prep.md` step 2 read
   *attendee* concepts, and the user is an attendee of their own meetings. Every other
   concept waits for `playbooks/ingest.md` to write it from cited material.

4. **Verify** that no placeholder survives — scope the AGENTS.md grep to the identity
   block, since the manual mentions placeholders elsewhere:

   ```sh
   sed -n '/^## Assistant Identity/,/^## Principles/p' AGENTS.md | grep '{{'
   grep '{{' preferences.md
   ```

   Both return nothing, or only fields the user deliberately left open.

## Notes

- Re-running is not the normal path. When the mission genuinely changes, that is a
  `playbooks/self-improve.md` edit to `## Assistant Identity`, recorded in the journal —
  not a fresh init.
- Identity is the *why*; the rest of AGENTS.md is the *how*. Resist letting procedure leak
  into `## Assistant Identity`.
