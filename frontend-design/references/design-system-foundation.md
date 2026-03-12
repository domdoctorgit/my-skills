# Design System Foundation — Extended Reference

> Load this file for complex projects needing extended theming, dark mode, alternative typographic scales, or color system construction.

## Table of Contents
1. Dark Mode Template
2. Color Construction Methods
3. Alternative Typographic Scales
4. Extended Shadow System
5. Z-Index Convention
6. Border & Divider Patterns
7. Dark Mode Toggle (Functional Code)

---

## 1. Dark Mode Template

Apply by swapping CSS variable values. Use `[data-theme="dark"]` for manual toggle or `@media (prefers-color-scheme: dark)` for system preference.

```css
[data-theme="dark"] {
  --color-bg-primary: #0A0A0A;
  --color-bg-secondary: #141414;
  --color-bg-tertiary: #1F1F1F;
  --color-surface: #1A1A1A;
  --color-text-primary: #F5F5F5;
  --color-text-secondary: #A3A3A3;
  --color-text-muted: #666666;
  --color-accent: #3B82F6;
  --color-accent-hover: #60A5FA;
  --color-accent-subtle: #1E3A5F;
  --color-success: #22C55E;
  --color-warning: #F59E0B;
  --color-error: #EF4444;
  --color-border: #2A2A2A;
  --color-border-strong: #404040;

  --shadow-xs: 0 1px 2px rgba(0,0,0,0.3);
  --shadow-sm: 0 1px 3px rgba(0,0,0,0.4), 0 1px 2px rgba(0,0,0,0.3);
  --shadow-md: 0 4px 6px rgba(0,0,0,0.35), 0 2px 4px rgba(0,0,0,0.3);
  --shadow-lg: 0 10px 15px rgba(0,0,0,0.4), 0 4px 6px rgba(0,0,0,0.3);
  --shadow-xl: 0 20px 25px rgba(0,0,0,0.45), 0 8px 10px rgba(0,0,0,0.3);
  --shadow-2xl: 0 25px 50px rgba(0,0,0,0.5);
}
```

