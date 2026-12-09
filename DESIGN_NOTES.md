# Design notes — Event Manager AI premium pass (9 Dec 2026)

Identity: electric night-city event radar. Deep indigo / near-black field, coral + amber signal accents, glass panels, grain + grid glow background built from own colours, Space Grotesk display type, dense first screen (hero + top-match strip + 3D landscape).

## References inspected (approach adapted, no assets/code copied)

1. One Page Love — Spatial festival: https://onepagelove.com/spatial
   - Inspected: dark festival one-pager, enormous letterforms, 3D distortion, dense programme layout.
   - Adapted: oversized display headline scale + dense programme feel on first screen. Not copied: monochrome letterform environment, layout, assets.
2. One Page Love — DistroNation: https://onepagelove.com/distronation
   - Inspected: dark music/event landing, typographic style, scroll effects.
   - Adapted: event-night typographic confidence, dark field with one hot accent family. Not copied: branding, typefaces, sections.
3. Land-book — dark landing gallery: https://land-book.com/design/landing-page?sort=featured&industry=design&colorSensitiveness=4.5&color=F8EFD4&type=software&style=dark-colors
   - Inspected: dark software landing patterns (Framer/Islands/Peggy etc. listings).
   - Adapted: product-first hero with proof/stats chips and layered panels. Not copied: any site's layout or assets.
4. dark.design — Twingate: https://www.dark.design/website/twingate
   - Inspected: dark software entry, confident minimal dark developer-tool aesthetic.
   - Adapted: restraint in chrome, near-black field letting content glow. Not copied: copy, layout, palette exactly.
5. Minimal Gallery design system summary: https://designmd.kutbay.art/s/minimal
   - Inspected: dark canvas that gets out of the way, grid rhythm, thin captions, colours pop on dark.
   - Adapted: dark canvas + grid texture background, small mono labels, content colour doing the talking. Not copied: gallery grid, achromatic palette.
6. Godly/Recent via LUMEN research summary: https://zenbin.org/p/lumen
   - Inspected: cosmic near-black, glassmorphism panels, ambient glow ellipses, warm cream on dark (sources cited there: godly.website Evervault/Twingate, land-book Stripe Sessions).
   - Adapted: glass-panel depth, soft coral/violet ambient glows behind content, warm off-white text. Not copied: lime accent, tokens, layout.

Background study: references use (a) near-black field with radial glow pools, (b) glass panels floating over glow, (c) grid/grain texture at low opacity. Rebuilt here from own colours: indigo field #070614, coral glow top-right, violet glow left, amber centre wash, SVG grain overlay, faint 72px grid masked to hero. No reference image/asset used.

## Palette
- Field: #070614 / #0a0722 deep indigo-near-black
- Glass: rgba(255,255,255,.03–.09) over indigo, border rgba(168,150,255,.28)
- Signal: coral #ff5a3c → amber #ffb03a gradient (primary actions, headline highlight, top matches)
- Support: teal #2ee6c8 (tags/register), pink #ff5d8f (paid), violet #8f7bff (data topic)
- Text: warm off-white #fff7ea, muted lavender #c9c2e8 (readable on field)

## 3D polish
Emissive bars (0.38, hover 1.15), exponential fog, ACES tone mapping, coral+amber point lights, glossy floor plane + mirrored bar reflections, date label sprites, amber/violet grid. Data mapping unchanged: x=date, height=match, colour=topic, outline=paid, footprint=seats, cap=registered, ghost=filtered.
