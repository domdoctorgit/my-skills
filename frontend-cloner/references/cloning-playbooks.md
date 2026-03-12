# Cloning Playbooks

> Section-by-section reconstruction recipes. Each playbook tells you exactly what to extract and how to rebuild it.

---

## Playbook 1 — Hero Section

### What to extract
- Background: solid color / gradient / image / video
- Layout: centered / split-left / split-right / fullscreen
- Headline: font, size, weight, color, line-height, max-width
- Subheadline: font, size, color, max-width
- CTA buttons: count, style, text, hierarchy (primary/secondary)
- Visual element: product photo / person / illustration / none
- Social proof snippet: star rating / counter / trust badge
- Animation: entrance animation? parallax?

### Reconstruction template

```html
<section class="hero">
  <!-- Background layer (gradient/image/color) -->

  <!-- Optional: decorative shapes -->
  <div class="hero__shape" aria-hidden="true"></div>

  <div class="container">
    <div class="hero__inner">    <!-- grid: 1fr or 1fr 1fr -->

      <div class="hero__content">
        <div class="hero__badge">[ badge text ]</div>      <!-- optional -->
        <h1 class="hero__title">[ headline ]</h1>
        <p class="hero__subtitle">[ subheadline ]</p>
        <div class="hero__stats">[ counters ]</div>        <!-- optional -->
        <div class="hero__ctas">
          <a href="#" class="btn-primary">[ CTA 1 ]</a>
          <a href="#" class="btn-secondary">[ CTA 2 ]</a>  <!-- optional -->
        </div>
      </div>

      <div class="hero__visual">
        <!-- image / illustration / product mock -->
        <!-- floating trust cards (optional) -->
      </div>

    </div>
  </div>
</section>
```

### Common hero patterns

| Type | CSS approach |
|---|---|
| Dark gradient + text | `background: linear-gradient(135deg, #dark 0%, #darker 100%)` |
| Split color (left dark / right light) | `background: linear-gradient(90deg, #dark 50%, #light 50%)` |
| Full-bleed photo | `background-image: url(...)` + `background-size: cover` + overlay |
| Video background | `<video autoplay muted loop playsinline>` + overlay |
| Geometric shapes | CSS pseudo-elements with `clip-path` or `border-radius` |

---

## Playbook 2 — Trust/Social Proof Bar

### What to extract
- Background: white / light / brand color
- Items: count (typically 3-5), icon style, label, sublabel
- Dividers: present? vertical line or dot?
- Layout: flex horizontal / grid / scrolling on mobile

### Reconstruction template

```html
<div class="trust-bar">
  <div class="container">
    <div class="trust-bar__inner">  <!-- display: flex, justify: center, gap: large -->

      <div class="trust-item">
        <div class="trust-item__icon">[ icon/emoji ]</div>
        <div class="trust-item__text">
          <strong>[ Label ]</strong>
          <span>[ sublabel ]</span>
        </div>
      </div>

      <div class="trust-divider" aria-hidden="true"></div>  <!-- optional -->

      <!-- repeat for each item -->
    </div>
  </div>
</div>
```

### Trust item icon patterns
- Rounded circle with brand-color bg + emoji/SVG inside
- Simple emoji (🚚 📦 🔒 ⭐ 🏆)
- Filled icon from icon library

---

## Playbook 3 — Featured Product (Split Banner)

### What to extract
- Background: solid brand color / gradient / image overlay
- Layout: content-left + image-right OR image-left + content-right
- Label: category tag / "Destaque" / product line badge
- Headline: size, font, color
- Description: length, color
- Benefits list: checkmarks? icons? bullet style?
- CTA: button style, text with price or without
- Image: product photo / bottle mock / illustration

### Reconstruction template

```html
<section class="featured-product featured-[color]">
  <div class="container">
    <div class="featured-product__inner">  <!-- grid: 1fr 1fr -->

      <!-- Content side -->
      <div class="featured-product__content">
        <div class="featured-product__label">[ badge ]</div>
        <h2 class="featured-product__title">[ headline ]</h2>
        <p class="featured-product__desc">[ description ]</p>

        <ul class="featured-product__benefits">
          <li>
            <span class="benefit-check">✓</span>
            [ benefit text ]
          </li>
          <!-- repeat -->
        </ul>

        <a href="#" class="btn-white">[ CTA — R$XX,XX ]</a>
      </div>

      <!-- Image side -->
      <div class="featured-product__image-area">
        <!-- product image or placeholder -->
      </div>

    </div>
  </div>
</section>
```

### Alternating pattern
When source has multiple featured products alternating left/right:
- Add `.featured-product--reverse` modifier
- On `.featured-product--reverse .featured-product__inner`: `direction: rtl` or swap grid column order

---

## Playbook 4 — Product Grid

