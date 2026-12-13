# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is an Obsidian vault + Claude Code skills configuration. The actual note content lives in `./vault/` (on disk, outside this git repo). Claude Code skills automate workflows that read and write to that vault.

## Way of Working

The vault follows a loose Capture → Organize → Distill → Express flow (CODE), each stage handled by different skills:

- **Capture** — raw input lands with minimal friction and no expectation of polish: `inbox/` (articles/PDFs via `obsidian-inbox-add`), `journal/YYYY-MM-DD.md` (meeting notes via `obsidian-journal-add`, daily tasks via `obsidian-journal-plan-my-day`). Mixed Polish/English and voice-dictation artifacts are expected here, not cleaned up yet.
- **Organize** — captured material is filed into the PARA structure (`work/`, `my/`): action items move out of the journal into the matching project file; completed/paused projects move to `archive/` via `obsidian-project-close` (people, teams, docs and journal files are archived manually).
- **Distill** — `obsidian-journal-review` moves the Decisions and Next Steps of journal entries tagged `#claude-review` into the linked project or person; `obsidian-project-outcomes-review` turns a project's raw next-actions into an outcomes-over-outputs framing and prunes stale/duplicate tasks; `obsidian-project-premortem-analysis` turns a project's failure modes into ranked risks and mitigations.
- **Express** — distilled context becomes something usable in a real conversation: `obsidian-meeting-f2f-agenda` and `obsidian-meeting-any-agenda` turn accumulated notes into a concrete meeting agenda.

Consistency in capturing and reviewing matters more than any single note being polished or perfectly filed — see `inbox/the-code-system-my-way.md`.

## Domains: work/ and my/

The vault has two domains: separate knowledge, identical rules.

| Domain | Scope |
|---|---|
| `work/` | Professional and engineering context: InPost / GoKart, teams, people, projects, architecture, SDLC and tooling notes. The owner is a software engineer, so technical knowledge lives here too. |
| `my/` | Personal space: family, firearms, mind & body, finance, books, cooking, hobbies. |

- **Knowledge stays separate**: a work-scoped skill (e.g. `obsidian-journal-plan-my-day`) reads only `work/`, and personal notes never appear in work artifacts. Skills that serve both (project review, premortem, close, journal review) take the domain from where the file lives. A name the user gives may be looked up in both domains (see "Find the project") only to resolve the file.
- **Rules are shared**: PARA layout, templates, name prefixes, links, write policy, tags, review tags and language below apply identically to both domains and are written once. Where something is domain-specific, the text says so.
- **Vault-level, shared by both**: `journal/` and `inbox/`.

## Vault structure

Both `work/` and `my/` are organised using the **PARA method** (Projects → Areas → Resources → Archive):

- **Projects** — active initiatives with a defined outcome and end date (one `.md` file per project)
- **Areas** — ongoing responsibilities without a fixed end (people, teams, domains)
- **Resources** — reference material, templates, guides
- **Archive** — completed or paused items

```
~/obsidian/vault/
├── todo.md                     # Loose personal to-do scratch list
├── journal/                    # Daily notes: YYYY-MM-DD.md (+ archive/, retro/)
├── inbox/                      # Incoming files, data files, clipped articles, PDFs, saved files and others
├── work/                       # PARA system — work and engineering context (InPost / GoKart)
│   ├── inpost-kanban.md        # Active project board (Doing / Backlog / Done)
│   ├── projects/               # P — one .md file per active project
│   ├── areas/
│   │   ├── _1_career/          # A — career
│   │   ├── _2_gokart/          # A — GoKart domain (systems `$name.md` under sc/)
│   │   ├── _3_global-tech/     # A — global tech: SDLC, incident management, dev metrics, GADRs
│   │   ├── _4_people/          # A — @name.md person notes
│   │   │   └── teams/          # A — team notes; subfolders per org grouping (gokart/, platform/, consumer/), plus top-level team files
│   │   └── _5_inpost/          # A — InPost company-wide (onboarding, hybrid working)
│   ├── resources/              # R — reference material, templates, PM docs (engineering-mgmt/, tools/)
│   └── archive/                # A(rchive) — <year>/, people/, <team-name>/
└── my/                         # PARA system — personal space (never used in work related stuff)
    ├── personal-kanban.md      # Personal project board
    ├── me.md                   # Personal index (father, engineer, firearms, mind&body, finance)
    ├── projects/               # P — personal active projects
    ├── areas/                  # A — life areas: engineer, father, finance, firearms, mind&body
    ├── resources/              # R — books, cook, interview notes
    └── archive/                # A(rchive) — <year>/ with a yearly archive board
```

