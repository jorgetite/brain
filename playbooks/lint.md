---
name: lint
description: Health check over the wiki bundle — OKF conformance, index reachability, link rot, staleness flags, and snapshot expiry; propose fixes, never auto-delete. Use for a periodic maintenance sweep, or when the user asks whether the brain is healthy.
---

# Lint

Scheduled (or on-demand) health check over the whole bundle.

## Checks

1. **OKF conformance:** every `wiki/` concept has parseable YAML frontmatter with a
   non-empty `type`; `description` present; dates are ISO 8601.
2. **Reachability:** every concept is linked from its directory's `index.md`; every
   index is reachable from the bundle root, `wiki/index.md`.
3. **Link health:** `resource:` and citation URLs resolve (via connector fetch where
   possible). Broken *external* links are reported; broken *internal* links are noted
   as not-yet-written knowledge, not errors.
4. **Staleness:** concepts of type `Project`/`Decision` with `verified` older than
   60 days — or 30 days for anything referencing active work — get `status: stale`.
5. **Snapshots:** anything in `wiki/snapshots/` older than 7 days is flagged for
   deletion.

These checks apply to `wiki/` only. Playbooks are procedures, not concepts — their
frontmatter is the Skill standard (`name`, `description`), not OKF, and they have no index.
The one thing worth checking there: every playbook's `name` matches its filename, and its
`description` still agrees with its row in the AGENTS.md routing table.

## Procedure

1. Run all checks (script them — bash/python over the tree is fine).
2. Apply only safe mechanical fixes (setting `status: stale`, regenerating indexes).
   **Never auto-delete or archive** — propose; the user confirms. There is no undo, so a
   fix that isn't obviously safe is a proposal, not a fix.
3. Record what was touched: a dated `# History` line on each concept whose frontmatter
   changed, and one `wiki/log.md` entry for the sweep as a whole. A silent mechanical
   edit is indistinguishable later from knowledge that was always wrong.

A sweep reports three things: findings, fixes applied, and fixes proposed but not taken.
The third is the one that gets dropped, and it is the one the user has to act on.
