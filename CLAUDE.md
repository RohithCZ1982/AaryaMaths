# Aarya Maths

## Browser support: Safari 12

**All code in this project must work in Safari 12** (iPad Air 1, iOS 12.5.8). There is no build step or transpiler, so what is written is what the iPad runs.

Do not rely on these, which Safari 12 does not support:

- **CSS:** `gap` in flexbox (use margins; `gap` in grid is fine, with `grid-gap` alongside), `clamp()`, `inset`, `aspect-ratio`, `:is()`, `:where()`, `:has()`, `:focus-visible`, `light-dark()`, `color-mix()`, CSS nesting, `@layer`, container queries, `dvh`/`svh` units
- **JavaScript:** `?.`, `??`, `??=`, class fields, BigInt, regex lookbehind, top-level `await`, `replaceAll()`, `.at()`, `Promise.allSettled()`, `structuredClone()`
- **HTML and browser APIs:** `<dialog>`, pointer events, `ResizeObserver`, WebP and AVIF images

Also:

- Write `position: -webkit-sticky` before `position: sticky`.
- iOS 12 ignores `prefers-color-scheme`, so the light theme must work as the default.
- Newer features are fine only as an extra, when the page still works fully without them. A JavaScript syntax error stops the whole script, so never use newer syntax.
- If unsure, check Safari 12 / iOS 12 support on MDN or caniuse. Working in a current browser does not prove it works in Safari 12.
