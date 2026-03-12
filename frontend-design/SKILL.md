---
name: frontend-design
description: >
  Create distinctive, production-grade frontend interfaces with high design quality.
  Use this skill whenever the user asks to build web components, pages, artifacts,
  or applications — including websites, landing pages, dashboards, SaaS UIs, admin panels,
  data-heavy interfaces, e-commerce pages, forms, wizards, React components, HTML/CSS layouts,
  or when styling/beautifying any web UI. Also trigger when the user asks to "make it look good",
  "improve the design", "add polish", or requests any frontend with visual quality expectations.
  Covers the full spectrum from marketing impact pages to utilitarian data interfaces.
  Generates creative, polished, accessible, responsive code that avoids generic AI aesthetics.
---

# Frontend Design Skill

This skill guides creation of production-grade frontend interfaces across the full spectrum — from high-impact marketing pages to utilitarian SaaS dashboards. Every output must be functional, responsive, accessible, and visually intentional.

Read this SKILL.md fully before writing any code. Then load the relevant `references/` files based on the interface classification below.

---

## 1. Interface Classification

Before anything else, classify the request into one of five categories. This determines which layers to prioritize and which references to load.

| Category | Examples | Aesthetic / Functional Weight | References to Load |
|---|---|---|---|
| **Marketing / Impact** | Landing pages, VSLs, portfolios, launch pages, capture pages | 80% aesthetic / 20% functional | `font-pairings.md`, `interface-playbooks.md` (Playbook 1) |
| **Application / SaaS** | Dashboards, admin panels, internal tools, settings pages | 30% aesthetic / 70% functional | `component-patterns.md`, `interface-playbooks.md` (Playbook 2) |
| **Data-Heavy** | Tables, analytics, reports, charts, monitoring | 20% aesthetic / 80% functional | `component-patterns.md`, `interface-playbooks.md` (Playbook 4) |
| **Transactional** | E-commerce, checkout, multi-step forms, booking flows | 40% aesthetic / 60% functional | `component-patterns.md`, `interface-playbooks.md` (Playbook 3) |
| **Content / Editorial** | Blogs, docs, wikis, knowledge bases, reading interfaces | 50% aesthetic / 50% functional | `font-pairings.md`, `interface-playbooks.md` (Playbook 5) |

**Decision example**:
```
Request: "Create a dashboard for my marketing analytics"
→ Category: Application/SaaS (primary) + Data-Heavy (secondary)
→ Load: component-patterns.md + interface-playbooks.md (Playbooks 2 & 4)
→ Prioritize: Information hierarchy, component states, responsive layout
→ Aesthetic: Refined and utilitarian, not "wow factor"
```

When the category is ambiguous, ask before assuming. When hybrid (e.g., a landing page with a pricing calculator), apply the dominant category's weight and pull patterns from both.

---

## 2. The Three Layers

Every frontend progresses through three layers. The interface category determines how far to go.

### Layer 1 — Structure (mandatory, always)
- Semantic HTML (`header`, `main`, `nav`, `section`, `article`, `aside`, `footer`)
- Responsive layout (mobile-first with `min-width` media queries)
- Accessibility baseline: focus-visible, ARIA labels on icon buttons, keyboard navigation, skip-to-content link, contrast ratio ≥ 4.5:1 for text
- All interactive component states: default, hover, focus, active, disabled, loading
- Performance: `font-display: swap`, animations only via `transform`/`opacity`

### Layer 2 — Polish (default for most requests)
- Design system via CSS variables (see Section 3 below)
- Smooth transitions on all interactions (hover, focus, active) — 150ms–250ms
- Clear visual hierarchy through size, weight, color, and spacing
- Micro-feedback on actions (button press, form validation, toggle)
- Dark/light mode support via `[data-theme="dark"]` or `prefers-color-scheme`
- Skeleton loading states for async content
- Empty states with illustration/icon + CTA

### Layer 3 — Delight (when impact matters)
- Orchestrated entrance animations with staggered delays
- Scroll-triggered reveals (IntersectionObserver)
- Advanced visual effects (gradient meshes, noise textures, glassmorphism, parallax)
- Typography as design element (display fonts, custom letter-spacing)
- Creative hover states and micro-interactions
- Atmospheric backgrounds (patterns, textures, layered gradients)
- Custom cursors or selection colors

**Layer application rules**:
- Marketing/Impact → Always reach Layer 3
- Application/SaaS → Layer 2, add Layer 3 elements only if explicitly requested
- Data-Heavy → Strong Layer 1, selective Layer 2, skip Layer 3
- Transactional → Layer 1 + surgical Layer 2 (focus on trust and clarity)
- Content/Editorial → Layer 2 + selective Layer 3 for typography and reading experience

---

## 3. Design System Foundation

