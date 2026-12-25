---
name: m3-expressive-bento
description: Use when designing or building warm, dark-mode bento UIs, Material 3 Expressive interfaces, Android Views/Canvas dashboards, or launcher widgets that need borderless tonal depth, tri-tonal pastel blocking, and spring motion.
license: MIT
---

# M3 Expressive Bento

A warm, tactile, flagship dark-mode design system inspired by Google Material 3 Expressive (2025–2026). It replaces clinical flat dark modes and harsh outlines with **borderless obsidian-plum tonal surfaces, tri-tonal pastel semantic blocking, oversized squircle-to-pill shape contrast, `Outfit` + `Inter` typography, and damped spring physics**.

## Five Non-Negotiable Laws

1. **Borderless Tonal Depth:** Build hierarchy strictly through obsidian-plum surface steps (`#141218` → `#211F26` → `#2B2930`) and tonal pastel fills. **Never** put `1dp`/`1px` hairline strokes or drop shadows (`elevation = 0`) on bento cards or floating capsules.
2. **Tri-Tonal Semantic Blocking:** Assign distinct product domains to three harmonious pastel roles (**Lavender** = primary/control, **Mint** = power/health/online, **Amber** = ambient/schedule/secondary) so users parse modules in milliseconds.
3. **Expressive Shape Contrast:** Pair oversized `28–32dp` bento squircles with `999dp` full-capsule pills and `16dp` icon badges. Never use sharp `4–10dp` corners or uniform `20dp` cards.
4. **Friendly, Scannable Type:** Pair `Outfit` (ExtraBold/Bold geometric display) with `Inter` (Regular–Bold humanist body & `tnum` tabular metrics). Never use monospace jargon (`01 // LABEL`) or system-default `sans-serif` when custom fonts are available.
5. **Springy, Alive Motion:** Use damped spring physics with subtle overshoot on hero pills, switches, and gauges while respecting system reduced-motion settings.

---

## Color Tokens (Obsidian-Plum + Tri-Tonal Pastels)

| Role | Hex / ARGB | Usage Rule |
| :--- | :--- | :--- |
| `background` / `surface` | `#141218` | Soft obsidian-plum canvas (never pure `#000000` OLED except burn-in-safe ambient modes). |
| `cardSurface` | `#211F26` | Standard bento tile, grouped row, dialog surface (**borderless**, `0dp` stroke). |
| `cardElevated` | `#2B2930` | Inner icon wells, pill tracks, tonal secondary buttons, floating dock. |
| `outline` | `#00000000` | Transparent on cards. Use `#3B383E` strictly for text-input borders or dialog dividers. |
| `ink` | `#E6E0E9` | Primary off-white text & icons (`~14.1:1` vs `#141218`). |
| `inkMuted` | `#CAC4D0` | Secondary metadata, descriptions, inactive icons. |
| `inkDim` | `#938F99` | Hints, disabled labels, unfilled chart ticks. |
| **Primary (Lavender)** | `#D0BCFF` | Hero squircle fill, primary pill CTAs, active dock/switch track. |
| `onPrimary` | `#1D192B` | **Required** dark plum ink on `#D0BCFF` (`~10.1:1`). Never white on pastel. |
| `primaryContainer` | `#4F378B` | Active tonal chip/pill well on dark cards (ink: `#EADDFF`). |
| **Secondary (Mint)** | `#B8F2E6` | Power/health/live dot, healthy metrics, active data bars (ink: `#07211C`). |
| **Tertiary (Amber)** | `#FFD88A` | Ambient/clock/schedule cues, secondary chart series, peak strip (ink: `#261A00`). |
| `danger` | `#F2B8B5` | M3 dark-scheme error accent (container `#8C1D18`, on-container `#F9DEDC`). |

> **Contrast Rule:** Every pastel fill (`#D0BCFF`, `#B8F2E6`, `#FFD88A`) MUST pair with its deep dark ink (`#1D192B`, `#07211C`, `#261A00`)—never `#FFFFFF`.

---

## Typography (`Outfit` + `Inter`)

