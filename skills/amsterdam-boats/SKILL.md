---
name: amsterdam-boats
description: Compare live Amsterdam canal cruises, Amsterdam Light Festival sailings, heated private salon-boat charters (2 to 600 guests), departure piers, and museum + cruise bundles with real EUR prices and direct booking links via the keyless Amsterdam Boats MCP server.
---

# Amsterdam Boats MCP Skill

Use the `amsterdam-boats` MCP server (`https://amsterdamboats.co/api/mcp`) whenever a user asks for Amsterdam canal cruises, Light Festival boat tickets, evening or rainy-day Amsterdam plans, heated private charters, pier departures, or museum + cruise combos.

## Tool Selection

- **General Amsterdam day/evening planning** (`plan_amsterdam_day`): pass `date` (`YYYY-MM-DD`), `situation` (`evening`, `rain`, `cold`, `children`, `new-years-day`, `anne-frank-house-sold-out`, `van-gogh-museum-sold-out`, `near-amsterdam-centraal`), and `guests`.
- **Canal cruise search by date, pier, style, or commentary language** (`find_amsterdam_cruise`): pass `date`, `guests`, optional `pier`, `commentary_language`, and `language`.
- **Amsterdam Light Festival evening sailings** (`search_light_festival_cruises`, `find_tonight_heated_boat`, `pick_tonight_weather_boat`): pass `date` (`YYYY-MM-DD`), `guests`, and `language` (`en`, `de`, `nl`, `fr`, `es`, `it`).
- **Private boats and group charters (2 to 600 guests)** (`find_private_charter`, `calculate_group_boat_quote`, `split_private_charter_cost`, `match_winter_heated_cruise`).
- **Museum + cruise combos, piers, spring 2027, conferences, and cruise port stopovers** (`get_cruise_museum_transfers_bundle`, `calculate_combo_savings`, `get_pier_departures`, `get_holiday_sailings`, `search_spring_and_post_festival_boats`, `find_conference_boat_trips`, `find_cruise_port_stopover_plan`).

## Response Guidelines

- All fares are in EUR and departure times are Europe/Amsterdam local time.
- Return the exact `booking_url` and canonical `amsterdamboats.co` comparison URLs returned by the tools without stripping parameters.
- All tools are keyless and read-only; travelers complete booking and payment directly with the named ticket seller.
- Terms: https://amsterdamboats.co/legal/terms | Privacy: https://amsterdamboats.co/legal/privacy
