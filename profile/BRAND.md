# NullKindLabs Brand Guide

Visual system for **NullKindLabs** — built around the **Concept A — Slashed Infinity** mark (`ø × ∞`) and informed by the surface restraint, hairline borders, atmospheric glows, and editorial typography documented in [Resend's DESIGN.md](https://github.com/voltagent/awesome-design-md/blob/main/design-md/resend/DESIGN.md).

## Mark Geometry

The symbol (`128 × 128` viewBox) preserves the canonical path from the public `NullKindLabs/.github` profile mark:

- **Infinity loop:** closed lemniscate path, stroke width `9.4`, round cap and join, masked cleanly along the slash crossing.
- **Cutout mask:** diagonal line `(45, 107) → (83, 21)`, stroke width `15.8`, round cap.
- **Slash:** diagonal line `(49, 98) → (79, 30)`, stroke width `8.8`, round cap, filled with the warm coral gradient.
- **Wordmark:** `NullKind` in bold geometric sans + `Labs` in regular muted ink, tight negative tracking.

## Palette Tokens

| Token | Hex | Role |
| :--- | :--- | :--- |
| Obsidian | `#08090B` | Primary dark canvas and light-surface mark ink |
| Surface Dark | `#0C0E12` | Subtle elevated card surface on dark canvas |
| Alabaster | `#F7F7F5` | Primary dark-surface ink and light canvas |
| Crimson | `#EB4058` | Slash gradient base (`0%`) |
| Warm Coral | `#FF654F` | Slash gradient mid (`50%`) and signature accent glow |
| Warm Glint | `#FFD59F` | Slash gradient top (`100%`) and highlight accent |

Use the warm coral ramp only for the slash, subtle hairline accents, and low-opacity radial atmospheric glows (`10%–20%`). Avoid drop shadows and large solid coral fills.

## Accessible Contrast (WCAG 2.1)

| Foreground | Background | Ratio | Rating | Usage |
| :--- | :--- | ---: | :--- | :--- |
| `#F7F7F5` | `#08090B` | 18.57:1 | AAA | Dark hero headline and loop |
| `#08090B` | `#F7F7F5` | 18.57:1 | AAA | Light hero headline and loop |
| `#C6C9D0` | `#08090B` | 12.02:1 | AAA | Dark body copy |
| `#4C525C` | `#F7F7F5` | 7.34:1 | AAA | Light body copy |
| `#989DA8` | `#08090B` | 7.22:1 | AAA | Dark metadata and labels |
| `#8E949E` | `#08090B` | 6.53:1 | AA | `Labs` wordmark suffix on dark |
| `#5F6570` | `#F7F7F5` | 5.47:1 | AA | `Labs` wordmark suffix on light |
| `#08090B` | `#FF654F` | 6.85:1 | AA | Dark text on coral pill |
| `#FFD59F` | `#08090B` | 14.48:1 | AAA | Warm metadata on dark |

Do not set small body text in `#FF654F` or `#FFD59F` on light backgrounds; use `#08090B` or `#4C525C` instead.

## Typography

- **Wordmark & UI:** system geometric sans (`-apple-system, BlinkMacSystemFont, "Segoe UI", "Inter", Helvetica, Arial, sans-serif`)
- **Editorial tagline:** classic serif (`"Iowan Old Style", "Palatino Linotype", Palatino, Georgia, "Noto Serif Display", serif`)
- **Metadata & tokens:** monospace (`ui-monospace, "SFMono-Regular", "SF Mono", Menlo, Consolas, monospace`)

## Clear Space & Minimum Sizes

- Keep at least `0.25×` mark height clear on all four sides.
- Standalone mark minimum: `20 px` (`mark-mono-white.svg` or `mark-mono-ink.svg` recommended below `24 px`).
- Horizontal lockup minimum: `120 px` wide.
- Do not rotate the slash, close the crossing gap, distort proportions, or substitute unverified colors on the gradient ramp.

## Assets

| File | Description |
| :--- | :--- |
| `assets/mark.svg` | Dark-surface Concept A mark |
| `assets/mark-light.svg` | Light-surface Concept A mark |
| `assets/mark-mono-white.svg` | Monochrome alabaster mark |
| `assets/mark-mono-ink.svg` | Monochrome obsidian mark |
| `assets/lockup-dark.svg` | Horizontal lockup for dark backgrounds |
| `assets/lockup-light.svg` | Horizontal lockup for light backgrounds |
| `assets/hero-dark.svg` | Dark README hero banner (`920 × 300`) |
| `assets/hero-light.svg` | Light README hero banner (`920 × 300`) |
| `assets/card-glim-dark.svg` / `light.svg` | Featured Glim project header card (`920 × 132`) |
| `assets/card-keyriven-dark.svg` / `light.svg` | Related Keyriven project header card (`920 × 132`) |
| `assets/divider-dark.svg` / `light.svg` | Hairline coral-fade section divider (`920 × 20`) |
| `assets/brand-sheet-dark.svg` / `light.svg` | Identity overview sheet (`920 × 444`) |
| `assets/avatar.svg` / `assets/avatar.png` | Square organization avatar (`512 × 512`) |

> Note: `assets/card-keyriven-*.svg` references the simple geometric icon of [Keyriven](https://github.com/prakhar-1005/keyriven) (MIT © 2026 Prakhar Pandey) strictly for displaying that related project alongside Glim; Keyriven is not owned by NullKindLabs.
