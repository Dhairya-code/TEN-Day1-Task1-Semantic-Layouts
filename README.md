# Nexus — Productivity Platform

A static B2B SaaS landing page and design system for **Nexus**, a milestone-tracking, asset versioning, and client sign-off workspace built for product and design studios.

## Project Structure

```text
.
├── nexus_design_system.md                 # Design tokens, typography, spacing, and content guidelines
├── README.md
└── nexus_productivity_platform/
    ├── index.html                         # Landing page markup and inline UI interaction script
    ├── styles.css                         # Design tokens, component styles, and responsive layout
    └── images/
        ├── hero-workspace.png             # Hero UI mockup (milestone timeline & deliverable approvals)
        └── about-studio.jpg               # About section studio collaboration photograph
```

## Page Sections & Behavior

Implemented in `nexus_productivity_platform/index.html` and styled in `nexus_productivity_platform/styles.css` with no build step or external JS dependencies:

- **Navigation Header & Mobile Drawer**: Sticky top bar with brand mark, anchor links (`Features`, `Product`, `Pricing`, `Resources`), action buttons, and a mobile menu toggle (`#mobile-menu-toggle` / `#mobile-menu-panel`).
- **Hero Section**: Release badge (`v2.4 — Client sign-off workflows`), primary/secondary CTAs, trust indicators, and a framed workspace visual (`images/hero-workspace.png`) paired with an approval status banner (`Q4 Brand System — Phase 2` · `v4.2 FINAL`).
- **Features Grid (`#features`)**: Asymmetric bento grid highlighting:
  - One-click client sign-off (`4.2h avg`)
  - Asset version history
  - Milestone SLA alerts
  - Studio capacity & retainer ledger (`Live sync`)
- **Product / About Section (`#about`)**: Two-column layout featuring `images/about-studio.jpg`, workflow benefits checklist, and key metrics (`99.98%` uptime, `38%` fewer revision cycles, `4.2h` median approval time).
- **Pricing Section (`#pricing`)**: Three plans—**Starter** (`$19` / `$15`), **Studio Pro** (`$49` / `$39`, featured), and **Enterprise** (`$99` / `$79`) per seat/month—with a working Monthly / Annual (`-20%`) billing toggle (`#billing-monthly`, `#billing-annual`).
- **Footer (`#footer`)**: Brand overview, operational status indicator, navigation columns (`Product`, `Resources`, `Company`), and legal links.

## Design System

Defined in `nexus_design_system.md` and mirrored as CSS custom properties in `nexus_productivity_platform/styles.css`:

- **Palette**: Cool mineral light surfaces (`#F7FAFC`, `#F1F4F6`, `#FFFFFF`), 1px hairline outlines (`#C4C5D7`), cobalt primary actions (`#0037B0` / `#1D4ED8`), coral accents (`#BA0035` / `#E21E49`), and success green (`#15803D`).
- **Typography** (loaded via Google Fonts):
  - `Plus Jakarta Sans` — display and section headings
  - `Instrument Sans` — body copy, labels, and navigation
  - `Source Code Pro` — `tabular-nums` pricing figures, version tags, and SLA metrics
  - `Material Symbols Outlined` — UI icons
- **Responsive Breakpoints**: Mobile-first single-column layout scaling across `640px`, `768px`, and `1024px` (12-column CSS grid within an `80rem` max-width container).

## Previewing Locally

No installation or build tools are required. Open `nexus_productivity_platform/index.html` directly in your browser, or run a local static server from `nexus_productivity_platform/`:

```powershell
cd nexus_productivity_platform
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser. *(Internet access is only needed to load Google Fonts and Material Symbols.)*

## Image Credits

- `nexus_productivity_platform/images/hero-workspace.png`: Custom Nexus studio workspace UI render styled with the Nexus design tokens.
- `nexus_productivity_platform/images/about-studio.jpg`: Studio collaboration photograph from Unsplash (`photo-1552664730-d307ca884978`).
