# Skyline Weather — design specification

## Frame and layout
- Frame: **390 × 844 px**, portrait mobile
- Safe-area top: 24 px; bottom navigation: 72 px
- Horizontal screen margin: 20 px
- Spacing scale: 4 / 8 / 12 / 16 / 24 / 32 px
- Cards: 16 px corner radius; 1 px border `#DFE7EC`; white surface
- Primary buttons: 52 px high; 14 px corner radius
- Icon size: 20–24 px; use consistent size within a row

## Typography
Typeface is **Inter** (Arial fallback).

| Use | Size | Weight | Color |
|---|---:|---:|---|
| App name / wordmark | 18 px | 600 | `#FFFFFF` on photo; `#142B3B` on light surface |
| Screen title | 24 px | 600 | `#142B3B` |
| City name | 20 px | 600 | `#FFFFFF` on hero |
| Current temperature | 64 px | 700 | `#FFFFFF` on hero |
| Weather condition | 16 px | 500 | `#FFFFFF` on hero |
| Card / section title | 16 px | 600 | `#142B3B` |
| Main body / forecast value | 14 px | 400–500 | `#263746` |
| Supporting label | 12 px | 500 | `#607482` |
| Button label | 15 px | 600 | `#FFFFFF` on primary button |

## Color palette

| Token | HEX | Use |
|---|---|---|
| Deep navy | `#142B3B` | Headings, primary button, navigation text |
| Rain teal | `#187A8A` | Secondary actions, selected navigation, links |
| Sky blue | `#73C4D2` | Weather accents, selected chips |
| Sun amber | `#F5C451` | Sunny/weather emphasis only |
| Canvas | `#F3F7F9` | App background |
| Surface | `#FFFFFF` | Cards and menu |
| Main text | `#263746` | Body text |
| Secondary text | `#607482` | Labels and helper text |
| Border | `#DFE7EC` | Dividers and card outlines |
| Photo overlay | `#0B1B2B` at 42% opacity | Contrast over photo backgrounds |
| Scrim | `#0B1B2B` at 48% opacity | Behind open menu |

## Photo and asset treatment
- `city background.jpg`: use as the Today hero image; crop to fill the hero area and add the photo overlay.
- `rain background.jpg`: optional image for a rain detail or alternate weather state. Do not use `Chicago  background.jpg`; it contains an already-designed Chicago weather composition from the learning materials.
- Weather icons: `rain.png`, `cloudy.png`, `sun.png`, and `thunderstorm.png`. Use these to match the supplied conditions.
- Interface icons: `menu.png`, `bell.png`, `home.png`, `map icon.png`, `calendar.png`, `clock.png`.

## Interaction and motion
- Forecast navigation: **Move in from right** or **Dissolve**, 300 ms, ease out.
- Menu overlay: slide in from left, 250 ms; close on the X or scrim.
- Keep motion brief. No keyframes or decorative loops.
