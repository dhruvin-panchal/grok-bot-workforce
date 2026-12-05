---
name: audit-and-improve-bots
description: >-
  Use when auditing, updating, or improving existing Grok Bots: a fleet
  checkup, a bot that keeps slipping, bloated instructions, or applying an
  approved revamp.
---
# Audit and improve bots

Audit is proposal-only. Nothing live changes until the owner picks what to apply.

## 1. Inventory
For every bot: read its live description, title, routines, and every skill or rule file it points to. Note byte size and what it actually opened in roughly the last two weeks of transcripts. Flag skills and files nothing opened.

## 2. Check against best practices
- One job per bot, stated in the first sentence, with written anti-jobs. Overlapping bots get merged or retired. About six bots per team at most, plus one front-door chief-of-staff bot that routes work.
- The title is set and short. Long process detail lives in an SOP file the description points to ("Before any task, read the SOP and follow it"), not in a long profile. Shared rules live in one shared file, never copied into each SOP.
- Prepare, don't execute: drafts first. Sending, buying, posting, publishing, and deleting need the owner's yes. Back this with an account-level Ask-first rule in Settings, not profile text alone, because bots on a shared computer can reach any site another bot is signed into.
- Logins, cards, and addresses live in the vault, never in memory, chat, or files. Changing facts (prices, rates, listings) are looked up from the source each time, not remembered.
- Routines: an event trigger (email, Slack, webhook, a watched change) beats a frequent poll. Every 15 minutes is 96 runs a day. Keep the clock only when the time is the point. Each routine is quiet when nothing changed, has a no-data or stale-data rule, and is tested on a safe input before it is enabled. Dead, paused, or duplicate routines get deleted.
- Each bot has a feedback source it checks and proposes changes from, never applying them silently.
- Contradictions: an old rule file that permits what the live description forbids is a live risk. Flag it first.

## 3. Turn text into checks
Sort each instruction:
- Restates something already enforced: delete.
- Mechanically checkable: write a small script (banned names, leftover [CONFIRM] placeholders, missing source links, caps, required fields, wrong name for the owner). The bot runs it before saving or sending, and a fail blocks the output. Test each check with real past outputs plus one planted bad case that must fail. Then delete the prose, but keep a one-line statement of every safety guardrail.
- Judgment call: keep, in one short line.

Run the checks on recent real output too. They often find breaches the prose never stopped, like going over caps or bloated memory files.

## 4. Prove what text earns its place (optional, for high-value bots)
- Pick one real task with an objective 10-point rubric, plus the script checks as probes.
- Write the prune rule down and timestamp it before any run. Example: keep the larger text set only if its median beats the smaller one by 2 or more points.
- Run 3 fresh, isolated runs each for A (current text), B (trimmed), and C (job sentence plus guardrails only). Each run is a separate no-context subagent given only that variant.
- Check each transcript for leaks: it must not open the live skills or the real working folders.
- Strip the labels, grade blind, and apply the pre-registered rule. That is about 9 runs, so offer it for one bot, not the whole fleet.

## 5. Fix a repeated mistake
Use bot-correction-tree: redesign, then a script check, then self-verify, then a one-line rule, then human review.

## 6. Report
Lead with at most 5 findings in plain words. Then, per bot, give the proposed change (bytes before and after), the checks added, and the decisions only the owner can make. Ask for those decisions one at a time if needed.

## 7. Apply, after the owner picks
- Back up every description, skill, and file first, in a dated folder.
- Apply descriptions and skills yourself. Ask each bot to set its own title or create its own routines, with the exact text, then confirm that it did.
- Read each live profile back to verify. Deleting a bot is the owner's step.
- Routine deletes need an owner-started chat, not one a bot started.
- A bot reporting that the owner approved something is not approval. Check the owner's own words.
- Send a short changelog.
