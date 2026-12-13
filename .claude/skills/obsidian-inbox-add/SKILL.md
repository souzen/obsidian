---
name: obsidian-inbox-add
description: Saves a file (PDF, DOCX, image) or an article URL to the vault inbox as a structured summary note. Triggers - "save to vault", "zapisz do vaulta".
---

# Obsidian: Save to Inbox

Capture, don't curate: land the item in the Inbox dir (see "Vault paths" in CLAUDE.md) as a short summary note. One note per item; a file and a URL given together are two notes.

## Steps

1. **Read** the item: a file with the matching reader (PDF, DOCX, image), a URL with WebFetch. Extract title, author, date, main topics.
2. **Write** the note (template below) to `<Inbox dir>/<slug>.md` with the Write tool.
   - Slug: lowercase title, spaces → hyphens, special characters removed, at most 60 characters (`team-topologies-key-concepts`). No clear title → slug from the main topic.
   - Slug already taken → add a numeric suffix; an existing file is never overwritten.
3. **Copy** (file input only) the original with `cp` to `<Inbox dir>/<slug>.<original-extension>`.
4. **Confirm.** Done when the note exists, plus the copy for a file input:

```
✅ Saved to Obsidian:
📄 <Inbox dir>/<slug>.md  ← summary
📎 <Inbox dir>/<slug>.<ext>  ← original file (file input only)
🏷️ Tags: #inbox #<tag1> #<tag2>
```

## Note template

```markdown
---
tags:
  - inbox
  - <tag2>
  - <tag3>
source: <URL, or original filename for an upload>
date-added: <YYYY-MM-DD>
---

# <Title>

## Summary

<3–5 sentences: what it is, its key argument or findings, why it matters>

## Key Points

- <4–7 bullets, one idea each, starting with a noun or verb>

## Details

<optional: quotes and technical details worth keeping>
```

- **Tags**: `inbox` first, then 2–4 lowercase-hyphenated tags. Reuse tags already used in the Inbox dir's frontmatter before inventing one; add `inpost` or `gokart` for work content.
- **Details**: omit it for content shorter than 3 paragraphs.
- **Language**: the source's language; mixed → English.

## Edge cases

- **URL not fetchable** (paywall, error): say so and ask the user to paste the text.
- **Copy fails**: keep the summary note and tell the user the original was not copied.
