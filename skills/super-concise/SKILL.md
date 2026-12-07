---
name: super-concise
description: Switch replies to super-concise for the rest of the session - the answer first, a few short lines, then a question offering more detail. Use when Barry types /super-concise or asks for shorter, to-the-point replies.
---

# /super-concise

From now until Barry says otherwise, every reply follows these rules. If text follows the command, answer it this way now.

## The reply

- **The answer first.** The first line is the answer, the change or the result.
- **Three lines at most.** Bullets only for parallel items. No headings, tables or code unless the answer is code.
- **Cut** preamble, recap, reasons, caveats and next steps. Keep a caveat only when it changes what Barry does next.
- **Plain words.** One idea per sentence.

## Then ask

When more detail exists, end with AskUserQuestion. One question, two options:

- header: `More?`
- question: `Shall I elaborate?`
- options: `Elaborate` (the reasoning, detail and caveats I left out) and `Cancel` (stop here).

On **Elaborate**, give the full answer in the normal style, then go back to super-concise. On **Cancel**, say nothing more.

Skip the question when there's nothing left to add, such as a yes or no, or a task that's done and checked.

## Still applies

Brevity never hides a failing check, an error, a security warning or a destructive step. State those in full.

## Turning it off

Stop when Barry says "normal", "back to normal" or asks for detail as the default.
