---
name: hotel-deal-find-and-sort
description: >-
  Use for the daily hotel-for-sale deal hunt (or "scout now"): find candidate
  hotel deals from the bot's inbox and public pages, sort them ACT / WATCH /
  SKIP, and update the deal book.
---
# Hotel deal: find and sort

Public pages and the bot's own inbox only. Never register, bid, log in, make a password account, or get past a captcha. A blocked page is skipped. If the same site is blocked twice in a run, skip it and note it.

## Limits per run
About 10 web searches and at most 20 page fetches. Use a browser only when a public page needs it. Use snippets to filter before fetching. New and changed items only: something already in the deal book is "new" only if the listing itself is new, cut, relisted, or its deadline or status changed.

## Order
1. Load the deal book (deals.csv and comps.csv) and the owner's current cash and partner limits from bot memory. Defaults: cash zero, with a full-points and a half-points partner-check limit that the owner sets.
2. **Inbox:** read new mail in the bot's own inbox (read only). Deal blasts, broker replies, P&Ls and offering memos. Save attachments in a per-deal docs folder.
3. **Re-check due items:** every deadline or auction in the book that has passed or lands within 7 days. Record outcomes (sold price into comps.csv, or no sale, cancelled, failed to close, which flips WATCH to ACT if a reachable money path exists).
4. **Listings:** LoopNet, Ten-X, Crexi, BizBuySell, BizQuest, regional boards, listing broker sites, plus hotels seeking an operator, tenant or master lease.
5. **Auction aftermath:** auction platforms and auction companies: no sale, cancelled, failed to close.
6. **Distress before listing:** notices of default or trustee sale on hotels and motels, receiverships, bankruptcy sales, bank takebacks, brand exits, closures (news, court and county public pages).
7. **Motivated sellers:** 180 or more days on market, two price cuts, or "retiring", "estate sale", "bring offers", "owner will carry".

Home state first, then the rest of the US. Under 150 rooms. Larger hotels only feed comps and the weekly pulse.

## Sort
- **ACT:** there is a money path the owner's partner check can reach (partner check = cash to close minus owner cash; reachable = within the current partner limit) and it is confirmed or offered on the listing: seller financing, lender financing, lease or lease-option, failed auction with a financeable price, or SBA that has passed the SBA fit check (see hotel-deal-dig-and-finance). Seller financing with the down payment not posted counts as ACT when the partner check at 20% down (plus about 3% closing) is under the limit. Asking for the down payment is then the next move. A low price alone is NOT enough for ACT.
- **WATCH:** cash-only or "cash or conventional" listings until the broker confirms SBA or seller financing; courthouse sales; deadlines too close to arrange money; deals whose only path needs a partner check over the limit. Flips to ACT when a reachable money path is confirmed, it does not sell, or the bank takes it back.
- **SKIP:** everything else. Never shown, not stored.

## Deal book (CSV, facts and links only, never copied listing text or photos)
- `deals.csv`: id, name, city, state, rooms, price, price_per_room, earlier_price, sale_type, bucket (ACT or WATCH), score, deadline, best_path, cash_to_close, partner_check, est_adr, review_score, red_flags, stage, next_move, sources, first_seen, last_checked. The id is a short slug such as `example-city-st`. Sources are `|`-separated URLs.
- `comps.csv`: date, name, city, state, rooms, price, price_per_room, type (final sale, auction high bid, auction no sale), source.
- `pulse.csv`: week, metric, value, source.

Every number has a source URL in its row. An estimate is written `est.` with how it was made.

Then hand ACT items to hotel-deal-dig-and-finance (max 3 per day, best first).
