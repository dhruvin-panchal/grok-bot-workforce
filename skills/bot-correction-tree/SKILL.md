---
name: bot-correction-tree
description: >-
  Use when a Grok Bot keeps making a mistake and you need to decide how to fix
  it so it cannot happen again, before adding another rule to its profile.
---
# Bot correction tree

Every correction becomes a check, not another line in the profile. Walk this in order and stop at the first yes. The cheapest, most trusted fix comes first.

1. **Redesign.** Can the job or routine change so the mistake cannot happen? For example, a routine that needs tools routines do not have gets rescoped to the tools it does have, or a risky step gets removed.
2. **Script check.** Can a small deterministic script catch it? Examples: a banned-word or regex scan, a format or required-fields check, dedupe by id. The bot runs the script before saving or sending, and a failure blocks the output. Test it with one planted bad case that must fail (use a real past mistake, word for word) and one clean case that must pass.
3. **Self-verify.** Can the bot catch it by checking its own output? Examples: required sections are present, a screenshot of the result, re-reading the item it sent. It gets one fix attempt, then reports.
4. **Written rule.** Use this only for a judgment call nothing above can catch. Write one clear line in the profile or a skill, not an essay.
5. **Human review.** This is the last resort. Say so plainly, because it puts the owner back in the loop.

No bandaids. Fix the root cause even when that is more invasive, because the next bot copies whatever pattern is already there.

When designing a new bot, give it a way to check its own output from day one.