### What to extract
- Column count at desktop (2 / 3 / 4 / 5)
- Card structure: image aspect ratio, body padding, badge system
- Price display: discount badge? original price strikethrough? installments?
- Rating: stars + count?
- CTA: button style (full-width? icon only? text?)
- Hover effects: lift? overlay? quick-add?
- Filter: tabs? dropdown? pills?

### Card reconstruction template

```html
<article class="product-card">
  <div class="product-card__image">
    <!-- image or placeholder -->
    <span class="product-card__badge badge-[type]">[ label ]</span>
    <button class="product-card__wishlist" aria-label="Favoritar [ name ]">♡</button>
  </div>

  <div class="product-card__body">
    <div class="product-card__category">[ category ]</div>
    <h3 class="product-card__name">[ product name ]</h3>

    <div class="product-card__rating">
      <span class="stars" aria-label="[ X ] estrelas">★★★★★</span>
      <span class="rating-count">([ N ] avaliações)</span>
    </div>

    <div class="product-card__pricing">
      <span class="price-current">R$[ XX,XX ]</span>
      <span class="price-original">R$[ XX,XX ]</span>    <!-- if discounted -->
      <span class="price-discount">-[ X ]%</span>        <!-- if discounted -->
    </div>

    <div class="product-card__installment">
      ou [ N ]x de R$[ XX,XX ] sem juros
    </div>

    <button class="btn-add-cart">Adicionar ao carrinho</button>
  </div>
</article>
```

### Badge color system (standard)
```css
.badge-bestseller { background: #f59e0b; color: #fff; }   /* amber */
.badge-new        { background: #16a34a; color: #fff; }   /* green */
.badge-sale       { background: #dc2626; color: #fff; }   /* red */
.badge-limited    { background: #1a1a1a; color: #fff; }   /* dark */
.badge-free-ship  { background: #2563eb; color: #fff; }   /* blue */
```

---

## Playbook 5 — Announcement/Promo Banner

### What to extract
- Background: brand primary / dark navy / gradient
- Layout: text-left + image-right OR centered text only
- Pre-launch cues: "Em breve", countdown timer, notify button
- Product lineup: row of bottles/products shown

### Reconstruction template

```html
<section class="promo-banner">
  <div class="container">
    <div class="promo-banner__inner">

      <div class="promo-banner__content">
        <div class="promo-banner__tag">[ ✦ Em breve / Lançamento ]</div>
        <h2 class="promo-banner__title">[ headline ]</h2>
        <p class="promo-banner__subtitle">[ description ]</p>
        <a href="#" class="btn-outline-white">[ CTA ]</a>
      </div>

      <div class="promo-banner__visual">
        <!-- product lineup / single hero image -->
      </div>

    </div>
  </div>
</section>
```

---

## Playbook 6 — Brand Manifesto / Story Section

### What to extract
- Background: dark (navy/black) with subtle overlay, or light
- Quote mark: oversized decorative character?
- Headline: size, font, color, italic accent word?
- Body copy: tone (emotional, factual, scientific)
- Value grid: 2x2 or 3-column? icon + label + desc?
- Photo: person / lifestyle / product atmosphere

### Reconstruction template

```html
<section class="manifesto">
  <div class="container">
    <div class="manifesto__inner">  <!-- grid: 1fr 1fr -->

      <div class="manifesto__image-area">
        <!-- lifestyle photo with rounded corners -->
      </div>

      <div class="manifesto__content">
        <div class="manifesto__quote-mark" aria-hidden="true">"</div>
        <h2 class="manifesto__tagline">
          [ headline with ]
          <span class="highlight">[ accent word ]</span>
        </h2>
        <p class="manifesto__body">[ brand story paragraph ]</p>

        <div class="manifesto__values">
          <div class="manifesto__value">
            <div class="manifesto__value-icon">[ emoji/icon ]</div>
            <div class="manifesto__value-label">[ title ]</div>
            <div class="manifesto__value-desc">[ 1-line desc ]</div>
          </div>
          <!-- repeat 3-4 times -->
        </div>
      </div>

    </div>
  </div>
</section>
```

---

## Playbook 7 — Navigation Bar

### What to extract
- Height (px)
- Background: white / transparent / dark / brand
- Logo: left aligned? centered?
- Nav links: count, style, hover behavior
- Right side: search? cart? account? CTA button?
- Sticky: always / on scroll / not sticky
- Mobile: hamburger → drawer? overlay? bottom nav?
- Announcement bar above nav?

### Reconstruction template

