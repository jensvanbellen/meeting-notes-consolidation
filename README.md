# meeting-notes-consolidation

A `/meeting-notes-consolidation` skill for Claude Code, Codex, and omp. It gathers your
recent meeting notes from multiple recorders (Granola, Gemini in Google Drive, Fathom, and
any you add later), reconciles each against Google Calendar (the source of truth for time,
attendees, and the real topic), and writes one clean, detailed Markdown note per meeting
into your Obsidian vault. Create-only: it never overwrites or deletes existing notes.

## Requirements

Any agent that can load a `SKILL.md` (Claude Code, Codex, omp, …) plus:

- **An Obsidian vault** on disk. The skill writes Markdown files directly, so the Obsidian
  app does not need to run.
- MCP servers for the sources you use:
  - **Granola**, **Fathom**: meeting recorders
  - **Google Drive**: for "Notes by Gemini" docs
  - **Google Calendar**: reconciliation, source of truth

Any subset of sources works; the skill treats them as additive. The tool names in the skill
(e.g. `list_events`, `get_meetings`) are illustrative: the exact names come from whichever
MCP servers your agent has loaded, so wire the equivalent tools in Codex/omp.

Granola runs as a remote MCP server, so it works anywhere (Claude, Codex, omp). Google
Calendar, Google Drive, and Fathom are available as claude.ai connectors, which follow your
Claude account to every machine you log in on. If your agent lacks the Google connectors
(omp does), you can still consolidate the recorders you have (e.g. Granola + Fathom into
Obsidian), but you lose calendar reconciliation and Gemini (Drive) notes until you add
standalone Google MCP servers.

The vault usually sits outside the agent's working directory. If your agent sandboxes
writes, allow the vault folder, e.g. `--add-dir "<vault path>"` in Claude Code and Codex.

## Install

```bash
git clone https://github.com/jensvanbellen/meeting-notes-consolidation.git && cd meeting-notes-consolidation && ./install.sh
```

| Tool | Location | Invoke |
|------|----------|--------|
| Claude Code | `~/.claude/skills/meeting-notes-consolidation` | `/meeting-notes-consolidation` |
| Codex | `~/.codex/skills/meeting-notes-consolidation` + `~/.codex/prompts/meeting-notes-consolidation.md` | `/meeting-notes-consolidation` |
| omp (Oh My Pi) | reads `~/.claude/skills` (needs `skills.enableClaudeUser: true`) | auto-loaded |

`install.sh` symlinks the one `SKILL.md` into Claude Code and Codex (no drift) and adds a
thin Codex prompt so the slash command works there too. omp needs no separate step: it reads
`~/.claude/skills` directly. Edits to this repo take effect immediately.
`./install.sh --uninstall` removes the links.

## State lives in the vault

The skill keeps no local state, so it runs the same from any machine or agent that syncs
your vault.

- **Finding the vault.** A vault path you give wins, then the `MEETING_NOTES_VAULT`
  environment variable. Otherwise the skill looks for an iCloud-synced vault
  (`~/Library/Mobile Documents/iCloud~md~obsidian/Documents/*/`) that holds
  `Meeting Notes Consolidation Config.md`.
- **The config note** `Meeting Notes Consolidation Config.md`, at the vault root, holds a
  **name-normalization map** under `## Name normalizations`. Recorders mishear recurring
  names the same way every time (`"Shawn" → Sean`, `"Kaitlin"/"Katelyn" → Caitlin`); a
  small lookup fixes them. On the first run the skill creates the note with an empty map
  and tells you; after each run it appends new normalizations.
- **The notes are the cursor.** Each run starts 48 hours before the newest meeting note
  and ends now. Nothing to advance, so two machines can never disagree. The dedup step
  skips meetings already written, which makes the overlap safe: it matches on the
  calendar `event_id`, and for notes without one (e.g. migrated notes) on date and start
  time.
- **Gaps are retried.** If a recorder or the calendar cannot be read for part of the
  window (error, quota, not authorised), the skill records the range in a `## Retry`
  section of the config note. The next run starts at the oldest entry and removes it once
  covered.
