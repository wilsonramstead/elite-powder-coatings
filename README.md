# Elite Powder Coatings — demo site

Demo marketing site built by Wilson Innovations for **Elite Powder Coatings**
(Plant City, FL). Single-page, self-contained (index.html + local assets),
runs from `file://`.

- **Trade:** Powder coating & media blasting (truck lift kits & suspension, wheels/rims,
  bicycle frames, motorcycle & auto parts, brackets/hardware; gloss, candy, metallic,
  satin, matte, textured finishes, color matching). Media blasting included honestly —
  confirmed by a real Google review.
- **Tier:** 2 — "Showpiece / Night Shift" system, recolored to a **cobalt / electric-blue
  + chrome** palette over a near-black canvas (living cobalt aurora + film grain). This
  palette is UNUSED by the five other powder siblings (dps=orange, diamond-shine=gold-chrome,
  classic-custom=red, dads=teal/red, zrt=lime, bp=candy-red).
- **Fonts:** Oswald (display) + Public Sans (body/UI) — assigned pair.
- **Phone:** (813) 422-4373 · tel:/sms: links + JSON-LD
- **Address:** 3509 FL-574, Plant City, FL 33563 (shown; drop-off / Maps link)
- **Rating shown:** 5.0 ★ · 18 Google reviews (≥4.4, so displayed) + aggregateRating JSON-LD
- **Hours:** Mon–Fri 8:30 AM–4:30 PM · Sat/Sun closed (real GBP hours, shown + JSON-LD)
- **Owner:** Rich (referenced factually in copy; no owner-personality section).
- Reviews are real Google reviews, first-name + last-initial (Carmen R., Pat R., Jorge G.,
  Donny M.). Trademark vehicle/brand names sanitized in copy: "Dodge Ram lift kit" → "truck
  lift kit"; "51-year-old Schwinn bicycle" → "51-year-old bicycle" (facts preserved, brands dropped).
- Shared rules: `noindex` demo meta, "Website by Wilson Innovations" footer, absolute og:
  URLs at https://wilsoninnovations.net/elite-powder-coatings/, og:image = hero. No invented
  facts (no email/license/founding year/pricing), no contact form, **no fixed bottom mobile
  call bar**, mobile header call CTA icon-only ≤600px flush right, brand ≤2 lines.

## Images (Unsplash — re-encoded ≤350KB, HTTP-200 verified, dedup-grep cleared)

0 own photos available, so stock is used with vigilance — **no trademark vehicles / brand
logos** (three otherwise-strong candidates were REJECTED after visual inspection: an ÖHLINS-
branded fork, a YAMAHA-badged engine, and a concrete-hydro-work shot that misrepresented
blasting). Global dedup grep run **immediately before download AND again before commit** over
`websites/*/index.html`, `websites/*/README.md`, and `templates/*/` — all IDs below unused.
Deliberately different subjects from the five powder siblings (no wheels-on-cars, no candy-red
show cars — this set is cobalt-toned process/prep/hard-parts detail).

| File | Unsplash ID | Subject / use |
|------|-------------|---------------|
| assets/hero_coat.jpg | photo-1674485190969-4347f72aad0e | electric-blue finish being sprayed on (hero / og:image) — sets the cobalt theme |
| assets/svc_blast.jpg | photo-1674117068691-034b4bf87bc2 | sparks flying as metal is cut/prepped (Media blasting & prep feature) |
| assets/svc_parts.jpg | photo-1669136048337-5daa3adef7b2 | B&W polished chrome coil-over/suspension detail (Wheels & hard parts feature) |

Stat band, "what we coat" chips, finishes lineup, divider pull-quote and CTA band are
CSS-only (dark gradient + cobalt radial glow / icons) — no photos.

## Verify
puppeteer-core + Edge, true 390px + 1440px + 1366px. Zero horizontal overflow at all widths.
Hero-stack (eyebrow → headline → sub → CTA pair → trust note + stat band) visible with no
scroll at 1440×900 and on 390px mobile. All motion gated behind `prefers-reduced-motion`.
