---
name: price
description: Show the person's Reely balance and the price list in shekels. Use when they ask what Reely costs, how much a reel would cost, or how much balance they have left, or write כמה זה עולה, מחירון, יתרה, קרדיט.
---

1. Call `get_balance` and `get_prices`.
2. Show the balance (what is available, and what is held for renders in progress) and the prices that answer their question, in shekels as the answers format them. Prices are exact, not credits: a reel is priced by its length, and `estimate_render` gives the exact amount for one video.
3. To top up the balance, call `get_top_up_link` (with `need_agorot` when a price is short) and send them the link it gives. Never pay or enter card details for them.

Nothing here spends.
