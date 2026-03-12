# Analysis Methodology

> Full extraction techniques for reverse-engineering any UI. Load this before starting any clone.

---

## Phase 1 — Visual Reconnaissance

### 1.1 Full Page Capture Strategy

Never analyze a page from a single screenshot. Use this scrolling protocol:

```
Scroll position 0    → Screenshot (above the fold)
Scroll position 600  → Screenshot (trust bar / intro)
Scroll position 1200 → Screenshot (first content section)
Scroll position 1800 → Screenshot (product/feature sections)
...continue every ~600px until footer
Footer              → Screenshot (final CTA + footer)
```

For each screenshot, note:
- What section type is visible
- Dominant background color
- Content layout pattern (centered / split / grid / full-bleed)
- Any animations or interactive elements in view

### 1.2 Section Boundary Detection

Look for these visual signals that mark section transitions:
- Background color change
- Full-width divider line
- Significant whitespace gap (>48px)
- Shift in content density (text-heavy → image-heavy)
- Structural layout change (full-width → constrained container)

### 1.3 Viewport Comparison

If possible, capture at three widths:
- **Mobile (375px)** — does it use a hamburger? Does the grid collapse?
- **Tablet (768px)** — intermediate layout? Sidebar or stacked?
- **Desktop (1280px)** — primary design target for most e-commerce sites

---

## Phase 2 — Color Extraction

### 2.1 Automated Extraction (browser available)

```javascript
// Extract all non-transparent, non-white background colors
(function() {
  const seen = new Set();
  const result = [];
  document.querySelectorAll('*').forEach(el => {
    const cs = window.getComputedStyle(el);
    const bg = cs.backgroundColor;
    const color = cs.color;
    const border = cs.borderColor;
    [bg, color, border].forEach(val => {
      if (val &&
          val !== 'rgba(0, 0, 0, 0)' &&
          val !== 'rgb(255, 255, 255)' &&
          val !== 'rgb(0, 0, 0)' &&
          !seen.has(val)) {
        seen.add(val);
        result.push({
          element: el.tagName + (el.className ? '.' + [...el.classList].slice(0,2).join('.') : ''),
          value: val
        });
      }
    });
  });
  return JSON.stringify(result.slice(0, 40), null, 2);
})()
```

### 2.2 Color Role Classification

After extracting raw values, classify each color by role:

| Role | How to identify |
|---|---|
| **Brand primary** | Used on CTAs, logo, active states |
| **Brand secondary** | Used on secondary buttons, accents, links |
| **Background** | Large surface areas, body bg |
| **Surface** | Cards, panels, modals |
| **Text primary** | Body text, headings |
| **Text secondary** | Subtext, labels, captions |
| **Text muted** | Placeholder, disabled text |
| **Success** | Confirmation states, green badges |
| **Warning** | Alert banners, sale badges |
| **Error** | Validation errors, out-of-stock |
| **Overlay** | Semi-transparent backgrounds |

### 2.3 Gradient Detection

```javascript
// Find elements with gradient backgrounds
(function() {
  const gradients = [];
  document.querySelectorAll('*').forEach(el => {
    const bg = window.getComputedStyle(el).backgroundImage;
    if (bg && bg.includes('gradient')) {
      gradients.push({
        element: el.tagName + ' ' + el.className.split(' ').slice(0,2).join('.'),
        gradient: bg.substring(0, 120)
      });
    }
  });
  return JSON.stringify(gradients.slice(0, 10), null, 2);
})()
```

---

## Phase 3 — Typography Extraction

### 3.1 Font Family Detection

```javascript
// Get all font families in use
(function() {
  const fonts = new Set();
  document.querySelectorAll('*').forEach(el => {
    const ff = window.getComputedStyle(el).fontFamily;
    if (ff) fonts.add(ff.split(',')[0].trim().replace(/['"]/g, ''));
  });
  return [...fonts];
})()
```

### 3.2 Type Scale Extraction

```javascript
// Map font sizes used across the page
(function() {
  const sizeMap = {};
  document.querySelectorAll('h1,h2,h3,h4,h5,h6,p,a,button,label,span,li').forEach(el => {
    const cs = window.getComputedStyle(el);
    const key = `${Math.round(parseFloat(cs.fontSize))}px`;
    if (!sizeMap[key]) {
      sizeMap[key] = {
        size: cs.fontSize,
        weight: cs.fontWeight,
        lineHeight: cs.lineHeight,
        family: cs.fontFamily.split(',')[0],
        exampleTag: el.tagName,
        exampleText: el.textContent.trim().slice(0, 40)
      };
    }
  });
  return JSON.stringify(sizeMap, null, 2);
})()
```

### 3.3 Font Weight Usage

| Weight | Typical use |
|---|---|
| 400 | Body text, descriptions |
| 500 | Nav links, labels, secondary text |
| 600 | Subheadings, card titles, badges |
| 700 | Buttons, strong headings |
| 800-900 | Display/hero headings |

### 3.4 Google Fonts Detection

```javascript
// Check if Google Fonts are loaded
[...document.querySelectorAll('link[href*="fonts.googleapis"]')]
  .map(l => l.href)
```