Key rules for dark mode:
- Accent colors often need to be slightly lighter (shift 1-2 stops toward bright)
- Shadows need higher opacity since dark backgrounds absorb light
- Borders become more important for defining component boundaries (slightly lighter than surface)
- Don't invert images — use `filter: brightness(0.85)` if needed
- Avoid pure white text (#FFFFFF) on pure black (#000000) — reduces eye strain to use off-white on near-black

---

## 2. Color Construction Methods

### 60-30-10 Allocation
- **60% Dominant**: Background surfaces (`--color-bg-primary`, `--color-bg-secondary`)
- **30% Secondary**: Cards, navigation, section backgrounds (`--color-surface`, `--color-bg-tertiary`)
- **10% Accent**: CTAs, active indicators, badges, highlights (`--color-accent`)

### Palette Generation from a Single Accent

Given one accent color, derive the full palette:

1. **Accent** → The chosen brand/accent color
2. **Accent-hover** → 10-15% darker (mix with black) for hover states
3. **Accent-subtle** → 90% lighter (mix with background) for subtle backgrounds
4. **Success** → Green family (keep same saturation level as accent)
5. **Warning** → Amber/orange family
6. **Error** → Red family
7. **Neutrals** → Desaturated version of accent hue for grays (adds warmth or coolness to the palette)

### Palette Styles by Interface Type

**Warm/Organic**: Start from amber/terracotta accent, warm grays (gray mixed with 5% orange)
**Cool/Technical**: Start from blue/cyan accent, cool grays (gray mixed with 5% blue)
**High Energy**: Start from vibrant red/magenta accent, near-neutral grays for contrast
**Earthy/Natural**: Start from forest green/olive accent, warm beige backgrounds
**Luxury/Refined**: Start from gold/deep purple accent, very dark or very light backgrounds with high contrast

---

## 3. Alternative Typographic Scales

The SKILL.md default uses Major Third (1.250). Alternative scales for different contexts:

### Minor Third (1.200) — Compact interfaces, data-heavy
```
xs: 0.75rem | sm: 0.833rem | base: 1rem | lg: 1.2rem
xl: 1.44rem | 2xl: 1.728rem | 3xl: 2.074rem | 4xl: 2.488rem
```
Best for: Dashboards, admin panels, dense UIs where space is premium.

### Perfect Fourth (1.333) — Bold, editorial
```
xs: 0.75rem | sm: 0.875rem | base: 1rem | lg: 1.333rem
xl: 1.777rem | 2xl: 2.369rem | 3xl: 3.157rem | 4xl: 4.209rem
```
Best for: Marketing pages, editorial layouts, portfolios where headings need drama.

### Perfect Fifth (1.500) — High impact, hero-driven
```
xs: 0.75rem | sm: 0.875rem | base: 1rem | lg: 1.5rem
xl: 2.25rem | 2xl: 3.375rem | 3xl: 5.063rem | 4xl: 7.594rem
```
Best for: Single-page impact pieces, presentations, large-screen displays.

### Choosing a Scale
- More contrast between heading sizes → more dramatic, editorial feel
- Less contrast → more uniform, professional, information-dense feel
- SaaS/Data: Minor Third or Major Third
- Marketing: Perfect Fourth or Perfect Fifth
- Editorial: Perfect Fourth

---

## 4. Extended Shadow System

Shadows create elevation hierarchy. Use consistently to indicate interactive depth.

| Token | Elevation | Use Case |
|---|---|---|
| `--shadow-xs` | Resting | Subtle borders, input fields |
| `--shadow-sm` | Slight lift | Cards, dropdown triggers |
| `--shadow-md` | Elevated | Hovered cards, active elements |
| `--shadow-lg` | Floating | Dropdowns, popovers, floating panels |
| `--shadow-xl` | Overlay | Modals, drawers, slide-over panels |
| `--shadow-2xl` | Maximum | Full-screen overlays, critical alerts |

**Interaction pattern**: Element at `--shadow-sm` → hover lifts to `--shadow-md` → active presses to `--shadow-xs`:
```css
.card {
  box-shadow: var(--shadow-sm);
  transition: box-shadow var(--transition-fast);
}
.card:hover {
  box-shadow: var(--shadow-md);
}
.card:active {
  box-shadow: var(--shadow-xs);
}
```

---

## 5. Z-Index Convention

Prevent z-index wars with a predefined scale:

| Token | Value | Usage |
|---|---|---|
| `--z-dropdown` | 100 | Dropdown menus, autocomplete |
| `--z-sticky` | 200 | Sticky headers, fixed sidebars |
| `--z-overlay` | 300 | Backdrop/overlay behind modals |
| `--z-modal` | 400 | Modal dialogs, slide-over drawers |
| `--z-toast` | 500 | Toast notifications |
| `--z-tooltip` | 600 | Tooltips (always on top) |

Rule: never use arbitrary z-index values. If something needs to be above a modal, it's a tooltip (600). If it conflicts, rethink the layout.

---

## 6. Border & Divider Patterns

```css
/* Subtle separator */
.divider {
  border: none;
  border-top: 1px solid var(--color-border);
  margin: var(--space-6) 0;
}

/* Section boundary */
.divider-strong {
  border-top: 1px solid var(--color-border-strong);
  margin: var(--space-12) 0;
}

/* Card border */
.bordered {
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
}

/* Focus ring (accessibility) */
.focus-ring:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}
```

---

## 7. Dark Mode Toggle — Functional Code

### HTML/Vanilla JS
```html
<button id="theme-toggle" aria-label="Toggle dark mode">
  <span class="icon-sun">☀️</span>
  <span class="icon-moon">🌙</span>
</button>

<script>
  const toggle = document.getElementById('theme-toggle');
  const root = document.documentElement;

  // Check for stored preference or system preference
  const stored = localStorage.getItem('theme');
  const systemDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
  const initial = stored || (systemDark ? 'dark' : 'light');
  root.setAttribute('data-theme', initial);

  toggle.addEventListener('click', () => {
    const current = root.getAttribute('data-theme');
    const next = current === 'dark' ? 'light' : 'dark';
    root.setAttribute('data-theme', next);
    localStorage.setItem('theme', next);
  });
</script>

<style>
  [data-theme="light"] .icon-moon { display: none; }
  [data-theme="dark"] .icon-sun { display: none; }
</style>
```

### React (with state)
```jsx
const [theme, setTheme] = useState(() => {
  if (typeof window !== 'undefined') {
    return window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
  }
  return 'light';
});

useEffect(() => {
  document.documentElement.setAttribute('data-theme', theme);
}, [theme]);

const toggleTheme = () => setTheme(prev => prev === 'dark' ? 'light' : 'dark');
```

Note: In Claude artifacts, localStorage is not available. Use React state only and default to system preference via `matchMedia`.
