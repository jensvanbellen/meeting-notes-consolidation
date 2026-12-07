---
name: meeting-notes-consolidation
description: Consolidate recent meeting notes from Granola, Gemini (Google Drive), Fathom, and any future recorder into an Obsidian vault, one Markdown note per meeting, verifying every meeting against Google Calendar. Use when the user says "consolidate my meeting notes", "sync meeting notes", "update my Obsidian meeting notes", or invokes /meeting-notes-consolidation.
user-invocable: true
# Claude Code only. Codex ignores this key and runs on its configured model.
model: sonnet
metadata:
  author: jens
---

# Meeting Notes Consolidation

Gather meeting notes scattered across recorders (Granola, Gemini notes in Google Drive,
Fathom, more later), reconcile them against Google Calendar, and write one clean, detailed
Markdown note per meeting into an Obsidian vault. Preserve as much substance as the sources
allow. Use your file tools on the vault directly, not the Obsidian CLI (it needs the app
running).

## Step 0: Load state from the vault (do this first)

All run state lives in the vault, so every machine and agent that syncs it shares one state.

1. **Find the work vault.** Use the vault path the user gives, else the
   `MEETING_NOTES_VAULT` environment variable. Otherwise look for the iCloud-synced vault
   with `Meeting Notes Consolidation Config.md` at its root
   (`~/Library/Mobile Documents/iCloud~md~obsidian/Documents/*/`). One match: use it.
   Several: ask which. None: ask for the vault path.
2. **Read the vault's `AGENTS.md`**, if it has one. It is the source of truth for layout,
   file names, frontmatter, and the body template. Where it differs from Step 4, follow it,
   but keep Step 4's `event_id` key and file-name safety rules.
