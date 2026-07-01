# Brand Jewellery — Demo Site

A single-page static demo website built by **ARO Solutions** for **Brand Jewellery**, a fine jewellery boutique in Amman, Jordan.

| Field | Value |
|---|---|
| **Business name** | Brand Jewellery |
| **Category** | Jewelry store |
| **Pitch type** | site |
| **Build date** | 2026-07-01 |
| **Demo URL** | https://aro-software.github.io/demo-brand-jewellery/ |

## About this build

Luxury boutique art direction: deep charcoal / near-black palette, warm gold & champagne gradients, ivory typography, Cormorant Garamond display paired with Jost sans, and gold hairline dividers. Mobile-first, single-page, fully self-contained (no backend).

### Sections
- **Hero** — CSS/SVG generated logotype, tagline, WhatsApp CTA, 5.0 Google trust badge
- **Atelier (about)** — brand story + craftsmanship credibility + stats
- **Collections & Services** — Rings · Necklaces · Bracelets · Bespoke Pieces
- **Gallery** — the 5 local photos in a tasteful grid with gentle zoom
- **Visit** — opening hours (today auto-highlighted) + lazy-loaded Google Maps iframe + directions button
- **Contact** — prominent WhatsApp CTA to the business number
- **Footer** — `Demo by ARO Solutions`, Arabic credibility line linking to aro.solutions, and Khalili Jewellery portfolio proof

### Contact data
- WhatsApp: https://wa.me/962799782003 (display +962 7 9978 2003)
- Address: Mahmoud Al Moussa Ubaydat, Amman, Jordan
- Hours: Mon–Thu 11:30 AM–8:30 PM · Fri Closed · Sat & Sun 11:30 AM–8:30 PM

### Assets
Local only, in `assets/`: `photo-1.jpg` (hero, `fetchpriority="high"`), `photo-2.jpg`–`photo-5.jpg` (gallery, `loading="lazy"` with width/height). No logo file — logotype is CSS/SVG generated.

### Technical
- Single `index.html`, all CSS/JS inline. Only external requests are Google Fonts.
- Motion via IntersectionObserver reveals, sticky condensing header, gentle hovers — all `transform`/`opacity`, all disabled under `prefers-reduced-motion: reduce`.
- Mobile-first from 375px, tap targets ≥ 44px, no horizontal scroll, fluid `clamp()` type.

---
Demo by ARO Solutions · https://aro.solutions
