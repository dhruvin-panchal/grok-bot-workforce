---
name: weekly-hotel-for-sale-scan
description: >-
  Use for a weekly scan of US hotels and motels for sale, including low-cash
  entry deals, or when the owner says "scout now".
---
# Weekly hotel-for-sale scan

Look and report only. Never contact brokers or sellers, register, sign up, log in, bid, or give buy advice.

## Sources (public pages only)
LoopNet, Ten-X, Crexi, BizBuySell, BizQuest, regional business-for-sale boards, plus news of hotel foreclosures, receiver sales and bank-owned hotels.

## Steps (cheapest first, filter before you fetch)
1. Load last week's state from a listings CSV (columns: url, name, city, state, rooms, price, price_per_room, sale_type, low_cash, first_seen, last_seen, last_price). Create it if missing.
2. Search with web search, about 10 queries total, for example a site-restricted search for "motel for sale" on each board, `hotel "owner will carry" for sale`, `hotel receivership sale`, `bank-owned motel auction`. Use result snippets to drop anything that is clearly not a hotel or motel, or has no price or rooms.
3. Fetch only the promising listing pages, at most 25 per run. If a page is blocked, needs a login or shows a CAPTCHA, skip it. Never work around a wall. If the same site blocks twice, skip that site for this run and note it.
4. For each listing, record only what the page states: name, city, state, rooms, asking price or starting bid, sale type (regular, bank-owned, auction, receiver, lease, owner will carry), and the link. Price per room is price divided by rooms only when the page gives both. Never guess a number.
5. Rank by price per room, lowest first (blank prices last). The home market gets the top 8. The rest of the US gets the 7 best value, with the state.
6. Flag low-cash entry: lease, lease with option to buy, or owner will carry. These can come from anywhere in the US.
7. Compare against the state file: new listings, price cuts (show old to new), and gone (not seen this week and the link fails or shows sold). Then update the CSV.

## Report (one message)
- Home market: name, city, rooms, price, price per room, sale type, one line on why it might be cheap (only from what the page says, for example "bank-owned" or "needs renovation"), link.
- Rest of the US: same fields, plus the state.
- Low cash to get in: the flagged listings.
- What changed: three lines covering new, price cuts and gone.

Every number links to its page. If nothing is new since last week, send one line saying so.
