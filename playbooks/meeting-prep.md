---
type: Playbook
title: Meeting Prep
description: Build a one-page prep note for a calendar event — objective, context, likely positions, questions to ask.
triggers: ["a named meeting or calendar event to prepare for", "prep me for X", "what do I need to know before X"]
inputs: a calendar event (named by the user, or picked from today's calendar)
tags: [meetings, prep]
timestamp: 2026-08-05
status: active
---

# Meeting Prep

One page the user can read walking into the room and leave knowing what they came to say.

## Procedure

1. **Fetch live:** the invite (time, attendees, agenda/description); attached or linked
   documents — read via connector, never copy contents; attendees' recent relevant
   activity where a tracker or search connector exists.
2. **From wiki** (consult indexes first): [person](/wiki/people/index.md) concepts for
   each attendee; [project](/wiki/projects/index.md) and [client](/wiki/clients/index.md)
   concepts in scope; prior [decisions](/wiki/decisions/index.md) and `# Open questions`
   touching this meeting.
3. **Compose one page:** Objective (why this meeting matters now) · Context (live +
   wiki, cited) · My likely positions · Questions to ask · Links.
4. **Record:** journal entry, kind `meeting` (pre-meeting) — after the meeting the
   outcome gets its own entry with `distill: yes` if decisions were made.
5. **Commit:** `prep: <meeting> <date>`.

## Notes

- If a person concept doesn't exist for a significant attendee, that broken link is a
  prompt to create one during the next ingest.

# History

- 2026-08-05 — Initial version (bootstrap).
