# Interface Playbooks

> Detailed recipes for each interface category. Load the relevant playbook(s) based on the classification in SKILL.md Section 1.

## Table of Contents
1. Playbook 1: Marketing / Landing Page
2. Playbook 2: SaaS Dashboard / Application
3. Playbook 3: E-commerce / Transactional
4. Playbook 4: Data-Heavy Interface
5. Playbook 5: Content / Editorial

---

## Playbook 1: Marketing / Landing Page

### Purpose
Convert visitors into leads or customers. Every element serves persuasion.

### Page Structure (top to bottom)

**1. Navigation Bar**
- Logo left, nav links center or right, CTA button right
- Sticky on scroll (with shadow on scroll)
- Mobile: hamburger → slide-out menu or full-screen overlay
- Minimal links (3-5 max): Features, Pricing, Testimonials, CTA
- CTA button should contrast with nav background

**2. Hero Section**
The most important section. Patterns:
- **Split hero**: Text left (60%) + image/screenshot right (40%). Best for SaaS/product
- **Centered hero**: Large headline centered + subtext + CTA + background visual. Best for brand launches
- **Video hero**: Autoplay background video (muted) + overlay text. Best for premium/experiential
- **Gradient hero**: Bold gradient background + white text + floating UI elements. Best for tech products

Hero checklist:
- [ ] Headline: Clear value proposition, 5-10 words, large display font
- [ ] Subheadline: Supporting detail, 15-25 words, readable body font
- [ ] Primary CTA: Action verb + value ("Start free trial", "Get the book")
- [ ] Secondary CTA (optional): Lower commitment ("Watch demo", "Learn more")
- [ ] Social proof snippet: "Trusted by 10,000+", star rating, or logo strip
- [ ] Visual: Screenshot, illustration, or product photo that reinforces the message

**3. Social Proof Bar**
- Logo strip of known clients/press mentions
- Grayscale logos, 5-8 items, horizontally scrolling on mobile
- Or: stat counters ("50K+ users", "4.9★ rating", "99.9% uptime")

**4. Features/Benefits Section**
- 3-4 key features, each with: icon + title + 1-2 sentence description
- Layout: grid (2x2 or 3-column) or alternating left-right with screenshots
- Avoid listing more than 6 features — pick the most compelling
- Each feature answers "so what?" — focus on benefit, not feature name

**5. How It Works**
- 3 steps with numbered indicators
- Visual: icons, illustrations, or mini-screenshots per step
- Concise: 1 sentence per step
- Optional: arrow or line connecting steps

**6. Testimonials / Case Studies**
- 2-3 testimonials with photo, name, title, company
- Quote format with large quote marks or card layout
- If video testimonials: thumbnail with play button
- Specific results: "Increased revenue by 40%" beats "Great product"

**7. Pricing Table** (if applicable)
- 2-3 tiers maximum
- Highlight recommended tier (scale, border, badge)
- Feature comparison with checkmarks
- Clear CTA on each tier
- Annual/monthly toggle
- FAQ below pricing

**8. Final CTA Section**
- Repeat the primary value proposition
- Strong background (gradient, dark, or accent color)
- Single focused CTA
- Optional: urgency or guarantee ("30-day money back")

**9. Footer**
- Organized link columns: Product, Company, Resources, Legal
- Social media links
- Newsletter signup (optional)
- Copyright line
- Keep compact — footer shouldn't compete with CTA

### Performance Target
- Above-the-fold content renders in < 1s
- Hero image: optimized, < 200KB
- Total page weight: < 1MB ideally
- No layout shift (explicit image dimensions)

---

## Playbook 2: SaaS Dashboard / Application

### Purpose
Enable users to complete tasks efficiently. Prioritize clarity and speed over visual impact.

### Layout Structure

```
┌──────────────────────────────────────────────────┐
│ [≡] App Name          [Search]  [🔔] [User ▼]   │  ← Top bar (56-64px height)
├────────────┬─────────────────────────────────────┤
│            │                                     │
│ Navigation │  Page Header                        │
│            │  ─────────────────────────────────   │
│ Dashboard  │                                     │
│ Projects   │  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐  │  ← KPI cards row
│ Team       │  │ KPI │ │ KPI │ │ KPI │ │ KPI │  │
│ Analytics  │  └─────┘ └─────┘ └─────┘ └─────┘  │
│ Settings   │                                     │
│            │  ┌────────────────────────────────┐  │  ← Primary content
│ ─────────  │  │                                │  │
│ Help       │  │    Chart / Table / Content     │  │
│ Account    │  │                                │  │
│            │  └────────────────────────────────┘  │
├────────────┴─────────────────────────────────────┤
│ (Mobile: bottom tab bar replaces sidebar)        │
└──────────────────────────────────────────────────┘
```

### Top Bar
- App logo/name left
- Global search center (Cmd+K accessible)
- Notifications bell with badge count
- User avatar with dropdown (profile, settings, logout)
- Height: 56-64px
- Fixed position (z-index: sticky)

