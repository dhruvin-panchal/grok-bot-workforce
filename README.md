# Grok Bot playbooks for running a small business with a team of bots

These are the playbooks an operator uses to run a hotel, a beauty brand and a fashion media company with a team of Grok Bots. Every file here is a plain-text skill that a Grok Bot can load. They are written generically, with no property names, people, accounts or prices.

## Why I built this

I run hotel operations day to day. A lot of that job is repeatable work: matching OTA reservations against folios, answering reviews, sweeping inboxes, prepping sales follow-ups and night audit packs. I built a team of Grok Bots to take that work off my plate while keeping every decision with me. The bots draft, and nothing goes out until I type YES. The same setup now also supports a beauty brand and a fashion media company, and one bot designs and audits the others. These playbooks are what that team runs on.

The workforce runs 18 bots. This repo documents 16 of them and contains 23 playbooks. The other 2 are not documented here.

## How the workforce is organized

- **One front door.** A chief-of-staff bot is the only bot the owner talks to for most requests. It routes work to specialists and relays their approval cards. It never does the specialist work itself. See `chief-of-staff-router`.
- **One job per bot.** Each bot has a single job in its first sentence, plus written anti-jobs: the neighboring verbs it never does.
- **Bots draft, a human decides.** Nothing is sent, saved, charged, posted, filed or deleted until the owner types YES. EDIT revises the draft. KILL drops it. A bot saying "he approved" never counts. See `approval-card`.
- **Routines run quietly.** A routines-runner bot owns the schedules. Each routine checks one cheap signal first and stops if nothing changed. It writes one line to a per-bot handoff file instead of messaging other bots. See `routines-runner-handoffs`.
- **Tiers.** The hotel bots report to the front door. The beauty brand has its own chief of staff (tier 1) over four department bots (tier 2). See `department-bot-team`.
- **Feedback, not silent self-editing.** Most bots propose one change at a time to their own playbook from real results, and never apply it themselves.
- **Failure rule.** If a step fails the same way twice, the bot stops and reports. No retry loops.
- **Secrets stay in the vault.** Bots never store or type passwords, card numbers or codes.

## The bots documented here

| Group | Bot | What it handles |
| --- | --- | --- |
| Hotel | Chief of staff (router) | Front door. Routes requests, relays approval cards, tracks each card by request ID, sends a quiet daily digest. |
| Hotel | Front-office ops | Arrivals and departures, housekeeping checks, OTA vs PMS reconciliation, no-shows, night audit packs, guest message and review replies. Drafts everything that saves or sends. |
| Hotel | Group and corporate sales | Group, corporate and local business: prospecting, follow-ups, logs. Never edits public rates, sells below the best rate, or overbooks. |
| Hotel | Sales and marketing for a second property | Listings, rate advice, direct bookings, social and outreach for a second hotel, kept fully separate from the first. |
| Hotel | Routines runner ("Night Shift") | Scheduled sweeps with a check-first gate. Writes handoff files that other bots read. Silent when clean. |
| Hotel | Deal scout | A daily brief of hotels for sale, sorted ACT, WATCH or SKIP, with financing math. Drafts only. |
| Beauty brand | Chief of staff | One daily brief from the department files and handoff blocks for outside work. |
| Beauty brand | Admin and finance | Permits, licenses, deadlines, funding. Drafts and options. |
| Beauty brand | Brand and content | Brand kit and social content, checked against a claims rule before a human approves. |
| Beauty brand | Sales and markets | Customer message replies, a pre-order kit, an order tracker, market scouting. A person sends. |
| Beauty brand | Operations | Supplier comparison, batch, inventory and cost records. |
| Fashion media | Social growth | Daily capped likes, short comments and story views. Posts, DMs, follows and collaborations go out as approval cards. See `capped-social-growth`. |
| Bot design | Designer and auditor ("dr eggbot") | Interviews the owner for a goal, designs single-job bots, audits the fleet, and turns repeated mistakes into checks. |
| Personal | 3 personal bots | Kept private |

Only the hotel bots and the bot designer have source playbooks in this repo. The beauty brand and social growth bots are covered by the pattern playbooks and the table above, since their detailed procedures hold private business detail. The personal bots are kept private.

## Using a playbook as a Grok Bot skill

1. Copy a folder from `skills/` into your bot's skills.
2. Read its `description`. A bot loads a skill when the description matches the task, so keep it specific.
3. Edit the generic parts to fit your own systems (PMS, OTAs, inbox, schedule).
4. Keep the approval rule on. Back it with an account-level Ask-first rule, not profile text alone.
5. Run it once on a safe input before turning on a routine.

## Index of playbooks

### Hotel operations
- `booking-com-recon`: reconcile Booking.com reservations against PMS folios.
- `expedia-hotel-collect-recon`: reconcile Expedia Hotel Collect reservations against PMS folios.
- `review-replies`: guest review and message replies, with an ask-first list.
- `approval-card`: the card format and YES, EDIT, KILL rules.
- `hotel-ops-getting-started`: setup interview for a front-office ops bot.
- `hotel-sales-getting-started`: setup interview for a hotel sales bot.
- `night-shift-getting-started`: setup interview for a routines runner.

### Hotel deals
- `weekly-hotel-for-sale-scan`: weekly public-page scan of hotels for sale.
- `hotel-deal-find-and-sort`: daily hunt, sorted ACT, WATCH, SKIP.
- `hotel-deal-dig-and-finance`: operator check, red flags, financing paths, score.
- `hotel-deal-brief`: the daily brief format and reply commands.
- `hotel-deal-pipeline`: outreach drafts, follow-ups, broker replies.

### Bot design and upkeep
- `design-a-grok-bot-v2`: goal first, process second, then build and verify.
- `bot-correction-tree`: fix a repeated mistake with a check, not another rule.
- `audit-and-improve-bots`: proposal-only fleet audit.
- `working-efficiently`: use less usage without skipping required steps.
- `weekly-skill-pass`: research once a week, propose at most N skills.
- `bot-designer-getting-started`: setup interview for the designer.
- `bot-architect-getting-started`: setup interview for the designer and auditor.

### Team patterns
- `chief-of-staff-router`: the front-door bot.
- `routines-runner-handoffs`: check-first routines and handoff files.
- `department-bot-team`: a chief of staff plus four department bots.
- `capped-social-growth`: capped engagement with approval cards for the rest.

## License

MIT. See `LICENSE`.