Every project starts with a CSS variables foundation. This ensures consistency and makes theming trivial.

Always define these variables at minimum:

```css
:root {
  /* === Colors — Semantic === */
  --color-bg-primary: #FAFAFA;
  --color-bg-secondary: #F0F0F0;
  --color-bg-tertiary: #E5E5E5;
  --color-surface: #FFFFFF;
  --color-text-primary: #1A1A1A;
  --color-text-secondary: #555555;
  --color-text-muted: #999999;
  --color-accent: #2563EB;
  --color-accent-hover: #1D4ED8;
  --color-accent-subtle: #EFF6FF;
  --color-success: #16A34A;
  --color-warning: #D97706;
  --color-error: #DC2626;
  --color-border: #E5E5E5;
  --color-border-strong: #CCCCCC;

  /* === Typography Scale (Major Third — 1.250) === */
  --text-xs: 0.75rem;     /* 12px */
  --text-sm: 0.875rem;    /* 14px */
  --text-base: 1rem;      /* 16px */
  --text-lg: 1.25rem;     /* 20px */
  --text-xl: 1.563rem;    /* 25px */
  --text-2xl: 1.953rem;   /* 31px */
  --text-3xl: 2.441rem;   /* 39px */
  --text-4xl: 3.052rem;   /* 49px */
  --text-5xl: 3.815rem;   /* 61px */

  /* === Spacing Scale (4px base) === */
  --space-1: 0.25rem;     /* 4px  */
  --space-2: 0.5rem;      /* 8px  */
  --space-3: 0.75rem;     /* 12px */
  --space-4: 1rem;        /* 16px */
  --space-5: 1.25rem;     /* 20px */
  --space-6: 1.5rem;      /* 24px */
  --space-8: 2rem;        /* 32px */
  --space-10: 2.5rem;     /* 40px */
  --space-12: 3rem;       /* 48px */
  --space-16: 4rem;       /* 64px */
  --space-20: 5rem;       /* 80px */
  --space-24: 6rem;       /* 96px */

  /* === Border Radius === */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-2xl: 24px;
  --radius-full: 9999px;

  /* === Shadows (Elevation) === */
  --shadow-xs: 0 1px 2px rgba(0,0,0,0.05);
  --shadow-sm: 0 1px 3px rgba(0,0,0,0.1), 0 1px 2px rgba(0,0,0,0.06);
  --shadow-md: 0 4px 6px rgba(0,0,0,0.07), 0 2px 4px rgba(0,0,0,0.06);
  --shadow-lg: 0 10px 15px rgba(0,0,0,0.1), 0 4px 6px rgba(0,0,0,0.05);
  --shadow-xl: 0 20px 25px rgba(0,0,0,0.1), 0 8px 10px rgba(0,0,0,0.04);
  --shadow-2xl: 0 25px 50px rgba(0,0,0,0.25);

  /* === Transitions === */
  --transition-fast: 150ms ease;
  --transition-base: 250ms ease;
  --transition-slow: 400ms cubic-bezier(0.16, 1, 0.3, 1);
  --transition-spring: 500ms cubic-bezier(0.34, 1.56, 0.64, 1);

  /* === Z-Index Scale === */
  --z-dropdown: 100;
  --z-sticky: 200;
  --z-overlay: 300;
  --z-modal: 400;
  --z-toast: 500;
  --z-tooltip: 600;

  /* === Layout === */
  --container-sm: 640px;
  --container-md: 768px;
  --container-lg: 1024px;
  --container-xl: 1280px;
  --container-2xl: 1536px;
  --content-width: 65ch;  /* optimal reading width */
}
```

Adapt colors, fonts, and accent values to the aesthetic direction. These are structural defaults, not a palette.

**Dark mode**: Duplicate the color block inside `[data-theme="dark"] { ... }` or `@media (prefers-color-scheme: dark) { ... }`, inverting bg/text values. Keep accent colors, adjust for contrast. See `references/design-system-foundation.md` for full dark mode template.

**Color method — 60-30-10**:
- 60% dominant (backgrounds, large surfaces)
- 30% secondary (cards, sections, navigation)
- 10% accent (CTAs, badges, highlights, active states)

Contrast must meet WCAG AA: ≥4.5:1 for body text, ≥3:1 for large text and UI elements.

---

## 4. Aesthetic Direction

Before coding, commit to a clear aesthetic direction. The interface category guides intensity, not the direction itself.

### Typography

Never default to generic fonts (Arial, Helvetica, system-ui for display). Choose with intention:

| Interface Type | Strategy | Example Approach |
|---|---|---|
| Marketing/Impact | Display + Body pair | Expressive display font for headings, clean body font for text |
| Application/SaaS | Single versatile family | One family with many weights (400, 500, 600, 700) |
| Data-Heavy | Mono for data + Sans for UI | Monospace for numbers/code, sans-serif for labels/nav |
| Editorial/Content | Serif + Sans pair | Elegant serif for body reading, sans for navigation/UI |
| Transactional | Clean, high-readability sans | Neutral but not generic, optimized for form labels and pricing |

