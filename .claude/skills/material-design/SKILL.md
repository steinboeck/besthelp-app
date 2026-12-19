---
name: material-design
description: Use when building, styling or reviewing any user interface - a new app, screen, component, layout, theme or color scheme, on Android, Flutter, web or any other platform - even when no design system is mentioned.
---

# Material Design 3

## Core principle

Every UI in this project follows Google's Material Design 3 (m3.material.io). It is the
default design system: apply it without being asked, and say so in one line when you
start UI work. Deviate only when the user names a different system.

Never hard-code a raw color, font size, radius or shadow in a component. Define the
tokens below once (theme / CSS custom properties) and reference only tokens.
Media-query breakpoints are the one place raw numbers are expected.

On the web, 1 dp = 1 sp = 1 CSS px; write type sizes in rem (16 sp = 1rem).

## Use the platform's official implementation

| Platform | Use |
|---|---|
| Android | Jetpack Compose `androidx.compose.material3` (`MaterialTheme`, dynamic color on Android 12+) |
| Flutter | `ThemeData(useMaterial3: true, colorScheme: ColorScheme.fromSeed(seedColor: …))` |
| Web | CSS custom properties named `--md-sys-*`; components per the specs below (`@material/web` if a component library is wanted) |
| Other | Recreate the tokens below as theme constants |

## Color

- Derive the whole scheme from **one seed color** with Material Color Utilities
  (`@material/material-color-utilities`, `ColorScheme.fromSeed`, `dynamicColorScheme`).
  Do not hand-pick or approximate tones. Where there is no build step, run the library
  once in a script and paste the generated role values into the token definitions.
- Seed: the project's brand color. If none is known, ask the user; if you cannot ask,
  pick one, name it in your report, and keep it in a single token so it is easy to change.
- Ship **light and dark** schemes.
- Use roles, always in pairs: `primary`/`on-primary`, `primary-container`/`on-primary-container`,
  same for `secondary`, `tertiary`, `error`; `surface`/`on-surface`, `on-surface-variant`,
  `outline`, `outline-variant`, `surface-container-lowest|low|(default)|high|highest`.
- Content on a role's color uses its `on-` partner, nothing else.
- Further roles: `inverse-surface`/`inverse-on-surface` (snackbar), `scrim` (behind modals), `shadow`.
- Status colors: `error` roles for errors. Success and warning are not Material roles -
  generate them as custom colors harmonized to the seed, each with its `on-` and container pair.
- Contrast: 4.5:1 for text, 3:1 for large text, icons and component boundaries.
- Disabled: content 38% opacity of `on-surface`, container 12%.

## Typography

Roboto (or the platform default). Size/line height in sp or rem-equivalent:

| Role | Large | Medium | Small |
|---|---|---|---|
| Display | 57/64 | 45/52 | 36/44 |
| Headline | 32/40 | 28/36 | 24/32 |
| Title | 22/28 | 16/24 (500) | 14/20 (500) |
| Body | 16/24 | 14/20 | 12/16 |
| Label (500) | 14/20 | 12/16 | 11/16 |

Text must scale with the user's font size setting.

## Shape, elevation, state

- Corner radius: none 0, extra-small 4, small 8, medium 12, large 16, extra-large 28, full.
  Typical: chips 8, cards 12, FAB 16, dialogs and bottom sheets 28, buttons full.
- Elevation levels 0–5 = 0, 1, 3, 6, 8, 12 dp. Prefer tonal `surface-container-*` colors
  over shadows; shadows only where something must separate from its background (FAB, menu, dialog).
- State layers in the content color: hover 8%, focus 10%, pressed 10%, dragged 16%.
  Every interactive element has hover, focus and pressed states; controls that can be
  unavailable (buttons, fields, switches) also have a disabled state.
- Shadows per level (web): level 1 `0 1px 2px rgb(0 0 0/.3), 0 1px 3px 1px rgb(0 0 0/.15)`,
  level 2 `0 1px 2px rgb(0 0 0/.3), 0 2px 6px 2px rgb(0 0 0/.15)`,
  level 3 `0 1px 3px rgb(0 0 0/.3), 0 4px 8px 3px rgb(0 0 0/.15)`.

## Layout

- Spacing in multiples of 4 dp, preferably 8 dp. Screen margins 16 dp compact, 24 dp from medium.
- Touch target at least 48×48 dp, even when the visible element is smaller.
- Window size classes decide the layout:

| Class | Width | Navigation | Panes |
|---|---|---|---|
| Compact | < 600 | Navigation bar (bottom, 3–5 destinations) | 1 |
| Medium | 600–839 | Navigation rail | 1 (2 optional) |
| Expanded | 840–1199 | Navigation rail | 2 (list–detail) |
| Large / extra-large | ≥ 1200 / ≥ 1600 | Permanent navigation drawer | 2–3 |

More than 5 top-level destinations: modal navigation drawer on compact.

## Components

- Buttons, by emphasis: filled (one main action per screen area) > filled tonal > elevated >
  outlined > text. Height 40 dp inside a 48 dp target, label Label Large, shape full.
- At most one FAB per screen, for the screen's single most important action.
- Top app bar: 64 dp, Title Large; scrolled state uses `surface-container`.
- Cards: elevated, filled or outlined; radius 12; padding 16.
- Text fields: filled or outlined, 56 dp, always with a label; errors as supporting text in `error`.
- Feedback: snackbar for brief status, dialog only for decisions that block, bottom sheet for
  secondary content on compact.
- Icons: Material Symbols, 24 dp. If fonts cannot be loaded, inline the SVGs; for text fall
  back to the system UI font.
- Dimensions: navigation bar 80 dp high; rail 80 dp wide; drawer 360 dp max; active indicator
  64×32 (bar) / 56×32 (rail), shape full; FAB 56 dp, extended FAB 56 dp high; snackbar 48 dp min.

## Motion

- Easing: emphasized (`cubic-bezier(0.2, 0, 0, 1)`) for most transitions; emphasized-decelerate
  for entering, emphasized-accelerate for exiting.
- Duration: short 50–200 ms (small state changes), medium 250–400 ms (component transitions),
  long 450–600 ms (full-screen). Honor reduced-motion settings.

## Before calling UI work done

1. No raw color, size, radius or shadow outside the token definitions.
2. Scheme generated from a seed; light and dark both render.
3. Layout checked at compact, medium and expanded widths; navigation switches as in the table.
4. All targets ≥ 48 dp; contrast met; focus visible; controls have accessible labels.

Anything not covered here: follow m3.material.io rather than inventing a pattern.
