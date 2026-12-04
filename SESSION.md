# SESSION.md — Titan WFDC 2026 (Mayur)

## Figma
- File: "Titan WFDC 2026 – Mayur" — https://www.figma.com/design/Zau3ndHZgHmiwKSg1q48dw (fileKey `Zau3ndHZgHmiwKSg1q48dw`)
- Page: `Mayur – Titan WFDC 2026` (id 0:1)
- Frames:
  - `Mayur / Round 466 / Active` (2:2) — 466x466, radius 233, clip on, centre (233,233)
  - `Mayur / Round 466 / AOD` (2:3) — 466x466, radius 233, black frame fill
  - `Mayur / Square 368x448 / Active` (2:4) — radius 64, clip on, centre (184,224)

## Active frames — layers (bottom → top)
- `Background` — rect; peacock photo goes here (**as of round 2 still the grey #9A9A9A placeholder, no image fill in file**)
- Guide: round = `Guide / Inner circle` (r=200, hidden); square = `Guide / Safe area` (rect inset 20 → 328x408 at 20,20, radius 48, hidden, id 4:6)
- `Ring / Turquoise halo` — 360x376, #22E3C8 8px
- `Ring / Step-goal thread` — 64% arc of r=145 from 12 o'clock clockwise, #4FE6EE 5px round caps, drop-shadow glow #4FE6EE 60% blur 6 (ids 4:3 round, 4:5 square)
- `Time` — "10:08" Rozha One 74 #F5C766, centred, drop shadow x2 y3 blur4 #000 40%
- Complication groups (Inter Semi Bold 22 + 26px icons, #2A1405), centre distance from face centre:
  - Round: Date 164 (top), Steps 164 (bottom), Heart rate 158 (left), Battery 158 (right)
  - Square: Date 164, Steps 164, Heart rate 140, Battery 140

## AOD layers (2:3)
`Ring / Turquoise halo` 360x376 #0F5A48 2px · `Ring / Cobalt outline` r=145 #163F86 2px ·
`Ring / Step-goal thread` 64% r=145 #1D7F86 3px round caps · `Time` 10:08 Rozha One 74 #A8894A. Nothing else.

## Decisions
- Data safe limit r ≤ 185 (round); square = r ≤ 185 AND inside the inset-20 rounded safe rect.
- Left/right complications pulled in symmetrically (165 → 158 round, → 140 square) because Battery (47px wide) would exceed the limits at 165.

## Known issues / open
- Peacock photo not present in the file → ring radii (bronze 165, cobalt 145) taken from the brief, not verified against artwork.
- Halo stroke exceeds r=185 at top/bottom (outer edge 192 Active, 189 AOD) — decorative ring, flagged only.
- Square: halo extends past the safe rect left/right (x 0–368 vs 20–348).
- Round Active: `Complication / Battery` ("82%") overlaps the halo stroke on the right (box to x=415, halo stroke x 409–417).

## Next steps
- Place peacock photo on both `Background` layers; re-check ring radii and complication positions against it.
- Decide fix for Battery/halo overlap (e.g. move battery to ~150 or shrink halo).
