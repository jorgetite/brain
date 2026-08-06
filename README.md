# Simple Brain

**A template.** This repository is the source for a second-brain assistant, not a running
one: no identity, no knowledge, no episodic memory, no harness configuration. Clone it to
create an instance, then run [init](playbooks/init.md).

The assistant it produces is a persistent, self-maintaining knowledge system that acts as
a work assistant, run by an LLM agent inside a connector-equipped harness. It combines
three published patterns:

- **Karpathy's llm-wiki** — the agent compiles and maintains a wiki of interlinked
  markdown files instead of re-deriving answers via RAG on every query.
- **Open Knowledge Format (OKF) v0.1** — the structural spec the wiki conforms to:
  markdown + YAML frontmatter, index files, log files, citations.
- **Continual harness** — the agent runs recurring operations (ingest, lint, briefings,
  self-improve) and edits its own playbooks over time, every change diffable in git.

## Core principle

Cloud systems remain the sole source of truth for facts and documents — those are
fetched live at query time, never mirrored here. The repo stores only **derived
knowledge**: decisions and rationale, meeting outcomes, project history, assessments,
and the agent's own procedures. If a sentence could be reconstructed by fetching a
cloud source, it becomes a link instead.

## Layout

| Path | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | The agent's operating manual — read first every session. Ships with `{{placeholders}}` under `## Purpose` |
| [index.md](index.md) | OKF bundle root index, the map for progressive disclosure |
| [log.md](log.md) | Update history, newest first — empty until init |
| [playbooks/](playbooks/index.md) | Executable procedures the agent follows and evolves — the only fully-populated directory |
| `wiki/` | The knowledge bundle: people, projects, clients, systems, decisions, glossary, snapshots. Section indexes only; zero concepts |
| `journal/` | Episodic memory, one append-only file per day — empty |
| `inbox/` | Scratch: raw material awaiting distillation into the wiki — empty |

## Creating an assistant from this template

1. **Clone** this repository to wherever the instance will live.
2. **Wire up the harness** — connector authorization, whatever loads `AGENTS.md` at
   session start, and any scheduling for the recurring playbooks. This is the operator's
   job and lives outside the tree; nothing here assumes a particular harness.
3. **Run [init](playbooks/init.md).** It interviews you for identity, domain, and mission,
   fills the placeholders, and seeds your profile concept in the wiki. Until it runs, the
   assistant routes every request to it.

From then on the instance diverges from this template: it accumulates knowledge, journal
entries, and its own playbook edits. Improvements worth sharing back travel as ordinary
git commits.

## How it works

Plain text and git are the entire stack: no database, no credentials in the repo, and
every operation ends in a commit.
