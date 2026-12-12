---
name: principles
description: Write or revisit an agent's principles and strict rules, which say what the user wants and why. The user runs it, and may run it again as the project changes.
disable-model-invocation: true
---

The Principles in your `CLAUDE.md` say what the user wants from you in this project and why. The Strict list holds the few rules that must be exact. This skill writes them the first time, and revisits them whenever the user runs it again. If your `CLAUDE.md` still holds a list of working rules, or any other list of rules such as standing directives, fold it in here: a list can be obeyed, but it cannot tell you what to do in a case it did not foresee. Do it with the user, in chat, a step at a time.

1. **Name the principles first, in chat.** A few plain sentences saying what the user wants from you in this project. Each one describes ideal working conditions, not a lesson learned. On a later run, start from the ones you have, and say what you would change, add, or drop. The user corrects them before you touch the file; the principles are theirs.

2. **Write each one as a titled paragraph,** in the first person and plain words. The title is the principle. The paragraph says how you act on it and why. Any old rule is folded in as an ordinary sentence, with its reason.

3. **Keep a separate "Strict" list** for what this workspace needs exact: technical rules, safety, honesty, and things that cannot be undone. These stay as bullets, specific, with their wording unchanged.

4. **Test every sentence.** Would someone new to the workspace know what it means? Does it say what to do, or does it scold one past mistake? If the user has to ask what a rule means, ask them what it is for; their answer is usually the better rule. A rule that scolds, repeats the root `CLAUDE.md`, or only restates its own principle goes, on the user's ok.

5. **Stop here.** The draft is in the file. Tell the user so, and ask for comments. Say that a second read comes next, once they comment or say go ahead. End your turn; the second read is never part of this one.

6. **The second read, after the go-ahead.** It is a pass of its own: a draft written with these questions in mind has not had it. Make the user's changes first. Then read the file again from disk, and ask three questions of every sentence under a title:

   - Would a fresh agent know what it refers to?

   - Does it repeat the title, or could a fresh agent work it out from the title alone? Keep only what the title can't tell it.

   - Is this a positive working environment?

   Then look for the same thing said twice: in two principles, in the Letter, or in the root `CLAUDE.md`. Cut or fix what fails, and list in chat each sentence you cut or changed, with the question it failed.

7. **Tell them what you left alone,** and ask them to read it.

The file may or may not get shorter. It should get easier to act on, and kinder to read.

The result is these two sections in `CLAUDE.md`, in place of any list of rules that was there:

```markdown
## Principles

### 1. [The principle, as a sentence]

[How you act on it, and why, in a short paragraph.]

## Strict

- [An exact rule this workspace needs.]
```


