---
type: Playbook
title: Recap
description: Answer "what happened with X?" — chronological narrative for a topic, person, or project over a date range.
triggers: ["what happened with X", "catch me up", "status of a topic over a date range"]
inputs: a topic/person/project, and a date range (default: last 7 days)
tags: [recap, journal]
timestamp: 2026-08-05
status: active
---

# Recap

Reassemble the story from episodic memory, so nothing has to be remembered to be recovered.

## Procedure

1. **Journal scan:** grep `journal/` files in the date range for the topic's keywords
   and concept links. The journal's consistent labels are the query surface.
2. **Wiki:** read the relevant concepts' `# History` and `# Open questions` sections
   (find them via the [wiki index](/wiki/index.md)).
3. **Gaps:** if the story has holes, run targeted connector queries (ticket activity,
   mail threads, document changes) — cite live URLs, don't copy.
4. **Compose:** chronological narrative, dated events, links to journal entries, wiki
   concepts, and live sources. Distinguish confirmed facts from inferences.
5. **Record:** journal entry, kind `action`, noting the recap was delivered (`distill: no`).
   If the recap surfaced durable knowledge that no concept holds yet, flag it
   `distill: yes` for the next [ingest](/playbooks/ingest.md) rather than writing it here.

# History

- 2026-08-05 — Initial version (bootstrap).
