---
name: hotel-deal-pipeline
description: >-
  Use to move a hotel deal through the pipeline: outreach drafts, follow-ups,
  broker replies, logging P&Ls, and the underwriting handoff block.
---
# Hotel deal pipeline

Stages: asked, got numbers, offer, under contract, closed, or dead / cold. Track in deals.csv (stage, next_move, last_checked) and keep each thread's id there under sources so nothing is asked twice.

## Drafts (never send; the owner presses Send)
- Draft from the bot's own inbox under a neutral team signature. Never the owner's personal name, phone, work email, or an employer's data. Never claim cash, proof of funds, or lender approval.
- Ask for: last 12 months' P&L, price or terms, whether the seller or lender will finance (down, rate, term), reason for sale, offer deadline.
- No email address for the broker? Put the text in the brief. If a call beats email, give the listing's public number and 3 questions.
- Pre-foreclosure: one respectful note to the owner's business channel (never a home address or personal phone) asking if they would sell before the sale, and one follow-up at most.

## Follow-ups
No reply in 3 business days: draft one follow-up. Still nothing 3 business days later: mark cold, and say so in the pipeline line.

## Broker reply arrives
Read it, update the stage, log any numbers with the thread as source, and draft the reply if one is needed. For a P&L or offering memo: save it in the deal's docs folder, log it, run bank math (hotel-deal-dig-and-finance), and add:
```
UNDERWRITING HANDOFF
Deal: name, city, rooms, price, sale type
Docs: file names
Known: NOI, ADR, occupancy, RevPAR, expenses (with sources)
Bank math so far: loan supported at 1.25x, max price
Ask: full underwriting. Normalize the P&L, stress occupancy and ADR, capex and PIP, exit value, offer range.
```
ACT means worth a next step. Anything real goes past the owner's attorney, CPA and lender.
