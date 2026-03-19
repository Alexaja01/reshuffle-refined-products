# CLAUDE.md — Reshuffle Refined Products Explainer

## Project Overview
Single-page interactive HTML explainer that walks viewers through the "Reshuffle" strategic framework (Sangeet Paul Choudary) applied to the refined products and biofuels supply chain. Built for executive presentations — not a website, but a self-guided presentation for laptops and iPads.

## Audience
- PE partners and portfolio operations teams (e.g., Ara Partners / Ara Energy)
- C-suite executives at fuel distribution, terminal, and renewable fuels companies
- Investment professionals evaluating energy-adjacent acquisitions
- Non-technical business strategists

## Design System
- **Background:** Dark navy (#0a1628)
- **Text:** White (#f0f2f5) and dim (#8899b0)
- **Accents:** Gold (#c9a84c) and Teal (#2ec4b6)
- **Font:** Inter (Google Fonts)
- **Aesthetic:** McKinsey/Bain strategy deck — clean, generous whitespace, no clutter
- **No emojis in UI** — use Unicode symbols sparingly for icons

## Architecture
- **Single file:** `index.html` contains all HTML, CSS, and JavaScript
- **No external dependencies** except Google Fonts (Inter)
- **9 sections** — each fills the viewport, navigation via dots, arrows, and keyboard
- **Responsive:** Works on laptop screens and iPad landscape

## Navigation Structure (9 Sections)
1. The Problem — Fragmentation (scattered nodes animation)
2. The Pattern — Bundle → Unbundle → Rebundle (three phase cards)
3. The Coordination Layer — Old way vs new way (side-by-side comparison)
4. Three Levels of AI Impact — Automation → Coordination → Learning (pyramid)
5. The Dual-Identity Problem — Physical vs regulatory molecule (split animation)
6. The Six Layers — Data architecture (click-to-reveal stacking layers)
7. The Art of the Possible — Today → Near-term → Future (three columns, dim to bright)
8. The Analogies — Shipping Container, SWIFT, Amazon/Google, VAKT (expandable cards)
9. The Strategic Question — Orchestrator or orchestrated? (closing statement)

## Key Interactions
- Arrow keys, arrow buttons, and dot navigation for section switching
- Touch swipe support for tablet
- Section 6: Click anywhere to progressively reveal layers bottom-up
- Section 8: Click cards to expand/collapse detail text

## Content Source
- `about-me.md` contains the complete framework, content, and navigation structure
- Based on "Reshuffle: Who Wins when AI Restacks the Knowledge Economy" by Sangeet Paul Choudary

## Owner
Strategic advisor with 30+ years in physical commodity trading. Does not code — all changes should be complete and ready to use.
