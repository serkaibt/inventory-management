---
description: Redesign a Vue 3 app into a modern SaaS-style interface with a vertical sidebar, consistent design tokens, and a polished professional look.
---

You are redesigning this Vue 3 application's UI into a modern SaaS-style interface. Follow every step below in order.

---

## Step 1 — Gather design preferences

Use the `AskUserQuestion` tool to ask these three questions **before touching any file**:

**Question 1 — Color theme** (single-select)
- Slate / Indigo — neutral grays with an indigo accent (like Linear or Notion)
- Slate / Blue — neutral grays with a royal-blue accent (like Vercel or GitHub)
- Zinc / Violet — warm grays with a violet accent (like Raycast)

**Question 2 — Sidebar style** (single-select)
- Minimal icons + labels — compact sidebar, icon left of label, no section grouping
- Grouped with section headers — nav items grouped under labeled sections (e.g. "Analytics", "Operations")
- Wide with descriptions — wider sidebar, each nav item has a small description line

**Question 3 — Mode** (single-select)
- Light mode only
- Dark mode only
- Respect system preference (light/dark via `prefers-color-scheme`)

Do not proceed until you have all three answers.

---

## Step 2 — Explore the codebase

Spawn an **Explore** subagent with this prompt:

> "Map the frontend of this Vue 3 app at /home/sergej/projects/inventory-management/client/src.
> Return:
> 1. Every .vue file path with a one-line description of its role
> 2. The full contents of App.vue (especially the nav/header markup and all global CSS classes)
> 3. Every CSS custom property (--var) or design token currently in use
> 4. The current color palette (hex values used for backgrounds, borders, text, accents)
> 5. All global CSS class names defined in App.vue <style> (not scoped) — e.g. .card, .badge, .stat-card
> 6. The router configuration (all route paths and their component names)
> Be specific and complete — this output drives the redesign."

Wait for the Explore agent to finish. Study its output carefully before writing any code.

---

## Step 3 — Plan the redesign

Based on the user's answers and the Explore output, produce a short internal plan covering:

- Which design tokens (colors, radius, shadow, spacing) will change
- Exact sidebar width and breakpoint behavior
- Which files need edits (usually: App.vue, possibly individual views if they have conflicting layout CSS)
- Whether any scoped styles in views conflict with the new layout (e.g. hardcoded `margin-left`, `max-width` that assumed a top-nav)

Do **not** output this plan as a long document. Use it to inform the next step.

---

## Step 4 — Implement via vue-expert

Spawn a **vue-expert** subagent with a fully self-contained prompt. Include in the prompt:

1. **All design tokens** derived from the user's color theme choice. Define a complete set of CSS custom properties:
   - `--color-bg` — page background
   - `--color-surface` — card / panel background
   - `--color-surface-hover` — hovered surface
   - `--color-border` — default border
   - `--color-border-strong` — stronger border
   - `--color-text` — primary text
   - `--color-text-muted` — secondary/muted text
   - `--color-accent` — primary accent (buttons, active states, links)
   - `--color-accent-hover` — darker accent for hover
   - `--color-accent-subtle` — very light tint of accent for active nav bg
   - `--color-danger`, `--color-warning`, `--color-success`, `--color-info` — status colors
   - `--radius-sm`, `--radius-md`, `--radius-lg` — border radii (e.g. 4px, 8px, 12px)
   - `--shadow-sm`, `--shadow-md` — box shadows

2. **The complete new App.vue** template + script + styles. The new layout must:
   - Replace the `<header class="top-nav">` with a `<aside class="sidebar">` on the left
   - Use CSS Grid on `.app`: `grid-template-columns: [sidebar-width]px 1fr` (sidebar-width depends on sidebar style choice: Minimal=220px, Grouped=240px, Wide=280px)
   - Sidebar contains: logo/brand at top, nav links in the middle, user profile menu at bottom
   - Each nav link: `<router-link>` with icon (use inline SVG — pick simple, recognizable icons for each route) + label, styled with the sidebar style the user chose
   - Active link: `--color-accent-subtle` background, `--color-accent` text/icon, left border `3px solid var(--color-accent)`
   - Hover: `--color-surface-hover` background, smooth 150ms transition
   - Remove `<FilterBar />` from inside the sidebar — keep it in the main content area above `<router-view />`
   - `<main class="main-content">` takes the right column; add `padding: 2rem`
   - On narrow viewports (<768px): sidebar collapses to icon-only strip (48px wide), labels hidden

3. **All global CSS classes** must be re-declared using the new design tokens:
   - `.card` — white/surface background, `var(--radius-md)` border-radius, `var(--shadow-sm)` shadow, `1px solid var(--color-border)` border
   - `.card-header` — flex row, border-bottom with `var(--color-border)`
   - `.card-title` — uses `var(--color-text)`, font-weight 700
   - `.stat-card` and variants — use design tokens for colors, not hardcoded hex
   - `.badge` and variants — use design tokens
   - `.stat-value`, `.stat-label` — use design tokens
   - `table`, `thead`, `th`, `td`, `tbody tr:hover` — use design tokens
   - `.loading`, `.error` — use design tokens
   - `.page-header h2`, `.page-header p` — use design tokens

4. **Read each existing .vue file before editing it.** Only change files that need updates — usually only App.vue needs major changes. Views rarely need changes unless they have layout-breaking scoped CSS (e.g. a hardcoded `.container { max-width: 1200px; margin: 0 auto }` that now conflicts). If a view has such styles, remove only the conflicting rules.

5. **Do not change any template logic, data loading, API calls, or business logic.** Only change CSS and layout structure.

6. **Icons**: use simple inline SVG paths. Suggested icon shapes per route:
   - Dashboard/Overview: grid of 4 squares
   - Inventory: stacked boxes / warehouse
   - Orders: clipboard or document list
   - Finance/Spending: currency circle or chart bar
   - Demand: trending arrow up
   - Reports: bar chart
   - Restocking: refresh/cycle arrow

After the vue-expert finishes, verify the files were written correctly by reading App.vue and confirming the sidebar structure is present.

---

## Step 5 — Verify in browser

Use Playwright (`mcp__playwright__*` tools) to:

1. Navigate to `http://localhost:3000`
2. Take a screenshot — confirm the sidebar is visible on the left and the main content fills the right column
3. Click each nav link and take a screenshot — confirm active state styling is correct and pages load
4. Check `http://localhost:3000/restocking` to verify the Restocking page still works

If any page looks broken (layout overlapping, sidebar missing, content cut off), diagnose by reading the relevant .vue file and spawning another vue-expert to fix the specific issue.

---

## Step 6 — Report to user

Summarize:
- The color theme and tokens applied
- Sidebar style and width
- Which files were changed and what was changed in each
- Screenshot confirmation that the layout is working
- Any known limitations or follow-up suggestions
