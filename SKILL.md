# Modern Web

## When to use this

Use this skill whenever you build or improve a web page for the user (Spaces, artifacts, dashboards, landing pages). It decides how the page is built; the design-taste skills decide how it looks.

## Principles

1. **Prefer the platform over JavaScript.** Before writing custom JS for a UI pattern, check whether the browser already has a native solution: `<dialog>` for modals, the Popover API for menus and tooltips, `<details>` for accordions, anchor positioning for floating elements, native form validation, CSS scroll-driven animations, and view transitions. Native means less code, better performance, and built-in accessibility.
2. **Modern layout.** Flexbox and grid by default; subgrid when nested elements must align; container queries so a component adapts to its own size, not just the viewport; `clamp()` and dynamic viewport units for fluid type and spacing; `text-wrap: balance` / `pretty` for headings; `oklch` for color.
3. **Performance.** Lazy-load images and iframes below the fold; give the hero image fetch priority; use `content-visibility` for long lists; skip heavy libraries when a native API does the job; keep the page light.
4. **Accessibility.** Semantic HTML first; keyboard operability with visible focus and a logical tab order; respect `prefers-reduced-motion`; alt text for images; show form error feedback only after the user has interacted with the field.
5. **Forms.** Correct `autocomplete` attributes (address, payment, sign-in); native input types (`email`, `tel`, `url`); fields that size to their content; validate with `:user-invalid`, never on page load.
6. **Safe adoption.** Check support with `@supports` or feature detection; provide a simple lightweight fallback, never a heavy polyfill; never make a cutting-edge feature the only way to do something essential.
7. **Reference on demand.** The public Modern Web Guidance collection (Google Chrome repo, Apache-2.0) lists 280 web features and 210 real-world use cases — look up a specific guide when a pattern is unfamiliar. Never run its npx installer: it targets other agents, not Muse.

## Rules

- Own playbook, instructions only. No upstream code installed.
- Test the page in a real browser before handing it over.
- Output to the user in Vietnamese, in the anh/em register, short and direct.
