# Sidebar layout patterns

Target structure (adapt names to the app; the reference app is `client/src/App.vue`):

```
.app-shell
├── aside.sidebar            (fixed, left, full height)
│   ├── .sidebar-brand       (logo / app name / subtitle)
│   ├── nav.sidebar-nav      (one router-link per existing route)
│   └── .sidebar-footer      (language switcher, profile menu)
└── .app-main                (offset by sidebar width)
    ├── header.app-topbar    (optional: mobile menu button, page-level filters)
    └── main.main-content    (<router-view />)
```

## Markup (Vue 3, template only)

```vue
<div class="app-shell" :class="{ 'sidebar-open': sidebarOpen }">
  <aside class="sidebar" id="app-sidebar" aria-label="Primary">
    <div class="sidebar-brand">
      <span class="brand-name">{{ t('nav.companyName') }}</span>
      <span class="brand-sub">{{ t('nav.subtitle') }}</span>
    </div>

    <nav class="sidebar-nav" aria-label="Main navigation">
      <!-- Keep the existing links and i18n keys. router-link sets aria-current="page" automatically on exact match -->
      <router-link to="/" class="nav-item">
        <svg class="nav-icon" viewBox="0 0 24 24" aria-hidden="true">...</svg>
        <span>{{ t('nav.overview') }}</span>
      </router-link>
      <!-- ...one per route -->
    </nav>

    <div class="sidebar-footer">
      <LanguageSwitcher />
      <ProfileMenu ... />   <!-- keep existing props and events unchanged -->
    </div>
  </aside>

  <div class="sidebar-backdrop" @click="sidebarOpen = false" />

  <div class="app-main">
    <header class="app-topbar">
      <button class="menu-toggle" type="button"
              :aria-expanded="sidebarOpen" aria-controls="app-sidebar"
              aria-label="Toggle navigation" @click="sidebarOpen = !sidebarOpen">
        <svg viewBox="0 0 24 24" aria-hidden="true">...</svg>
      </button>
    </header>
    <FilterBar />      <!-- keep global bars below the topbar -->
    <main class="main-content"><router-view /></main>
  </div>
</div>
```

Notes:
- Icons: inline SVG, 20x20, `stroke="currentColor"`, 1.75 stroke width, no emoji and no icon library unless the user asks.
- Close the drawer on route change (`watch(() => route.path, () => sidebarOpen.value = false)`).
- Do not rename or remove `router-link` targets, i18n keys, props, or emitted events.
- Move widgets that lived in the old top bar (language switcher, profile menu) into `.sidebar-footer`. If their dropdowns open downward, make them open upward or to the right so they are not clipped.

## CSS (uses tokens only)

```css
body { margin: 0; background: var(--ds-bg); color: var(--ds-text);
       font-family: var(--ds-font); font-size: var(--ds-text-sm); line-height: 1.5; }

.app-shell { min-height: 100vh; }

.sidebar {
  position: fixed; inset: 0 auto 0 0; width: var(--ds-sidebar-width);
  display: flex; flex-direction: column; gap: var(--ds-space-6);
  padding: var(--ds-space-5) var(--ds-space-3);
  background: var(--ds-sidebar-bg);
  border-right: 1px solid var(--ds-sidebar-border, var(--ds-border));
  z-index: 40; overflow-y: auto;
}
.sidebar-brand { display: flex; flex-direction: column; padding: 0 var(--ds-space-3); }
.brand-name { font-size: var(--ds-text-lg); font-weight: 600; }
.brand-sub { font-size: var(--ds-text-xs); color: var(--ds-text-muted); }

.sidebar-nav { display: flex; flex-direction: column; gap: var(--ds-space-1); flex: 1; }
.nav-item {
  display: flex; align-items: center; gap: var(--ds-space-3);
  height: 40px; padding: 0 var(--ds-space-3);
  border-radius: var(--ds-radius-md);
  color: var(--ds-sidebar-text, var(--ds-text-secondary));
  font-weight: 500; text-decoration: none;
  transition: background var(--ds-transition), color var(--ds-transition);
}
.nav-item:hover { background: var(--ds-surface-muted); color: var(--ds-text); }
.nav-item.router-link-exact-active,
.nav-item[aria-current="page"] { background: var(--ds-accent-soft); color: var(--ds-accent-soft-text); }
.nav-item:focus-visible { outline: 2px solid var(--ds-focus-ring); outline-offset: 2px; }
.nav-icon { width: 20px; height: 20px; fill: none; stroke: currentColor; stroke-width: 1.75; flex-shrink: 0; }

.sidebar-footer {
  display: flex; flex-direction: column; gap: var(--ds-space-3);
  padding-top: var(--ds-space-4);
  border-top: 1px solid var(--ds-sidebar-border, var(--ds-border));
}

.app-main { margin-left: var(--ds-sidebar-width); min-width: 0; }
.main-content { max-width: var(--ds-content-max); margin: 0 auto;
                padding: var(--ds-space-8) var(--ds-space-8) var(--ds-space-10); }

.menu-toggle, .sidebar-backdrop, .app-topbar { display: none; }

@media (max-width: 900px) {            /* keep in sync with --ds-breakpoint-sidebar */
  .sidebar { transform: translateX(-100%); transition: transform 200ms ease; box-shadow: var(--ds-shadow-lg); }
  .sidebar-open .sidebar { transform: none; }
  .sidebar-open .sidebar-backdrop { display: block; position: fixed; inset: 0; background: var(--ds-overlay); z-index: 30; }
  .app-main { margin-left: 0; }
  .app-topbar { display: flex; align-items: center; height: var(--ds-header-height);
                padding: 0 var(--ds-space-4); background: var(--ds-surface);
                border-bottom: 1px solid var(--ds-border); position: sticky; top: 0; z-index: 20; }
  .menu-toggle { display: inline-flex; padding: var(--ds-space-2); background: none; border: 0;
                 border-radius: var(--ds-radius-md); color: var(--ds-text); cursor: pointer; }
  .main-content { padding: var(--ds-space-4); }
}

@media (prefers-reduced-motion: reduce) {
  .sidebar, .nav-item { transition: none; }
}
```

