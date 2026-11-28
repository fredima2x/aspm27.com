# aspm27 Homepage Refresh Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Refresh the static aspm27 homepage to clearly present a free messaging service and lead visitors to https://chat.aspm27.com.

**Architecture:** Keep the current static HTML/CSS/JS. Replace placeholder landing page content, use semantic links for navigation and the app CTA, and update the existing landing-page styles for a responsive square-edged visual hierarchy.

**Tech Stack:** HTML, CSS, existing vanilla JavaScript; no new dependencies.

**Spec:** `docs/superpowers/specs/2026-11-28-square-messaging-homepage-design.md`

## Global Constraints

- Keep the current static HTML/CSS/JS structure and existing dependencies/assets; do not introduce a framework.
- Do not claim security, privacy, feature, or encryption guarantees not established by the existing project.
- Do not redesign or change the chat application itself.
- Use a clean, square-edged visual style inspired by fredima.de; no rounded corners.
- The main CTA must be a semantic link to `https://chat.aspm27.com`.

## Review Focus

- Narrow screens: navigation and app CTA remain visible, legible, and usable without horizontal overflow.
- Keyboard navigation: every navigation and CTA action is a semantic, focusable link with visible focus.
- Reduced-motion preference: decorative motion does not obscure or delay access to the main content.
- Missing reference details: design does not claim exact fredima.de colors, typography, or layout that could not be inspected.
- Footer destinations: existing links are preserved only where actual destinations are available; no nonfunctional text is presented as a link.

---

### Task 1: Replace placeholder homepage content and wire app entry points

**Files:**
- Modify: `public/index.html`
- Modify: `public/scripts/header.js` (remove obsolete button navigation handlers if no longer needed)

**Interfaces:**
- Consumes: Existing static stylesheets, assets, and `download.html` destination.
- Produces: Semantic page content, navigation links, and visible app CTA linking to `https://chat.aspm27.com`.

- [ ] Replace the empty logo and placeholder content with a simple aspm27 wordmark, concise description that this is a free messaging service, hero CTA, and meaningful product/about section copy without unsupported capabilities.
- [ ] Convert navigation controls to semantic anchors for in-page sections and the download page; keep GitHub's existing destination. Ensure every visible link has a real destination.
- [ ] Make every Get Started CTA a semantic anchor with exact `href="https://chat.aspm27.com"`; remove script-based navigation that is no longer needed.
- [ ] Verify manually with source search that placeholder copy and empty `src` values are gone and the app URL is present on all intended CTAs.

### Task 2: Restyle landing page and verify responsive/accessibility behavior

**Files:**
- Modify: `public/styles/index/general.css`
- Modify: `public/styles/index/header.css`
- Modify: `public/styles/index/sections.css`
- Modify: `public/styles/index/section-curves.css` (remove unused wave treatment or update it to fit the chosen graphic language)
- Modify: `public/styles/index/animation.css`
- Modify: `public/styles/index/footer.css`

**Interfaces:**
- Consumes: Semantic structure and class names from Task 1.
- Produces: Responsive, square-cornered page styling matching the approved visual direction.

- [ ] Establish a cohesive, high-contrast palette, readable typography, generous spacing, sharp borders, and consistent interaction/focus styling; do not use rounded corners.
- [ ] Style header/navigation and hero CTA for desktop and narrow screens; ensure content does not overflow at widths down to 320px.
- [ ] Refine sections and footer; remove stale rules for deleted markup while retaining applicable existing destinations.
- [ ] Honor `prefers-reduced-motion` by disabling or simplifying decorative animations without hiding content.
- [ ] Validate HTML structure, link targets, and page rendering at desktop/mobile viewports where browser tooling is available; otherwise run available static checks and report the limitation.
