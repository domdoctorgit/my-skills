# Component Patterns Reference

> Load this file for Application/SaaS, Data-Heavy, and Transactional interfaces. Contains states matrix, form patterns, navigation, data display, and feedback components.

## Table of Contents
1. Component States Matrix
2. Button Patterns
3. Form Patterns
4. Navigation Patterns
5. Data Display Patterns
6. Feedback & Notification Patterns
7. Modal & Dialog Patterns
8. Empty States
9. Loading Patterns

---

## 1. Component States Matrix

Every interactive component must implement these states. Missing states = incomplete component.

| Component | Default | Hover | Focus | Active | Disabled | Loading | Error | Empty |
|---|---|---|---|---|---|---|---|---|
| **Button** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (spinner) | — | — |
| **Input** | ✅ | ✅ | ✅ (ring) | — | ✅ | — | ✅ (border+msg) | — |
| **Select** | ✅ | ✅ | ✅ | ✅ (open) | ✅ | ✅ | ✅ | — |
| **Card** | ✅ | ✅ (lift) | ✅ | ✅ | — | ✅ (skeleton) | — | — |
| **Table Row** | ✅ | ✅ (highlight) | — | ✅ (selected) | — | ✅ (skeleton) | ✅ | ✅ |
| **Link** | ✅ | ✅ (underline) | ✅ | ✅ (visited) | — | — | — | — |
| **Toggle** | ✅ (off) | ✅ | ✅ | ✅ (on) | ✅ | — | — | — |
| **Checkbox** | ✅ | ✅ | ✅ | ✅ (checked) | ✅ | — | ✅ | — |
| **Tab** | ✅ | ✅ | ✅ | ✅ (selected) | ✅ | — | — | — |
| **Accordion** | ✅ (closed) | ✅ | ✅ | ✅ (open) | — | — | — | — |

---

## 2. Button Patterns

### Variants

```css
/* Primary — main CTA */
.btn-primary {
  background: var(--color-accent);
  color: white;
  border: none;
  padding: var(--space-3) var(--space-6);
  border-radius: var(--radius-md);
  font-weight: 600;
  cursor: pointer;
  transition: background var(--transition-fast), box-shadow var(--transition-fast), transform var(--transition-fast);
}
.btn-primary:hover { background: var(--color-accent-hover); box-shadow: var(--shadow-md); }
.btn-primary:active { transform: scale(0.98); box-shadow: var(--shadow-xs); }
.btn-primary:focus-visible { outline: 2px solid var(--color-accent); outline-offset: 2px; }
.btn-primary:disabled { opacity: 0.5; cursor: not-allowed; pointer-events: none; }

/* Secondary — less emphasis */
.btn-secondary {
  background: transparent;
  color: var(--color-text-primary);
  border: 1px solid var(--color-border-strong);
  /* ... same padding, radius, transitions */
}
.btn-secondary:hover { background: var(--color-bg-secondary); }

/* Ghost — minimal */
.btn-ghost {
  background: transparent;
  color: var(--color-text-secondary);
  border: none;
  /* ... same padding, radius, transitions */
}
.btn-ghost:hover { background: var(--color-bg-secondary); color: var(--color-text-primary); }

/* Destructive — dangerous actions */
.btn-destructive {
  background: var(--color-error);
  color: white;
  /* ... same structure as primary */
}
```

### Button Sizes
```css
.btn-sm { padding: var(--space-2) var(--space-4); font-size: var(--text-sm); }
.btn-md { padding: var(--space-3) var(--space-6); font-size: var(--text-base); }
.btn-lg { padding: var(--space-4) var(--space-8); font-size: var(--text-lg); }
```

### Loading Button
```css
.btn-loading {
  position: relative;
  color: transparent;
  pointer-events: none;
}
.btn-loading::after {
  content: '';
  position: absolute;
  inset: 0;
  margin: auto;
  width: 1.25em;
  height: 1.25em;
  border: 2px solid rgba(255,255,255,0.3);
  border-top-color: white;
  border-radius: 50%;
  animation: spin 0.6s linear infinite;
}
@keyframes spin { to { transform: rotate(360deg); } }
```