### Sidebar
- Width: 240-280px on desktop
- Collapsible to 64px (icon-only) via toggle
- Grouped nav items with subtle section dividers
- Active item: accent left border or subtle background
- Bottom section: help, support, account links
- Mobile: transform to bottom tab bar (max 5 items) or hamburger drawer

### Page Content Area
- Page header: title + breadcrumbs + page-level actions (buttons top-right)
- Content padding: 24-32px
- Max content width: depends on content type
  - Forms/settings: max-width 720px
  - Tables/data: full width
  - Mixed: max-width 1200px

### Dashboard-Specific Patterns
- KPI cards at top (4 columns → 2 on tablet → 1 on mobile)
- Charts below KPIs (combination of line, bar, pie — use Recharts or Chart.js)
- Recent activity feed or table at bottom
- Date range picker for filtering (top-right of content area)

### Key Interactions
- Sidebar navigation: no page reload (SPA-style)
- Data refresh: subtle spinner in header, not full page reload
- Settings save: inline "Saved" confirmation, not redirect
- Bulk actions: selection mode + action bar at bottom

---

## Playbook 3: E-commerce / Transactional

### Purpose
Drive purchases with trust, clarity, and minimal friction.

### Product Listing Page

```
┌─────────────────────────────────────────────┐
│ [Breadcrumbs: Home > Category > Subcategory]│
│                                             │
│ Category Title                (42 results)  │
│                                             │
│ [Sort: Relevance ▼]  [Filter ▼]            │
│                                             │
│ ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│ │ [Image] │ │ [Image] │ │ [Image] │       │
│ │ Title   │ │ Title   │ │ Title   │       │
│ │ ★★★★☆   │ │ ★★★★★   │ │ ★★★★☆   │       │
│ │ R$79.90 │ │ R$49.90 │ │ R$129   │       │
│ │ [Add]   │ │ [Add]   │ │ [Add]   │       │
│ └─────────┘ └─────────┘ └─────────┘       │
│                                             │
│ [Load More] or [1 2 3 ... 5]               │
└─────────────────────────────────────────────┘
```

### Product Detail Page
- Large image gallery with thumbnails + zoom on hover
- Product info: title, price (with discount if applicable), rating, description
- Variant selectors (size, color) with clear visual state
- Quantity selector + "Add to cart" CTA (prominent)
- Trust signals: shipping info, return policy, secure payment icons
- Related products carousel at bottom

### Cart
- Sidebar slide-out (desktop) or dedicated page (mobile)
- Line items: image thumbnail, name, quantity (editable), unit price, line total
- Remove button per item
- Subtotal + shipping + taxes breakdown
- "Proceed to checkout" CTA
- "Continue shopping" link

### Checkout Flow
Step 1: Shipping info (form with address autocomplete)
Step 2: Shipping method selection
Step 3: Payment (card form or payment method selection)
Step 4: Review order
Step 5: Confirmation (order number, estimated delivery, email confirmation note)

