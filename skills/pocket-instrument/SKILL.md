---
name: pocket-instrument
description: Use when designing or building high-density, hardware-inspired dark UIs, telemetry dashboards, or launcher widgets in the Dieter Rams, Teenage Engineering, and Nothing OS aesthetic with monochrome hairlines and surgical signal accents.
license: MIT
---

# Pocket Instrument

A high-density, tactile, precision-hardware design system rooted in **Dieter Rams (Braun) → Teenage Engineering (OP-1 Field / OP-XY) → Nothing OS**. Instead of glossy consumer gradients or soft pastel blobs, interfaces feel like machined pocket instruments: **strict OLED monochrome, `1dp`/`1px` hairlines, `14dp` dot-matrix faceplates, `Space Grotesk` + `JetBrains Mono` typography, and surgical Signal Orange (`#FF4D2D`)**.

## Five Non-Negotiable Laws

1. **Honest Structure ("Less, but better"):** Zero decorative gradients, zero fake glass blur, zero drop shadows (`elevation = 0`).
2. **Flat Machined Depth:** Build hierarchy strictly with surface luminance steps (`#080808` → `#111111` → `#181818`) and `1dp`/`1px` hairline borders (`#26FFFFFF`).
3. **Surgical Signal Accent:** 90–95% of the screen is strict monochrome. Reserve **Signal Orange (`#FF4D2D`)** for active states, live telemetry, and primary triggers—never rainbow status greens/yellows/pinks fighting for attention. Reserve `#D71921` strictly for destructive/thermal-critical warnings.
4. **Hardware Grammar Over Generic UI:** Prefix sections with index tags (`01 // PRIMARY CONTROL`), show state with `6dp` LED dots (`● LIVE`), use sharp-shouldered rectangular slide switches and boxed keycaps, and render charts as calibrated oscilloscopes and step sequencers.
5. **Grid-First Telemetry:** Apply tabular numerals (`tnum`), monospace alignment, explicit units, and `Locale.US` numeric formatting so live readouts never jitter.

---

## Color Tokens (Strict Monochrome + Surgical Signal)

| Role | Hex / ARGB | Usage Rule |
| :--- | :--- | :--- |
| `background` / `surface` | `#080808` | Base OLED faceplate. Pair with `14dp` dot grid (`#24FFFFFF`, `0.85dp` radius) on main screens. |
| `cardSurface` | `#111111` | Primary module housing, dialogs, widget shells (`1dp #26FFFFFF` stroke). |
| `cardElevated` | `#181818` | Recessed inner wells, segmented tracks, inactive keycaps, stat tiles. |
| `outline` / `outlineStrong` | `#26FFFFFF` / `#44FFFFFF` | Standard `1dp` hairline module border / focused or dialog hairline. |
| `ink` | `#FAFAFA` | Primary text, hero readouts, active icons (`~18.6:1` vs `#080808`). |
| `inkMuted` | `#8E8E93` | Micro-labels, units, inactive icons, secondary metadata (`~5.8:1` vs `#111111`). |
| `inkDim` | `#52525B` | Disabled states, grid ticks, inactive ruler marks. |
| **Signal Accent** | `#FF4D2D` | Live LED dot, active arc/bar, primary CTA fill, active switch thumb/border. |
| `onAccent` | `#080808` | Text/icons seated directly on `#FF4D2D` (`~6.4:1`). |
| `accentContainer` | `#2A1410` | Active chip/tile tinted well (paired with `#FF7A61` `onAccentContainer`). |
| `etaFill` / `etaStroke` | `#332A1410` / `#66FF4D2D` | Translucent signal highlight strip fill and `1dp` border. |
| `seriesSecondary` | `#A1A1AA` | Secondary chart series (upload / baseline) keeping monochrome discipline. |
| `danger` | `#D71921` | Destructive actions & critical thermal warnings only. |
| `gridDot` | `#24FFFFFF` | Background `14dp × 14dp` dot-matrix circle (`0.85dp` radius). |

---

