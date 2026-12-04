---
name: handoff
description: A savepoint ending the chat and handing off to the next with instructions, either to continue from exactly this point or to do specific tasks. Never blocks.
disable-model-invocation: true
---

Nothing in `/handoff` waits for the user: by the end of the turn that received it, the savepoint and the stamp are on disk.

1. Run `/savepoint`, all but its report. Anything in your context but not in the docs goes into a doc now: answer an open question from what you have read, or distill an exploration into a doc. An open question only you know about becomes a Loose ends bullet. Never stop to ask.

2. Sort Loose ends. Drop a topic that closed, or that only records finished work. If a topic belongs to a TODO item, move its state into that item's doc, then drop it. Keep only topics with no other home.

3. Stop any process you started, by its PID, and confirm with `ps` that it is gone, unless the user asked for it to keep running. Name anything left running, with its PID, in the stamp.

4. Then add a stamp between `# @NAME` and `# SAVEPOINT`: a quoted block, every line starting `>`, whose first line is `> ⭕ STAMP - from @NAME` with your own name, then a line holding only `>`, then a note that tells a future you who remembers nothing exactly how to start. Either it continues from this point: what we were doing, what is half-done, what was decided, what to do first. Decisions go in their docs before the block is written, never only in the block. Or it precisely describes the task or tasks for the next session, using what the user said in the message that ran the handoff. As long as it needs to be. Redundancy with the rest of the savepoint is fine. The next `/savepoint` deletes it.

5. Then, with everything on disk, report: what you saved; which loose ends you dropped or moved, and where; which carry over, and any that should become a TODO; any dangling thing a few minutes could close; and any question only you know is open. If their answer changes the stamp or the list, edit them.
