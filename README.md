# Simple Brain

A second brain that maintains itself. It lives in a folder on your computer, learns what you
work on, and keeps track of it — so you stop re-explaining context and stop losing decisions
to old chat threads.

Ask it things like:

- **"Good morning"** — today's calendar, the mail that actually needs you, and what you should
  know walking into each meeting.
- **"Prep me for the 2pm"** — one page on who's in the room, what was decided last time, and
  what to ask.
- **"Catch me up on Acme"** — what's happened on that account over the past month, in order.

The difference from an ordinary chat is that it **remembers between conversations**. Decisions
and the reasoning behind them, how a meeting actually went, who owns what, why you ruled an
option out — it writes those down and uses them next time. Everything it writes is plain text
you can open, read, and correct yourself.

**This folder is a starting point, not a finished assistant.** It ships empty: no name, no
knowledge, no history. You copy it somewhere permanent, connect it to Claude, and answer a
short interview. From there it's yours, and it diverges — accumulating your knowledge, your
history, and its own improvements.


## Setting it up with Claude

The brain is a folder of markdown files on your computer, and **Claude Cowork** is built to
work exactly that way: you point a Cowork project at a local folder, and Claude reads and
writes it directly. No uploading, no syncing, no copies in the cloud. That matters here,
because this assistant has to *write* — it appends to the journal, files knowledge into the
wiki, and edits its own playbooks. Read-only access would give you half an assistant.

**What you need:** the Claude desktop app (macOS or Windows) on a Pro, Max, Team, or
Enterprise plan. The desktop app has to stay installed and running for local file access,
and you need to be online.

### One-time setup

1. **Put the folder somewhere permanent.** `~/Documents/brain` is a good choice — not
   Downloads. This is a folder your assistant will keep for years.

