# Update Log

## 2026-08-06

- **Update** — Wired the operating layer after an audit of bootstrap and playbook
  invocation. AGENTS.md is now loaded by a SessionStart hook (`.claude/settings.json`)
  rather than by an unenforced instruction, and gained `## Purpose` and `## Bootstrap`
  sections plus a trigger → playbook routing table with explicit routing rules. All
  playbooks carry `triggers:` frontmatter.
- **Creation** — Added the [init](/playbooks/init.md) playbook: the brain had no procedure
  for defining its own purpose or seeding the user's context.
- **Correction** — Restored the Git conventions section removed on 2026-08-05, which had
  orphaned the `Commit:` step in every playbook; added a dependency-check step to
  [self-improve](/playbooks/self-improve.md) so removals are checked against references.
- **Correction** — Replaced the hardcoded journal filename in [index.md](/index.md), which
  no playbook maintained and which was already stale.

## 2026-08-05

- **Initialization** — Bootstrapped the second brain: OKF v0.1 bundle root, wiki
  directory tree (people, projects, clients, systems, decisions, glossary, snapshots),
  journal, inbox, AGENTS.md operating manual, and six initial playbooks
  (morning-briefing, meeting-prep, recap, ingest, lint, self-improve).
