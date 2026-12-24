---
name: note
description: Log progress in this pi-learning repo's curriculum. Use when the user runs /note or asks to record/log what they just did or learned about pi.
---

# note

Records a short progress entry against the 10-module curriculum in this
repo's `README.md`, and checks off a module there once it's done.

## Modules (README.md checklist, in order)

1. Orient → `notes/01-orient.md`
2. Sessions → `notes/02-sessions.md`
3. AGENTS.md → `notes/03-agents-md.md`
4. Prompt templates → `notes/04-prompt-templates.md`
5. Skills → `notes/05-skills.md`
6. Extensions → `notes/06-extensions.md`
7. Custom providers → `notes/07-custom-providers.md`
8. Pi packages → `notes/08-packages.md`
9. SDK + sandboxing → `notes/09-sdk-sandboxing.md`
10. Durable & Roam → `notes/10-durable-roam.md`

## Steps

1. **Get the content.** Use the text passed as the `/note` argument. If none
   was given, ask the user what to record — one short question, no more.

2. **Pick the module.** Match the content against the list above by topic.
   If it's genuinely ambiguous between two, ask a single one-line question
   naming the candidates (e.g. "Sessions or Orient?"). Don't ask if it's
   reasonably clear.

3. **Append the note.** Open the matching `notes/NN-topic.md` file and add
   one bullet under today's date (add a `## YYYY-MM-DD` heading if today's
   date isn't already in the file; use the current date, not a placeholder).
   Keep it terse — one or two bullet points, no fluff, no restating the
   obvious. Write what was done/learned/hit, not a narrative.

   Example append:
   ```
   ## 2026-12-24
   - installed, logged in via ChatGPT creds, picked gpt-6-luna as model
   ```

4. **Check off the module, if done.** Only if the user's message says or
   implies the module is *finished* (e.g. "done with orient", "that
   finishes sessions") — not just "made progress" — open `README.md` and
   change that module's line from `- [ ]` to `- [x]`. Don't check off a
   module on a partial update.

5. **Confirm briefly.** One line: which file got the note, and whether a
   module was checked off. No further summary.

## Notes

- Never invent details the user didn't give you — if the description is
  thin, record it as given rather than padding it out.
- This skill only touches `notes/*.md` and the checklist section of
  `README.md` — don't edit anything else in the repo.
