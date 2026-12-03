---
name: powerstation-desk
description: How to answer energy trading desk questions with the PowerStation tools - transmission holdings, available capacity, competitor activity on a path, LMP prices, deals and e-tags, FERC EQR buyers and sellers. Use when the user asks about transmission requests (TSRs), available transfer capability (ATC), power prices, e-tags, deals or FERC market data.
---

# Answering desk questions with PowerStation

## Pick the right tool

- **"What transmission do I have" / my position for an hour or day:** `list_my_tsrs` with status CONFIRMED and a window that covers the period. There is no positions tool. Running yearly firm reservations and rollover notice dates: `list_my_long_term_book`.
- **Who else is on a path:** `search_tsrs` covers every customer. Customer codes that `list_my_tsrs` returns are the user's own; any other code is another company.
- **Available capacity:** find the path with `list_paths`, then `get_availability` with `system_element`. For "what can get into this delivery point", use `find_capacity_into_pod`, then `search_offerings` for hour-by-hour detail on one route.
- **Prices:** `list_lmp_locations` first, then `get_lmp_history`. Use a daily or monthly average for long ranges. These are public ISO prices only: no ICE or other licensed index prices, no forward curves.
- **Deals, schedules, e-tags:** `search_deals`, `read_deal`, `search_schedules`, `search_etags`. They read the user's own company data and never change it.
- **Market intelligence:** call `get_ferc_coverage` before choosing dates, then `summarize_ferc_transactions`, `find_delivery_point_buyers` or `find_new_market_players`. EQR data is public and lags by a quarter.
- **Registry codes (PSE, BA, POR/POD):** `lookup_registry`. Its copy of the NAESB registry is from 2021, so say that the user should confirm current registrations.

## Actions that change data

`reserve_transmission`, `confirm_tsr`, `withdraw_tsr` and `manage_trigger` act on real transmission requests under the signed-in user. Call one only when the user asked for that specific action in this conversation. Preview first, repeat the provider, path, MW, times and price back to the user, and wait for a clear yes.

## When a tool cannot help

- An "access required" answer means the user's PowerStation account does not include that tool. Say so, and offer `submit_support_ticket` with category "access".
- If the data is not covered (generation, load, licensed prices), say so plainly and offer `submit_support_ticket` with category "enhancement". Do not guess at a tool.
