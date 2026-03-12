# Code Snippets Reference

> Ready-to-use CSS and JavaScript patterns for common frontend needs. Copy and adapt to the project's design system variables.

## Table of Contents
1. Scroll-Triggered Fade-In
2. Staggered Animation
3. CSS-Only Hamburger Menu
4. Toast Notification System
5. Responsive Grid Auto-Fit
6. CSS Noise Texture Overlay
7. Gradient Mesh Background
8. Focus Trap (for modals)
9. Smooth Scroll Behavior
10. CSS-Only Accordion
11. Skeleton Loading
12. Scroll Progress Bar
13. CSS-Only Tooltip
14. Back to Top Button

---

## 1. Scroll-Triggered Fade-In

```javascript
const observerCallback = (entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target);
    }
  });
};

const observer = new IntersectionObserver(observerCallback, {
  threshold: 0.1,
  rootMargin: '0px 0px -50px 0px'
});

document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));
```

```css
.fade-in {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.6s ease, transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
}
.fade-in.visible {
  opacity: 1;
  transform: translateY(0);
}

@media (prefers-reduced-motion: reduce) {
  .fade-in {
    opacity: 1;
    transform: none;
    transition: none;
  }
}
```

---

## 2. Staggered Animation (Page Load)

```css
.stagger-in > * {
  opacity: 0;
  transform: translateY(16px);
  animation: stagger-fade 0.5s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

.stagger-in > *:nth-child(1) { animation-delay: 0.05s; }
.stagger-in > *:nth-child(2) { animation-delay: 0.1s; }
.stagger-in > *:nth-child(3) { animation-delay: 0.15s; }
.stagger-in > *:nth-child(4) { animation-delay: 0.2s; }
.stagger-in > *:nth-child(5) { animation-delay: 0.25s; }
.stagger-in > *:nth-child(6) { animation-delay: 0.3s; }
.stagger-in > *:nth-child(7) { animation-delay: 0.35s; }
.stagger-in > *:nth-child(8) { animation-delay: 0.4s; }

@keyframes stagger-fade {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (prefers-reduced-motion: reduce) {
  .stagger-in > * {
    opacity: 1;
    transform: none;
    animation: none;
  }
}
```

---

## 3. CSS-Only Hamburger Menu

```html
<input type="checkbox" id="menu-toggle" class="menu-toggle-input" aria-label="Toggle menu">
<label for="menu-toggle" class="menu-toggle-label" aria-hidden="true">
  <span></span><span></span><span></span>
</label>
<nav class="mobile-nav">
  <a href="#home">Home</a>
  <a href="#about">About</a>
  <a href="#contact">Contact</a>
</nav>
```

```css
.menu-toggle-input { display: none; }

.menu-toggle-label {
  display: flex;
  flex-direction: column;
  gap: 5px;
  cursor: pointer;
  z-index: calc(var(--z-overlay) + 1);
  position: relative;
}
.menu-toggle-label span {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--color-text-primary);
  transition: transform var(--transition-base), opacity var(--transition-fast);
}

.menu-toggle-input:checked ~ .menu-toggle-label span:nth-child(1) {
  transform: translateY(7px) rotate(45deg);
}
.menu-toggle-input:checked ~ .menu-toggle-label span:nth-child(2) {
  opacity: 0;
}
.menu-toggle-input:checked ~ .menu-toggle-label span:nth-child(3) {
  transform: translateY(-7px) rotate(-45deg);
}

.mobile-nav {
  position: fixed;
  inset: 0;
  background: var(--color-bg-primary);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: var(--space-8);
  transform: translateX(100%);
  transition: transform var(--transition-slow);
  z-index: var(--z-overlay);
}
.menu-toggle-input:checked ~ .mobile-nav {
  transform: translateX(0);
}
```

---

## 4. Toast Notification System

```javascript
function showToast(message, type = 'info', duration = 5000) {
  const container = document.getElementById('toast-container') ||
    (() => {
      const c = document.createElement('div');
      c.id = 'toast-container';
      document.body.appendChild(c);
      return c;
    })();

  const toast = document.createElement('div');
  toast.className = `toast toast-${type}`;
  toast.setAttribute('role', type === 'error' ? 'alert' : 'status');
  toast.innerHTML = `
    <span class="toast-message">${message}</span>
    <button class="toast-dismiss" aria-label="Dismiss">&times;</button>
  `;

  toast.querySelector('.toast-dismiss').addEventListener('click', () => removeToast(toast));
  container.appendChild(toast);

  requestAnimationFrame(() => toast.classList.add('toast-visible'));

  if (type !== 'error') {
    setTimeout(() => removeToast(toast), duration);
  }
}

function removeToast(toast) {
  toast.classList.remove('toast-visible');
  toast.addEventListener('transitionend', () => toast.remove());
}
```

