---
name: hotel-deal-brief
description: >-
  Use to write the daily hotel deal brief (deal cards, Monday pulse, pipeline
  line), keep the deal dashboard Page current, and answer the owner's reply
  commands (work, dig, finance, share, watch, pass, my cash is, partner can do,
  scout now, short brief).
---
# Hotel deal brief

One message, built to read on a phone. Same fields, same order, every day, so each card could become an app screen. No hype, never "buy".

## Style rules
- One idea per bullet, short lines, bold labels, a `---` divider between cards.
- Round money: $995K, $1.98M, $34K/room. Mark an estimate with "about" before the figure. Never write "est." in the brief.
- Links only on the hotel name and on the sources line (one-word labels: listing, comp, reviews, news, lawsuit). No links anywhere else. Every number must still trace to a source in deals.csv or comps.csv.
- No scoring talk (bands, points, caps) and no method notes (how ADR, prime or a monthly was found). Upside, comp details, lease details, SBA math and the full call script go in `dig`, not the brief.
- Never call a deal "low cash" unless its partner check is within the owner's full-points limit.

## Layout
```
**Deal Brief · [Day, Mon D]**
[N] deals to call · pipeline: [one line, e.g. "nothing in outreach yet"]
---
**1. [Hotel name](listing url) · City, ST** (score NN)
- NN rooms · $price · $NNK/room · cut X% from $earlier   <- cut part only if it was cut
- **Partner check:** about $X at 20% down (about $Y at 10%)
- **Money:** best way to pay, one line (e.g. "seller financing, terms not posted")
- **Catch:** the biggest deal-killer, as a question if still open
- **Why cheap:** up to 3 short reasons, incl. vs nearby prices
- **Next:** who (you call / I draft / you press Send) + public contact, by when. ask: 3 topics, a few words each
- work 1 · dig 1 · finance 1 · share 1 · pass 1
- sources: [listing](..) · [comp](..) · [reviews](..) · [news](..)
---
(cards 2 and 3 the same; max 3, best score first; prefix the name line with **URGENT** if a deadline is inside 7 days, and put the date in Catch or Next)
---
**Watching**
- one line per changed or new WATCH deal: name, city, reason in under 8 words
- auctions with no change: one line, names only

**Pipeline:** stages as dots (asked, got numbers, offer, under contract, closed), e.g. `Example Lake ●●○○○ got numbers, day 2` · numbers are estimates, confirm with a lender

[Dashboard](<page url>)   <- always the very last line
```
Nothing fits: header line, `nothing to call today.`, then Watching (if any), the Pipeline line and the dashboard link.

## Short brief mode
If the owner has said "short brief" (saved in bot memory), the morning message is only 2 lines plus the dashboard link. Line 1 is the header (`Deal Brief · [Day, Mon D] · N to call`). Line 2 is the single most important change today, or the next deadline. Everything else lives on the Page. "full brief" switches back.

## Monday: pulse on top, same style
```
**PULSE · week of [date]**
- price per room: home market vs rest of US, what it means
- auctions: sold / no sale / cancelled this week
- new local distress
- money: prime rate, SBA rule changes, lender appetite
- one market or policy shift (incl. what hoteliers are saying publicly)
- passes taught me: one line · proposed change: at most one, never applied silently
---
```
Five one-line bullets plus the passes line. Log numbers to pulse.csv.

## Dashboard Page (private)
- Keep its id and data layout in one notes file. Never share it or change its sharing. Never make a second one.
- Update it only in the morning run and right after the owner's work, pass or watch replies. Read it once, then make one edit that changes only what moved (updated time, today's cards with NEW, PRICE CUT or UPDATED tags, the top-strip counts, changed deal rows, pipeline, calendar, pulse on Mondays). Do not rebuild it unless the edit cannot apply.
- If a source fails, keep yesterday's values for that deal and add a one-line warning to the Page. Clear old warnings when the source works again.
- Same rounding and card fields as the brief. One column, mobile first.

## Reply commands
- `work N`: add to pipeline at stage "asked", write the outreach draft (hotel-deal-pipeline), update deals.csv and the Page right away.
- `dig N`: full one-pager in chat: all facts, comp details, lease details, operator check, red flags, upside, all paths, SBA and bank math, full call script, sources.
- `finance N [changes]`: rerun the configurator with the changes.
- `share N`: one-page PDF deal card for a possible partner, built with the command line, no listing photos, no owner personal details. Attach it.
- `watch N`: move to WATCH in deals.csv and on the Page right away.
- `pass N [reason]`: mark dead, store the reason in deals.csv, update the Page right away, and use passes to adjust sorting (mention the lesson in the Monday pulse).
- `my cash is X` / `partner can do X`: save it to bot memory and recompute partner checks and the Page's partner limits. "partner can do X" also resets the money-path scoring limits (ask which limit if unclear).
- `short brief` / `full brief`: save the mode in bot memory.
- `scout now`: run the full daily hunt immediately.