2. **Install the desktop app** from [claude.com/download](https://claude.com/download) and
   sign in.

3. **Create the project.** Open **Projects** in the left sidebar, click **+**, and choose
   **Use an existing folder**. Select the folder from step 1 — that folder becomes the
   project's context. Give the project a name ("Brain"), choose where to save it, then
   **Create**.

4. **Add the project instructions.** In the project's instructions field, put:

   > Read always AGENTS.md in this folder and follow it.

   That one line is the whole handshake. `AGENTS.md` tells Claude to read your preferences and
   your two most recent journal entries, then handle whatever you actually asked for.

5. **Start a task in Cowork, not Chat.** In the message box, pick **Cowork** — that's the mode
   with file access. Then check it worked:

   > List the files in this project.

   You should see `AGENTS.md`, `preferences.md`, `wiki/`, `playbooks/`, `journal/`, and
   `inbox/`. Claude will ask permission the first time it touches the folder; you can allow
   once or always.

### First run

The first time you run it, Claude will notice the `{{placeholders}}` and interview you — name,
role, what this brain is for, how you like to be worked with. Answer in one pass. It fills the
files and writes your profile into the wiki. That's [init](playbooks/init.md), and it happens
once.

### Connecting your calendar and email

The briefing and meeting-prep playbooks need live data. Add whichever of Google Calendar,
Gmail, or your ticket tracker you use from the **+** menu in the message box, or at
[Customize → Connectors](https://claude.ai/customize/connectors). Each connector can be set to
ask before every action, let Claude decide, or skip approval entirely.

The assistant checks what's reachable at the moment it needs live data. If something isn't
connected, it says so in the briefing rather than guessing or quietly leaving it out.

Nothing fetched this way gets copied into your files. The brain stores links and its own
conclusions; the live systems stay the source of truth.

### Good to know

- **Projects are local and desktop-only.** No cloud sync, and Team and Enterprise members
  can't share a Cowork project. Archiving one removes it from the sidebar but leaves your
  files untouched.
- **Claude can edit the project instructions itself.** That's the same reflex as
  `self-improve` — so if you notice the instructions have grown, it's the assistant tuning
  itself, not drift. Keep the handshake line intact.

### If something looks wrong

Say so, in plain words: *"that briefing was too long"*, *"you filed that under the wrong
project"*. The correction becomes a permanent edit to the relevant playbook — see
[Customization](#customization).


## What it remembers, and what it doesn't

Your calendar, email, documents, and tickets stay exactly where they are. The brain reads them
live when it needs them and saves a link. It never keeps its own copy — so it can never show
you a stale version of a document that has since changed.

What it *does* keep is the part that lives nowhere else:

- decisions, and why you made them
- what actually came out of a meeting
- how a project has really gone
- who owns what, and how people prefer to work
- your own preferences, and the procedures it has learned

The test it applies before writing anything down: *could I get this back just by looking it
up?* If yes, it saves a link instead. That's what keeps the folder small and worth reading —
it holds judgment, not copies.

## Playbooks

A playbook is the procedure for a task the assistant does more than once. They live in
`playbooks/` as plain markdown — readable and editable like anything else here. You don't
invoke them by name; you say what you want and the assistant routes to the right one.

| Say something like | What runs |
|---|---|
| "good morning" / "what's today?" | **Morning briefing** — calendar, mail, and tickets, enriched with what the wiki knows |
| "prep me for the 2pm" | **Meeting prep** — a one-page note: objective, context, positions, questions to ask |
| "catch me up on Acme" | **Recap** — a chronological narrative for a topic, person, or project |
| "ingest this" (or drop a file in `inbox/`) | **Ingest** — turns raw notes into proper wiki entries, with links back to the source |
| "is the brain healthy?" | **Lint** — a checkup: broken links, entries that have gone stale, anything filed wrong |
| *(you correct an outcome)* | **Self-improve** — turns the correction into a permanent edit |
| *(first ever session)* | **Init** — the setup interview |

The assistant names the playbook it's running in its first line, so a misroute costs you a
sentence rather than a wasted operation. If nothing matches, it just does the task directly.

**Adding one.** Ask for it — *"you've done this three times now, make it a playbook."* The
assistant writes the file, shows you the draft before saving, and registers it in the routing
table in [AGENTS.md](AGENTS.md). That table is the only inventory of playbooks: a file that
isn't listed there is a capability the assistant doesn't know it has. If you write one by
hand, add the row yourself.

## Customization

**The easiest way to customize is to say so.** *"Too long — keep briefings to five bullets"*
isn't a one-off request; the assistant edits the playbook, tells you exactly what it changed,
and the new behavior sticks from then on. That loop is the `self-improve` playbook, and it is
the intended way to tune the system. Editing files by hand works too.

Four things you might change:

| File | What it controls | When to touch it |
|---|---|---|
| [preferences.md](preferences.md) | Your name, role, and how you want to be worked with — tone, level of detail, what to escalate versus batch | Whenever your preferences change. `init` fills it the first time |
| [AGENTS.md](AGENTS.md) | The operating manual: identity and mission, principles, how knowledge gets filed, which playbook handles what | Rarely, and usually by asking rather than editing |
| `playbooks/*.md` | An individual procedure | When one consistently produces the wrong shape of output |
| `wiki/` | The knowledge itself | Read it freely; leave the writing to the assistant so its links and contents pages stay in step |

Two things to know before editing by hand:

- **There is no undo.** No version control stands behind this folder, so the assistant asks
  before deleting anything and prefers editing a section over rewriting a file. Hold yourself
  to the same standard, or put the folder in version control yourself.
- **Keep the routing table honest.** If you add or rename a playbook, update its row in
  `AGENTS.md`. Nothing else lists them.

## What's in the folder

| | |
|---|---|
| [AGENTS.md](AGENTS.md) | The operating manual — how the assistant works. It reads this first, every session |
| [preferences.md](preferences.md) | Who you are and how you like to be worked with |
| [wiki/](wiki/index.md) | The knowledge: people, projects, clients, decisions, systems. Starts empty and fills up as you work |
| `playbooks/` | The procedures — the one folder that ships full |
| `journal/` | One file per day of what happened. Starts empty |
| `inbox/` | Drop notes and files here for the assistant to file away. Starts empty |

Open any of them in any text editor. There is nothing else — no database, no application, no
account. Copy the folder to another machine and the whole assistant goes with it.


## Under the hood

*Skip this unless you're curious about the design.*

The assistant combines three published patterns:

- **Karpathy's llm-wiki** — it compiles and maintains a wiki of interlinked markdown files and
  reads from that, rather than re-deriving answers from a search index on every question.
- **Open Knowledge Format (OKF) v0.1** — the structural spec `wiki/` conforms to: markdown
  with YAML frontmatter, index files, a change log, numbered citations. Only `wiki/` is an OKF
  bundle; `playbooks/`, `journal/`, and `inbox/` are ordinary folders. Links inside the wiki
  are bundle-relative — a leading `/` means the wiki root — so the wiki can be lifted out on
  its own and every link still resolves.
- **Continual harness** — it runs recurring operations (ingest, lint, briefings,
  self-improve) and edits its own playbooks over time, recording each change in the day's
  journal entry.

Plain text is the entire stack: no database, no version control, no credentials stored in the
folder. Because nothing can be rolled back, the assistant records rather than reverts — wiki
changes go to `wiki/log.md`, a change to a single concept gets a dated `# History` line, and
what happened lands in the day's journal entry. Deletion always asks first.
