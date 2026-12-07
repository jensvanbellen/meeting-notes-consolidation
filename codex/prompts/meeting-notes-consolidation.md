---
description: Consolidate recent meeting notes (Granola/Gemini/Fathom) into your Obsidian vault, reconciled against Google Calendar
argument-hint: "[date range | meeting name]"
---

Read the file `~/.codex/skills/meeting-notes-consolidation/SKILL.md` and execute the
skill described there.

The skill writes Markdown notes into an Obsidian vault: the one the `MEETING_NOTES_VAULT`
environment variable names, otherwise the iCloud-synced vault that holds `Meeting Notes Consolidation Config.md`.
On a first run it asks for the vault path and creates that config note. If the sandbox
blocks writes to the vault, ask the user to restart Codex with `--add-dir "<vault path>"`.

Command argument (may be empty): "$ARGUMENTS"
