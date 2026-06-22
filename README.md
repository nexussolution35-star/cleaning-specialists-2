# The Cleaning Specialists — Website

A static marketing website for **The Cleaning Specialists** — professional cleaning &
hygiene services, trusted and recommended since 1978, serving Nelspruit (Mbombela),
the Highveld (Emalahleni) and the Winelands.

## How this site was built

Three reference inputs were combined:

| Source | Role | What was used |
| --- | --- | --- |
| **Website A** (`cn9-export`) | Conversion framework | The exact section sequence and conversion architecture — replicated, not simplified. |
| **Website B** (`thespecialists` rendered) | Visual reference | Typography, spacing, dark-navy hero, blue/green palette, card styling, stat counters, pill buttons, overlays and overall design language. |
| **Website C** (`thecleaningspecialists` rendered) | Asset + business reference | Logo, photography, branch contact details, services and approved copy. |

The result keeps **Website A's conversion architecture** while rendering everything in
**Website B's visual style**, populated with **Website C's brand assets and details**.

## Home page section sequence (Website A architecture)

1. Top bar + sticky header (logo, nav, Services dropdown, phone, "Get a Quote")
2. Hero + lead-capture quote form
3. Trust marquee
4. Stats / social proof
5. About — "We Are Specialists"
6. Services grid (8 services)
7. Our Commitment — "The Specialists Way"
8. Why Choose Us (checklist)
9. Process — "Four Steps, No Surprises"
10. Reviews / testimonials
11. Gallery — "Cleaning & Hygiene In Action"
12. Free Quotes / disinfecting offer
13. Owner-managed helpline strip
14. Blog teasers
15. FAQ accordion
16. Service areas (branches)
17. Final CTA + quote form
18. Footer

## Pages

```
index.html            Home (full conversion flow)
about.html            Company story, values, mission
services.html         Services overview (8 cards)
services/             8 service detail pages
  cleaning · hygiene · deep-cleaning · pre-occupational-cleaning
  gutter-cleaning · solar-panel-cleaning · surface-cleaning · fabric-material-cleaning
gallery.html          Filterable project gallery
service-areas.html    Nelspruit · Highveld · Winelands branches
quote.html            Free-quote lead-capture page
blog.html             Featured article + grid
contact.html          Branch directory + message form
```

## Assets

- `assets/styles.css` — full design system (brand tokens, components, responsive)
- `assets/app.js` — vanilla JS: dropdown, mobile drawer, FAQ accordion, gallery filter,
  smooth scroll, scroll-reveal, animated counters, form handling
- `assets/img/` — logo, photography and maps sourced from Website C

Fonts: **Poppins** (headings) + **Inter** (body) via Google Fonts.

## Interactivity

Forms currently call a placeholder handler (`alert`). **Replace the
`form[data-quote]` submit logic in `assets/app.js` with a real CRM / email
submission** before going live.

## Run locally

```bash
python -m http.server 8000
# open http://localhost:8000
```

## Brand

- Blue `#0a5cb0` · Green `#5aa90f` · Navy `#191245`
- Branches: Nelspruit 013 753 3502 · Highveld 013 245 0071
