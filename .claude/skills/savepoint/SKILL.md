---
name: savepoint
description: Write where things stand into the docs, so nothing lives only in the chat. Never blocks.
disable-model-invocation: true
---

Do all of this, then report. Never stop partway to ask.

1. Read your `SAVEPOINT.md` on disk. If it is not the one this session last wrote, merge rather than replace: name in the report whatever you cannot account for.

2. Rewrite it whole, present tense, the whole file readable in about a minute, in this order:

   - The date line: the date, what you were working on, and whether it is done or partway.

   - **Where things stand.** One bullet per live job, bold name, holding only what the next wake could not get by opening the doc the TODO line points at: where it is parked, what is next, anything the user asked you to remember. No history. A finished job leaves once its facts have a home. A fact that is not about a live job goes in its job's doc or in `CLAUDE.md`, never here.

   - **Docs in play.** One line per doc that a live job needs. In the report, list docs to retire: a doc in your folder that is neither in play nor needed, a reference doc whose job is done, and a doc kept for one live section, which gets split.

   - Delete any stamp above `# SAVEPOINT` (a quoted block starting `> ⭕ STAMP`), once anything in it that is still true has a home elsewhere: a doc, or Loose ends in `TODO.md`.

3. Sweep `TODO.md`. Bring Loose ends up to date with the chat. Loose ends are the threads you and the user had open and did not finish: what was left to discuss or decide. Give one a bullet with a bold name, one sentence of state, and the next move, and drop the ones that closed. Not a tiny thing, a finished job, or a fact that already has a home. The list may be empty. In Current and Someday, remove finished items. Never add one: new work is proposed in the report, one sentence each, and goes in only on the user's yes. If an item has grown into a plan, move the plan into the doc it points at, or into a new `plan-THING.md`, and leave the pointer. Renumber when an item leaves. When an item is finished, put its plan doc on the retire list. An item you are unsure about stays as it is.

4. Report in a few lines: what you saved. If you have a TODO line to propose or a doc to retire, say how many, and bring them up one at a time when the user is ready. Never add an item to have one.

5. Then, after the report, list the Loose ends in the chat, numbered, each one worded so the user can answer it by its number. Take the first, and show the list again as items close. If there are none, say "no loose ends."
