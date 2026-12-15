---
name: review-feedback
description: Decide accept, partly accept or push back on each reviewer comment before editing. Use when asked to address, answer or work through PR or code review comments.
---

Reviewer comments are suggestions, not orders. For each, decide accept,
partly accept or push back, after finding out why the code is that way
(commit messages, PR description, notes, or ask me). Label each with the
reviewer's comment number. If a comment undoes a deliberate choice, draft a
reply giving the reason instead. Check every push-back reason against the
code (does the alternative really change behavior or touch those files?);
drop a reason that doesn't hold, and change the verdict if none is left.
Wait for my go before editing.

Group the verdicts under three headings, in this order:

- `## OPEN`: needs my decision or an edit. Most important first: a behavior
  or correctness risk, then a comment that may block the PR, then style or
  naming. Add one line on why each sits there.
- `## WAITING for reviewer`: a reply is posted or drafted, or the reviewer
  was asked a question; say what the reply says.
- `## DONE`: fixed (commit hash), or resolved by the reviewer.

Then save that answer as the steps in `~/.claude/skills/save-answer/SKILL.md`
say, with the topic `review-feedback-<ticket>`. On later rounds (an edit
lands, a reply is posted, the reviewer answers), move the items between the
sections and update that same file, with a short line in chat, instead of
writing a new file.
