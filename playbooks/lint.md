---
type: Playbook
title: Lint
description: Health check — OKF conformance, index reachability, URL rot, staleness flags, and snapshot expiry; propose fixes, never auto-delete.
triggers: ["health check", "is the brain healthy", "periodic maintenance"]
tags: [lint, maintenance]
timestamp: 2026-08-05
status: active
---

# Lint

Scheduled (or on-demand) health check over the whole bundle.

## Checks

1. **OKF conformance:** every `wiki/` concept has parseable YAML frontmatter with a
   non-empty `type`; `description` present; dates are ISO 8601.
2. **Reachability:** every concept is linked from its directory's `index.md`; every
   index is reachable from the root [index.md](/index.md).
3. **Link health:** `resource:` and citation URLs resolve (via connector fetch where
   possible). Broken *external* links are reported; broken *internal* links are noted
   as not-yet-written knowledge, not errors.
4. **Staleness:** concepts of type `Project`/`Decision` with `verified` older than
   60 days — or 30 days for anything referencing active work — get `status: stale`.
5. **Snapshots:** anything in `wiki/snapshots/` older than 7 days is flagged for
   deletion.

## Procedure

1. Run all checks (script them — bash/python over the tree is fine).
2. Apply only safe mechanical fixes (setting `status: stale`, regenerating indexes).
   **Never auto-delete or archive** — propose; the user confirms. There is no undo, so a
   fix that isn't obviously safe is a proposal, not a fix.
3. Record what was touched: a dated `# History` line on each concept whose frontmatter
   changed, and one [log.md](/wiki/log.md) entry for the sweep as a whole. A silent mechanical
   edit is indistinguishable later from knowledge that was always wrong.
4. Append a lint report to today's journal (kind `observation`, `distill: no`)
   summarizing findings, fixes applied, and fixes proposed but not taken.

# History

- 2026-08-06 — Added step 3. Lint was mutating concept frontmatter with no trail beyond the
  journal report, which the recording rules in AGENTS.md require.
- 2026-08-05 — Initial version (bootstrap).
