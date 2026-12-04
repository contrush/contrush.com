---
inclusion: fileMatch
fileMatchPattern: ["resources/**", "vite.config.ts", "tsconfig.json", "package.json"]
---

# CONTRUSH frontend steering (Inertia v3, React 19, TypeScript, Tailwind v4)

Load the `inertia-frontend` skill before editing pages. Design rules come from `docs/product/PDD.md`, the brand guide `docs/core/CONTRUSH_Brand_Identity_and_Guidelines_v1.0.md`, and the implementation mapping in `docs/design/DESIGN-SYSTEM.md`.

## Brand and tokens

- Colors only through the semantic tokens defined in `resources/css/app.css` (`@theme`). Never write brand hex values in components.
- Pairings: Dark Comet text on Pink, Lime, or white; white or Lime text on Dark Comet. Never Lime text on white, never small Lime text on Pink, never Pink text on white for normal-size text.
- No final wordmark, tagline, or brand-wide typeface exists. Use the symbol SVG from brand guide §7.9 unchanged, and the name typeset in the current UI font. Do not invent logo variants.
- Two modes: marketing pages may be expressive; admin and checkout UI stay calm and task-focused (brand guide §12.1).

## Accessibility (WCAG 2.1 AA baseline)

- Semantic landmarks, one `h1`, logical headings, visible labels, errors tied to fields with `aria-describedby`, async results announced via a live region.
- Visible `:focus-visible` style distinct from hover; status never shown by color alone.
- Respect `prefers-reduced-motion`; decorative motion only, with a static fallback.

## States and forms

Every interactive flow handles idle, focus, disabled, pending, success, validation error, system error, empty, and (admin) permission denied (PDD §8.2). Disable submit while pending. Keep safe input after recoverable errors. Never put sensitive values in URLs.

## Code

- TypeScript strict; no `any`, no non-null assertions to silence errors. Type page props from what the handler sends; validate untrusted data at the boundary.
- Keep server state on the server; avoid client stores for data Inertia already provides.
- Watch bundle size: no heavy dependency without a reason in the step report. Lazy-load below-the-fold media and reserve its dimensions.
- Checks: `npm run types:check`, `npm run check`, `npm run build`.