---

## 3. Form Patterns

### Input with Validation

```html
<div class="form-group">
  <label for="email" class="form-label">Email</label>
  <input type="email" id="email" class="form-input" placeholder="you@example.com" required>
  <p class="form-error" role="alert" aria-live="polite">Please enter a valid email address</p>
  <p class="form-hint">We'll never share your email</p>
</div>
```

```css
.form-label {
  display: block;
  font-size: var(--text-sm);
  font-weight: 500;
  color: var(--color-text-primary);
  margin-bottom: var(--space-2);
}

.form-input {
  width: 100%;
  padding: var(--space-3) var(--space-4);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  font-size: var(--text-base);
  background: var(--color-surface);
  color: var(--color-text-primary);
  transition: border-color var(--transition-fast), box-shadow var(--transition-fast);
}
.form-input:focus {
  outline: none;
  border-color: var(--color-accent);
  box-shadow: 0 0 0 3px var(--color-accent-subtle);
}
.form-input[aria-invalid="true"],
.form-input.error {
  border-color: var(--color-error);
  box-shadow: 0 0 0 3px rgba(220, 38, 38, 0.1);
}
.form-input:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  background: var(--color-bg-secondary);
}

.form-error {
  font-size: var(--text-sm);
  color: var(--color-error);
  margin-top: var(--space-2);
  display: none;
}
.form-input[aria-invalid="true"] ~ .form-error,
.form-input.error ~ .form-error {
  display: block;
}

.form-hint {
  font-size: var(--text-xs);
  color: var(--color-text-muted);
  margin-top: var(--space-1);
}
```

### Multi-Step Wizard

Structure:
```
[Step 1: Info] → [Step 2: Details] → [Step 3: Review] → [Step 4: Confirm]
     ●————————————○————————————○————————————○
```

Key patterns:
- Progress indicator at top showing completed/current/upcoming steps
- "Back" and "Next" buttons (never just "Next")
- Validate current step before allowing progression
- Summary/review step before final submission
- Success state with clear next action
- Persist data across steps (React state or JS object, NOT localStorage in artifacts)

### Inline Validation Timing
- Validate on blur (not on every keystroke — too aggressive)
- After first validation, revalidate on change (shows correction in real-time)
- Show success state (green border/check) for validated fields
- Debounce async validation (email uniqueness, username availability) at 300-500ms

---

## 4. Navigation Patterns

### Sidebar Navigation (Dashboard/SaaS)

```
┌──────────────────────────────────────────┐
│ [Logo]        [User Avatar ▼]            │
├────────────┬─────────────────────────────┤
│ Dashboard  │                             │
│ Analytics  │     Main Content Area       │
│ Products   │                             │
│ Customers  │                             │
│ Settings   │                             │
│            │                             │
│ ─────────  │                             │
│ Help       │                             │
│ Logout     │                             │
├────────────┴─────────────────────────────┤
│ (mobile: bottom nav or hamburger)        │
└──────────────────────────────────────────┘
```

Key patterns:
- Fixed sidebar on desktop (width: 240-280px)
- Collapsible to icon-only on tablet (width: 64px)
- Transform to bottom nav or slide-out drawer on mobile
- Active state: accent background or left border indicator
- Group related items with subtle separators
- Icon + Label for each item
- Keyboard navigable with arrow keys within the nav

### Breadcrumbs

```html
<nav aria-label="Breadcrumb">
  <ol class="breadcrumb">
    <li><a href="/">Home</a></li>
    <li aria-hidden="true">/</li>
    <li><a href="/products">Products</a></li>
    <li aria-hidden="true">/</li>
    <li aria-current="page">Edit Product</li>
  </ol>
</nav>
```

