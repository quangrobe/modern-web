# modern-web

A condensed playbook for building modern web pages: prefer native browser features over JavaScript, use modern CSS layout, keep pages fast and accessible, and adopt new features safely with lightweight fallbacks.

## Principles

1. **Prefer the platform over JavaScript** — `<dialog>`, Popover API, `<details>`, anchor positioning, native form validation, scroll-driven animations, view transitions. Native means less code, better performance, and built-in accessibility.
2. **Modern layout** — flexbox and grid by default, subgrid for nested alignment, container queries, `clamp()` and dynamic viewport units, `text-wrap: balance` / `pretty`, `oklch` colors.
3. **Performance** — lazy-load below-the-fold media, fetch priority for the hero image, `content-visibility` for long lists, no heavy libraries when a native API does the job.
4. **Accessibility** — semantic HTML, keyboard operability, visible focus, `prefers-reduced-motion`, alt text, error feedback only after interaction.
5. **Forms** — correct `autocomplete` attributes, native input types, content-sized fields, `:user-invalid` validation.
6. **Safe adoption** — `@supports` or feature detection, simple lightweight fallbacks, never a heavy polyfill, never a cutting-edge feature as the only way.
7. **Reference on demand** — the public Modern Web Guidance collection (Google Chrome, Apache-2.0) covers 280 features and 210 use cases; look up a guide when a pattern is unfamiliar. Its npx installer targets other agents, not Muse, so it is not used.

## Rules

- Instructions only. No upstream code installed.
- Test in a real browser before handing a page over.
- Output in Vietnamese, short and direct.

## Install (Muse)

Copy `SKILL.md` into your Muse home:

```
~/workspace/custom-skills/modern-web/SKILL.md
```

## License

MIT
