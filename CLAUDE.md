# Flowise - Claude Code Guide

## UI/UX Pro Max Skill

The **UI/UX Pro Max** design intelligence skill is installed at `.claude/skills/ui-ux-pro-max/`.

### Search Script

Run from the project root (`/Users/gregb./Flowise`):

```bash
# Domain search
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<query>" --domain <domain> [-n <max_results>]

# Generate full design system
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<product type & keywords>" --design-system [-p "Project Name"]

# Generate and persist design system
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system --persist -p "Project Name" [--page "page-name"]

# Stack-specific search
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<query>" --stack <stack>
```

### Available Domains

| Domain | Contents |
|--------|----------|
| `product` | 161 product type recommendations (SaaS, e-commerce, fintech, etc.) |
| `style` | 67 UI styles (glassmorphism, minimalism, brutalism, neumorphism, etc.) |
| `color` | 161 color palettes by product category |
| `typography` | 57 font pairings with Google Fonts imports |
| `landing` | Page structures and CTA strategies |
| `chart` | 25 chart types with accessibility guidance |
| `ux` | 99 UX best practices and anti-patterns |
| `google-fonts` | Full Google Fonts database |
| `icons` | Icon library reference |
| `react` | React/Next.js performance patterns |
| `web` | Web accessibility and interface guidelines |

### Available Stacks

`html-tailwind`, `react`, `nextjs`, `astro`, `vue`, `nuxtjs`, `nuxt-ui`, `svelte`, `swiftui`, `react-native`, `flutter`, `shadcn`, `jetpack-compose`

### Skill File Structure

```
.claude/skills/ui-ux-pro-max/
├── SKILL.md              # Full skill definition (loaded by Claude Code)
├── CLAUDE.md             # Repo-level guidance from upstream
├── scripts/
│   ├── search.py         # CLI entry point
│   ├── core.py           # BM25 + regex hybrid search engine
│   └── design_system.py  # Design system generation
└── data/
    ├── products.csv
    ├── styles.csv
    ├── colors.csv
    ├── typography.csv
    ├── landing.csv
    ├── charts.csv
    ├── ux-guidelines.csv
    ├── google-fonts.csv
    ├── icons.csv
    ├── react-performance.csv
    ├── app-interface.csv
    ├── ui-reasoning.csv
    ├── design.csv
    ├── draft.csv
    └── stacks/
        └── react-native.csv
```

### Additional Skills

| Skill | Path | Purpose |
|-------|------|---------|
| `ui-ux-pro-max` | `.claude/skills/ui-ux-pro-max/` | Design intelligence (main) |
| `banner-design` | `.claude/skills/banner-design/` | Banner creation |
| `brand` | `.claude/skills/brand/` | Brand guidelines |
| `design-system` | `.claude/skills/design-system/` | Design tokens & components |
| `design` | `.claude/skills/design/` | Logo, icon, CIP design |
| `slides` | `.claude/skills/slides/` | Presentation design |
| `ui-styling` | `.claude/skills/ui-styling/` | Tailwind & shadcn styling |

### Prerequisites

Python 3.x (no external dependencies required).

```bash
python3 --version  # verify Python is available
```