3. **Read the config note** (ignore sections not named here):
   - `## Personal vault` (optional): first line is the folder name of a second vault next
     to the work vault, for private meetings. Optional lines `Work domain: <domain>`
     (default: your work email's domain) and `Personal calendar: <calendar name or id>`
     feed the routing in Step 2.
   - `## Retry` (optional): date ranges a source could not cover, one per line (Step 5).
   - `## Name normalizations`: how your recorders mishear recurring people, companies, and
     tools. Transcription garbles names consistently, so a small lookup fixes them.

   **First run (no config note):** create `Meeting Notes Consolidation Config.md` at the
   vault root with an empty `## Name normalizations` section, and tell the user.
4. **Window.** Take the latest `date` in the frontmatter of `Meetings/**/*.md` in the work
   vault and the personal vault (if set); the `YYYY-MM-DD HHmm` file-name prefix carries the
   same value, so listing file names is enough. Start the window **48 hours before** it, or
   at the oldest `## Retry` entry if that is earlier, and end now. The overlap is
   deliberate: recorders lag, and the Step 3 dedup skips anything already written. No
   meeting notes yet: ask the user for a start date. If the user names a date range or
   meeting, honor that instead.

## Step 1: Gather from every source

Pull candidate meetings from each recorder for the Step 0 window. Sources are additive: add
new recorders here as they appear; the reconciliation in Step 2 makes them interchangeable.

- **Granola** (MCP): `list_meetings` / `query_granola_meetings` (last_30_days), then
  `get_meetings` (plural, by id). Its `summary` field is the enhanced-note body. Granola's
  enhanced note is usually the **most reliable** written record. Do **not** use
  `get_meeting_transcript` unless on a paid Granola tier; on free/basic it returns
  `Transcripts are only available to paid Granola tiers` and `get_meetings` is the way in.
- **Gemini notes** (Google Drive MCP): `search_files` with a structured query like
  `title contains 'Notes by Gemini' and modifiedTime > '<RFC3339>'` (no `order_by`, no
  doc-type words), then `read_file_content`. Gemini "not enough conversation in a
  supported language" means an empty note: skip it. Gemini 1:1 transcripts are often
  near-useless audio ("Yeah… yeah"), so use Gemini mainly for **attendees and titles**,
  not content.
- **Fathom** (MCP): `list_meetings` / `search_meetings` for the window, then
  `get_meeting_summary` (+ `get_meeting_transcript` if you need detail). Fathom summaries
  are structured (good for action items and decisions) but carry **no reliable speaker
  labels** (a bot-less capture renders everyone as "Speaker 1"), so never attribute a
  quote, role, or decision to a named person from Fathom alone. Take names from Granola or
  the calendar.
- **Future recorders**: same pattern. List in window, fetch summary/transcript, feed into
  Step 2.

**Recorders lag.** An ad hoc meeting can take 30 to 60 minutes to surface in
Granola/Fathom, and Gemini longer. If the user says a meeting happened but it isn't listed,
re-poll rather than concluding it's missing. If one recorder is still processing, write the
note from the reliable sources now and mention the pending one in the source line.
Create-only means folding a late source in later needs an explicit update, rarely worth it
for a 1:1 (Gemini is low value there anyway).

**Gaps.** If a source cannot be read for part of the window (error, quota, not authorised),
note the uncovered range and source for `## Retry` (Step 5), so the next run covers it
again. An empty result is not a gap.

## Step 2: Reconcile against Google Calendar (source of truth)

**Google Calendar is authoritative for time, attendees, and the real meeting/counterpart.**
Recorder auto-titles are frequently wrong: a recorder names the session from whatever was
said first, not from the invite, so a 1:1 often lands under the wrong topic or the wrong
counterpart. The calendar event is the truth.

- `list_events` (uses `startTime`/`endTime`) over the window. **Calendar unavailable**
  (error, quota, not authorised) is not the same as "no matching event": write nothing for
  the range it could not read and record it in `## Retry` as a calendar gap.
- Match each recorder note to a calendar event by **date + time**. Granola timestamps ≈
  Gemini's `HH:MM <TZ>` in the doc title ≈ the gcal event. Keep the event's id (for a
  recurring series, the instance id) for `event_id`.
- Take the **title, attendees, and real counterpart from the calendar event**, not the
  recorder.
- **Merge** all sources for the same meeting into one note: prefer Granola/Fathom for
  content, gcal for metadata, Gemini as a fallback for attendees/title.
- **Ad hoc / off-calendar meetings.** Not every meeting has a gcal event (impromptu calls,
  ad hoc Google Meets). With no matching event there is nothing to reconcile against: take
  attendees from the recorders, **treat the counterpart as unverified**, and say so in the
  source line. Recorder titles guess the counterpart from the audio and are often wrong: a
  note titled "with X" may name someone who was only *discussed*, not present. If the
  counterpart matters and no calendar event confirms it, **flag it to the user** instead of
  trusting the title.
- **Skip company-wide all-hands** (for example a weekly all-company kickoff). The
  company-wide invite delivers their Gemini notes whether or not you attended, and they
  hold none of your follow-ups. List them as skipped in the report; do not ask whether to
  add them.
- **Pick the vault.** Work is the default. Use the personal vault only when the meeting is
  clearly private: no attendee from the `Work domain` (or the event is on the
  `Personal calendar`), **and** the topic is private life (personal finance, housing, job
  search, health, family). A work meeting with a short personal aside stays in work. When
  unsure, use the work vault and list the meeting as "might be personal" in the report.
  Without a `## Personal vault` section, everything goes to the work vault and meetings
  that look personal are flagged in the report.
- Apply the **name-normalization map** from Step 0 to fix misheard names, companies, and
  tools. If you spot a **new** mishearing that the map doesn't cover, note it; you'll add
  it back in Step 5.

## Step 3: Dedup against both vaults

Before creating anything, check `Meetings/` in the work vault and the personal vault (if
set). A meeting already exists if a note has:

1. the same `event_id`, or
2. no `event_id` (migrated notes) and the same date and start time: its frontmatter `date`,
   also the `YYYY-MM-DD HHmm` prefix of its file name.

An ad hoc meeting has no event, so for it only rule 2 applies, against every note. Two
different events in the same minute are two notes. **If the meeting exists, skip it**: do
not recreate and do not overwrite. Only update an existing note if the user explicitly asks
you to (e.g. "re-do yesterday's standup note"), and even then confirm which note first.

This dedup is the **primary** guard, not a backstop: the Step 0 window overlaps the last run
on purpose, several meetings share a day, and ad hoc ones surface hours later. Always run it.

## Step 4: Write one note per meeting

Create `Meetings/<year>/YYYY-MM-DD HHmm <calendar title>.md` in the vault chosen in Step 2
(create the year folder if missing). Date and time are the calendar event's start in the
user's local time zone, not UTC. Personal meetings use the same layout, frontmatter, and
body; if the personal vault folder does not exist, write nothing for that meeting and report
it (never fall back to the work vault for a clearly private meeting).

- **File name.** In the calendar title, replace each of `/ \ : * ? " < > | # ^ [ ]` and
  `%%` with `-`, collapse repeated spaces and dashes, and cap it at 100 characters (the full
  title stays in `title`). If another event already took that file name, append ` (2)`.
- **Write safety.** Immediately before writing, check again that the target file does not
  exist. Never replace an existing file: if it now exists with the same `event_id`, skip
  the meeting; otherwise use the ` (2)` name.

**Frontmatter** (quote string values, keep `date` unquoted, no import-only keys such as
`notion_url`):

```yaml
---
title: "Roadmap sync: Q3 priorities and hiring plan"   # descriptive title
subject: "One-line tagline"
date: 2030-01-15T10:00          # local time from the calendar event
event_id: "a1b2c3d4e5_20300115T090000Z"   # calendar event id; omit for ad hoc meetings
follow_up: "To follow up"       # To follow up | In progress | No follow-ups | Done
attendees: ["Alex", "Sam"]      # as on the Attendees line
sources: ["granola", "fathom", "gemini"]   # the recorders that fed the note
language: "en"                  # the meeting's language code
---
```

**Body template** (English meetings):

```
## Summary
<prose summary, as much detail as the sources support>

## <Topic>
- <bullet>
- <bullet>

## Next steps
- [ ] <action> (owner)
- [ ] <action> (owner)

**Attendees:** <names, normalized, from calendar>

---

*Source: Granola [& Fathom] [& Gemini notes: [title](url)]. Attendee and time verified against Google Calendar.*
```

- The italic **source line goes at the bottom**, listing which recorders fed the note. For
  an off-calendar meeting, say so and name where attendees came from instead, e.g.
  `*Source: Granola & Fathom. Ad hoc meeting, not on Google Calendar; attendees per recorders.*`
- **Write each note in the meeting's own language** and set `language` to match. If you
  hold meetings in more than one language, match it: e.g. a Dutch meeting gets a fully
  Dutch note (`## Samenvatting`, `## Volgende stappen`, `**Aanwezig:**`, `*Bron: …*`).
- Favor detail. The vault is the single source of truth, so capture decisions, rationale,
  numbers, and owners, not just headlines.

## Step 5: Update the config and report

There is no cursor to move: the next run derives its window from the notes. In the config
note, change only these two sections:

- **`## Retry`** (create it above `## Name normalizations` if needed): add one line per gap
  from Steps 1 and 2, e.g. `- 2030-01-15T00:00 to 2030-01-16T12:00: fathom (quota)`, and
  remove entries this run covered. A covered gap only adds meetings that no other source
  had; existing notes stay as they are.
- **`## Name normalizations`**: append any **new name normalizations** from Step 2 at the
  end of the section. Leave out mappings learned only from personal-vault meetings; list
  them in the report instead.

Then report to the user: which meetings were added (and to which vault), updated, or
skipped; meetings that might be personal; private meetings not written because the personal
vault folder is missing; gaps recorded in `## Retry`; and anything that needed a judgment
call (ambiguous title, empty note, unmatched calendar event).

## Guardrails

- **Create-only for meeting notes. This skill never overwrites or deletes an existing
  meeting note.** The only file it edits is the config note: created on first run, then
  updated in `## Retry` and `## Name normalizations` only. Two independent guards keep it
  from re-touching notes: the Step 0 window starts from the latest meeting already written,
  and the Step 3 dedup skips any meeting already there. Editing an existing note happens
  only on an explicit, confirmed request.
- Run from one machine at a time. iCloud syncs with a delay, so two machines running close
  together can both write the same meeting.
- Touch nothing else in either vault: no other notes, no `AGENTS.md`, no `.obsidian/`.
- No secrets (API keys, tokens, passwords) in a vault: it syncs to iCloud and to phones.
  No git repository inside a vault: iCloud syncs `.git` file by file and corrupts it.
- iCloud can evict files from the local disk. If notes seem missing or unreadable, say that
  iCloud may have evicted them (fix: Finder, Keep Downloaded on the vault folder) rather than
  concluding they do not exist, and do not write meetings that might already be there.
- Never invent meeting content. If a source is empty or unintelligible, say so and rely on
  the others; if none has real content, skip the note rather than fabricate.
- Calendar wins for who/when. When recorder and calendar disagree, trust the calendar.
- Confirm before writing if the run would create a large batch (say, >10 notes) or if the
  date range is ambiguous.
