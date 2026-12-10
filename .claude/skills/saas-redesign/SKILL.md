---
name: saas-redesign
description: Redesign a Vue 3 application's UI into a modern SaaS-style interface with a left vertical sidebar instead of a top nav bar, design tokens, a consistent 4px spacing scale and a polished professional look. Use this skill when asked to restyle, modernize, "make it look like a SaaS app", add a sidebar navigation, or apply a new color palette to a Vue 3 frontend.
---

# SaaS Redesign

Converts a Vue 3 app to a sidebar-based SaaS layout driven by design tokens. Default look: light, neutral (slate surfaces, one blue accent, subtle borders and shadows). The palette is isolated so custom colors can be applied on demand without touching component CSS.

Reference files (read them when you reach the matching phase):
- `reference/tokens.css`: palette, semantic roles, spacing/radius/shadow/type/layout scales
- `reference/palettes.md`: applying a custom palette, dark sidebar, contrast checks
- `reference/sidebar-layout.md`: sidebar markup, CSS, responsive drawer, page-level component styles

## Principles
1. **Behavior is untouched.** Do not change routes, props, emitted events, API calls, i18n keys or data logic. This is a visual and structural change only.
2. **Tokens only.** After the redesign no component CSS contains a hex/rgb color or an off-scale spacing value. Everything uses `var(--ds-*)`.
3. **Shell first, then pages.** Get the layout and tokens right before touching individual views.
4. **Public repo.** Never commit credentials, internal hostnames or registry changes. Do not add dependencies (icon libraries, UI kits) unless the user asks.

## Workflow

### Phase 0: Audit (read-only)
Find and record a short inventory before editing anything:
- Router: where routes are defined (e.g. `client/src/main.js`) and the list of paths
- Current navigation: file and markup of the top bar (e.g. `<header class="top-nav">` in `client/src/App.vue`), the link labels and i18n keys
- Header widgets to relocate (language switcher, profile menu, notifications) and any global bars (e.g. `FilterBar`)
- Where global styles live and which shared classes exist (`.card`, `.stat-card`, `.badge`, `.table-container`, `.page-header`, `.stats-grid`, ...)
- Hard-coded colors and spacing in views/components: `grep -rnE '#[0-9a-fA-F]{3,8}\b|rgba?\(' client/src --include=*.vue --include=*.css`
- Modals and dropdowns (they need the new tokens and may clip inside the sidebar)

Ask the user whether they want the default neutral blue palette or custom colors (see `reference/palettes.md`). If they don't care, use the default.

### Phase 1: Tokens
- Add `reference/tokens.css` to the app (preferably `client/src/styles/tokens.css` imported once in `main.js`; otherwise the top of the global `<style>` in `App.vue`).
- If a custom palette was requested, edit only the `PALETTE` block (or add a `[data-palette]` override block) and run the contrast checks in `palettes.md`.
- Replace the old global body/background/font rules with the token-based ones.

### Phase 2: Shell (sidebar layout)
Follow `reference/sidebar-layout.md`:
- Replace the top nav with `aside.sidebar` (brand, `nav` with one `router-link` per existing route, footer with the relocated header widgets).
- Offset the content area by `--ds-sidebar-width`; keep global bars (filters) at the top of the content area.
- Add a collapsible icon-only rail (see "Collapsible sidebar" in `reference/sidebar-layout.md`): user toggle on desktop, defaults to the rail at <= 1200px, state remembered in `localStorage` (guarded).
- Below 900px, the sidebar becomes an off-canvas drawer with a toggle button and backdrop; close it on route change.
- Accessibility: `nav` landmark with a label, `aria-current="page"` (router-link provides it), visible `:focus-visible` rings, toggle with `aria-expanded`/`aria-controls`, respect `prefers-reduced-motion`.
- Icons are inline SVG with `currentColor`. No emojis.
- Dropdowns that moved into the sidebar footer must open upward or sideways so they are not clipped.

Delegate the `.vue` edits to the `vue-expert` subagent (required by this project's CLAUDE.md for any `.vue` creation or significant change). Give it the audit inventory, the token file location, and the shell spec from `sidebar-layout.md`.

### Phase 3: Pages and components
1. Retarget the shared global classes onto tokens using the table in `sidebar-layout.md` (most views inherit the new look from this step alone).
2. Then go view by view and component by component: replace hard-coded colors and off-scale px values in scoped styles with tokens. Normalize page padding, card padding (20px), grid gaps (16px), section gaps (24px), table cell padding and control heights (36px).
3. Status colors map to the semantic pairs (`--ds-success/-soft`, `warning`, `danger`, `info`) for badges, KPI values and chart accents. Charts (custom SVG) read colors from tokens via CSS variables or computed styles.
4. Restyle modals (surface, radius, shadow, overlay token).
Batch independent views to `vue-expert` in parallel where they don't share files.

### Phase 4: Verify
1. Start the servers (`/start`) and use the Playwright MCP tools against `http://localhost:3000`.
2. For every route, take a screenshot at 1440px and at 390px width. Check: sidebar visible on desktop, drawer works on mobile, active item highlighted, content not overlapped by the sidebar.
3. Exercise: filters still change the data, language switcher and profile menu open fully, tasks/detail modals open and close, no console errors (`browser_console_messages`).
4. Run the leftover check; it should only match the tokens file:
   `grep -rnE '#[0-9a-fA-F]{3,8}\b|rgba?\(' client/src --include=*.vue --include=*.css`
5. Spot-check spacing: no `padding/margin/gap` values outside the 4/8/12/16/20/24/32/40 scale.
6. Optionally run the `code-reviewer` subagent on the changed files.

### Phase 5: Wrap up
- Summarize what changed (shell, tokens location, how to swap the palette) and anything left unconverted.
- If the project's `CLAUDE.md` has a "Design System" section, offer to update it to describe the tokens (don't edit it without the user's say-so).
- Do not commit unless asked.

## Quality checklist
- [ ] Sidebar replaces top nav on desktop; collapsible to icons-only; drawer on mobile
- [ ] All routes reachable; active state correct
- [ ] No hard-coded colors outside the palette block
- [ ] All spacing on the 4px scale
- [ ] Consistent card, table, badge, button, input and modal styling
- [ ] Text contrast meets WCAG AA; focus states visible
- [ ] No behavior, route, i18n or API changes
- [ ] No emojis, no new dependencies