Key patterns:
- Progress indicator at top
- Order summary sidebar (sticky on desktop)
- Form validation inline (on blur, not on submit)
- Trust badges near payment section
- Guest checkout option (don't force registration)

### Badge System
- `SALE` — red badge, overlay on product image
- `NEW` — accent color badge
- `BESTSELLER` — gold/amber badge
- `LIMITED` — dark badge
- `FREE SHIPPING` — green badge near price

### Price Display
- Current price: large, bold, dark
- Original price (if discounted): smaller, strikethrough, muted
- Discount percentage: accent color badge next to price
- Installment info: small text below price ("or 3x of R$26.63")

---

## Playbook 4: Data-Heavy Interface

### Purpose
Present large volumes of data with clarity, enabling analysis and action.

### Layout

```
┌──────────────────────────────────────────────────┐
│ Page Title          [Date Range ▼] [Export ▼]    │
│                                                  │
│ ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│ │ Metric 1 │ │ Metric 2 │ │ Metric 3 │         │  ← Summary KPIs
│ │ 12,847   │ │ 3.24%    │ │ R$42.3K  │         │
│ │ ↑ 12.5%  │ │ ↓ 0.3%   │ │ ↑ 8.2%   │         │
│ └──────────┘ └──────────┘ └──────────┘         │
│                                                  │
│ ┌────────────────────────────────────────────┐   │
│ │            Primary Chart                   │   │  ← Visualization
│ │         (Line, Bar, or Area)               │   │
│ └────────────────────────────────────────────┘   │
│                                                  │
│ [Search...] [Status ▼] [Category ▼] [Reset]     │  ← Filter bar
│ ┌──────┬──────────┬────────┬────────┬────────┐  │
│ │ Name │ Status   │ Value  │ Date   │ Action │  │  ← Data table
│ ├──────┼──────────┼────────┼────────┼────────┤  │
│ │ ...  │ ...      │ ...    │ ...    │  ⋮     │  │
│ └──────┴──────────┴────────┴────────┴────────┘  │
│ Showing 1-25 of 1,247      [< 1 2 ... 50 >]    │
└──────────────────────────────────────────────────┘
```

### Dense Information Layout Principles
- Reduce spacing (use `--space-2` to `--space-4` instead of `--space-6` to `--space-8`)
- Smaller font sizes (`--text-sm` as base for tables)
- Minimal decorative elements — every pixel serves data
- Monospace font for numeric data (alignment + readability)
- Alternating row backgrounds (very subtle: 2-3% opacity difference)
- Sticky table header on scroll
- Horizontal scroll for wide tables on mobile (with scroll indicator)

### Chart Patterns
- Line chart: trends over time (use for revenue, users, growth)
- Bar chart: comparisons between categories
- Area chart: volume/cumulative (use for pageviews, stock)
- Pie/donut: composition (max 5-6 slices, combine rest into "Other")
- Sparklines: inline mini-charts inside KPI cards or table cells

Chart requirements:
- Responsive width (percentage-based, not fixed)
- Tooltip on hover with formatted values
- Legend with toggleable series
- Axis labels with proper formatting (dates, currencies)
- Accessible colors (distinguishable, not only by hue)

### Filter Bar
- Search input (left, widest element)
- Dropdown filters (status, category, date range)
- Active filter badges with clear (×) buttons
- "Reset all filters" link when any filter is active
- Filters persist in URL params (for shareability)

### Export / Actions
- Export dropdown: CSV, XLSX, PDF
- Bulk select: checkbox column + floating action bar
- Inline row actions: three-dot menu → dropdown (Edit, Duplicate, Delete)

---

## Playbook 5: Content / Editorial

### Purpose
Deliver an excellent reading experience with clear navigation and content discovery.

### Layout

```
┌──────────────────────────────────────────┐
│ [Logo]   Blog  Guides  About  [Search]  │  ← Simple top nav
│                                          │
│         Category: Engineering            │
│                                          │
│ ┌──────────────────────────────────────┐ │
│ │                                      │ │
│ │        Featured Article              │ │  ← Hero article (large card)
│ │        Large image + title           │ │
│ │        Author · Date · 8 min read    │ │
│ │                                      │ │
│ └──────────────────────────────────────┘ │
│                                          │
│ ┌──────────┐ ┌──────────┐ ┌──────────┐ │
│ │ Article  │ │ Article  │ │ Article  │ │  ← Article grid
│ │ Card     │ │ Card     │ │ Card     │ │
│ └──────────┘ └──────────┘ └──────────┘ │
│                                          │
│ [Load more articles]                     │
└──────────────────────────────────────────┘
```

### Article Page Layout

```
┌──────────────────────────────────────────┐
│ Category · 8 min read                    │
│                                          │
│ Article Title (h1, large)                │
│ Subtitle or excerpt                      │
│                                          │
│ [Author photo] Author Name · Date       │
│                                          │
│ ┌──────────────────────────────────────┐ │
│ │       Hero Image (full width)        │ │
│ └──────────────────────────────────────┘ │
│                                          │
│    ┌────────────────────────────┐        │
│    │                            │        │
│    │  Article body text         │ ← max-width: 65ch
│    │  with proper line-height   │
│    │  (1.6-1.8) and spacing     │
│    │                            │
│    │  > Blockquote styling      │
│    │                            │
│    │  ## Subheading (h2)        │
│    │                            │
│    │  More content...           │
│    │                            │
│    │  [Image with caption]      │
│    │                            │
│    └────────────────────────────┘        │
│                                          │
│    Tags: #engineering #tutorial          │
│                                          │
│    ── Related Articles ──                │
│    [Card] [Card] [Card]                  │
└──────────────────────────────────────────┘
```

### Reading Experience Essentials
- Body text: serif font recommended for long-form, 16-18px base size
- Line-height: 1.6-1.8 for body text
- Max content width: 65ch (optimal reading line length)
- Paragraph spacing: 1.5em margin-bottom
- Headings: clear hierarchy with generous top margin (2-3em) and smaller bottom margin (0.5-1em)
- Links: visible underline or distinct color, hover state
- Images: full-width with optional captions (italic, muted)
- Blockquotes: left border accent, italic or distinct style
- Code blocks: monospace font, subtle background, horizontal scroll

### Typography for Editorial
- Body: serif fonts read better for long-form (Lora, Merriweather, Libre Baskerville, Source Serif 4)
- Headings: can be sans-serif for contrast (DM Sans, Plus Jakarta Sans)
- Metadata (date, author, tags): small sans-serif, muted color
- Pull quotes: oversized, different weight or style, breaks the column
- Captions: small, muted, italic

### Content Discovery
- Category filters at top of listing page
- "Related articles" at bottom of each article
- Tags system with tag pages
- Search with instant results
- Newsletter signup inline or at article end
- "Reading time" estimate on cards and article header

### Dark Mode for Reading
- Warm dark background (#1A1A1A or warmer) instead of pure black
- Reduced body text brightness (off-white: #E5E5E5 instead of #FFF)
- Slightly reduced image brightness (`filter: brightness(0.9)`)
- Maintain accent color visibility