### Tab Navigation

```html
<div role="tablist" aria-label="Account settings">
  <button role="tab" aria-selected="true" aria-controls="panel-1" id="tab-1">General</button>
  <button role="tab" aria-selected="false" aria-controls="panel-2" id="tab-2">Security</button>
  <button role="tab" aria-selected="false" aria-controls="panel-3" id="tab-3">Billing</button>
</div>
<div role="tabpanel" id="panel-1" aria-labelledby="tab-1">...</div>
```

Key: Arrow keys switch tabs, Tab key moves focus into the panel content. Selected tab has `aria-selected="true"`.

### Command Palette (Cmd+K)

Triggered by keyboard shortcut. Overlay with search input + filtered results list. Navigate with arrow keys, select with Enter, close with Escape. Useful for SaaS apps with many navigation targets.

---

## 5. Data Display Patterns

### Table with Sorting, Filtering, Pagination

```
┌─────────────────────────────────────────────┐
│ [Search...] [Filter ▼] [Export ▼]           │
├──────┬────────────┬────────┬───────┬────────┤
│ Name ▼│ Status     │ Date   │ Value │ Action │
├──────┼────────────┼────────┼───────┼────────┤
│ ...  │ ● Active   │ ...    │ ...   │ ⋮      │
│ ...  │ ○ Inactive │ ...    │ ...   │ ⋮      │
├──────┴────────────┴────────┴───────┴────────┤
│ Showing 1-10 of 142    [< 1 2 3 ... 15 >]  │
└─────────────────────────────────────────────┘
```

Key patterns:
- Sticky header row on scroll
- Sortable columns with visual indicator (▲▼)
- Hover highlight on rows
- Inline actions menu (three dots → dropdown)
- Filter bar above table (search + dropdowns)
- Pagination below with total count
- Loading: skeleton rows
- Empty: illustration + "No results found" + clear filters CTA
- Error: inline error banner with retry

### Stats / KPI Cards Row

```
┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐
│ Revenue    │ │ Users      │ │ Conv. Rate │ │ Avg Order  │
│ $42,389    │ │ 12,847     │ │ 3.24%      │ │ $67.50     │
│ ↑ 12.5%    │ │ ↑ 8.2%     │ │ ↓ 0.3%    │ │ ↑ 2.1%     │
└────────────┘ └────────────┘ └────────────┘ └────────────┘
```

