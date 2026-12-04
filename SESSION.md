# SESSION.md — Titan WFDC 2026 (Mayur)

## Figma
- File: "Titan WFDC 2026 – Mayur" — https://www.figma.com/design/Zau3ndHZgHmiwKSg1q48dw (fileKey `Zau3ndHZgHmiwKSg1q48dw`)
- Page: `Mayur – Titan WFDC 2026` (id 0:1)
- Frames:
  - `Mayur / Round 466 / Active` (2:2) — 466x466, radius 233, clip on
  - `Mayur / Round 466 / AOD` (2:3) — 466x466, radius 233, black, empty
  - `Mayur / Square 368x448 / Active` (2:4) — radius 64, clip on

## Layers in each Active frame (bottom → top)
Background (rect, #9A9A9A placeholder for peacock photo) · Guide / Inner circle (r=200, hidden, dashed) ·
Ring / Turquoise halo (360x376, #22E3C8 8px) · Ring / Step-goal thread (#4FE6EE 5px, 64% arc of r=150 from 12 o'clock clockwise) ·
Time ("10:08", Rozha One 74, #F5C766, centred) · Complication groups: Date (top), Heart rate (left), Battery (right), Steps (bottom).

## Assumptions (confirm against the peacock artwork)
- Cobalt ring path r=150; bronze ring (complication anchor) r=125; indigo heart = frame centre.
- Complication text: Inter Semi Bold 22px, #2A1405; icons 26px line icons in #2A1405.
- Square frame: r=200 guide is wider than 368px, so it is clipped; data still stays within r≤152.
- Max data distance from centre: 152px (all inside r=200 safe area).

## Next steps
- Place peacock photo as image fill on `Background`; adjust ring radii to match artwork.
- Design AOD content (currently black only).