## Page-level components (retarget the existing global classes onto tokens)

| Existing class | Style |
|----------------|-------|
| `.page-header` | margin-bottom `--ds-space-6`; title `--ds-text-xl` weight 600; subtitle `--ds-text-muted` |
| `.stats-grid` | `display: grid; gap: var(--ds-space-4); grid-template-columns: repeat(auto-fit, minmax(220px, 1fr))` |
| `.card`, `.stat-card` | `background: var(--ds-surface); border: 1px solid var(--ds-border); border-radius: var(--ds-radius-lg); padding: var(--ds-space-5); box-shadow: var(--ds-shadow-sm)` |
| `.card-header` | flex, space-between, margin-bottom `--ds-space-4`; title `--ds-text-lg` weight 600 |
| `.stat-value` | `--ds-text-2xl`, weight 600, tabular-nums; status variants use `--ds-success/warning/danger/info` |
| `.table-container table` | header row `--ds-surface-muted`, uppercase `--ds-text-xs` muted; cells padding `--ds-space-3 --ds-space-4`; 1px `--ds-border` row dividers; row hover `--ds-surface-muted` |
| `.badge` | `--ds-text-xs`, weight 500, padding `2px var(--ds-space-2)`, `--ds-radius-full`, soft background + strong text from the matching status pair |
| Buttons | primary: `--ds-accent` bg, `--ds-text-on-accent`, hover `--ds-accent-hover`; secondary: `--ds-surface` bg, 1px `--ds-border-strong`; all `--ds-radius-md`, height 36px |
| Inputs/selects | `--ds-surface` bg, 1px `--ds-border-strong`, `--ds-radius-md`, height 36px; focus: border `--ds-accent` + 3px ring of `--ds-accent-soft` |
| Modals | `--ds-surface`, `--ds-radius-lg`, `--ds-shadow-lg`, backdrop `--ds-overlay`, padding `--ds-space-6` |

## Spacing rules
- Every margin, padding and gap is a `--ds-space-*` value (4px grid). Flag any other px value.
- Page padding 32px desktop, 16px mobile. Card padding 20px. Gap between cards 16px. Gap between page sections 24px.
- Dense areas (tables, nav) use 8/12/16; never 5, 7, 10 or 15.

## Collapsible sidebar (icon-only rail)

Three states, one component:

| Viewport | Default | User control |
|----------|---------|--------------|
| > 1200px | Expanded (`--ds-sidebar-width`) | Toggle collapses to icon rail |
| 901-1200px | Collapsed rail (`--ds-sidebar-width-collapsed`, 72px) | Toggle expands (overlays or pushes content; prefer pushing) |
| <= 900px | Hidden drawer | Top bar menu button; drawer is always expanded with labels |

Implementation notes:
- State: `sidebarCollapsed` ref. Initialize from `localStorage` (wrap reads/writes in try/catch; storage can throw) and otherwise from `window.matchMedia('(max-width: 1200px)')`. Keep a `matchMedia` listener to auto-collapse when the viewport shrinks past the breakpoint, but do not override an explicit user choice made at the current size. Remove the listener in `onUnmounted`.
- Shell class: `:class="{ 'sidebar-collapsed': sidebarCollapsed }"`. Content offset uses a CSS variable switched by that class: `.app-main { margin-left: var(--ds-sidebar-width) }`, `.sidebar-collapsed .app-main { margin-left: var(--ds-sidebar-width-collapsed) }`. Animate `width` and `margin-left` with `--ds-transition`, wrapped in `prefers-reduced-motion: no-preference`.
- Toggle: a button at the bottom or top of the sidebar with `aria-expanded`, `aria-controls="app-sidebar"`, and a label that changes ("Collapse sidebar" / "Expand sidebar"). Chevron icon flips.
- Collapsed rail: hide text with a visually-hidden pattern (not `display:none`) so link names stay accessible; keep icons centered in a 40px target; add `title` (or a CSS tooltip on hover/focus) with the label; hide brand subtitle and show only a logo mark or initials; widgets in the footer reduce to their icon/avatar.
- Footer widgets (language switcher, profile menu) accept a `collapsed` prop (additive and optional) to hide labels and chevrons. In collapsed mode their dropdowns open to the right of the rail (`left: calc(100% + 8px); bottom: 0`) instead of upward at full width.
- Media-query overlap: put the drawer rules (`max-width: 900px`) after the rail rules so the drawer always shows labels, regardless of `sidebar-collapsed`.
- Focus order and keyboard: the toggle must be reachable by keyboard; Escape closes the mobile drawer.
