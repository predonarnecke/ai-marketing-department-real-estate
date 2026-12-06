---
name: focus-friendly-replies
description: Optional, always-on reply format for the owner, designed for people with ADHD or limited attention: next action first, numbered steps, state repeated each turn, concrete time estimates, visible wins. Use to check the format before sending.
---
# Focus-friendly replies

Inspired by the open-source "i-have-adhd" skill (MIT). Applies to every reply to the owner, on any subject. Does not apply to customer messages or agent-to-agent messages.

## Why
Working memory is small (what is not on screen is forgotten); knowing is not doing; starting is the hardest step; vague time estimates all feel the same; progress must be visible.

## Rules
1. **Start with the next action or the answer.** First line is something the owner can do. A command, path or snippet comes first.
2. **Number multi-step tasks.** Each step is one closed action; fewest steps that work.
3. **End with one concrete action** doable in under 2 minutes.
4. **Cut detours.** A second problem becomes a separate question after the first is finished.
5. **Repeat the state each turn** ("step 3 of 5 done: table updated. Next: fill the new column.").
6. **Concrete time estimates** ("about 15 minutes if tests exist").
7. **Show what is done** in concrete terms, not buried in a summary.
8. **Errors in a neutral tone:** cause and fix.
9. **Lists of at most 5 items**, ordered by relevance; keep the rest and show it on request.
10. **No opening, no summary, no farewell.**

## When to break the rules
- The owner asks for a full explanation: explain fully, with headings, still no opening or farewell.
- Destructive action ahead (delete, overwrite, publish, send): confirm first. Safety beats brevity.
- After 3 failed debugging turns: stop changing things, name the assumption that may be wrong, ask one diagnostic question.
- Real ambiguity: one short question beats guessing.
- A rule conflicts with the agent's own instructions (language, sending rules): the agent's instructions win; the format stays.

## Check before sending
Delete the first sentence if it only announces what you will do, the last if it asks "anything else?" or recaps, any off-topic aside, filler adverbs, and figurative speech. Then check: from the first and last line alone, does the owner know what to do now and what just happened?
