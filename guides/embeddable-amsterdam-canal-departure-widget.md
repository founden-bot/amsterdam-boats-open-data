# Free Embeddable Live Amsterdam Canal Cruise & Weather Departure Board

Hotels, hostels, Airbnb/short-stay hosts, travel blogs, and event organizers can embed a lightweight, live-updating Amsterdam canal weather and departure card on any webpage with zero API keys, zero cookies, and zero maintenance.

- **Interactive generator (QR code, printable reception card & HTML embed code):** https://amsterdamboats.co/for-hotels#embed-widget
- **Direct embed endpoint:** `https://amsterdamboats.co/embed/departures`

## Supported Parameters

| Parameter | Values | Description |
| --- | --- | --- |
| `mode` | `tonight`, `nye`, `private`, `combos` | Live tonight/Light Festival seats, 31 Dec NYE sailings, Q1 private/corporate charters (2 to 600 guests), or 5 indoor museum + heated boat combos |
| `lang` | `en`, `nl`, `de`, `fr`, `es`, `it` | Renders labels, weather advisory, and target pages in the chosen language |
| `src` | `<your-site-slug>` | Tags outbound clicks (`utm_source=embed&utm_medium=widget`) so referral counts can be tracked |

## Ready-to-Use HTML Embed Snippets

### Tonight's Heated Cruises & Live Canal Weather (English)
```html
<iframe src="https://amsterdamboats.co/embed/departures?mode=tonight&lang=en&src=guide" title="Amsterdam Boats live departures" width="100%" height="420" loading="lazy" style="border:0;border-radius:16px;max-width:580px;"></iframe>
```

### Private & Corporate Heated Boats (2 to 600 Guests, Q1 2027)
```html
<iframe src="https://amsterdamboats.co/embed/departures?mode=private&lang=en&src=corporate" title="Amsterdam private boats" width="100%" height="420" loading="lazy" style="border:0;border-radius:16px;max-width:580px;"></iframe>
```

### Indoor Museum + Heated Canal Cruise Combos (5 Attractions)
```html
<iframe src="https://amsterdamboats.co/embed/departures?mode=combos&lang=en&src=museums" title="Amsterdam museum and canal cruise combos" width="100%" height="480" loading="lazy" style="border:0;border-radius:16px;max-width:580px;"></iframe>
```

Powered by live MET Norway canal weather and operator booking calendars at https://amsterdamboats.co.