---

## Phase 4 — Layout & Spacing

### 4.1 Grid Detection

```javascript
// Find CSS Grid containers
(function() {
  const grids = [];
  document.querySelectorAll('*').forEach(el => {
    const cs = window.getComputedStyle(el);
    if (cs.display === 'grid' || cs.display === 'inline-grid') {
      grids.push({
        element: el.tagName + ' ' + el.className.split(' ').slice(0,3).join(' '),
        columns: cs.gridTemplateColumns,
        rows: cs.gridTemplateRows,
        gap: cs.gap,
        childCount: el.children.length
      });
    }
  });
  return JSON.stringify(grids.slice(0, 15), null, 2);
})()
```

### 4.2 Container Width

```javascript
// Find max-width container
(function() {
  const containers = [];
  document.querySelectorAll('div, section, main, article').forEach(el => {
    const cs = window.getComputedStyle(el);
    const mw = cs.maxWidth;
    if (mw && mw !== 'none' && parseInt(mw) > 600) {
      containers.push({
        el: el.tagName + ' ' + el.className.split(' ').slice(0,2).join('.'),
        maxWidth: mw,
        padding: cs.paddingLeft + ' / ' + cs.paddingRight
      });
    }
  });
  return JSON.stringify([...new Set(containers.map(c => JSON.stringify(c)))].slice(0, 8).map(s => JSON.parse(s)), null, 2);
})()
```

### 4.3 Spacing Rhythm

Look for the base spacing unit by finding the smallest repeated gap:
- If smallest gap is **4px** → base unit is 4px (Tailwind-style)
- If smallest gap is **8px** → base unit is 8px (Material-style)
- Most e-commerce: 4px base with 8/16/24/32/48/64/96px rhythm

---

## Phase 5 — Component Inventory

### 5.1 Button Audit

For every button variant found, document:
- Background color + hover color
- Text color + font weight
- Padding (horizontal / vertical)
- Border radius
- Border (if any)
- Icon (if any, which side)
- Size variants (sm / md / lg)

### 5.2 Card Anatomy

For product/feature cards, document:
- Border vs shadow vs neither
- Border radius
- Image aspect ratio
- Content padding
- Hover effect (lift? glow? underline?)
- Badge position (top-left, top-right)
- CTA button style

### 5.3 Navigation Anatomy

- Height of nav bar (px)
- Logo position (left / centered)
- Link style (weight, color, underline on hover?)
- CTA button in nav (color, style)
- Mobile behavior (hamburger, slide-out, full overlay)
- Sticky behavior (always / on scroll / never)
- Transparent at top? (common in hero sections)

---

## Phase 6 — Interaction & Motion

### 6.1 Hover State Detection

Observe these on interaction:
- Buttons: color shift? shadow? scale?
- Cards: lift (translateY)? shadow increase? image zoom?
- Links: underline appear? color change?
- Images: overlay appear? zoom?

### 6.2 Scroll Behavior

- Does content fade/slide in as you scroll? (IntersectionObserver)
- Is the nav sticky?
- Is there a back-to-top button?
- Parallax on hero image?

### 6.3 Animation Timing

```javascript
// Check for CSS animation/transition rules
(function() {
  const transitions = new Set();
  document.querySelectorAll('*').forEach(el => {
    const t = window.getComputedStyle(el).transition;
    if (t && t !== 'all 0s ease 0s') transitions.add(t);
  });
  return [...transitions].slice(0, 15);
})()
```

---

## Phase 7 — Copy & Content Inventory

Document all text content in order:
- Page title / `<h1>`
- Hero headline + subheadline
- All `<h2>` section titles
- CTAs (exact button text)
- Badge labels (SALE, NEW, BESTSELLER, etc.)
- Trust signals (shipping, returns, guarantee copy)
- Footer tagline
- Copyright text

This inventory is your content map — reconstruction should use all of it verbatim.

---

## Output Template

After running all phases, produce this report before writing code:

```
## Clone Analysis Report — [Site Name]

### Mode: [Pixel-faithful / Inspired / Migration / Extraction]

### Token Map
PALETTE: primary=#xxx, secondary=#xxx, accent=#xxx, bg=#xxx, surface=#xxx,
         text-primary=#xxx, text-secondary=#xxx, text-muted=#xxx
FONTS: display=[name] weights=[list], body=[name] weights=[list]
SCALE: [list of px values observed: 12, 14, 16, 20, 24, 32, 48, 64...]
SPACING: base=4px, rhythm=[8,16,24,32,48,64,96]
RADIUS: sm=4px, md=8px, lg=14px, pill=9999px
SHADOWS: card=[value], elevated=[value]
MOTION: hover=[150ms ease], reveal=[scroll-triggered fade-up]

### Section Inventory
1. [section type] — [layout] — [bg color] — [key elements]
2. [section type] — [layout] — [bg color] — [key elements]
...

### Asset Inventory
- Logo: [description]
- Images: [list + purpose]
- Icons: [library or custom]
- Fonts: [Google Fonts URL if found]

### Notes & Observations
- [anything unusual, complex, or requiring special attention]
```