```css
#toast-container {
  position: fixed;
  top: var(--space-6);
  right: var(--space-6);
  z-index: var(--z-toast);
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
  pointer-events: none;
}

.toast {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-3) var(--space-4);
  border-radius: var(--radius-md);
  background: var(--color-surface);
  border-left: 4px solid var(--color-accent);
  box-shadow: var(--shadow-lg);
  pointer-events: auto;
  opacity: 0;
  transform: translateX(100%);
  transition: opacity var(--transition-base), transform var(--transition-slow);
}
.toast-visible { opacity: 1; transform: translateX(0); }

.toast-success { border-left-color: var(--color-success); }
.toast-error   { border-left-color: var(--color-error); }
.toast-warning { border-left-color: var(--color-warning); }
.toast-info    { border-left-color: var(--color-accent); }

.toast-dismiss {
  background: none;
  border: none;
  font-size: 1.25rem;
  cursor: pointer;
  color: var(--color-text-muted);
  padding: 0 var(--space-1);
}
```

---

## 5. Responsive Grid Auto-Fit

```css
/* Cards grid — auto-fills columns, minimum 280px each */
.auto-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: var(--space-6);
}

/* Two-column split — stacks on mobile */
.split-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-8);
}
@media (min-width: 768px) {
  .split-grid { grid-template-columns: 1fr 1fr; }
}

/* Sidebar layout — stacks on mobile */
.sidebar-layout {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--space-6);
}
@media (min-width: 1024px) {
  .sidebar-layout { grid-template-columns: 260px 1fr; }
}
```

---

## 6. CSS Noise Texture Overlay

```css
/* Subtle grain overlay — applies on top of any background */
.noise-overlay::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
  opacity: 0.04;
  pointer-events: none;
  z-index: 1;
}

/* Usage: parent must have position: relative */
.hero-section {
  position: relative;
  background: var(--color-bg-primary);
}
```

---

## 7. Gradient Mesh Background

```css
/* Multi-stop radial gradients layered for a mesh effect */
.gradient-mesh {
  background:
    radial-gradient(at 20% 80%, hsla(220, 80%, 60%, 0.3) 0%, transparent 50%),
    radial-gradient(at 80% 20%, hsla(340, 70%, 55%, 0.25) 0%, transparent 50%),
    radial-gradient(at 50% 50%, hsla(180, 60%, 50%, 0.2) 0%, transparent 60%),
    var(--color-bg-primary);
}

/* Animated version — slow color shift */
.gradient-mesh-animated {
  background:
    radial-gradient(at 20% 80%, hsla(220, 80%, 60%, 0.3) 0%, transparent 50%),
    radial-gradient(at 80% 20%, hsla(340, 70%, 55%, 0.25) 0%, transparent 50%),
    radial-gradient(at 50% 50%, hsla(180, 60%, 50%, 0.2) 0%, transparent 60%),
    var(--color-bg-primary);
  background-size: 200% 200%;
  animation: mesh-shift 15s ease-in-out infinite alternate;
}

@keyframes mesh-shift {
  0%   { background-position: 0% 0%; }
  50%  { background-position: 100% 50%; }
  100% { background-position: 0% 100%; }
}

@media (prefers-reduced-motion: reduce) {
  .gradient-mesh-animated { animation: none; }
}
```

---

## 8. Focus Trap (for Modals)

```javascript
function trapFocus(element) {
  const focusable = element.querySelectorAll(
    'a[href], button:not([disabled]), textarea, input:not([disabled]), select, [tabindex]:not([tabindex="-1"])'
  );
  const first = focusable[0];
  const last = focusable[focusable.length - 1];

  first?.focus();

  function handleKeydown(e) {
    if (e.key !== 'Tab') return;

    if (e.shiftKey) {
      if (document.activeElement === first) {
        e.preventDefault();
        last.focus();
      }
    } else {
      if (document.activeElement === last) {
        e.preventDefault();
        first.focus();
      }
    }
  }

  element.addEventListener('keydown', handleKeydown);
  return () => element.removeEventListener('keydown', handleKeydown);
}

// Usage:
// const cleanup = trapFocus(modalElement);
// On modal close: cleanup();
```

---

## 9. Smooth Scroll Behavior

```css
/* Global smooth scroll with motion preference respect */
@media (prefers-reduced-motion: no-preference) {
  html { scroll-behavior: smooth; }
}

/* Scroll padding for fixed headers */
html {
  scroll-padding-top: 80px; /* adjust to header height + margin */
}
```

```javascript
// Programmatic smooth scroll for buttons
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
  anchor.addEventListener('click', (e) => {
    e.preventDefault();
    const target = document.querySelector(anchor.getAttribute('href'));
    target?.scrollIntoView({ behavior: 'smooth', block: 'start' });
  });
});
```

---

## 10. CSS-Only Accordion