## Vault paths

Single source of truth for locations. Skills use these absolute paths and never relative ones — the working directory is `~/obsidian` for launchd jobs and varies interactively.

| What | Domain | Path |
|---|---|---|
| Vault root | both | `/Users/lsosnicki/obsidian/vault` |
| Journal | both | `/Users/lsosnicki/obsidian/vault/journal/` |
| Inbox | both | `/Users/lsosnicki/obsidian/vault/inbox/` |
| Projects | work | `/Users/lsosnicki/obsidian/vault/work/projects/` |
| Projects | my | `/Users/lsosnicki/obsidian/vault/my/projects/` |
| People | work | `/Users/lsosnicki/obsidian/vault/work/areas/_4_people/` |
| Teams | work | `/Users/lsosnicki/obsidian/vault/work/areas/_4_people/teams/` (recurse into subfolders) |
| Templates | both (stored under work) | `/Users/lsosnicki/obsidian/vault/work/resources/tools/obsidian/templates/` |
| F2F template | work | `/Users/lsosnicki/obsidian/vault/work/resources/engineering-mgmt/feedback/przepis_na_f2f.md` |

## Skills (`.claude/skills/`)

These skills drive the main workflows. Each skill file is a detailed step-by-step spec that Claude must follow exactly:

| Skill | Trigger phrases | What it does |
|---|---|---|
| `obsidian-journal-add` | "add to journal", "meeting notes", "save to Obsidian" | Appends a meeting note to `journal/YYYY-MM-DD.md` (journal only — never writes to project files) |
| `obsidian-journal-import-wispr` | "import wispr notes", "add new wispr notes to journal", "sync wispr" | Fetches finalized Wispr Flow notes, skips already imported ones, and runs `obsidian-journal-add` for each (asks only before creating a new entry) |
| `obsidian-journal-plan-my-day` | "plan my day", "what's on my agenda" | Builds today's journal file's Meetings section from the calendar |
| `obsidian-journal-review` | "review journal", "przejrzyj dziennik" | For journal entries tagged `#claude-review`: the first link decides — a project gets Decisions in its Log and Next Steps in its Next Actions, a person (f2f) gets them in Log and Talking points; then retags `#claude-reviewed` |
| `obsidian-project-outcomes-review` | "review project", "sprawdź projekt", "przejrzyj projekt", "wygeneruj outcome dla projektu" | Reviews a project file for language quality, outcomes quality, and next-actions relevance |
| `obsidian-project-premortem-analysis` | "premortem", "zrób premortem", "what could go wrong with project X" | Imagines the project failed, ranks the failure reasons, saves a `### Premortem` table with mitigations in the project's Log |
| `obsidian-project-close` | "close project", "zamknij projekt", "zarchiwizuj projekt" | Stamps `date-resolved`, moves the project to `archive/<year>/`, moves its kanban card to the yearly archive board |
| `obsidian-inbox-add` | "save to vault", "zapisz do vaulta" | Summarises a PDF/URL and writes a structured note to `inbox/` |
| `obsidian-meeting-f2f-agenda` | "prepare f2f agenda", "przygotuj agendę na f2f", "agenda na spotkanie z @X" | Builds a proposed 1:1 agenda for a person from vault context (projects, teams, journal); offers to save as today's meeting note |
| `obsidian-meeting-any-agenda` | "prepare meeting agenda", "przygotuj agendę na spotkanie", "agenda na spotkanie o <project>" | Builds a proposed agenda for a project-related meeting from the project's own Outcomes/Next Actions/Decisions; offers to save as today's meeting note |

## Templates

