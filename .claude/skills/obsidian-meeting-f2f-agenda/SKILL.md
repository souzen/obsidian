---
name: obsidian-meeting-f2f-agenda
description: Builds a proposed 1:1 agenda for a named person from vault context, using the f2f template. Triggers - "prepare f2f agenda", "przygotuj agendę na f2f", "agenda na spotkanie z @X".
---

# Prepare F2F Agenda

Builds a 1:1 agenda grounded in what the vault holds about the person (never generic management advice), then offers to save it as today's meeting note. Paths (People, Teams, work Projects, Journal, F2F template): "Vault paths" in CLAUDE.md.

## Step 1 — Resolve the person

Input is a handle (`@jpintera`) or a name. Handle → read `@handle.md` in the People dir. Name → match it case-insensitively against the People dir's file names. No match or several → ask the user to confirm the handle. An empty person note is fine.

## Step 2 — Gather context (in parallel)

- **2a Person note**: every open `- [ ]` item is a standing topic for this person.
- **2b Projects and teams**: `grep -rl` the handle (with and without `@`) over the work Projects dir and the Teams dir. A `~` file name marks a team; keep its slug. Read each match: the person's role (frontmatter), open Next Actions (especially ones tagged to them), unresolved Decisions, Issues and Questions.
- **2c Journal**: `grep -rl` the handle, the person's first name (older notes predate `[[@handle]]` links) and, for each team from 2b, its slug and `[[~slug]]`. Read the matches for past notes with this person, action items about them, and decisions or blockers touching them or their team.
- **2d Today's entry**: an existing `### <title> [[@handle]]` heading in today's journal, else the calendar (see "Journal meeting entries" in CLAUDE.md). Title and time become the target of Step 4. Content already under that heading is extra input for 2c.

## Step 3 — Build and present

Read the F2F template and use its four items verbatim (its own Polish labels), with the minutes scaled to the meeting length (the template's are for 30 minutes). Fill them:

- **Sukcesy, Feedback dla Ciebie, Feedback dla mnie**: open prompts, plus the template's standing prompts: `[[fwi-feedback-with-impact]]` as the framework under "Feedback dla Ciebie", and a request for 1x positive and 1x negative feedback under "Feedback dla mnie". Put a recent win under "Sukcesy" only when the vault clearly shows one.
- **Aktualne wyzwania**: everything from 2a–2c, which are the project and team items needing a decision or status check, plus unresolved issues, blockers and questions.

Format as checkboxes, not a numbered list, in chat and in the journal alike. Item headers are plain bullets with their minutes; every topic is an unchecked `- [ ]`, indented one level and followed by its source in brackets:

```
- Aktualne wyzwania (22 min)
	- [ ] Status [[cag-upgrade]] — decyzja OneWeb BE nt. backlogu wciąż otwarta (Next Actions)
```

Done when every topic from 2a–2c is on the agenda or knowingly dropped as resolved. Present it and save nothing yet. Nothing found for the person, or the template missing or restructured → say so, and present the bare four-item agenda (wins → challenges → feedback both ways).

## Step 4 — Offer to save

Ask: "Save this agenda as today's meeting note in the journal? (yes / no)". No → write nothing.

Yes:
- Take the meeting from 2d. No meeting found → create `### <name>` without a time.
- Insert the agenda under that heading per "Journal meeting entries" in CLAUDE.md, and link referenced projects after the heading (`### <title> [[@handle]] [[project-name]]`).
- Content already under the heading → show it next to the new agenda and ask: append, replace, or skip.
- Save with Edit (Write policy in CLAUDE.md) and confirm:

```
✅ Note saved:
📅 <Journal dir>/<YYYY-MM-DD>.md
📌 Meeting: <title> [[@handle]]
```