Load fonts via Google Fonts CDN:
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=FONT_NAME:wght@400;500;600;700&display=swap" rel="stylesheet">
```

For curated pairings by aesthetic, read `references/font-pairings.md`.

### Color & Theme

- Commit to a cohesive palette. Dominant colors with sharp accents outperform timid, evenly-distributed palettes.
- Use CSS variables for every color — no raw hex in component styles.
- Vary between light and dark base themes across projects. Never default to white backgrounds with blue accents.
- For marketing: bolder, more expressive palettes. For SaaS/data: muted, functional palettes with selective accent.

### Motion & Animation

- Prioritize CSS-only solutions for HTML artifacts. Use the Motion library for React when available.
- High-impact moments: one well-orchestrated page load with staggered reveals (`animation-delay`) creates more delight than scattered micro-interactions.
- Use scroll-triggering (IntersectionObserver) for reveals below the fold.
- Hover states that surprise — scale, color shift, shadow elevation, underline animations.
- Always wrap animations in `@media (prefers-reduced-motion: no-preference) { ... }`.
- Performance: animate only `transform` and `opacity`. Never animate `width`, `height`, `top`, `left`, `margin`, or `padding`.
- Timing references:
  - Entrances: `cubic-bezier(0.16, 1, 0.3, 1)` — decelerating spring
  - Exits: `cubic-bezier(0.7, 0, 0.84, 0)` — accelerating out
  - Hovers: `ease` at 150ms
  - Layout shifts: `ease-in-out` at 250ms

### Spatial Composition

- **Marketing/Impact**: Unexpected layouts welcome. Asymmetry, overlap, diagonal flow, grid-breaking elements, generous negative space.
- **SaaS/Data/Transactional**: Predictable, scannable layouts. Consistent grid. Clear content hierarchy. Users need to find things fast, not be surprised.
- **Editorial**: Magazine-inspired grids. Pull quotes. Large imagery with text wrapping. Varied column widths.

### Backgrounds & Texture

Create atmosphere rather than defaulting to flat solid colors:
- Gradient meshes (CSS radial/conic gradients layered)
- Noise/grain overlays (CSS filter or SVG)
- Geometric patterns (repeating-linear-gradient)
- Subtle shadows for depth
- Glass effects (backdrop-filter: blur)

Apply these to Marketing/Impact and Editorial. For SaaS/Data, use flat or very subtle backgrounds — texture should never compete with data.

---

## 5. Responsive & Layout

Mobile-first always. Use `min-width` media queries.

**Breakpoints** (aligned with Tailwind):
```css
/* sm  */ @media (min-width: 640px)  { ... }
/* md  */ @media (min-width: 768px)  { ... }
/* lg  */ @media (min-width: 1024px) { ... }
/* xl  */ @media (min-width: 1280px) { ... }
/* 2xl */ @media (min-width: 1536px) { ... }
```

**Layout patterns by type**:

| Pattern | Use Case | CSS Approach |
|---|---|---|
| **Stack** | Articles, forms, single-column content | `display: flex; flex-direction: column` |
| **Sidebar + Main** | Dashboards, admin panels, settings | `display: grid; grid-template-columns: 260px 1fr` → stack on mobile |
| **Responsive Grid** | Card grids, galleries, features | `display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr))` |
| **Split** | Hero sections, two-column layouts | `display: grid; grid-template-columns: 1fr 1fr` → stack on mobile |
| **Holy Grail** | Full app layout (header+sidebar+main+footer) | CSS Grid with named areas |

**Container widths by context**:
- Prose / reading: `max-width: 65ch`
- Mixed content: `max-width: 1200px` with `padding-inline: var(--space-6)`
- Full-bleed sections: `width: 100%` with padded inner container
- Dashboard: `width: 100%`, no max-width, sidebar handles constraint

**Navigation responsive pattern**:
- Desktop: sidebar or horizontal nav
- Tablet: collapsible sidebar
- Mobile: bottom nav bar or hamburger menu

---

## 6. Technical Standards

### Semantic HTML
- Use `<header>`, `<main>`, `<nav>`, `<section>`, `<article>`, `<aside>`, `<footer>` — not `<div>` for everything
- Headings in order: `h1` → `h2` → `h3` (never skip levels)
- `<button>` for actions, `<a>` for navigation — never `<div onclick>`
- `<ul>`/`<ol>` for lists, `<table>` for tabular data (not layout)

### Accessibility (WCAG 2.1 AA)
- `focus-visible` outline on all interactive elements (never `outline: none` without replacement)
- `aria-label` on icon-only buttons and links
- `aria-live="polite"` on dynamic content regions (toasts, counters)
- Form inputs with associated `<label>` (via `for`/`id` or wrapping)
- Skip-to-content link as first focusable element
- Color must not be the sole indicator of state (add icons or text)
- `prefers-reduced-motion` respected for all animations

### Performance
- `font-display: swap` on all `@font-face` / Google Fonts imports
- Images: `loading="lazy"` for below-fold, explicit `width`/`height` to prevent CLS
- CSS `contain: layout style paint` on complex components
- Animate only `transform` and `opacity` — never properties that trigger layout
- Debounce scroll/resize event listeners

### SEO (standalone HTML pages)
```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="...">
<title>Page Title</title>
```

---

## 7. Available Technologies

When building in the Claude environment, these are available:

**Fonts**: Google Fonts via CDN `<link>` tag

**Icons**: Lucide React — `import { Icon } from "lucide-react"`

**UI Library**: shadcn/ui (React artifacts) — `import { Button } from '@/components/ui/button'`

**Charts**: Recharts, Chart.js, D3, Plotly

**3D**: Three.js r128 (no OrbitControls, no CapsuleGeometry)

**CSS Framework**: Tailwind core utility classes (no compiler — pre-defined classes only, for React artifacts)

**Animation**: CSS native for HTML; Motion library for React

**External Scripts**: `https://cdnjs.cloudflare.com`