`vault/work/resources/tools/obsidian/templates/` holds the latest templates for new notes: `daily.md` (journal), `project.md`, `@person.md` and `~team.md`. The other files in that folder are older period notes (weekly, monthly, quarterly, yearly).

- **`project.md`** — frontmatter (`tags`, `date-added`), then `## Outcomes`, `## Next Actions`, `## Resources`, `## Log %% fold %%` (Decisions, Questions, Issues, Messages)
- **`@person.md`** — `## Talking points` (checkboxes to raise with the person), `## Log %% fold %%` (Decisions, Questions, Issues, Messages)
- **`~team.md`** — frontmatter (`EM`, `PM`, `members`), then `## Log %% fold %%` (Decisions, Questions, Issues, Messages)

Existing notes may predate a template (e.g. person notes use `### Talking points`), so skills match headings by keyword, not by fixed level.

## Journal file format

Daily notes follow this structure (populated by the `obsidian-journal-plan-my-day` skill using the template at `vault/work/resources/tools/obsidian/templates/daily.md`):

```markdown
## Meetings           # ### Title [[project-link]] subsections
                       # format: ### Meeting Title (HH:MM–HH:MM)

## Journal %% fold %% # fold-wrapper heading; no content of its own
### Notes              # narrative notes about the day
### Reflections        # random reflections
```

## Journal meeting entries

Shared rules for any skill that attaches a note or agenda to a meeting in today's journal:

- **Find the meeting** (Outlook calendar, `mcp__claude_ai_Microsoft_365__outlook_calendar_search`): match by title keywords on the target day; else by approximate time (±30 min); else the meeting that ended latest before now. If today's journal already has a matching `### <title>` heading, use it instead. Keep title and `HH:MM–HH:MM`; never save participants.
- **Find the project**: look in `work/projects/` first (`ls`), then in `my/projects/` only if there is no match. Match the name case-insensitively, ignoring dashes/spaces. One match → use it; more than one → ask the user; none in either folder → the calling skill decides.
- **Insert the entry**: existing `### <title>` heading → insert under it; `## Meetings` exists but no such heading → append `### <title> (HH:MM–HH:MM) [[links]]` at the end of that section; no `## Meetings` section → append the section at the end of the file.

## Working rules

- **Write policy**: change an existing vault file in place with the Edit tool, one targeted edit per change, so unrelated lines (invisible characters, trailing spaces) stay byte-identical. Use Write only to create a new file.
- **Unattended runs** (launchd, `claude -p`): never ask a question. Skip what would need an answer, and list it in the final report.
- **Skill output language**: prompts, confirmations, reports and agenda labels written by a skill are English. The note content keeps its own language per section (see Language below). Trigger phrases in skill descriptions stay bilingual.
- **Handles**: a person's handle is the file name in `_4_people/` (`@bszymanska-olbrys.md` → `@bszymanska-olbrys`). Only when no file exists is it built as `@flastname` (see `obsidian-journal-add`).

## Glossary

