---
name: dxc-ui-redesign
description: Restyles a web app's UI into a modern DXC-inspired system — deep navy/electric-blue/white palette, left vertical nav sidebar, consistent spacing/radius/shadow tokens. TRIGGER: user asks to redesign, restyle, rebrand, or modernize the UI/theme of a web app, or apply a "DXC style"/"DXC.com look" to a frontend. SKIP: feature/business-logic requests or backend-only work with no visual component.
---

# DXC UI Redesign

Restyles an existing web app's frontend into a modern, DXC-inspired visual system: deep navy + electric-blue + white palette, a left-side vertical navigation sidebar, and a consistent spacing/radius/shadow scale in place of ad hoc, hardcoded styling.

This skill is framework-agnostic. It always proceeds in the same order — **tokens → structure → migration** — and never as one giant diff. Each phase should leave the app in a runnable, visually-checkable state before moving to the next.

The token values below are qualitative defaults inspired by DXC's public marketing site (dxc.com): deep navy, electric-blue accent, white/light neutral backgrounds, dark charcoal text, minimal border radius (0–4px) except fully-pill buttons, generous whitespace, subtle shadows. They are **not** sourced from any internal DXC design-system specification — they're a reasonable palette built to match that public visual impression while preserving WCAG AA-safe contrast. You may nudge hue/lightness slightly to fit a specific app's contrast needs, but keep the token names and structure intact so downstream instructions in this skill still apply.

## Design Tokens

Copy this block into a new global CSS file (see Phase 2):

```css
:root {
  /* Brand navy — sidebar, headings, high-emphasis surfaces */
  --dxc-navy-900: #0a1a35;
  --dxc-navy-800: #102a4c;
  --dxc-navy-700: #163a63;

  /* Electric blue accent — links, active states, CTAs, focus rings */
  --dxc-blue-600: #0072ce;
  --dxc-blue-400: #00b8ff;

  /* Neutrals */
  --dxc-white: #ffffff;
  --dxc-bg: #f7f9fc;
  --dxc-border: #e3e7ed;
  --dxc-charcoal-900: #1a1f29;
  --dxc-charcoal-600: #56606f;

  /* Status semantics — adjust to match the app's existing meaning, don't invent new ones */
  --dxc-success: #16a34a; --dxc-success-bg: #dcfce7;
  --dxc-warning: #d97706; --dxc-warning-bg: #fef3c7;
  --dxc-danger:  #dc2626; --dxc-danger-bg:  #fee2e2;
  --dxc-info:    #0072ce; --dxc-info-bg: #e0f2fe;

  /* Spacing scale — consistent layout rhythm across the whole app */
  --dxc-space-1: 4px;  --dxc-space-2: 8px;  --dxc-space-3: 12px;
  --dxc-space-4: 16px; --dxc-space-5: 24px; --dxc-space-6: 32px;
  --dxc-space-7: 48px; --dxc-space-8: 64px;

  /* Radius — near-square cards/inputs, fully round only for pill buttons */
  --dxc-radius-sm: 2px; --dxc-radius-md: 4px; --dxc-radius-pill: 999px;

  /* Elevation */
  --dxc-shadow-sm: 0 1px 2px rgba(10, 26, 53, 0.06);
  --dxc-shadow-md: 0 4px 12px rgba(10, 26, 53, 0.08);
  --dxc-shadow-lg: 0 12px 32px rgba(10, 26, 53, 0.14);

  /* Typography */
  --dxc-font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  --dxc-text-xs: 0.75rem;  --dxc-text-sm: 0.875rem;  --dxc-text-base: 1rem;
  --dxc-text-lg: 1.125rem; --dxc-text-xl: 1.5rem;    --dxc-text-2xl: 1.875rem; --dxc-text-3xl: 2.25rem;

  /* Sidebar geometry */
  --dxc-sidebar-width: 240px;
}
```

## Phase 1 — Audit

Before changing anything, build a short inventory:

