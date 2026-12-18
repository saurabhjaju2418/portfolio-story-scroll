# Saurabh Jaju — Story Scroll Portfolio

A single-file, scroll-driven portfolio variant for **Saurabh Jaju**, Senior Software Engineer at Emirates, Dubai (10+ years; Java / Spring / AI Agents / MCP).

## Concept

The portfolio is a story in 7 chapters — Hello → Journey → Craft → Beacon → VaultFind → Proof (330 LeetCode) → Connect (CodeWithJazz). As you scroll:

- A top progress bar, a “Chapter X of 7 · N%” readout, and a side chapter rail (with `aria-current`) track where you are; the rail is clickable chapter navigation.
- Giant outlined chapter words and gradient orbs drift in 3D-ish parallax, cards tilt in perspective as they pass the viewport centre, and a CSS 3D cube (Java / Spring / MCP / AI Agents / APIs / Dubai) rotates with overall scroll progress.
- All motion is disabled under `prefers-reduced-motion`.

Honest status is stated in-copy: Beacon (https://beacon-ctm.pages.dev/) is a live working prototype, VaultFind (https://vaultfind.pages.dev/) is live and local-first; no inflated claims.

## Rules implemented

- **i18n:** English default (never auto-switched from device locale), Hindi, and Arabic with full RTL (`dir="rtl"`). Choice persisted in `localStorage` (`story-scroll-lang`).
- **Theme:** Dark / System / Day, persisted (`story-scroll-theme`); System follows `prefers-color-scheme` live.
- **10 UX rules:** primary action first in the same position in every chapter; form labels above fields; validation errors explain the fix; scroll position preserved on back/reload (`sessionStorage`); visible progress (bar + chapter count + %); selected states use ✓ + underline + `aria-pressed`, not colour alone; destructive “Clear form” is separated from the primary copy action; an empty state guides the next step; the disabled copy button always shows why it is disabled; body text capped at readable line lengths (~62ch).
- **Accessibility/responsive:** ≥48px touch targets, visible focus rings, skip link, `aria-live` progress/copy feedback, single-column layout on small screens, no horizontal overflow.

## Run

Open `index.html` in any browser — no build step, no dependencies, all CSS/JS inline. The contact chapter copies an intro to the clipboard; nothing is sent from the page.

Not pushed/deployed — local variant only.