## Typography (`Space Grotesk` + `JetBrains Mono`)

Use a **dual-font architecture**—never pure monospace everywhere:
- **Display & Headings (`Space Grotesk` 400/500/600/700):** Clock heroes (`86–88sp` Bold, `-0.03em`, `tnum`), display heroes (`36–48sp` Bold), screen titles (`22–26sp` Bold), module titles (`15–17sp` SemiBold).
- **Telemetry & UI Chrome (`JetBrains Mono` 400/500/600/700):** Section indices (`10.5–11.5sp` Bold, `+0.10em`, UPPERCASE `01 // LABEL`), button labels (`12–13sp` Bold, `+0.06em`, UPPERCASE), micro-labels (`9.5–11sp`, `+0.08em`, `tnum`), big metrics (`20–24sp` Bold, `tnum`).

---

## Shape, Components & Charts

- **Machined Radii (Never puffy `20–28dp` blobs):** Outer card / dialog `10dp` · Launcher widget shell `12dp` · Inner cell / button `8dp` · Keycap / segmented pill / chip / rectangular switch track `4–6dp` · Standalone LED dots `999dp` (`6dp`).
- **Borders:** Always `1dp` solid hairline (`#26FFFFFF` default, `#44FFFFFF` dialogs/focus, `#FF4D2D` active 1x1 quick tiles). Never `1.5–3dp` thick borders.
- **Toggle Switch:** Machined rectangular slide switch (`44×24dp`, `6dp` radius track; `16×16dp`, `4dp` radius thumb)—not an oval Material switch.
- **Segmented Rack:** Single `#181818` recessed well (`8dp` radius, `1dp #26FFFFFF`, `3dp` padding) containing equal-weight `6dp`-radius `JetBrains Mono` keycaps (`#FF4D2D` + `#080808` when active).
- **Gauges:** `270°` open-bottom (or `360°` countdown) arc with `Paint.Cap.BUTT` (`~6.5dp` stroke) + `40` radial tick marks (`#24FFFFFF` inactive, `#FF4D2D` active).
- **Charts:** `#0C0C0C` recessed plot frame (`1dp #1F2729`), sparse dashed horizontal gridlines (`#22FFFFFF`), crisp `2dp` step/linear polyline with subtle scanline wash (`#33FF4D2D` → `#00FF4D2D`), and flat-top `2dp`-radius sequencer bars over `#181818` tracks.

---

## Motion & Haptics

- **Temperament:** Crisp, mechanical, damped—never bouncy or floaty.
- **Durations:** Press detent `60–90ms` (`scale = 0.985`) · Switch/segmented indicator `140–180ms` (`FastOutSlowInInterpolator` / CSS `cubic-bezier(0.2, 0, 0, 1)`) · Gauge sweep `220–260ms` (`DecelerateInterpolator`).

---

## Platform Implementation

For Android XML Views, MDC `1.12.0`, `Canvas`, `RemoteViews` widgets, and safe live theme switching, read [references/android-views.md](references/android-views.md).

---

## Common Mistakes

| Mistake | Fix |
| :--- | :--- |
| Using `14–24dp` rounded cards or `20dp` widgets | Use `10dp` cards/dialogs, `12dp` launcher widgets, `8dp` wells, `4–6dp` keycaps |
| Adding green/yellow/pink status accents | Keep 90–95% monochrome + surgical `#FF4D2D` Signal (`#D71921` for critical danger only) |
| Using pure monospace for headings and titles | Pair `Space Grotesk` (display/titles) with `JetBrains Mono` (telemetry/labels) |
| Default oval `MaterialSwitch` | Build rectangular `6dp` track + `4dp` thumb slide switch |
| Smooth `Cap.ROUND` donuts or Bezier blobs | Use `Cap.BUTT` 40-tick radial arcs, polylines, and flat-top sequencer blocks |
| Using `?attr/` or `partiallyUpdateAppWidget()` in widgets | Use static drawables + full `updateAppWidget()` (see Android reference) |
