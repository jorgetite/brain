---
name: ingest
description: "Distill inbox items and flagged journal entries into wiki concepts, with citations, regenerated indexes, and log entries. Use when the user asks to ingest, file, or distill something, when `inbox/` is non-empty, or when journal entries are flagged `distill: yes`."
---

# Ingest

The compilation step: raw episodic material → durable wiki knowledge.

## Procedure

1. **Collect candidates:** files in `inbox/`, and journal entries with `distill: yes`
   (grep across `journal/`).
2. **For each candidate:**
   - Apply the prime-directive litmus test (AGENTS.md): keep only what cannot be
     reconstructed from a cloud source; everything else becomes a link.
   - Identify affected concepts via the wiki index (`wiki/index.md`); follow broken
     links as prompts for new concepts.
   - Create or update concepts: frontmatter (`type`, `title`, `description`,
     `timestamp`, `tags`), citations to live URLs, and a dated `# History` line on
     every changed concept.
   - **Judgment calls** (conflicting accounts, uncertain ownership, contradictions
     with live sources): ask the user rather than guessing; record uncertainty
     explicitly if unresolved.
3. **Bookkeeping:** regenerate affected `index.md` files; add entries to
   `wiki/log.md` naming which concepts changed and why; flip each processed journal
   flag to `distilled: <date>` in place; delete processed inbox files (confirm with the
   user first — deletion cannot be undone, so confirm the content landed in a concept
   before removing its source).
