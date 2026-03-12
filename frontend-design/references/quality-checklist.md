# Quality Checklist

> Run through this checklist before delivering any frontend. Items marked [CRITICAL] must pass — they represent accessibility, usability, or correctness issues. Items marked [RECOMMENDED] improve quality significantly.

---

## Gate 1: Visual Coherence

- [ ] [CRITICAL] All colors come from CSS variables (no hardcoded hex in component styles)
- [ ] [CRITICAL] Typography follows the defined scale (no arbitrary font sizes)
- [ ] [CRITICAL] Spacing uses the spacing scale (no arbitrary pixel values)
- [ ] [RECOMMENDED] Font weights are intentional (400 body, 500 labels, 600 emphasis, 700 headings)
- [ ] [RECOMMENDED] Border radius is consistent (same token for same component type)
- [ ] [RECOMMENDED] Shadow usage follows elevation hierarchy (not random)
- [ ] [RECOMMENDED] Color palette follows 60-30-10 distribution
- [ ] [RECOMMENDED] No more than 2 font families loaded

---

## Gate 2: Responsiveness

- [ ] [CRITICAL] Page renders without horizontal scroll at 375px viewport width
- [ ] [CRITICAL] Text is readable without zooming at 375px (min 14px body, 12px labels)
- [ ] [CRITICAL] Navigation is accessible on mobile (hamburger, bottom nav, or adapted layout)
- [ ] [RECOMMENDED] Images don't overflow containers (max-width: 100%)
- [ ] [RECOMMENDED] Tables have horizontal scroll wrapper on mobile
- [ ] [RECOMMENDED] Touch targets are at least 44x44px on mobile

---

## Gate 3: Component States

- [ ] [CRITICAL] Buttons have: hover, focus-visible, active, disabled states
- [ ] [CRITICAL] Links have: hover and focus-visible states
- [ ] [CRITICAL] Form inputs have: focus, error, disabled states
- [ ] [CRITICAL] Forms show validation errors inline (not just on submit)
- [ ] [RECOMMENDED] Cards have: hover state (lift or border change)
- [ ] [RECOMMENDED] Data components have: loading skeleton, empty state, error state
- [ ] [RECOMMENDED] Toggles/checkboxes have: transition animation between states
- [ ] [RECOMMENDED] Disabled elements have: reduced opacity (0.5-0.6) + `cursor: not-allowed`

---

## Gate 4: Accessibility

- [ ] [CRITICAL] Text contrast ratio ≥ 4.5:1 against background (WCAG AA)
- [ ] [CRITICAL] Large text (18px+ or 14px+ bold) contrast ≥ 3:1
- [ ] [CRITICAL] Focus indicator visible on all interactive elements (never `outline: none` without replacement)
- [ ] [CRITICAL] Icon-only buttons have `aria-label`
- [ ] [CRITICAL] Form inputs have associated `<label>` elements
- [ ] [CRITICAL] Page uses semantic HTML (header, main, nav, footer — not all divs)
- [ ] [RECOMMENDED] Skip-to-content link as first focusable element
- [ ] [RECOMMENDED] Dynamic content uses `aria-live` regions
- [ ] [RECOMMENDED] Color is not the sole indicator of state (add icons or text)
- [ ] [RECOMMENDED] `prefers-reduced-motion` respected for all animations
- [ ] [RECOMMENDED] Heading hierarchy is sequential (h1 → h2 → h3, no skipping)

---

## Gate 5: Performance

- [ ] [CRITICAL] Animations use only `transform` and `opacity` (no layout-triggering properties)
- [ ] [CRITICAL] Google Fonts use `font-display: swap`
- [ ] [RECOMMENDED] Below-fold images use `loading="lazy"`
- [ ] [RECOMMENDED] Images have explicit `width` and `height` (prevents CLS)
- [ ] [RECOMMENDED] No JavaScript-driven scroll position animations unless behind `prefers-reduced-motion`
- [ ] [RECOMMENDED] Event listeners on scroll/resize are debounced

---

## Quick Self-Test

Before delivery, mentally walk through these scenarios:

1. **Mobile user**: Can I complete the primary task on a 375px screen?
2. **Keyboard user**: Can I navigate everything with Tab, Enter, Escape, arrow keys?
3. **Screen reader**: Do interactive elements have clear labels? Is heading order logical?
4. **Slow connection**: What does the page look like before fonts and images load?
5. **Dark mode**: If implemented, does everything remain readable and aesthetic?
6. **First-time user**: Is the empty state helpful? Does the interface explain itself?
7. **Error case**: What happens when something fails? Is there a graceful message?