1. Grep the app for hardcoded color literals (`#[0-9a-fA-F]{3,6}`, `rgb(`) and repeated spacing/radius numeric literals, to size the migration.
2. Find the single global stylesheet entry point — a global CSS/SCSS file, or an unscoped `<style>` block in a root component (e.g. `App.vue`, `App.jsx`), or an `index.css`/`App.css`.
3. Find the current navigation markup and the router/route table, whatever form they take (a component framework's router config, plain `<a>` tags, a hash-based router, etc.).
4. List: existing routes/pages, existing reusable UI classes already in use (cards, tables, badges, buttons, stat tiles), and the color literals currently in play.

Do not edit anything yet — this inventory is what the later phases key off of.

## Phase 2 — Introduce Tokens

1. Create one new CSS file (e.g. `styles/tokens.css` under the app's source root) containing the `:root` block above, adjusted per the audit's existing semantic colors if the app already has meaningful success/warning/danger colors.
2. Import it exactly once, globally, at the app's true entry point — **before** the root component is created/mounted (e.g. first import in `main.js`/`main.ts`/`index.js`), or as the first `<link>`/`<style>` in `<head>` for a static site.
3. Stop here for this phase. Don't delete or rewrite any existing rules yet — Phase 2 only makes tokens available; Phase 4 rewires consumers.

## Phase 3 — Left Sidebar Navigation

Build a two-column app shell:

- A fixed-width sidebar (`var(--dxc-sidebar-width)`) pinned to the **left**, full viewport height, background `var(--dxc-navy-900)`.
- A content column taking the remaining width, background `var(--dxc-bg)`, scrollable independently of the sidebar.
- Sidebar contents top-to-bottom: logo/wordmark near the top (light text/mark on the navy background), then a vertical list of nav items below it.
- Each nav item is a full-width row (icon + label). The active item gets a left accent bar or background tint in `var(--dxc-blue-400)` — not a bottom-border underline, which doesn't read correctly in a vertical list.
- Extract nav items into a single config source (an array of `{ path, label, icon }` or equivalent) consumed by both the router and the sidebar component, so adding/removing a nav entry never requires touching two places.

### Framework notes

**Vue 3 / Vue Router** (this repo's stack): extract the sidebar into its own single-file component with scoped styles consuming the tokens via `var(--dxc-*)`. Drive `<router-link>` items from a nav-config array — either a small local array, or derived from `meta` fields on the route table if the router config exposes them. Keep this subsection self-contained: a future pass of this skill for React or Svelte only needs its own equivalent subsection here, not a rewrite of Phases 1–4.

**Other frameworks**: apply the same shell/config pattern using whatever the framework's idiomatic component + routing primitives are.

## Phase 4 — Migrate Existing Components to Tokens

1. Start with reusable class families shared across the whole app (cards, stat tiles, tables, badges, buttons, alerts) rather than one page at a time — this keeps the diff reviewable and avoids missing a page that reuses a class you already migrated.
2. Then sweep each page/view individually for local hex literals the shared classes didn't cover — including inline SVG chart strokes/fills, since those are commonly hardcoded per-component.
3. Replace ad hoc spacing literals with the nearest `--dxc-space-N` token — but only where the value is genuinely layout rhythm (padding, gap, margin). Don't force-fit unrelated one-off values (e.g. a 18px icon size) into the scale.
4. Buttons get `var(--dxc-radius-pill)`; cards/tables/inputs get `var(--dxc-radius-sm)` or `var(--dxc-radius-md)`.
5. This is a restyle, not a refactor: don't change component markup, props, emits, or business logic beyond what's directly required to move the nav out and apply tokens.

## Delegation and documentation

- Before creating or editing any framework-specific file (e.g. a `.vue`, `.jsx`, `.svelte` file), check the host repo's own CLAUDE.md or agent configuration for a mandated specialist subagent for that file type, and delegate to it if one exists. (This repo, for example, mandates the `vue-expert` subagent for any `.vue` file creation or significant edit.)
- Add a comment only where the change isn't self-evident from the code itself — token-derivation choices, sidebar stacking/z-index decisions, or any layout offset hack needed to accommodate the fixed sidebar. Don't narrate what the CSS obviously does.

## Phase 5 — Verify

1. Start the app's existing dev workflow (use the project's own start script or skill if one exists — don't assume a generic command).
2. Visually check every route/page after migration (screenshot via a browser automation tool if available): sidebar renders on the left and correctly highlights the active route, text contrast is readable against the navy sidebar, no layout overlap or scroll issues introduced by the fixed sidebar, tables/cards/badges render correctly with the new tokens.
3. Re-grep the app for hardcoded hex/rgb literals outside the new tokens file — any survivors are either a completion gap or an intentional non-token value (document which).

## Key Reminders

- Tokens before structure before per-component migration — never skip ahead.
- Never touch unrelated business logic, component APIs, or route paths in this pass — only styling/layout files change.
- Re-grepping for stray hardcoded colors is the definition of "done," not a nice-to-have.
- Respect the host repo's own subagent mandates for whichever file types you touch.
- If the target app has a dead/orphaned view or component discovered during the audit, leave it alone — reviving or deleting it is a product decision outside a UI restyle's scope; flag it to the user instead.