Key patterns:
- Label (muted, small), Value (large, bold), Trend (colored + arrow)
- Green for positive trend, red for negative (with icon — don't rely on color alone)
- Responsive: 4 columns → 2 on tablet → 1 on mobile (or horizontal scroll)
- Optional sparkline chart inside each card

### Cards Grid

```css
.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: var(--space-6);
}
```

Each card: image (optional), title, description snippet, metadata, action. Hover: slight lift (`translateY(-2px)` + shadow increase).

---

## 6. Feedback & Notification Patterns

### Toast Notifications

Position: top-right or bottom-right. Stack vertically with gap.

Variants:
- **Success** (green accent): "Changes saved successfully"
- **Error** (red accent): "Failed to save. Please try again."
- **Warning** (amber accent): "Your session will expire in 5 minutes"
- **Info** (blue accent): "New features available"

Behavior:
- Auto-dismiss after 5s (except errors — require manual dismiss)
- Dismiss button (×) always present
- Enter with slide + fade, exit with fade
- ARIA: `role="alert"` for errors/warnings, `role="status"` for info/success

### Inline Alerts

```html
<div class="alert alert-warning" role="alert">
  <svg class="alert-icon"><!-- warning icon --></svg>
  <div>
    <strong class="alert-title">Attention needed</strong>
    <p class="alert-message">Your subscription expires in 3 days.</p>
  </div>
  <button class="alert-dismiss" aria-label="Dismiss">×</button>
</div>
```

### Confirmation Dialog

Use for destructive actions (delete, remove, cancel subscription):
- Clear title: "Delete this project?"
- Description of consequences: "This will permanently delete the project and all its data. This action cannot be undone."
- Two buttons: "Cancel" (secondary) + "Delete" (destructive)
- Focus trap inside dialog
- Close on Escape
- Backdrop click closes (or doesn't — depends on criticality)

---

## 7. Modal & Dialog Patterns

### Structure

```html
<div class="modal-backdrop" aria-hidden="true"></div>
<dialog class="modal" role="dialog" aria-modal="true" aria-labelledby="modal-title">
  <header class="modal-header">
    <h2 id="modal-title">Modal Title</h2>
    <button class="modal-close" aria-label="Close">×</button>
  </header>
  <div class="modal-body">
    <!-- content -->
  </div>
  <footer class="modal-footer">
    <button class="btn-secondary">Cancel</button>
    <button class="btn-primary">Confirm</button>
  </footer>
</dialog>
```

### Requirements Checklist
- [ ] Focus trapped inside modal (Tab cycles within modal elements)
- [ ] First focusable element receives focus on open
- [ ] Escape key closes modal
- [ ] Backdrop click closes modal (optional for critical modals)
- [ ] Focus returns to trigger element on close
- [ ] `aria-modal="true"` on dialog
- [ ] `aria-labelledby` pointing to heading
- [ ] Body scroll locked while open (`overflow: hidden` on body)
- [ ] Animation: fade in backdrop + slide/scale modal

---

## 8. Empty States

Every data view needs an empty state. Never show a blank screen.

### Structure
```
       ┌─────────────┐
       │   [Icon/     │
       │    Illust.]  │
       │              │
       │  No projects │
       │     yet      │
       │              │
       │ Create your  │
       │ first project│
       │ to get       │
       │ started.     │
       │              │
       │ [+ Create]   │
       └─────────────┘
```

Key patterns:
- Centered in the available space
- Icon or simple illustration (not complex artwork)
- Short title: "No [items] yet" or "No results found"
- Brief description with next action
- Primary CTA button
- For search/filter with no results: suggest clearing filters

---

## 9. Loading Patterns

### Skeleton Screen

```css
.skeleton {
  background: linear-gradient(
    90deg,
    var(--color-bg-secondary) 25%,
    var(--color-bg-tertiary) 50%,
    var(--color-bg-secondary) 75%
  );
  background-size: 200% 100%;
  animation: skeleton-shimmer 1.5s ease-in-out infinite;
  border-radius: var(--radius-sm);
}

@keyframes skeleton-shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

.skeleton-text { height: 1em; margin-bottom: var(--space-2); }
.skeleton-text:last-child { width: 60%; }
.skeleton-heading { height: 1.5em; width: 40%; margin-bottom: var(--space-4); }
.skeleton-avatar { width: 40px; height: 40px; border-radius: var(--radius-full); }
.skeleton-image { width: 100%; height: 200px; }
```

### Spinner

For inline loading (buttons, small areas):
```css
.spinner {
  width: 1.5em;
  height: 1.5em;
  border: 2px solid var(--color-border);
  border-top-color: var(--color-accent);
  border-radius: 50%;
  animation: spin 0.6s linear infinite;
}
```

### Progress Bar

For uploads, multi-step processes:
```css
.progress-bar {
  height: 4px;
  background: var(--color-bg-tertiary);
  border-radius: var(--radius-full);
  overflow: hidden;
}
.progress-bar-fill {
  height: 100%;
  background: var(--color-accent);
  border-radius: var(--radius-full);
  transition: width var(--transition-base);
}
```

### When to Use What
- **Skeleton**: Replacing content that's loading (cards, lists, tables) — preferred default
- **Spinner**: Inline actions (button click, field validation)
- **Progress bar**: Known duration (file upload, multi-step process)
- **Full page loader**: Initial app boot only (avoid when possible, prefer skeleton)