- **The vault's `AGENTS.md`**, if present, is read first and wins on layout, file names,
  and frontmatter.

Notes land in `Meetings/<year>/YYYY-MM-DD HHmm <calendar title>.md`, in local time, with
frontmatter (`title`, `subject`, `date`, `event_id`, `follow_up`, `attendees`, `sources`,
`language`) that works with Obsidian Bases views. File names drop characters that break
paths or Obsidian links and cap the title at 100 characters; the full title stays in
`title`.

### Optional personal vault

Add a `## Personal vault` section to the config note, above `## Name normalizations`:

```
## Personal vault

Personal
Work domain: example.com
Personal calendar: Personal
```

The first line is the folder name of a second vault next to the work vault; the other two
lines are optional. Meetings that are clearly private (no attendee from the work domain or
on the personal calendar, and a private-life topic) go to that vault's `Meetings/<year>/`;
everything else stays in the work vault. If the personal vault folder is missing, private
meetings are reported, not written. Dedup and the run window cover both vaults. Name
normalizations learned only from private meetings are reported, not written to the work
vault. Without the section, everything goes to the work vault and meetings that look
personal are flagged in the report.

## Usage

| Command | What happens |
|---------|--------------|
| `/meeting-notes-consolidation` | Consolidates every meeting since the newest note in the vault |
| `/meeting-notes-consolidation last week` | Restricts to a date range |
| `/meeting-notes-consolidation the Monday standup` | A single named meeting |

## How it works

1. **Load state**: find the vault, read its `AGENTS.md` and the config note; window from
   the newest meeting note.
2. **Gather**: pull candidate meetings from each recorder for the window.
3. **Reconcile against Google Calendar**: calendar wins for time, attendees, and the real
   counterpart; recorder auto-titles are often wrong. Pick the work or personal vault.
4. **Dedup**: skip any meeting that already has a note.
5. **Write**: one detailed note per meeting, in the meeting's own language, with a source
   line citing which recorders fed it.
6. **Update state**: update `## Retry` and append new normalizations in the config note.

## Design decisions

- **Create-only, two guards.** The note-derived window and the dedup step both stop it
  re-touching existing meeting notes; it only ever adds new ones and never replaces a
  file. The config note is the one file it edits, and only its `## Retry` and
  `## Name normalizations` sections.
- **No local state.** A cursor in a local file or agent memory is stuck on one machine,
  and alternating machines forks it. Deriving the window from the notes keeps one truth.
- **Calendar is the source of truth.** Recorders name a session from whatever was said
  first, not the invite, so titles and counterparts drift. The calendar corrects them.
- **Sources are additive.** Add a recorder by describing how to list and fetch from it;
  the calendar reconciliation makes them interchangeable.
- **Plain files, no Obsidian CLI.** Writing Markdown directly works without the app running
  and on any machine that syncs the vault.
- **Personal state lives outside the skill**, in your own vault, so the workflow is
  shareable while your vault paths and name map stay yours.
- **Sonnet in Claude Code.** The work is fetch, match, and write, with the judgment calls
  spelled out in the skill, so `model: sonnet` handles it at lower cost than Opus. Effort
  is inherited from the session, keeping the cross-referencing thorough. Codex ignores
  `model:` and runs on its configured model.

## Vault hygiene

- Run the skill from one machine at a time: iCloud syncs with a delay, so two machines
  running close together can both write the same meeting.
- Keep secrets out of the vault: iCloud syncs it to every device.
- Never put a git repository inside an iCloud vault: iCloud syncs `.git` file by file and
  corrupts it.
- iCloud can evict files from local disk. Set the vault folder to Keep Downloaded in Finder
  so dedup sees every note.

## Repo layout

```
skills/meeting-notes-consolidation/SKILL.md   # the skill
codex/prompts/meeting-notes-consolidation.md  # Codex slash-command prompt
install.sh                                    # symlinks into ~/.claude and ~/.codex
```

## License

Licensed under the [MIT License](LICENSE).
