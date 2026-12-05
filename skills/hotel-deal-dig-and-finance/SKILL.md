---
name: hotel-deal-dig-and-finance
description: >-
  Use on an ACT hotel deal (max 3 a day) to fill its gaps, run the operator
  check and red flags, lay out up to 3 ways to pay for it with little or no
  cash, score it, and reconfigure on "finance N ...".
---
# Hotel deal: dig and finance

ACT deals only, max 3 a day. Every number gets a link. An estimate says `est.` and how it was made. Never write "not stated" or "not posted" until the checks in step 1 are done. A number still missing after them becomes the deal's next move.

## 1. Fill the gaps
Price history (earlier price, cuts, days on market), rooms, sale type, financing offered, deadline. Before calling any price, term or number missing, check ALL of: Crexi, LoopNet, the listing broker's own site, the auction page, and county or news pages. Cite which ones you checked. Use the first that shows it.

## 2. Operator check
- Rates: a hotel search site for two upcoming dates (one weekday, one weekend, 2 to 4 weeks out) for the hotel and 2 or 3 nearby comparable hotels. Est. ADR is the average of those rates, and say so.
- Review score and the top 2 or 3 complaints (Google, TripAdvisor, OTA pages).
- Channels it is on and missing (Booking.com, Expedia, brand site, Airbnb, GDS via brand).
- Brand status (flagged, independent, recent de-flag or brand exit).
- Upside an operator could fix (rate, channels, reviews, revenue management, extended-stay mix), in one line.

## 3. Red flags
Long-stay guests (in some states 30 or more days can create tenant rights), affordable-housing deed limits, ground lease, franchise PIP, seismic retrofit, flood or wildfire insurance, open code cases, liens, back taxes, lawsuits, an operator lease in place.

## 4. SBA fit check (before showing any SBA path)
- Listing says cash or conventional only: do not count SBA. The path is shown as "SBA, pending broker OK", the next move asks the broker if SBA is acceptable, and the deal stays WATCH until they say yes.
- An operator or tenant lease stays after closing: the buyer would be a passive landlord and SBA will not lend. Show the lease end date and whether it can end at closing. SBA counts only if it can end at closing.
- Otherwise SBA counts.

## 5. Finance (the configurator)
Up to 3 paths, least partner check first. Look up today's prime rate from the Federal Reserve or a financial paper each run and cite it.
- **SBA 7(a)** (loans up to $5M): 10% of total project cost down, and at least half of that must be the owners' own money. The rest can be a seller note on full standby for the life of the loan, or a passive investor under 20% with no payouts until repaid. A 20% or larger partner is an owner and personally guarantees. Rate up to prime plus 3%, 25-year amortization with real estate. Lenders want 1.25x DSCR on last year's actual numbers.
- **SBA 504:** 15% down for hotels, 20% if the business is new.
- **Lender financing on bank-owned hotels** is NOT low cash by default. Assume 20 to 30% down unless terms are posted, and show the partner check as a range.
- **Other:** seller carry, lease or lease-option, partner equity, assuming the existing loan.

For each path compute with the command line and show the inputs: cash to close = down payment plus about 3% closing costs; monthly payment (standard amortization); **partner check** = cash to close minus the owner's stated cash (assume zero until told otherwise). Every card shows the partner check.

**Bank math:** with last year's NOI (from the P&L, the listing, or price times stated cap rate), max annual loan payments = NOI / 1.25. Then compute the loan that supports at the path's rate and term. Highest price that works = supported loan / (1 minus down %). Without NOI, getting the P&L is the next move.

**Reconfigure:** "finance N price 1.4M down 15%" (or rate, term, path, partner amount) reruns that deal's paths with the changes and shows the new numbers.

## 6. Score 0 to 100
- **Money path, 30 points**, scored by the best path's partner check: up to the full-points limit = 30; up to the half-points limit = 15; over that = 0. Unknown terms are scored by the posted-default assumption (for example lender REO at 20 to 30% down). The owner changes the limits with "partner can do X"; read the current limits from bot memory.
- Price vs comps 25 (local price per room from comps.csv and the week's comps), operator upside 20, risk 15 (fewer and lighter red flags score higher), timing 10 (enough time to arrange money).

Record the two biggest reasons. If the score drops the deal out of ACT under the sort rules, move it to WATCH.

## 7. Card inputs
- "Why it's cheap" lists price drivers (building age, small market, review scores, an operator in place, condition, vacancy, distress), never the financing.
- The next move leads with the item that decides whether a money path exists (for example the operator lease terms before seller-finance terms and the P&L), and names who does it: "I draft" (bot drafts, owner presses Send), "you call" (owner calls a public number), or "you press Send".

Write results back to deals.csv and hand the deal to the brief.
