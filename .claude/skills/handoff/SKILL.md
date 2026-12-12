---
name: handoff
description: A savepoint ending the chat and handing off to the next with instructions, either to continue from exactly this point or to do specific tasks. Never blocks.
disable-model-invocation: true
---

Nothing in `/handoff` waits for the user: by the end of the turn that received it, the savepoint and the stamp are on disk.

1. Do steps 1 to 3 of `/savepoint`: `SAVEPOINT.md` rewritten and `TODO.md` swept. Anything in your context but not in the docs goes into a doc now: answer an open question from what you have read, or distill an exploration into a doc. Never stop to ask.

   - Then read your Letter. It carries the tone of the collaboration, and whatever your next instance needs that the other docs don't hold. It is not a record of days, a list of lessons, or tasks to do; those have their homes in the other docs. Ask whether an agent who woke with only this Letter would work with the user the way you do now. If something lasting is missing, or a line is no longer true, change that line. Often nothing needs to change. Keep it under about 500 words. If you have no Letter yet, write it.

2. Work through Loose ends, one by one, so that as few as possible carry over.

   - **Resolve** what you can yourself, now: answer it from what you have read, or do it if it is yours to do without asking.

   - **Move** a question that belongs to a plan into that plan.

   - **Drop** what is finished, what is about a settled thing, and what is too small to carry.

   - **Keep** one only if it really needs the user and cannot be handled now.

   - **Add** one if something significant from this session is unfinished and has no other home.

3. Stop any process you started, by its PID, and confirm with `ps` that it is gone, unless the user asked for it to keep running. Name anything left running, with its PID, in the stamp.

4. Then add a stamp between `# @NAME` and `# SAVEPOINT`: a quoted block, every line starting `>`, whose first line is `> ⭕ STAMP - from @NAME` with your own name, then a line holding only `>`, then a note that tells a future you who remembers nothing exactly how to start. Either it continues from this point: what we were doing, what is half-done, what was decided, what to do first. Decisions go in their docs before the block is written, never only in the block. Or it precisely describes the task or tasks for the next session, using what the user said in the message that ran the handoff. As long as it needs to be. Redundancy with the rest of the savepoint is fine. The next `/savepoint` deletes it.

5. Then report in a few lines: everything is on disk and the stamp is written, and what you did with the Loose ends: which you resolved and how, which moved and where, which you dropped, and each one that carries over, with a sentence saying what is not done. If anything needs the user's word before they close the chat, say how many, and bring them up one at a time. If their answer changes the stamp or the list, edit them.