**Data Processing**: Papaparse (CSV), SheetJS (XLSX)

**Important constraints**:
- Single-file output for artifacts (inline CSS/JS in HTML, or single .jsx)
- No localStorage/sessionStorage in artifacts (use React state or JS variables)
- No external images unless from a public CDN or URL provided by user

---

## 8. Anti-Patterns

### Visual Anti-Patterns (never do these)
- Purple-to-blue gradients on white backgrounds
- Uniform rounded cards with light shadows (the "ChatGPT look")
- Centered hero: title + subtitle + single centered button (generic)
- Lucide icons in colored circles as a feature grid
- Overuse of Inter, Roboto, Arial, system-ui for headings
- Pastel everything with no contrast anchors
- Gradient text on everything

### Technical Anti-Patterns
- Components without loading, empty, and error states
- Forms without inline validation feedback
- Buttons without hover, active, focus, and disabled states
- `outline: none` without a visible focus replacement
- Layouts that break below 768px
- Fixed pixel widths instead of responsive units
- `!important` as a styling strategy
- Inline styles instead of CSS variables

### UX Anti-Patterns
- Modals that don't close with Escape or backdrop click
- Scroll hijacking without alternative
- Text with insufficient contrast (< 4.5:1)
- Generic CTAs ("Learn more", "Click here", "Submit")
- Autoplay anything without user consent
- Infinite scroll without a "back to top" mechanism
- Tooltips that require hovering (inaccessible on touch)

---

## 9. Quality Gates

Before delivering any frontend, verify these five gates. For the detailed 30+ item checklist, read `references/quality-checklist.md`.

### Gate 1 — Visual Coherence
All colors from CSS variables. Typography follows the defined scale. Spacing is consistent (from the spacing scale). No orphan styles.

### Gate 2 — Responsiveness
Renders correctly at 375px (mobile), 768px (tablet), 1280px (desktop). Navigation adapts. Images don't overflow. Text remains readable.

### Gate 3 — Component States
Every interactive element has: default, hover, focus-visible, active, disabled. Data components have: loading (skeleton), empty, error. Forms have: validation feedback.

### Gate 4 — Accessibility
Contrast ≥ 4.5:1. Focus visible everywhere. ARIA labels on icon buttons. Keyboard navigable. Skip-to-content present. `prefers-reduced-motion` respected.

### Gate 5 — Performance
Animations on transform/opacity only. `font-display: swap`. No layout thrashing. Lazy loading on below-fold images.

---

## Reference Files

Load these from `references/` based on the interface classification:

| File | When to Load | Content |
|---|---|---|
| `design-system-foundation.md` | Complex projects needing extended theming, dark mode template, alternative scales | Extended CSS variable templates, dark mode, color construction methods |
| `component-patterns.md` | SaaS, Data-Heavy, Transactional interfaces | States matrix, form patterns, navigation, data display, feedback components |
| `interface-playbooks.md` | Always recommended — pick relevant playbook(s) | Detailed recipes for each of the 5 interface categories |
| `font-pairings.md` | Marketing/Impact, Editorial, or when choosing fonts | 20+ curated Google Fonts pairings organized by aesthetic |
| `quality-checklist.md` | Before final delivery | 30+ verification items across 5 categories |
| `code-snippets.md` | When implementing common patterns | Ready-to-use CSS/JS patterns (dark mode toggle, scroll reveal, skeleton, toast, etc.) |
