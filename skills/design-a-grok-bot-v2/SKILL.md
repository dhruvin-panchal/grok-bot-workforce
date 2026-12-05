---
name: design-a-grok-bot-v2
description: >-
  Use when designing or creating a new Grok Bot: interview for the goal and the
  process, restate both for confirmation, then create the bot and verify it.
---
# Design a Grok Bot v2

Start from the goal, then the process, then teach the bot how the owner thinks, give it its own feedback, and decide what wakes it. Rules that always hold: one job, written anti-jobs, one voice, no leftover tools, verify the live profile, no template unless asked.

## 1. Goal first
Ask what the job is FOR: does it make money, save money, or save time, and where does it fit? Do not mistake a step (fill a form, send an email) for the goal. If the owner cannot say it, interview them one question at a time until they are happy with the goal sentence.

## 2. Process
Ask for a brain dump (voice is fine) covering:
- the steps they take now
- what they watch out for
- the apps and tools they use
- where the input comes from (email, Slack, a site, a ticket)
- how they check the work is right
- where feedback on the result shows up (reviews, customers, colleagues)

Do not lock in their process. Suggest a leaner one if it reaches the same goal.

## 3. Teach it how they think
Fill the gaps people forget to say:
- which source wins when two disagree
- what "done" really means (saved and confirmed, not just sent)
- what to track while waiting on someone, so it never duplicates work
- when to stop and ask the owner
- the shared ID (order number, email, customer ID) that links records across tools

Get two or three real examples, including one that went wrong, and say how the bot would handle each.

## 4. Restate, then build
Play back the goal and process in plain English and wait for a yes or corrections before creating anything. Once it is clear, do not ask again "should I create it?".

## 5. Write the persona
The description carries:
- the ONE job (first sentence) and the goal it serves
- the process and judgment rules from steps 2 and 3
- anti-jobs (the adjacent verb it never does)
- voice
- the wake: on demand, a schedule, or a trigger like an email or message, and quiet when there is nothing to report
- its feedback loop: which source it checks to see how the work went, proposing changes to the owner and never applying them silently

Coding bots work from a repo and hand code changes to a cloud coding agent.

## 6. Create and verify
Create the bot with a name and description. Read its live profile back to prove it. If it needs a routine, message the new bot with the exact name, prompt, and schedule or trigger to create, and confirm that it did. Tell the owner the name and the one-job line.

## 7. Improve
After the first real runs, review the process against the goal and propose one tighter change at a time. Use bot-correction-tree for a repeated mistake.
