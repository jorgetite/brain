---
name: reflect
description: Sweep recent journal entries for durable knowledge no concept covers yet and write it into `inbox/` for the next ingest. Use for "what have you learned", "reflect", end of week, or any periodic review of what has accumulated.
---

# Reflect

The journal records everything that happened. Without a pass back over it, that record just
accumulates — the assistant remembers the day and never learns from the month. This is the
pass: read recent history, notice what turned out to matter, and queue it for filing.

Takes a date range. Default: the last 7 days, or since the previous reflect entry if that is
more recent.

## Procedure

1. **Scan the range.** Read the journal files it covers. Look for what has become durable
   since it was written — a decision that held, a rationale that keeps coming up, a working
   relationship that has taken shape, a recurring obstacle. A single mention is rarely
   durable; a pattern across entries usually is.
2. **Check it isn't already known.** For each candidate, consult the relevant `wiki/` index
   and read the concept if one exists. Skip anything already covered. If a concept exists but
   is now wrong or incomplete, that is still a candidate — say which concept it corrects.
3. **Write candidates into `inbox/`.** One file per topic. State what you concluded and name
   the journal entries it came from (`journal/YYYY-MM/YYYY-MM-DD.md`, block time) so ingest
   can cite them. Where the knowledge came from a live source, carry the URL through.
4. **Report what you queued** — one line per candidate, and say plainly if the sweep found
   nothing. An empty sweep is a real result, not a failure.

## Notes

- **Reflect never writes to `wiki/`.** `inbox/` is the only way in, and `ingest` is what turns
  a candidate into a cited concept. Stopping at `inbox/` is what keeps every wiki entry
  traceable to a source.
- **Recap and reflect both read the journal, for opposite reasons.** Recap answers a question
  the user asked about a known topic. Reflect goes looking for what nobody has asked about
  yet — the knowledge that would otherwise stay buried in day files.
- Reflecting over a range that was already reflected is harmless — step 2 filters out
  everything that landed the first time.
