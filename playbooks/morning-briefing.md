---
name: morning-briefing
description: Produce the daily briefing from live calendar, mail, and ticket data, enriched with wiki context (~70% live, 30% wiki). Use at the start of the day — "good morning", "what's today" — or for any request for the daily briefing.
---

# Morning Briefing

Deliver one briefing note the user can read in two minutes and act on all day.

## Procedure

1. **Discover connectors.** Check which connectors are reachable right now. Any system
   that cannot be reached is named in a "Degraded" section of the briefing — never
   silently omitted, never invented.
2. **Fetch live data** (system of record for each):
   - Calendar: today's and tomorrow's events.
   - Mail: overnight/unread messages that appear to need attention or a reply.
   - Tickets (if a tracker connector exists): items assigned to the user or blocked on
     them; notable changes in watched projects.
3. **Enrich from wiki.** Consult the wiki index (`wiki/index.md`); for each meeting pull
   attendee person and project concepts (`wiki/people/index.md`,
   `wiki/projects/index.md`), prior decisions (`wiki/decisions/index.md`), and any
   `# Open questions` the user flagged. Target ratio: ~70% live data, 30% wiki context.
4. **Compose the briefing:** sections — Today's calendar (with per-meeting context),
   Needs attention (mail/tickets), Watched changes, Open questions, Degraded (if any).
   Links for everything; no pasted bodies.
5. **Record:** append the briefing to today's journal as kind `briefing`
   (`distill: no` unless it surfaced durable knowledge). The journal entry is the record —
   nothing else to file, since a briefing reads live data rather than changing the bundle.

## Notes

- If all connectors are down, still deliver the wiki-context portion and say plainly
  what is missing and how to restore it.
