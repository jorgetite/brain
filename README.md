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
| "what have you learned?" / reflect | **Reflect** — reads back over recent days and queues up anything worth keeping |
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


## Putting the recurring ones on a timer

Three of these are worth scheduling. The rest are things you ask for when you need them.

| Playbook | Good cadence | Why on a timer |
|---|---|---|
| **Morning briefing** | Weekdays, before you start | It's ready when you sit down instead of after you remember to ask |
| **Reflect** | Weekly — Friday afternoon or Sunday evening | Sweeps the week's notes into `inbox/` while you can still tell what mattered |
| **Lint** | Monthly | Catches broken links and stale entries before they pile up into a chore |

Ingest deliberately isn't on the list: it runs when you put something in `inbox/`, and that
doesn't happen on a clock. Reflect feeds it, so a weekly reflect plus an occasional "ingest
this" keeps the wiki current on its own.

### Setting one up

1. Click **Scheduled** in the left sidebar, then **New task**.
2. Pick **Create with Claude** and describe what you want, or fill in the form yourself.
3. For the task's instructions, repeat the handshake and then say what you'd normally say:

   > Read AGENTS.md in this folder and follow it. Then: good morning.

   Spelling the handshake out means the task behaves identically whether or not it inherits
   your project instructions.
4. Set **how often** — hourly, daily, weekdays, weekly, or on demand — and when.
5. Set the **folder** to your brain folder. That's what gives the task access to your files.

Same shape for the other two: *"…Then: reflect on the past week."* and *"…Then: is the brain
healthy?"*

### The one constraint that will bite you

Scheduled tasks normally run on Anthropic's machines, so they fire even with your laptop shut.
**Tasks that need local files don't — and every task here needs local files.** So these run on
your computer, which means:

> Your machine has to be awake, with the desktop app running, at the moment the task fires.

A 7am briefing on a laptop that's still closed at 7am is a briefing you don't get. Pick times
you're realistically at your desk, or set the machine to wake beforehand. Missing one costs
nothing — say *"good morning"* and you get the same briefing by hand.

### Keeping an eye on them

**Scheduled** in the sidebar shows upcoming and past runs, and lets you edit the instructions
or the cadence, pause a task, delete it, or run one immediately without waiting for its slot.
Results show up in Cowork for you to read, and the run is recorded in the day's journal like
any other piece of work.

Worth revisiting after the first week — the cadence you guessed at is rarely the one you
actually want, and scheduled tasks are still rolling out, so behavior may shift.


## Customization

**The easiest way to customize is to say so.** Tell it *"too long — keep briefings to five
bullets"* and it treats that as a standing preference, not a one-off: it writes the change
down, tells you exactly what it changed, and the new behavior sticks from then on. When it
genuinely can't tell whether you meant this once or from now on, it asks — one sentence.

That loop is the `self-improve` playbook, and it's the intended way to tune the system.

### How far your correction reaches

Before writing anything down, the assistant works out *how broadly you meant it* — because
that decides where the note goes, and where it goes decides what it affects:

| If you say | It's written into | So it changes |
|---|---|---|
| "be more concise", "stop using emoji", "always flag anything urgent" | your preferences file | **everything**, starting the next time you open it |
| "keep briefings to five bullets", "put the questions first in prep notes" | that one procedure | **just that task**, the next time it runs |
| "always confirm before deleting anything" | the operating manual | **how it works across the board** |

This is worth knowing because it's the difference between saying something once and saying it
five times. **Phrase it as broadly as you actually mean it.** *"Keep your answers short"* will
shorten everything; *"that recap was long"* will only ever fix recaps. If a correction could
plausibly go either way, the assistant takes the narrower option and you can widen it later —
so if you meant it universally and it only changed one thing, just say so.

### What it won't change on its own

Adjusting how something is *worded or shaped* is one thing. Changing how it *works* is
another. Adding a step to a task, changing what a task is for, rewriting a rule in the
operating manual — those are shown to you as before-and-after text and wait for your yes.
There is no undo here, so they're worth a second look.

### Editing the files yourself

You never have to, but nothing stops you. Four you might open:

| File | What it holds | When to open it |
|---|---|---|
| [preferences.md](preferences.md) | Your name and role, plus anything you want applied to everything — tone, level of detail, what to flag versus save for later | Whenever how you like to work changes. The setup interview fills it the first time |
| [AGENTS.md](AGENTS.md) | The operating manual: who the assistant is, how it decides where knowledge goes, and which task each request maps to | Rarely, and usually better done by asking |
| `playbooks/` | One task's procedure, one file each | When a particular task keeps coming out the wrong shape |
| `wiki/` | The knowledge itself | Read it freely; leave the writing to the assistant so its links and contents pages stay in step |

Two things to know before editing by hand:

- **There is no undo.** No version control stands behind this folder, so the assistant asks
  before deleting anything and prefers editing a section over rewriting a file. Hold yourself
  to the same standard, or put the folder in version control yourself.
- **Tell the manual about new tasks.** If you add or rename a playbook by hand, add it to the
  list in `AGENTS.md` as well. That list is the only place the assistant looks to find out
  what it can do — a file missing from it might as well not exist.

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
