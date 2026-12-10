# Palettes

All raw colors live in the `PALETTE` block of `tokens.css`. The `SEMANTIC ROLES` block maps them to roles (`--ds-accent`, `--ds-border`, ...), and components only use roles. To re-theme, change palette values or the role mapping. Never touch component CSS.

## Default: neutral blue (light)
Already in `tokens.css`. Slate neutrals, blue accent (`--pal-accent-600` = #2563eb).

## Applying a custom palette

Ask the user for (or derive from a brand color) the following, then override only the palette block:

| Input | Maps to |
|-------|---------|
| Brand/primary color | `--pal-accent-600` (main), `-700` (hover, 10% darker), `-500` (focus ring, 10% lighter), `-50` (tint, ~8% opacity on white), `-100` |
| Neutral family (cool slate, warm stone, pure gray) | `--pal-neutral-*` |
| Status colors (optional) | `--pal-success/warning/danger/info-*` |

Steps:
1. Put overrides in a separate block so the default stays intact:
   ```css
   :root[data-palette="custom"] {
     --pal-accent-50:  #f0fdfa;
     --pal-accent-100: #ccfbf1;
     --pal-accent-500: #14b8a6;
     --pal-accent-600: #0d9488;
     --pal-accent-700: #0f766e;
   }
   ```
   Activate with `document.documentElement.dataset.palette = 'custom'` (or replace the default block if the user wants a permanent change).
2. Check contrast (WCAG AA):
   - `--ds-text` on `--ds-surface` and `--ds-bg`: 4.5:1 or better
   - `--ds-text-muted` on `--ds-surface`: 4.5:1 or better
   - `--ds-text-on-accent` on `--ds-accent`: 4.5:1 or better
   - `--ds-accent-soft-text` on `--ds-accent-soft`: 4.5:1 or better
3. If a light accent fails contrast with white text, set `--ds-text-on-accent` to the dark neutral instead of darkening the brand color.

## Dark sidebar variant (optional)
Only the sidebar roles change; the content area stays light:
```css
:root[data-sidebar="dark"] {
  --ds-sidebar-bg: var(--pal-neutral-900);
  --ds-sidebar-text: var(--pal-neutral-300);
  --ds-sidebar-border: rgba(255, 255, 255, 0.08);
}
```
The sidebar CSS in `sidebar-layout.md` reads `--ds-sidebar-text` and `--ds-sidebar-border` with light-theme fallbacks.

## Full dark theme (optional)
Re-map the semantic roles under `:root[data-theme="dark"]` (bg to neutral-900, surface to a slightly lighter slate, borders to white at 10%). Do not duplicate the palette; only remap roles.
