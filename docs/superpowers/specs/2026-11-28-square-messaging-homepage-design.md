# aspm27 Homepage Refresh — Design

## Intent
Refresh the aspm27 landing page so visitors immediately understand it is a free messaging service and can open the app at https://chat.aspm27.com. Follow the user's requested fredima.de-inspired look; no rounded corners.

## Goals
- Clearly describe aspm27 as a free messaging service, without claiming it is open source.
- Add an accessible, prominent Get Started link to the chat app.
- Replace placeholder page copy and improve hierarchy, spacing, and responsive behavior.
- Use a clean, square-edged visual style inspired by fredima.de.

## Non-goals and constraints
- Do not claim security, privacy, feature, or encryption guarantees not established by the existing project.
- Do not redesign or change the chat application itself.
- Keep the current static HTML/CSS/JS structure and existing dependencies/assets; do not introduce a framework.
- The reference site could not be inspected with available browser/fetch tools, so use only the user's stated direction and avoid asserting unverified details of its exact design.

## Approaches
1. Focused refresh of the existing static landing page and its styles — selected; fits the project and keeps the change low-complexity.
2. Rebuild the site with new tooling — not selected; adds complexity without being needed for the stated outcome.

## Design
Replace the placeholder hero and sections with concise, accurate messaging-service copy and a clear app entry point. Use a high-contrast editorial layout with square geometry, sharp borders, deliberate whitespace, and responsive navigation. Keep useful existing site links (such as downloads and GitHub) functional, and avoid inventing product capabilities. The main CTA must be a semantic link to the app URL, not a script-dependent button.

## Builder decisions
Use the existing typography/assets and CSS organization where useful. Reuse or simplify existing static assets rather than adding dependencies. Preserve relevant footer destinations; report if any existing destinations cannot be verified.
