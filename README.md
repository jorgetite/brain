# Second Brain

A persistent, self-maintaining knowledge system that acts as a work assistant, run by an
LLM agent inside a connector-equipped harness. It combines three published patterns:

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
| [AGENTS.md](AGENTS.md) | The agent's operating manual — read first every session |
| [index.md](index.md) | OKF bundle root index, the map for progressive disclosure |
| [log.md](log.md) | Update history, newest first |
| `wiki/` | The knowledge bundle: people, projects, clients, systems, decisions, glossary, snapshots |
| `journal/` | Episodic memory — one append-only file per day |
| `playbooks/` | Executable procedures the agent follows and evolves |
| `inbox/` | Scratch: raw material awaiting distillation into the wiki |

## How it works

Plain text and git are the entire stack: no database, no credentials in the repo, and
every operation ends in a commit. Clone the repo into the same harness on any machine
and the second brain works identically.