```html
<details class="accordion-item">
  <summary class="accordion-header">Section Title</summary>
  <div class="accordion-content">
    <p>Content goes here...</p>
  </div>
</details>
```

```css
.accordion-item {
  border-bottom: 1px solid var(--color-border);
}

.accordion-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--space-4) var(--space-2);
  cursor: pointer;
  font-weight: 500;
  list-style: none;
  user-select: none;
}
.accordion-header::-webkit-details-marker { display: none; }
.accordion-header::after {
  content: '+';
  font-size: 1.25rem;
  color: var(--color-text-muted);
  transition: transform var(--transition-fast);
}

.accordion-item[open] .accordion-header::after {
  content: '−';
}

.accordion-content {
  padding: 0 var(--space-2) var(--space-4);
  color: var(--color-text-secondary);
}
```

---

## 11. Skeleton Loading (Extended)

```css
/* Base skeleton shimmer */
.skeleton {
  background: linear-gradient(
    90deg,
    var(--color-bg-secondary) 25%,
    var(--color-bg-tertiary) 50%,
    var(--color-bg-secondary) 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
  border-radius: var(--radius-sm);
}

@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

/* Skeleton shapes */
.skeleton-line        { height: 1em; margin-bottom: var(--space-2); }
.skeleton-line:last-child { width: 60%; }
.skeleton-heading     { height: 1.5em; width: 40%; margin-bottom: var(--space-4); }
.skeleton-avatar      { width: 40px; height: 40px; border-radius: var(--radius-full); }
.skeleton-thumbnail   { width: 100%; aspect-ratio: 16/9; border-radius: var(--radius-md); }
.skeleton-button      { height: 40px; width: 120px; border-radius: var(--radius-md); }

/* Skeleton card composition */
.skeleton-card {
  padding: var(--space-4);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
}

@media (prefers-reduced-motion: reduce) {
  .skeleton { animation: none; }
}
```

---

## 12. Scroll Progress Bar

```javascript
function initScrollProgress() {
  const bar = document.createElement('div');
  bar.className = 'scroll-progress';
  document.body.prepend(bar);

  window.addEventListener('scroll', () => {
    const scrollTop = window.scrollY;
    const docHeight = document.documentElement.scrollHeight - window.innerHeight;
    const progress = (scrollTop / docHeight) * 100;
    bar.style.width = `${progress}%`;
  }, { passive: true });
}
```

```css
.scroll-progress {
  position: fixed;
  top: 0;
  left: 0;
  height: 3px;
  background: var(--color-accent);
  z-index: var(--z-tooltip);
  transition: width 50ms linear;
}
```

---

## 13. CSS-Only Tooltip

```html
<button class="tooltip-trigger" data-tooltip="This is a tooltip">Hover me</button>
```

```css
.tooltip-trigger {
  position: relative;
}
.tooltip-trigger::after {
  content: attr(data-tooltip);
  position: absolute;
  bottom: calc(100% + 8px);
  left: 50%;
  transform: translateX(-50%) translateY(4px);
  padding: var(--space-2) var(--space-3);
  background: var(--color-text-primary);
  color: var(--color-bg-primary);
  font-size: var(--text-sm);
  white-space: nowrap;
  border-radius: var(--radius-sm);
  opacity: 0;
  pointer-events: none;
  transition: opacity var(--transition-fast), transform var(--transition-fast);
  z-index: var(--z-tooltip);
}
.tooltip-trigger:hover::after,
.tooltip-trigger:focus-visible::after {
  opacity: 1;
  transform: translateX(-50%) translateY(0);
}
```

---

## 14. Back to Top Button

```javascript
function initBackToTop() {
  const btn = document.createElement('button');
  btn.className = 'back-to-top';
  btn.setAttribute('aria-label', 'Back to top');
  btn.innerHTML = '↑';
  document.body.appendChild(btn);

  window.addEventListener('scroll', () => {
    btn.classList.toggle('visible', window.scrollY > 500);
  }, { passive: true });

  btn.addEventListener('click', () => {
    window.scrollTo({ top: 0, behavior: 'smooth' });
  });
}
```

```css
.back-to-top {
  position: fixed;
  bottom: var(--space-8);
  right: var(--space-8);
  width: 44px;
  height: 44px;
  border-radius: var(--radius-full);
  background: var(--color-accent);
  color: white;
  border: none;
  cursor: pointer;
  font-size: 1.25rem;
  box-shadow: var(--shadow-lg);
  opacity: 0;
  transform: translateY(16px);
  transition: opacity var(--transition-base), transform var(--transition-base);
  z-index: var(--z-sticky);
}
.back-to-top.visible {
  opacity: 1;
  transform: translateY(0);
}
.back-to-top:hover {
  background: var(--color-accent-hover);
  box-shadow: var(--shadow-xl);
}
```
