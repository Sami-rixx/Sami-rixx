# Profile visual assets

Original, lightweight SVG artwork for the Sami-rixx GitHub profile. The concept is **The Inevitable Form**: editorial identity type, architectural grids, orbital Möbius-inspired geometry and restrained technical labels.

## Palette

| Role | Colour |
|---|---|
| Primary brand blue | `#0A2463` |
| Deep background | `#080B12` |
| Secondary background | `#101725` |
| Gold emphasis | `#D8B65C` |
| Primary text | `#F2F4F8` |
| Secondary text | `#A5AFBF` |
| Muted borders | `#273248` |

Gold is reserved for small points of emphasis. No asset contains JavaScript, animation, `foreignObject`, external images, external stylesheets or network references. Font stacks use locally available DejaVu fonts first for deterministic validation, followed by common system fallbacks. Essential information is repeated as selectable Markdown text in the profile README.

## Files

| File | Dimensions | Purpose |
|---|---:|---|
| `hero.svg` | 1200 × 540 | Founder identity, original Möbius/orbital ribbon and positioning |
| `ecosystem.svg` | 720 × 1240 | Vertical, mobile-conscious Möbius Muse initiative diagram |
| `project-console.svg` | 800 × 400 | Four-layer **architecture direction**, not an implementation claim |
| `project-blueprint.svg` | 800 × 400 | Intake → GateChecker → Balancer flow; dashed Timetable Generator next stage |
| `project-inner-orbit.svg` | 800 × 400 | Original native-Android product schematic; **not a device screenshot** |
| `project-marketing-intelligence.svg` | 800 × 400 | Agent workflow terminating at human review; nothing auto-posts |
| `closing.svg` | 800 × 340 | Kenya-to-world closing statement and brand sign-off |

## Rendering contract

- Reference assets with repository-relative paths from `README.md`.
- GitHub supplies responsive image scaling; the README does not depend on custom CSS, JavaScript or external image hosts.
- SVG `<title>` and `<desc>` elements supplement the HTML image alt text.
- Project status is communicated in Markdown as well as artwork so a visual label is never the sole evidence statement.
