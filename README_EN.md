# Sloth-OnePage-Den — HTML Slide Deck Engine

Generate professional single-file HTML slide decks (web-based presentations) from structured content such as personal profiles, skill portfolios, and service brochures. Dark theme, mouse/keyboard navigation, auto-play, progress bar, fully responsive — double-click to present, zero dependencies.

## Features

1. **Single-file output**: One `.html` file with all CSS + JS inlined. No build tools needed.
2. **Interactive navigation**: Mouse click zones, keyboard arrows, scroll wheel, auto-play with pause/resume.
3. **Deep-sea blue visual system**: Unified dark theme with glass-morphism cards and gradient progress bar.
4. **Multiple slide types**: Cover, profile, timeline, projects, value ring, skill detail, section divider, services, closing.
5. **Responsive**: Adapts to PC, tablet, and mobile with automatic padding and font scaling.
6. **Skill link management**: Auto-attaches demo video, poster, and PPT links; private-repo badges where applicable.
7. **Progress indicators**: Bottom gradient progress bar + top-right page counter.

## Quick Start

### Option 1: Agent-generated (recommended)

Describe your needs in QoderWork and the agent will generate the HTML file automatically.

### Option 2: Template-based

Copy `templates/deck-template.html` as a skeleton and fill in content following `references/design-spec.md`.

### Option 3: Reference example

Open `examples/example-intro-deck.html` for a complete 25-slide example (personal intro + 14 skills + 4 services + closing).

## Slide Types

| Type | CSS Class | Purpose |
|------|-----------|---------|
| Cover | `.cover-content` | Avatar + name + title + stats + slogan |
| Profile | `.profile-content` | 2×2 card grid |
| Timeline | `.timeline-content` | Company/position list |
| Projects | `.projects-content` | 2-column project cards |
| Value Ring | `.ring-slide-inner` | Circular SVG skill flow diagram |
| Skill | `.skill-slide-inner` | Left info panel + right detail panel |
| Section | `.section-slide-inner` | Large title + skill preview cards |
| Service | `.service-content` | Service item details |
| Closing | `.end-content` | Slogan + brand + QR code |

## Navigation

| Action | Effect |
|--------|--------|
| Click left 35% | Previous slide |
| Click right 35% | Next slide |
| Click center 30% | Pause / resume auto-play |
| → arrow / Space | Next slide |
| ← arrow | Previous slide |
| P key | Toggle pause |
| Scroll up | Previous slide |
| Scroll down | Next slide |

## Version

Current version: 1.0.0

## License

MIT License
