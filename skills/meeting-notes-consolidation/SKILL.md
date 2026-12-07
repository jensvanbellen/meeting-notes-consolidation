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
   but Step 4's `event_id` key, file-name safety rules, and quoting of string values always
   apply, and new notes never get `notion_url` or other import-only keys.
3. **Read the config note** (ignore sections not named here):
   - `## Personal vault` (optional): first line is the folder name of a second vault next
     to the work vault, for private meetings. Optional lines `Work domain: <domain>`
     (default: the domain of your own address on the work calendar) and
     `Personal calendar: <calendar name or id>` feed the routing in Step 2.
   - `## Retry` (optional): ranges a source could not cover, one per line (Step 5). A
     date-only range covers whole days, end date included.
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
   meeting, honor that instead and ignore `## Retry`. Every `date` and file-name time in the
   vault is local time (the calendar's time zone); convert when a tool wants UTC.

## Step 1: Gather from every source

Pull candidate meetings from each recorder for the Step 0 window. Sources are additive: add
new recorders here as they appear; the reconciliation in Step 2 makes them interchangeable.

- **Granola** (MCP): `search_meetings` with explicit `from_date` / `to_date` (without them
  it covers only the last 7 days), then `get_meetings` (by id) for the notes. Granola's
  enhanced note is usually the **most reliable** written record. `get_meeting_transcript`
  needs a paid Granola plan: use it when the notes lack detail, and on a paid-plan error
  rely on `get_meetings`.
- **Gemini notes** (Google Drive MCP): `search_files` with a structured query like
  `title contains 'Notes by Gemini' and mimeType = 'application/vnd.google-apps.document'
  and modifiedTime > '<RFC3339>'` (the `mimeType` clause drops the shortcuts that duplicate
  each doc), then `read_file_content`. Title matching is fuzzy, so keep only docs whose
  title date (`YYYY/MM/DD HH:MM <TZ>`) falls in the window. A Gemini doc owned by the
  organizer may not show up in the search: also check the Drive attachments on each
  calendar event from Step 2. Gemini "not enough conversation in a supported language"
  means an empty note: skip it. Gemini 1:1 transcripts are often near-useless audio
  ("Yeah… yeah"), so use Gemini mainly for **attendees and titles**, not content.
- **Fathom** (MCP): `list_meetings` with `created_after` / `created_before` (UTC) and
  `include_summary: true`, then `get_meeting_transcript` if you need detail. The list has
  no start time, and bot-less captures are all titled "Impromptu Call", so match each
  recording to a meeting by its summary content (against Granola and the calendar), not
  by title. Fathom summaries are structured (good for action items and decisions) but
  carry **no reliable speaker labels** (a bot-less capture renders everyone as
  "Speaker 1"), so never attribute a quote, role, or decision to a named person from
  Fathom alone. Take names from Granola or the calendar.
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

- `list_events` over the window (`startTime` / `endTime` in local time, no UTC offset).
  Ignore lunches, focus and out-of-office blocks. **Calendar unavailable**
  (error, quota, not authorised) is not the same as "no matching event": write nothing for
  the range it could not read and record it in `## Retry` as a calendar gap.
- Match each recorder note to a calendar event by **date + time**: it matches when the
  recording starts between the event's start and end (recorders often start a few minutes
  late). Granola timestamps ≈ Gemini's `HH:MM <TZ>` in the doc title ≈ the gcal event. A
  block with no attendees and no real title ("Busy", a placeholder) is not a match: treat
  the meeting as ad hoc. Keep the event's id (for a recurring series, the instance id) for
  `event_id`.
- A calendar event with no recorder note gets no note.
- Take the **title, attendees, and real counterpart from the calendar event**, not the
  recorder.
- **Merge** all sources for the same meeting into one note: prefer Granola/Fathom for
  content, gcal for metadata, Gemini as a fallback for attendees/title. When sources
  disagree on a number, date, or decision, use the reading that fits the rest of the
  sources; if none clearly does, give both values in the note and flag it in the report.
- **Ad hoc / off-calendar meetings.** Not every meeting has a gcal event (impromptu calls,
  ad hoc Google Meets). With no matching event there is nothing to reconcile against: take
  attendees from the recorders, **treat the counterpart as unverified**, and say so in the
  source line. Its time is the earliest recorder start. A generic recorder title such as
  "Impromptu Call" says nothing: before calling a recording ad hoc, check that it is not
  the same meeting as another source's note. Recorder titles guess the counterpart from
  the audio and are often wrong: a note titled "with X" may name someone who was only
  *discussed*, not present. If the counterpart matters and no calendar event confirms it,
  **flag it to the user** instead of trusting the title.
- **Skip company-wide all-hands** (for example a weekly all-company kickoff): events
  invited through a company-wide group rather than named people. The company-wide invite
  delivers their Gemini notes whether or not you attended, and they hold none of your
  follow-ups. List them as skipped in the report; do not ask whether to
  add them.
- **Pick the vault.** Work is the default. Use the personal vault only when the meeting is
  clearly private: no attendee from the `Work domain` (or the event is on the
  `Personal calendar`), **and** the topic is private life (personal finance, housing, job
  search, health, family). An ad hoc meeting has no attendee list, so there the topic
  decides. A work meeting with a short personal aside stays in work. When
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
2. no `event_id` (migrated notes) and a frontmatter `date` equal to the meeting's local
   start: the calendar start, or for an ad hoc meeting the recorder start. Titles are
   never compared, and `date` wins over the file-name prefix if they differ.

An ad hoc meeting has no event, so for it only rule 2 applies, against every note; a note
within 15 minutes on the same topic also counts. Two different events in the same minute
are two notes. **If the meeting exists, skip it**: do not recreate, do not overwrite, and
do not backfill `event_id`. If it sits in the wrong vault (a private meeting in work),
report it rather than move it. Only update an existing note if the user explicitly asks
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
`notion_url`; the comments below explain the keys, do not copy them):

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
  If the event lists no attendees, say the time is verified and attendees are per
  recorders.
- Name attendees as the sources do. Someone whose name no source gives is named by role
  (e.g. "mortgage advisor"), never guessed.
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
  remove entries this run covered: the source was read without error for the whole range,
  even if it returned nothing new. Keep the heading when it is empty. A covered gap only
  adds meetings that no other source had; existing notes stay as they are.
- **`## Name normalizations`**: append any **new name normalizations** from Step 2 at the
  end of the section. Leave out mappings learned only from personal-vault meetings; list
  them in the report instead.

Then report to the user: which meetings were added (and to which vault), updated, or
skipped, or that nothing was new; meetings that might be personal; misfiled existing notes;
private meetings not written because the personal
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
  date range is ambiguous. With no one to answer (an unattended run), write nothing that
  needed the answer and list it in the report.
