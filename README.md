# Design System Skills (`m3-expressive-bento` & `pocket-instrument`)

Two portable, app-agnostic design system skills built to the [Agent Skills](https://agentskills.io) specification for AI coding agents (Antigravity, Claude Code, Codex, Gemini CLI, Cursor, and GitHub Copilot).

## Included Skills

| Skill | Lineage | Aesthetic & Core Tokens |
| :--- | :--- | :--- |
| **[`m3-expressive-bento`](skills/m3-expressive-bento/SKILL.md)** | Google Material 3 Expressive | Borderless obsidian-plum (`#141218` → `#211F26` → `#2B2930`), tri-tonal pastel blocking (`#D0BCFF` Lavender, `#B8F2E6` Mint, `#FFD88A` Amber with dark paired inks), `28–32dp` squircles + `999dp` pills, `Outfit` + `Inter`, `Cap.ROUND` arcs, spring press physics. |
| **[`pocket-instrument`](skills/pocket-instrument/SKILL.md)** | Dieter Rams → Teenage Engineering → Nothing OS | Strict OLED monochrome (`#080808` + `14dp` dot grid → `#111111` → `#181818`), `1dp #26FFFFFF` hairlines, surgical `#FF4D2D` Signal Orange, `10dp`/`8dp`/`4–6dp` machined radii, `Space Grotesk` + `JetBrains Mono`, `Cap.BUTT` 40-tick radial gauges, mechanical detents. |

Each skill includes a platform-agnostic core `SKILL.md` (applicable to Web/CSS, Jetpack Compose, and mobile/desktop UI) plus `references/android-views.md` with production-tested Android XML Views, Material Components (`1.12.0`), `Canvas`, `RemoteViews` widget, and safe theme-switching patterns.

## Installation

### Option 1: Skills CLI (Cross-Agent)
```bash
npx skills add <your-github-username>/design-system-skills
```

### Option 2: Manual Copy / Symlink

Clone the repo and copy (or symlink) `skills/m3-expressive-bento` and `skills/pocket-instrument` into your agent's skills directory:

- **Cross-runtime (`Codex`, `Gemini CLI`, `Copilot CLI`):** `~/.agents/skills/`
- **Claude Code:** `~/.claude/skills/`
- **Antigravity:** `~/.gemini/config/skills/`
- **Project-local (any agent):** `.agents/skills/` inside your repository

## License

[MIT](LICENSE)
