---
name: sidebar-redesign
description: Redesign the Vue 3 client UI into a modern SaaS-style interface with a left vertical sidebar instead of the top nav bar, consistent spacing and a polished professional look. Use this skill when asked to redesign the layout, navigation, or overall look of the client app.
---

# Sidebar Redesign

Converts the client from a sticky top nav into a left sidebar layout with a shared design-token system. Work in four phases: audit, propose, apply, verify. Do not edit anything until the user approves the proposal.

## Hard Rules

- **Delegate every `.vue` create or significant edit to the `vue-expert` subagent** (project rule in CLAUDE.md). Give it the approved proposal and the exact files it owns.
- Keep the design system: slate palette (`#0f172a`, `#64748b`, `#e2e8f0`), status colors green/blue/yellow/red, CSS Grid layouts, custom SVG charts.
- **No emojis in the UI.** Nav icons are inline SVG (stroke icons, 20px, `currentColor`).
- Do not change the script logic in `App.vue` (task API calls, modal state). Only the template and styles around it change.
- Every user-visible string goes through `t()` from `useI18n`. Add keys to both `client/src/locales/en.js` and `ja.js`.
- Use unique `v-for` keys (route path, not index). Comment any non-obvious logic.
- Behavior must not change: filters, modals, language switching and routing work exactly as before.

## Phase 1: Audit (read-only)

Read these and note the couplings that the redesign must resolve:

| File | What to check |
|---|---|
| `client/src/App.vue` | `header.top-nav` template, global `<style>` block (the only non-scoped styles), `.main-content` |
| `client/src/components/FilterBar.vue` | sticky `top: 70px` is tied to the old nav height |
| `client/src/components/ProfileMenu.vue`, `LanguageSwitcher.vue` | dropdowns open downward, which breaks in a sidebar footer |
| `client/src/main.js` | the six routes: `/`, `/inventory`, `/orders`, `/demand`, `/spending`, `/reports` |
| `client/src/locales/en.js`, `ja.js` | `nav.*` keys; there is no `nav.reports` key (the Reports link is hard-coded) |

Known baseline: no CSS variables, no media queries, active link set by hand with `$route.path`, hex colors hard-coded across views.

## Phase 2: Propose (stop for approval)

Present a short plan covering the token set, sidebar structure, files to touch and any risks. Wait for the user's approval before Phase 3.

## Phase 3: Apply

### 3.1 Design tokens
Add a `:root` block at the top of the global style in `App.vue`:

- Colors: map existing hex values (`--color-text #0f172a`, `--color-muted #64748b`, `--color-border #e2e8f0`, `--color-bg #f8fafc`, `--color-surface #fff`, `--color-primary #2563eb`, `--color-primary-soft #eff6ff`, plus success/warning/danger).
- Spacing scale on a 4px base: `--space-1 .25rem` through `--space-8 2rem`.
- Radius: `--radius-sm 6px`, `--radius-md 8px`, `--radius-lg 12px`.
- Shadows: two levels only (`--shadow-sm`, `--shadow-md`).
- Layout: `--sidebar-width 256px`, `--sidebar-width-collapsed 72px`, `--transition 150ms ease`.

Migrate the shared global classes first (`.card`, `.stat-card`, `.page-header`, tables, `.badge`). Touch scoped view styles only to swap hex values for tokens, never to restructure them.

### 3.2 Layout
- `.app` becomes a CSS Grid with a sidebar column and a content column. `.main-content` keeps `max-width: 1600px` and uses token padding.
- **Sidebar** (`aside.sidebar`, `<nav aria-label>`):
  - Brand block using `nav.companyName` and `nav.subtitle`.
  - Grouped links with small section labels: *Operations* (Overview, Inventory, Orders, Demand Forecast) and *Finance and Insights* (Finance, Reports).
  - Use `<router-link>` with `active-class` / `exact-active-class` styling; remove the manual `$route.path` comparison.
  - Active item: `--color-primary-soft` background, `--color-primary` text, 3px left accent.
- **Footer:** `LanguageSwitcher` and `ProfileMenu`. Change their dropdowns to open upward (`bottom: 100%`), and keep the `@show-profile-details` and `@show-tasks` handlers wired.
- **Collapse:** toggle button shrinks the sidebar to the 72px icon rail; labels hide, `title` attributes act as tooltips. Persist the choice in `localStorage`, wrapped in try/catch so a blocked store never breaks the page.
- **Mobile (under 900px):** sidebar becomes an off-canvas drawer opened from a slim top bar with a hamburger; a backdrop closes it, and it closes on route change. Add `aria-expanded` to the toggles.
- **FilterBar:** change sticky `top: 70px` to `top: 0` (or the mobile top bar height), and align its padding to the content column.

### 3.3 i18n
Add `nav.reports`, the two group labels and the collapse/expand/open-menu labels to both locale files.

## Phase 4: Verify

1. Start the app (`/start`) and use the Playwright MCP tools against `http://localhost:3000` (API on `http://localhost:8001`).
2. Screenshot all six routes at 1440px (expanded), 1440px (collapsed) and 390px (drawer open and closed).
3. Check the browser console for errors and warnings.
4. Exercise: each filter, profile modal, tasks modal, language switch to Japanese and back, reload with the sidebar collapsed.
5. Confirm there is no horizontal scroll at 390px and that modals sit above the sidebar.
6. Run the `code-reviewer` subagent over the changed files and fix what it reports.
7. Run `/test` to confirm the backend suite is unaffected.

## Pitfalls

- **z-index:** modals must stay above the sidebar and drawer backdrop; check `ProfileDetailsModal` and `TasksModal` overlays.
- **Sticky inside grid:** `position: sticky` needs the grid item to stretch; set `align-self: start` on the sidebar and give it `height: 100vh`.
- **Scoped styles:** a view's scoped hex colors will not pick up tokens until they are swapped; do not assume the global tokens restyle everything.
- **Wide content:** tables and SVG charts need `min-width: 0` on the content column or they push the layout wider than the viewport.
- **Dropdown clipping:** the sidebar needs `overflow: visible` on the footer (or the dropdowns must be positioned outside it), or the upward menus get cut off.

## Definition of Done

- [ ] No top nav remains; sidebar present on all six routes
- [ ] Tokens defined and used by the global classes
- [ ] Collapse, mobile drawer and upward dropdowns work
- [ ] `en.js` and `ja.js` both updated; no hard-coded labels
- [ ] Screenshots reviewed at all three widths; console clean
- [ ] `code-reviewer` findings addressed; `/test` passes