```html
<!-- Optional announcement bar -->
<div class="announcement-bar">
  [ message ] — <a href="#">[ link ]</a>
</div>

<nav class="nav" id="main-nav">
  <div class="container">
    <div class="nav__inner">

      <a href="/" class="nav__logo">
        <!-- SVG logo or text logo -->
      </a>

      <ul class="nav__links" role="list">
        <li><a href="#section">[ Link ]</a></li>
        <!-- repeat -->
      </ul>

      <div class="nav__actions">
        <!-- cart, search, account icons -->
        <a href="#cart" class="nav__cart">[ cart icon ] Carrinho</a>
        <a href="#shop" class="btn-nav-cta">[ CTA ]</a>
      </div>

      <button class="nav__hamburger" id="nav-toggle" aria-label="Abrir menu" aria-expanded="false">
        <span></span><span></span><span></span>
      </button>

    </div>
  </div>
</nav>
```

---

## Playbook 8 — Footer

### What to extract
- Background color (usually dark)
- Column count and topics (Products, Company, Support, Legal)
- Brand column: logo + tagline + socials?
- Newsletter signup?
- Payment badges?
- Legal line: copyright + CNPJ?

### Reconstruction template

```html
<footer>
  <div class="container">
    <div class="footer__top">  <!-- grid: 2fr 1fr 1fr 1fr typically -->

      <!-- Brand column -->
      <div class="footer__brand">
        [ logo ]
        <p class="footer__tagline">[ tagline ]</p>
        <div class="footer__socials">
          <a href="#" class="footer__social" aria-label="Instagram">[ icon ]</a>
          <!-- repeat -->
        </div>
      </div>

      <!-- Link columns -->
      <nav aria-label="[ Column Title ]">
        <h3 class="footer__col-title">[ TITLE ]</h3>
        <ul class="footer__col-links">
          <li><a href="/[ slug ]">[ Link ]</a></li>
          <!-- repeat -->
        </ul>
      </nav>
      <!-- repeat columns -->

    </div>

    <div class="footer__bottom">
      <p class="footer__copy">© [ year ] [ Brand ]. Todos os direitos reservados.</p>
      <div class="footer__payments">
        <span class="payment-badge">VISA</span>
        <span class="payment-badge">MASTER</span>
        <span class="payment-badge">PIX</span>
        <!-- etc -->
      </div>
    </div>

  </div>
</footer>
```

---

## Playbook 9 — Filter Bar / Category Tabs

### What to extract
- Style: pills / tabs / dropdown / sidebar
- Active state: background fill? underline? border?
- Count badge on pills?
- "All" / "Todos" option?
- Behavior: filter live? navigate to page?

### Reconstruction template (pills style)

```html
<div class="filter-bar" role="group" aria-label="Filtrar por categoria">
  <button class="filter-pill active" aria-pressed="true">Todos</button>
  <button class="filter-pill" aria-pressed="false">[ Category ]</button>
  <!-- repeat -->
</div>
```

```css
.filter-pill {
  padding: var(--space-2) var(--space-5);
  border-radius: var(--radius-full);
  border: 1.5px solid var(--color-border);
  background: var(--color-surface);
  color: var(--color-text-secondary);
  font-weight: 600;
  cursor: pointer;
  transition: all 150ms ease;
}
.filter-pill.active,
.filter-pill:hover {
  border-color: var(--color-accent);
  background: var(--color-accent-subtle);
  color: var(--color-accent);
}
```

---

## Playbook 10 — Interactive Feedback Patterns

### Add to Cart button feedback

```javascript
document.querySelectorAll('.btn-add-cart').forEach(btn => {
  btn.addEventListener('click', () => {
    const original = btn.innerHTML;
    btn.innerHTML = '✓ Adicionado!';
    btn.style.background = '[ darker shade of btn color ]';
    btn.disabled = true;
    setTimeout(() => {
      btn.innerHTML = original;
      btn.style.background = '';
      btn.disabled = false;
    }, 1800);
  });
});
```

### Wishlist toggle

```javascript
document.querySelectorAll('.btn-wishlist').forEach(btn => {
  btn.addEventListener('click', () => {
    const liked = btn.dataset.liked === 'true';
    btn.dataset.liked = !liked;
    btn.textContent = liked ? '♡' : '♥';
    btn.style.color = liked ? '' : '#e53e3e';
  });
});
```

### Scroll reveal (IntersectionObserver)

```javascript
const observer = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      e.target.classList.add('visible');
      observer.unobserve(e.target);
    }
  });
}, { threshold: 0.08, rootMargin: '0px 0px -20px 0px' });

requestAnimationFrame(() => {
  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
});
```

```css
@media (prefers-reduced-motion: no-preference) {
  .reveal {
    opacity: 0;
    transform: translateY(24px);
    transition: opacity 0.65s cubic-bezier(0.16, 1, 0.3, 1),
                transform 0.65s cubic-bezier(0.16, 1, 0.3, 1);
  }
  .reveal.visible { opacity: 1; transform: translateY(0); }
  .reveal-delay-1 { transition-delay: 0.1s; }
  .reveal-delay-2 { transition-delay: 0.2s; }
  .reveal-delay-3 { transition-delay: 0.3s; }
}
```
