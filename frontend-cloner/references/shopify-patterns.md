# Shopify Migration Patterns

> Platform-specific patterns for migrating cloned designs into Shopify. Load this when the target is a Shopify store.

---

## 1. Shopify Architecture Overview

```
theme/
├── layout/
│   └── theme.liquid          ← global shell: <html>, <head>, <body>, nav, footer
├── templates/
│   ├── index.liquid           ← homepage
│   ├── collection.liquid      ← product listing page
│   └── product.liquid         ← product detail page
├── sections/
│   ├── hero-banner.liquid     ← each LV section = one file here
│   ├── featured-product.liquid
│   ├── product-grid.liquid
│   └── footer.liquid
├── snippets/
│   ├── product-card.liquid    ← reusable card component
│   └── icon-cart.liquid
├── assets/
│   ├── theme.css              ← global styles
│   └── theme.js               ← global JS
└── config/
    └── settings_schema.json   ← theme editor controls
```

---

## 2. Converting HTML Sections to Liquid

### Static HTML → Shopify Section

Every `<section>` in the cloned HTML becomes a file in `/sections/`.

**Original HTML:**
```html
<section class="hero" style="background: #131921;">
  <div class="container">
    <h1>Longevidade começa com escolhas diárias</h1>
    <p>Suplementos desenvolvidos por especialistas...</p>
    <a href="#produtos" class="btn-primary">Ver produtos</a>
  </div>
</section>
```

**Shopify `/sections/hero-banner.liquid`:**
```liquid
<section class="hero" style="background: {{ section.settings.bg_color }};">
  <div class="container">
    <h1>{{ section.settings.headline }}</h1>
    <p>{{ section.settings.subheadline }}</p>
    <a href="{{ section.settings.cta_url }}" class="btn-primary">
      {{ section.settings.cta_text }}
    </a>
  </div>
</section>

{% schema %}
{
  "name": "Hero Banner",
  "settings": [
    {
      "type": "color",
      "id": "bg_color",
      "label": "Background Color",
      "default": "#131921"
    },
    {
      "type": "text",
      "id": "headline",
      "label": "Headline",
      "default": "Longevidade começa com escolhas diárias"
    },
    {
      "type": "textarea",
      "id": "subheadline",
      "label": "Subheadline",
      "default": "Suplementos desenvolvidos por especialistas..."
    },
    {
      "type": "url",
      "id": "cta_url",
      "label": "CTA URL"
    },
    {
      "type": "text",
      "id": "cta_text",
      "label": "CTA Button Text",
      "default": "Ver produtos"
    }
  ],
  "presets": [
    {
      "name": "Hero Banner"
    }
  ]
}
{% endschema %}
```

---

## 3. Product Card → Snippet

The product card HTML becomes `/snippets/product-card.liquid`:

```liquid
{%- comment -%}
  Usage: {% render 'product-card', product: product %}
{%- endcomment -%}

<article class="product-card">
  <div class="product-card__image">
    <a href="{{ product.url }}">
      {%- if product.featured_image -%}
        <img
          src="{{ product.featured_image | image_url: width: 600 }}"
          alt="{{ product.featured_image.alt | escape }}"
          width="600"
          height="600"
          loading="lazy"
        >
      {%- else -%}
        <div class="product-card__image-placeholder">
          <span>{{ product.title }}</span>
        </div>
      {%- endif -%}
    </a>

    {%- if product.tags contains 'bestseller' -%}
      <span class="product-card__badge badge-bestseller">MAIS VENDIDO</span>
    {%- elsif product.tags contains 'new' -%}
      <span class="product-card__badge badge-new">NOVO</span>
    {%- elsif product.compare_at_price > product.price -%}
      <span class="product-card__badge badge-sale">
        -{{ product.compare_at_price | minus: product.price | times: 100.0 | divided_by: product.compare_at_price | round }}%
      </span>
    {%- endif -%}
  </div>

  <div class="product-card__body">
    {%- if product.type != blank -%}
      <div class="product-card__category">{{ product.type }}</div>
    {%- endif -%}

    <h3 class="product-card__name">
      <a href="{{ product.url }}">{{ product.title }}</a>
    </h3>

    <div class="product-card__pricing">
      <span class="price-current">{{ product.price | money }}</span>
      {%- if product.compare_at_price > product.price -%}
        <span class="price-original">{{ product.compare_at_price | money }}</span>
      {%- endif -%}
    </div>

    <button
      type="button"
      class="btn-add-cart"
      data-product-id="{{ product.variants.first.id }}"
    >
      Adicionar ao carrinho
    </button>
  </div>
</article>
```

---

## 4. Add to Cart — Shopify Fetch API

Replace the static feedback JS with Shopify's Cart API:

