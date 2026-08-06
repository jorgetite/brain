# Simple Brain

**A template.** This project is the source for a second-brain assistant, not a running
one: no identity, no knowledge, no episodic memory, no harness configuration. Copy it to
create an instance, then run [init](playbooks/init.md).

The assistant it produces is a persistent, self-maintaining knowledge system that acts as
a work assistant, run by an LLM agent inside a connector-equipped harness. It combines
three published patterns:

- **Karpathy's llm-wiki** — the agent compiles and maintains a wiki of interlinked
  markdown files instead of re-deriving answers via RAG on every query.
- **Open Knowledge Format (OKF) v0.1** — the structural spec the wiki conforms to:
  markdown + YAML frontmatter, index files, log files, citations.
- **Continual harness** — the agent runs recurring operations (ingest, lint, briefings,
  self-improve) and edits its own playbooks over time, every change recorded in a dated
  `# History` line.

## Core principle

Cloud systems remain the sole source of truth for facts and documents — those are
fetched live at query time, never mirrored here. The tree stores only **derived
knowledge**: decisions and rationale, meeting outcomes, project history, assessments,
and the agent's own procedures. If a sentence could be reconstructed by fetching a
cloud source, it becomes a link instead.

## Layout

| Path | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | The agent's operating manual — read first every session. Ships with `{{placeholders}}` under `## Assistant Identity` |
| [preferences.md](preferences.md) | How the user wants to be worked with — read at every cold start. Ships with `{{placeholders}}` |
| [wiki/](wiki/index.md) | **The OKF v0.1 bundle**, and the only one. Its `index.md` carries `okf_version`; its `log.md` is the bundle's change history. Section indexes only; zero concepts |
| `playbooks/` | Executable procedures the agent follows and evolves — the only fully-populated directory. Inventoried by the routing table in `AGENTS.md`; no index of its own |
| `journal/` | Episodic memory, one append-only file per day — empty |
| `inbox/` | Scratch: raw material awaiting distillation into the wiki — empty |

Only `wiki/` is an OKF bundle. The project is a working directory that contains one;
`playbooks/`, `journal/`, and `inbox/` are ordinary directories, and the project as a whole
is not a bundle. Links inside `wiki/` are bundle-relative — a leading `/` means `wiki/` —
so the bundle can be lifted out intact; links everywhere else are project-relative.

## Creating an assistant from this template

1. **Copy** this directory to wherever the instance will live.
2. **Wire up the harness** — connector authorization, whatever loads `AGENTS.md` at
   session start, and any scheduling for the recurring playbooks. This is the operator's
   job and lives outside the tree; nothing here assumes a particular harness.
3. **Run [init](playbooks/init.md).** It interviews you for identity, domain, and mission,
   fills the placeholders, and seeds your profile concept in the wiki. Until it runs, the
   assistant routes every request to it.

From then on the instance diverges from this template: it accumulates knowledge, journal
entries, and its own playbook edits.

## How it works

Plain text files are the entire stack — no database, no version control, no credentials in
the tree. Because nothing can be rolled back, the assistant records rather than reverts:
bundle changes land in `wiki/log.md`, concept changes in a dated `# History` line, and what
happened in the day's journal entry. Deletion always asks first.