- **Display (`Outfit` 500/600/700/800):** Hero words (`40–44sp` ExtraBold, `-0.02em`), hero numerals (`36–40sp` ExtraBold, `tnum`), screen titles (`22–26sp` Bold), tile titles (`18–22sp` Bold).
- **UI & Metrics (`Inter` 400/500/600/700):** Kickers (`11sp` SemiBold, `+0.10em`, UPPERCASE), body (`13–14sp`), pill labels (`11–12sp` Bold, `tnum`), micro metadata (`10.5–11.5sp`, `tnum`).
- **Scaling & Formatting:** Always use `minHeight` (never fixed `height`) on bento cards so large accessibility font scales never clip. Format live telemetry numbers with explicit `Locale.US` when consistent decimal dots are expected.

---

## Shape, Components & Charts

- **Radii:** Hero anchor card `32dp` · Bento tile / widget shell `24–28dp` · Inner well / dialog `20–24dp` · Icon squircle `16dp` · Buttons, chips, segmented tracks, switches, HUD capsules `999dp` (full pill).
- **Switches:** Plump `999dp` capsule track with circular thumb (`#2B2930`/`#938F99` off → `#D0BCFF`/`#1D192B` on).
- **Ring Gauges:** Thick (`10–12dp`) smooth `Cap.ROUND` continuous arcs over translucent tonal tracks (`0x26` alpha of accent)—never segmented mechanical ticks.
- **Line Charts:** Smooth cubic Bezier curve (`3dp`, `Cap.ROUND`) with soft vertical gradient wash (`#44` → `#00`) inside a borderless `#1B1920` (`20dp` radius) well.
- **Bar Charts:** Plump capsule/rounded vertical bars (`8dp`–`999dp` radius) over `#2B2930` tracks.
- **Floating HUD Capsules:** Translucent `#D9211F26` `999dp` pill, borderless, `Inter Bold` (`tnum`).

---

## Motion Physics

- **Press Feedback:** On pointer-down scale to `0.96` (`60ms`, decelerate); on release/cancel spring back to `1.0` (`220ms`, overshoot `1.6` / CSS `cubic-bezier(0.34, 1.56, 0.64, 1)`).
- **Selection & Gauges:** `240–320ms` with gentle overshoot (`0.8–1.4`).
- **Reduced Motion:** Check system animation scale / `prefers-reduced-motion` and skip spring animations when disabled.

---

## Platform Implementation

For Android XML Views, MDC `1.12.0`, `Canvas`, `RemoteViews` widgets, and safe live theme switching, read [references/android-views.md](references/android-views.md).

*Note on Platform Honesty:* Experimental Jetpack Compose M3 Expressive APIs (`MaterialExpressiveTheme`, `LoadingIndicator`, `ButtonGroup`, `SplitButtonLayout`) do not exist in Android XML Views / MDC `1.12.0` or Web CSS—never hallucinate them outside Compose.

---

## Common Mistakes

| Mistake | Fix |
| :--- | :--- |
| Adding `1dp` card borders (`strokeWidth="1dp"`) | Set `strokeWidth="0dp"` / `border: none`; use tonal `#141218` → `#211F26` → `#2B2930` |
| Pure `#000000` background or generic `#0E1117` slate | Use `#141218` obsidian-plum base |
| White text on `#D0BCFF` / `#B8F2E6` / `#FFD88A` | Pair with `#1D192B`, `#07211C`, `#261A00` |
| Fixed `layout_height` on bento tiles | Use `wrap_content` + `minHeight` so font scaling doesn't clip |
| Segmented ticks or `Cap.BUTT` on gauges | Use thick `10–12dp` `Cap.ROUND` continuous arcs |
| Using `?attr/` or `partiallyUpdateAppWidget()` in widgets | Use static drawables + full `updateAppWidget()` (see Android reference) |
| Calling `Activity.recreate()` right after dialog dismiss | Persist via `applicationContext`, dismiss dialog, restart via `Intent` (`CLEAR_TOP \| NEW_TASK`) |
