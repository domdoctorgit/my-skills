# Extraction Checklist

> 50-point checklist to run before starting any clone. Never skip this phase.
> Mark each item as ✅ confirmed, ⚠️ uncertain, or ❌ not present.

---

## Block 1 — Visual Reconnaissance (10 items)

- [ ] **1. Full page scrolled** — every section captured via screenshot
- [ ] **2. Above-the-fold identified** — what the user sees at 0px scroll
- [ ] **3. Section count confirmed** — exact number of distinct content blocks
- [ ] **4. Section order documented** — top-to-bottom sequence mapped
- [ ] **5. Viewport tested at 375px** — mobile layout observed
- [ ] **6. Viewport tested at 768px** — tablet layout observed
- [ ] **7. Viewport tested at 1280px** — desktop layout observed
- [ ] **8. Sticky nav confirmed** — does nav follow on scroll?
- [ ] **9. Announcement bar present?** — above nav or inside nav
- [ ] **10. Footer captured** — all columns and bottom bar visible

---

## Block 2 — Color Tokens (10 items)

- [ ] **11. Brand primary color** — exact hex extracted
- [ ] **12. Brand secondary color** — exact hex extracted
- [ ] **13. Accent/highlight color** — used for badges, CTAs
- [ ] **14. Page background** — main page bg color
- [ ] **15. Card/surface color** — bg of cards and panels
- [ ] **16. Text primary** — main body/heading text color
- [ ] **17. Text secondary** — subtext, descriptions
- [ ] **18. Text muted** — placeholder, small labels
- [ ] **19. Gradient directions** — any gradients documented (start → end color + angle)
- [ ] **20. Dark sections** — dark bg color (footer, manifesto, nav)

---

## Block 3 — Typography (8 items)

- [ ] **21. Display/heading font family** — exact name confirmed
- [ ] **22. Body font family** — exact name confirmed
- [ ] **23. Font weights used** — list all (400, 600, 700, 900, etc.)
- [ ] **24. Hero headline size** — in px or rem
- [ ] **25. Section title size** — h2 equivalent
- [ ] **26. Body text size** — base paragraph size
- [ ] **27. Small/label text size** — badges, categories, metadata
- [ ] **28. Google Fonts URL captured** — if applicable, exact URL extracted

---

## Block 4 — Layout & Spacing (8 items)

- [ ] **29. Container max-width** — 1200px? 1280px? 1440px?
- [ ] **30. Container horizontal padding** — px value on left/right
- [ ] **31. Section vertical padding** — top/bottom whitespace per section
- [ ] **32. Hero grid structure** — 1-column centered or 2-column split?
- [ ] **33. Product grid columns** — 2, 3, or 4 at desktop
- [ ] **34. Card aspect ratio** — product image width:height ratio
- [ ] **35. Base spacing unit** — 4px or 8px rhythm?
- [ ] **36. Gaps in grids/flex** — gap between cards, between items

---

## Block 5 — Components Inventory (8 items)

- [ ] **37. Primary CTA button** — color, size, radius, text, hover
- [ ] **38. Secondary CTA button** — ghost? outline? different color?
- [ ] **39. Badge system** — BESTSELLER, NEW, SALE styles documented
- [ ] **40. Star rating** — present on cards? style?
- [ ] **41. Price display** — current + original strikethrough + discount %?
- [ ] **42. Installment text** — "Nx de R$XX sem juros" present?
- [ ] **43. Trust icons style** — emoji? SVG? colored circle bg?
- [ ] **44. Filter/tab pills** — present? style of active state?

---

## Block 6 — Assets & Content (8 items)

- [ ] **45. Logo format** — SVG? PNG? text-only? colors?
- [ ] **46. Hero image** — person photo? product? illustration? none?
- [ ] **47. Product images** — real photos available? what format?
- [ ] **48. Background textures** — any noise/pattern/grain overlays?
- [ ] **49. All CTA text captured** — exact button labels
- [ ] **50. All section headlines** — exact h1, h2, h3 text documented

---

## Pre-Code Gate

Before writing a single line of code, verify:

**Required (block if missing):**
- [ ] At least 8 of 10 color tokens identified
- [ ] Both font families confirmed
- [ ] Section count and order confirmed
- [ ] Container max-width confirmed
- [ ] Primary CTA button style documented

**Strongly recommended:**
- [ ] Mobile layout observed at 375px
- [ ] All headline text captured verbatim
- [ ] Product card structure documented

**Nice to have (document as TODO if missing):**
- [ ] Exact hover states observed
- [ ] Animation/transition timing values
- [ ] Icon library identified

---

## Uncertainty Protocol

For any item marked ⚠️ uncertain:

1. **Make a reasonable inference** based on the design system patterns
2. **Document the assumption** clearly in the Delta Notes
3. **Use a variable** (not hardcoded) so it's easy to update
4. **Add a comment** in the code: `/* assumed value — verify with source */`

Never silently guess. Always surface uncertainty.

---

## Asset Replacement Guide Template

After cloning, produce this table:

| Placeholder | Description | Real asset needed | Notes |
|---|---|---|---|
| `.hero__circle-frame` | Hero model photo | Woman 50+, active/athletic, outdoor | Matches Amazon store imagery |
| `.brand-story__image-frame` | Brand story lifestyle photo | Same model or similar | Aspect ratio 4:5 |
| `.manifesto__image-frame` | Manifesto photo | Senior man, sunset/outdoors | Emotional, warm tones |
| `product-card__image` × 6 | Product bottle photos | Official Dom Doctor product shots | White or light bg preferred |
| `.nav__logo-icon` | SVG logo mark | Official Dom Doctor logo SVG | Current SVG is approximation |
| `footer__social` icons | Social media icons | Brand's actual social profiles + SVG icons | Instagram, Facebook, YouTube, TikTok |
