# Frontend Best Practices (Project Notes)

This is a short, practical checklist for future edits to this portfolio. It focuses on the kinds of problems that show up with real devices, OS scaling, and browsers.

## Layout & Scale

- Design for *ranges*, not exact pixels. Test at 1280, 1440, 1920, 2560 widths.
- Expect OS scaling + browser zoom to stack. Don’t try to “lock” size across devices.
- Use `max-w-prose` or a `65ch` limit for text blocks to keep line length readable.
- Avoid fixed heights for content-heavy cards. Use `aspect-*` for images and let text size naturally.

## Typography

- Prefer fluid type for headings and body copy using `clamp()`.
- Keep a consistent scale for H1/H2/H3 (see `src/styles/global.css` classes: `fluid-h1`, `fluid-h2`, `fluid-h3`, `fluid-body`, `fluid-lead`).
- Avoid mixing multiple ad‑hoc text sizes in the same section—pick a scale and stick to it.

## Cards & Media

- Keep image sizes consistent across a grid using `aspect-*` + `object-cover`.
- For 2‑column cards, lock the media column width at large breakpoints to prevent oversized images.
- Use `sizes`/`widths` on `Picture` and `Image` to avoid huge downloads.

## Spacing & Rhythm

- Use a small set of spacing values per section to avoid visual “lumpiness.”
- Prefer `gap-*` on grids and `space-y-*` for vertical rhythm.
- If a section feels too tall, reduce padding *and* heading size; don’t just shrink text.

## Performance & Assets

- Use `astro:assets` with `Picture` for responsive formats (`avif`/`webp`).
- Set `quality` intentionally. Most images look fine at `60–70`.
- Keep background images at lower quality and opacity.

## Accessibility & UX

- Ensure contrast stays acceptable when you use gradients or muted text.
- Keep tap targets large enough; avoid overly small buttons at smaller breakpoints.
- Links should have visible hover/focus states.

## What You Might Not Think About Yet

- **Browser zoom** (125–150%) can make layouts feel cramped. Use max widths and fluid type.
- **4k + 200% scaling** makes CSS pixels small. Don’t rely on tiny text or thin borders.
- **Long content drift**: text-heavy cards expand; design with worst‑case content in mind.
- **Grid density**: large collections (20+ cards) need tighter gaps and more columns at `xl/2xl`.
- **Motion balance**: too many hover lifts feel jittery; keep motion subtle and consistent.

## Quick Testing Routine

- Chrome zoom: 80%, 100%, 125%, 150%.
- Viewport widths: 1280, 1440, 1920, 2560.
- Mobile check: 390, 430, 768.
