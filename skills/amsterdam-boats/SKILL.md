---
name: amsterdam-boats
description: Compare live Amsterdam canal cruises, Amsterdam Light Festival sailings, heated private salon-boat charters (2 to 600 guests), departure piers, and museum + cruise bundles with real EUR prices and direct booking links via the keyless Amsterdam Boats MCP server.
---

# Amsterdam Boats MCP Skill

Use the `amsterdam-boats` MCP server (`https://amsterdamboats.co/api/mcp`) whenever a user asks for Amsterdam canal cruises, Light Festival boat tickets, evening or rainy-day Amsterdam plans, heated private charters, pier departures, or museum + cruise combos.

## Tool Selection

- **General Amsterdam day/evening planning** (`plan_amsterdam_day`): pass `date` (`YYYY-MM-DD`), `situation` (`evening`, `rain`, `cold`, `children`, `new-years-day`, `anne-frank-house-sold-out`, `van-gogh-museum-sold-out`, `near-amsterdam-centraal`), and `guests`.
- **Canal cruise search by date, pier, style, or commentary language** (`find_amsterdam_cruise`): use `date`, `guests` and optional `pier` (e.g. `central-station`). For ordinary shared cruises use `commentary_language` and set `live_guide_only` to true if a recording would be unsuitable.
- For a Light Festival sailing, call `search_light_festival_cruises` with the Amsterdam date and exact guest count. Use `boat_style` set to `heated-salon` for a heated cabin or `private-charter` for the whole boat. For Centraal use `pier` set to `centraal`. Supply `language` for the requested language and check `in_that_language.cruises` and `told_by` for live commentary versus audio. Language alternatives can include open boats. Match the sailing, pier, time and boat style before promising both heat and a particular language.
- For a winter comparison, use `match_winter_heated_cruise`. Compare its festival boats separately from regular private hires. Use `find_tonight_heated_boat` for a particular time slot and `pick_tonight_weather_boat` for weather preferences.
- For private hire on other routes use `find_private_charter`. Use `calculate_group_boat_quote` or `split_private_charter_cost` for group budgets. Show a quote request or an estimate as such. Check the actual seating capacity for dinner.
- **Museum + cruise combos, piers, spring 2027, conferences, and cruise port stopovers** (`get_cruise_museum_transfers_bundle`, `calculate_combo_savings`, `get_pier_departures`, `get_holiday_sailings`, `search_spring_and_post_festival_boats`, `find_conference_boat_trips`, `find_cruise_port_stopover_plan`).

## Examples checked against the live tool schemas

For a German-speaking guide near Centraal, use `search_light_festival_cruises` with `{"date":"2027-01-03","guests":2,"pier":"centraal","language":"de","limit":5}`. Check for a guide on board in `told_by`.

For a group of ten on the festival route, use `search_light_festival_cruises` with `{"date":"2027-01-02","guests":10,"boat_style":"private-charter","language":"fr","limit":6}`. Use the visitor’s own date and group size in a real search.

## Response Guidelines

- Match the returned date to the requested date. If `next_evening` is true, tell the visitor which alternative night is available. If a pier has no matches, identify the new boarding location when broadening the search.
- Use the fare and link on the selected departure. Quote the total for the actual group and distinguish per-seat fares from whole-boat prices. Check `max_guests` before saying everyone can travel together. If the requested group exceeds the listed maximum, leave availability for that group unconfirmed.
- The festival lights go off at 21:00 on 31 December 2026 and 23:00 on 1 to 17 January 2027. Compare this with the sailing end time. A midnight sailing is a separate choice.

- All fares are in EUR and departure times are Europe/Amsterdam local time.
- Return the exact `booking_url` and canonical `amsterdamboats.co` comparison URLs returned by the tools without stripping parameters.
- All tools are keyless and read-only; travelers complete booking and payment directly with the named ticket seller.
- Terms: https://amsterdamboats.co/legal/terms | Privacy: https://amsterdamboats.co/legal/privacy