```javascript
document.querySelectorAll('.btn-add-cart').forEach(btn => {
  btn.addEventListener('click', async () => {
    const variantId = btn.dataset.productId;
    if (!variantId) return;

    const original = btn.innerHTML;
    btn.innerHTML = 'Adicionando...';
    btn.disabled = true;

    try {
      const res = await fetch('/cart/add.js', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ id: variantId, quantity: 1 })
      });

      if (res.ok) {
        btn.innerHTML = '✓ Adicionado!';
        btn.style.background = '#2d6a20';

        // Update cart count in nav
        const cartRes = await fetch('/cart.js');
        const cart = await cartRes.json();
        const countEl = document.querySelector('[data-cart-count]');
        if (countEl) countEl.textContent = cart.item_count;

        setTimeout(() => {
          btn.innerHTML = original;
          btn.style.background = '';
          btn.disabled = false;
        }, 2000);
      }
    } catch (err) {
      btn.innerHTML = 'Erro — tente novamente';
      setTimeout(() => {
        btn.innerHTML = original;
        btn.disabled = false;
      }, 2000);
    }
  });
});
```

---

## 5. CSS Variables → Shopify settings_schema

Map your CSS token map to theme settings for merchant editability:

**`/config/settings_schema.json` (colors section):**
```json
[
  {
    "name": "Cores da Marca",
    "settings": [
      {
        "type": "color",
        "id": "color_primary",
        "label": "Cor primária (verde)",
        "default": "#4A8A3A"
      },
      {
        "type": "color",
        "id": "color_secondary",
        "label": "Cor secundária (azul)",
        "default": "#1B6CA8"
      },
      {
        "type": "color",
        "id": "color_accent",
        "label": "Cor de destaque",
        "default": "#B8294A"
      },
      {
        "type": "color",
        "id": "color_text",
        "label": "Cor do texto",
        "default": "#1A1A1A"
      },
      {
        "type": "color",
        "id": "color_bg",
        "label": "Cor de fundo",
        "default": "#FAF9F5"
      }
    ]
  }
]
```

**In `theme.liquid` `<head>`:**
```liquid
<style>
  :root {
    --color-primary: {{ settings.color_primary }};
    --color-secondary: {{ settings.color_secondary }};
    --color-accent: {{ settings.color_accent }};
    --color-text: {{ settings.color_text }};
    --color-bg: {{ settings.color_bg }};
  }
</style>
```

---

## 6. Image Handling

### Always use Shopify image filters

```liquid
{# Wrong — never hotlink Amazon images #}
<img src="https://m.media-amazon.com/images/I/..." alt="...">

{# Right — Shopify CDN with size filter #}
<img
  src="{{ product.featured_image | image_url: width: 600 }}"
  srcset="
    {{ product.featured_image | image_url: width: 400 }} 400w,
    {{ product.featured_image | image_url: width: 600 }} 600w,
    {{ product.featured_image | image_url: width: 800 }} 800w
  "
  sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 400px"
  alt="{{ product.featured_image.alt | escape }}"
  width="600"
  height="600"
  loading="lazy"
>
```

### Section background images

```liquid
{%- if section.settings.bg_image -%}
  <section
    class="hero"
    style="background-image: url('{{ section.settings.bg_image | image_url: width: 1920 }}');"
  >
{%- else -%}
  <section class="hero" style="background: {{ section.settings.bg_color }};">
{%- endif -%}
```

---

## 7. Font Loading in theme.liquid

```liquid
{# In <head> of layout/theme.liquid #}
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link
  href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=Fraunces:ital,opsz,wght@0,9..144,700;0,9..144,900&display=swap"
  rel="stylesheet"
>
```

Or use Shopify's font picker:
```json
{
  "type": "font_picker",
  "id": "font_heading",
  "label": "Fonte dos Títulos",
  "default": "fraunces_n7"
}
```

---

## 8. Homepage Section Order (index.liquid)

```liquid
{# templates/index.liquid — renders sections in order #}
{{ content_for_index }}
```

In the Shopify customizer, sections are added to `index` in this order:
1. `hero-banner`
2. `trust-bar`
3. `brand-story`
4. `featured-product` (blue)
5. `featured-product` (rose, with `is_reverse: true` setting)
6. `product-grid`
7. `promo-banner`
8. `manifesto`
9. `final-cta`

---

## 9. Collection Page (product listing)

```liquid
{# templates/collection.liquid #}
<div class="collection-page">
  <div class="container">

    <header class="collection-header">
      <h1>{{ collection.title }}</h1>
      <p>{{ collection.description }}</p>
    </header>

    <div class="products-grid">
      {%- for product in collection.products -%}
        {% render 'product-card', product: product %}
      {%- else -%}
        <p>Nenhum produto encontrado.</p>
      {%- endfor -%}
    </div>

    {%- if paginate.pages > 1 -%}
      {% render 'pagination', paginate: paginate %}
    {%- endif -%}

  </div>
</div>
```

---

## 10. Common Migration Mistakes to Avoid

| Mistake | Fix |
|---|---|
| Hardcoding product names/prices | Use `{{ product.title }}` and `{{ product.price \| money }}` |
| Hotlinking external images | Upload to Shopify Files, use `asset_url` or `image_url` filter |
| Using `<script>` tags with `document.ready` | Use `DOMContentLoaded` or defer attribute |
| Forgetting CSRF token on forms | Add `{% form 'cart', cart %}` wrapper |
| Static navigation links | Use Shopify menus via `{{ linklists.main-menu.links }}` |
| Missing `{{ content_for_header }}` | Required in `<head>` — Shopify injects scripts here |
| No `{{ content_for_layout }}` | Required in `<body>` — renders template content |
