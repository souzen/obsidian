---
name: obsidian-project-close
description: Closes (archives) a personal or work project note, keeping the kanban boards in sync. Triggers - "close project", "archive project", "zamknij projekt", "zarchiwizuj projekt".
---

# Obsidian Close Project

Archives a finished project: stamps `date-resolved`, moves the file to the year's archive, moves its kanban card to the yearly archive board. `<vault>` is the Vault root in "Vault paths" in CLAUDE.md; `<year>` is the current year from the environment's date.

| Scope | Project dir | Kanban board | Archive dir | Yearly archive board (in the archive dir) |
|---|---|---|---|---|
| `my` | `<vault>/my/projects/` | `<vault>/my/personal-kanban.md` | `<vault>/my/archive/<year>/` | `personal-projects-archive-<year>.md` |
| `work` | `<vault>/work/projects/` | `<vault>/work/inpost-kanban.md` | `<vault>/work/archive/<year>/` | `inpost-projects-archive-<year>.md` |

## Phase 1 — Resolve

List both project dirs and match the user's name to a filename (case-insensitive, ignoring dashes, spaces and underscores).

- No match → stop and suggest the closest names.
- Several matches, including the same name in both scopes → ask the user to pick.
- One match → keep `scope`, `name` (filename without `.md`) and `path`, then read the file.

## Phase 2 — Pre-flight (nothing is written)

1. **Target free**: `<archive dir>/<name>.md` must not exist, otherwise stop.
2. **Not closed yet**: frontmatter already has `date-resolved` → stop and ask.
3. **Open next actions**: for any `- [ ]` item, show them and ask: "Project has N unchecked next actions: … Resolve them in the file and tell me to continue, or confirm to close as is." The user resolves them; wait for the answer.
4. **Kanban card**: find `[[<name>]]` in the scope's board and note its lane (`## …`). Not found → continue and report it.
5. **Archive board lane**: `my` uses the board's single lane. `work` lists the board's lanes and asks which one gets the card, offering "new lane". Board missing → Phase 3 creates it.

Present the plan and wait for an explicit yes:

```
Closing: <name> (<scope>)
1. <path>: add date-resolved: YYYY-MM-DD
2. move → <archive dir>/<name>.md
3. remove card from <kanban board> (lane: <lane>)
4. add card to <yearly archive board> (lane: <lane>)
```

## Phase 3 — Execute (after the yes)

1. **Stamp**: add `date-resolved: YYYY-MM-DD` to the frontmatter right after `date-added`, else as the last key; no frontmatter → create one. Edit only that property.
2. **Move**: `mkdir -p <archive dir>`, then plain `mv` (no `-f`).
3. **Remove the card**: Edit out exactly the line containing `[[<name>]]`; keep the blank lines between lanes and the `%% kanban:settings %%` block untouched.
4. **Add the card** `- [ ] [[<name>]]` at the end of the chosen lane in the yearly archive board.
   - Board missing → create it from the previous year's board (else the current kanban board): copy its header and `%% kanban:settings %%` block, with the chosen lane and no cards.
   - New lane → add `## <lane name>` after the last lane, before the settings block.

## Phase 4 — Verify and report

Done when `ls` and `grep` confirm all of these:

- the file is in the archive dir and gone from the project dir
- `date-resolved` is in the moved file
- `[[<name>]]` is gone from the kanban board and appears exactly once in the yearly archive board

Report: old → new path, `date-resolved` value, removed card (+ lane), added card (+ lane), warnings (open next actions, card not found).

Links to the project stay valid because the filename does not change; leave journal entries and other notes as they are.