- **Entry** — a `###` meeting heading in a journal file with everything below it.
- **Next Steps** — checkbox action points inside a journal entry. `obsidian-journal-review` moves them out of the journal.
- **Next Actions** — the `## Next Actions` list of a project file (destination of a project entry's Next Steps).
- **Talking points** — the `## Talking points` list of a person file (destination of an f2f entry's Next Steps).
- **Log** — the `## Log %% fold %%` section of a project, person or team: Decisions, Questions, Issues, Messages.
- **f2f** — a 1:1 meeting whose heading's first link is `[[@handle]]`.

## Key conventions

- **Project links**: `[[project-name]]` in headings — the name is the project filename without `.md`
- **Note name prefixes** identify the note type, wherever the file sits: `@` person (`@handle.md`), `~` team (`~slug.md`), `$` system (`$name.md`, linked as `[[$name]]`). Projects have no prefix.
- **People links**: `[[@handle]]` — handle = file name under `work/areas/_4_people/`
- **Team links**: `[[~team-slug]]` — team notes are named `~<slug>.md` under `work/areas/_4_people/teams/` (recurse into subfolders). The `~` prefix, not the subfolder, is what identifies a team note.
- **System links**: `[[$name]]` — system notes are named `$<name>.md` (e.g. `work/areas/_2_gokart/sc/$feeder.md`). The `$` prefix, not the folder, is what identifies a system note.
- **Person notes**: follow `templates/@person.md` — `Talking points` (running task checkboxes about things to raise/follow up with that person; `obsidian-journal-review` appends f2f Next Steps here) and `Log`, plus inline `[[...]]` links to teams/projects. Older notes may be empty or have a loose `### Goals` section. Don't impose frontmatter that isn't already there.
- **Action items**: saved to the matching project file, not left in the journal
- **Language**: notes are mixed Polish/English; detect per-section, never translate
- **Meeting titles**: strip time patterns (`HH:MM`, `HH:MM–HH:MM`) before using as headings
- **Kanban**: a project is a card `- [ ] [[project-name]]` in a lane of `work/inpost-kanban.md` or `my/personal-kanban.md`. Closing a project (`obsidian-project-close`) moves its card to the yearly archive board.
- **`#claude-review` / `#claude-reviewed` tags**: `#claude-review` on a meeting heading in the journal queues that entry for `obsidian-journal-review`; after processing it becomes `#claude-reviewed` and is never processed again
- **Archive**: projects are archived by `obsidian-project-close` into `archive/<year>/`, with the yearly board `<inpost|personal>-projects-archive-<year>.md`. Everything else is manual: inactive people → `archive/people/`; team-specific docs → `archive/<team-name>/`. Journal archive is flat (`journal/archive/YYYY-MM-DD.md`, no year subfolder) — inconsistent with the others but that's the real state.
- **Tags live in two places**: personal project files often tag via frontmatter (`tags:\n  - firearms`), while kanban boards mix in inline `#hashtag` text on the same line as the item. A tag-based search/analysis must check both — grepping only for `#hashtag` will silently miss frontmatter-tagged files.
- **Voice-dictated meeting notes can be garbled**: raw dictated text occasionally mis-transcribes meeting titles, acronyms, or proper nouns (e.g. a meeting title heard as unrelated words, or a topic word garbled into something that looks like a real acronym). When the dictated content doesn't cleanly match the calendar event or vault content, flag the mismatch to the user instead of silently guessing.

## Automation

Scheduled tasks are launchd jobs. The plists in `launchd/` are the **source of truth** — edit them there, never in `~/Library/LaunchAgents/`.

- `launchd/com.lsosnicki.obsidian-plan-my-day.plist` — runs `claude -p "First run skill obsidian-journal-review, then run skill obsidian-journal-plan-my-day."` Mon–Fri (currently 08:00). Log: `~/Library/Logs/obsidian-plan-my-day.log`
- `launchd/com.lsosnicki.obsidian-import-wispr.plist` — runs `obsidian-journal-import-wispr` unattended Mon–Fri every 30 minutes at :00 and :30, 10:00–17:00 (skips notes that would need a new journal entry). Log: `~/Library/Logs/obsidian-import-wispr.log`
- `launchd/com.lsosnicki.obsidian-review-journal.plist` — runs `obsidian-journal-review` unattended Mon–Fri every 30 minutes at :15 and :45, 10:15–17:15 (offset from the import job so the two never run at the same time). Log: `~/Library/Logs/obsidian-review-journal.log`
- After editing a plist, deploy it: `launchctl unload ~/Library/LaunchAgents/<name>.plist; cp launchd/<name>.plist ~/Library/LaunchAgents/ && launchctl load ~/Library/LaunchAgents/<name>.plist`

## MCP integrations

- **Microsoft 365** — calendar and email search, tool names `mcp__claude_ai_Microsoft_365__outlook_calendar_search` and `mcp__claude_ai_Microsoft_365__outlook_email_search` (pre-approved in `settings.local.json`)
- **PDF Viewer** — read PDFs for inbox summarisation

Vault files themselves are read/written with the built-in Read/Write/Edit tools and Bash (`ls`, `cp`) — there is no "Filesystem" MCP server. Skill files should reference these, not `Filesystem:*` tool calls.
