# CLAUDE.md

Working notes for AI assistants. CritKit is a dev-only design-crit overlay for React apps, published to npm as `critkit`. `README.md` is the user-facing spec.

## Layout

pnpm workspace with two packages:

- **`src/`**: the `critkit` npm package (tsup → ESM in `dist/`). Entry `src/index.ts` exports `registerCritKit()`.
- **`site/`**: `critkit-site`, the Next.js 16 landing page (Vercel). It is also a live demo: `site/components/critkit-provider.tsx` boots CritKit in production too, so visitors can press `C` and crit the page.

**The site imports `critkit` from the built `dist/`, not `src/`.** After any `src/` change, run `pnpm build` (or keep `pnpm dev` running for tsup watch) before checking the site.

## Library (`src/`)

- `store.ts`: one tiny store (`critStore`), the only state. Crits and the dock anchor persist to `localStorage` (`critkit:crits:v1`, `critkit:anchor:v1`); bump the key's version if the shape changes.
- `picker.ts`: hover-highlight and click-to-select while crit mode is on. `shortcut.ts`: the `C` / `Esc` keys.
- `source.ts`: resolves an element to its component and file by reading React's dev-mode fiber (`_debugOwner`, `_debugStack`). React 19 has no `_debugSource`. Component name is exact; file path is best-effort.
- `harvest.ts`: pulls observed values (spacing, color, copy, etc.) from the live DOM by `CritCategory`. The category is an internal hint, never shown or written out.
- `format.ts` / `writer.ts`: turn the session into the copyable crit prompt. `clipboard.ts` has a focus-safe fallback; don't replace it with a bare `navigator.clipboard` call.
- `overlay/`: the React UI (launcher, highlight, popover, list panel), mounted into a **shadow root** by `overlay/mount.tsx`. All styles live as a string in `styles.ts` (`ck-` class prefix) so nothing leaks to or from the host app. No CSS files and no Tailwind in `src/`.
- `api.ts`: `window.__CRITKIT__` for programmatic control.

Rules for the package:

- Keep it light: peers are `react` / `react-dom` ^19; the only runtime dependency is `motion`. Ask before adding another.
- It must stay safe to import on the server: every DOM touch sits behind `registerCritKit()`, which no-ops without `window`.
- Public types are exported from `src/index.ts`; anything not exported there is internal.

## Site (`site/`)

shadcn + Tailwind v4, `lucide-react` icons, `motion` for animation, `next-themes`. `site/components/` is hand-written components; there's no separate shadcn-only folder here.

## Commands

```bash
pnpm dev:web      # site on :3000
pnpm dev          # tsup --watch for the package
pnpm build        # build the package into dist/
pnpm typecheck    # tsc --noEmit (package)
pnpm lint         # eslint src
pnpm --filter critkit-site typecheck
```

CI (`.github/workflows/ci.yml`) runs typecheck, lint and build on every PR and push to main. Vercel builds the site.

## Releasing

Publishing is GitHub Release → `publish.yml` → npm (trusted publisher, no tokens). To cut one: `npm version patch`, push with tags, `gh release create vX.Y.Z --generate-notes`. Only release when asked.

## Feedback format

Kevin often sends UI feedback as a pasted crit prompt from CritKit itself. Treat each `note` as a to-do and its `source:` / `element:` / observed lines as the pointer to the code. Act on it; don't ask about the format.
