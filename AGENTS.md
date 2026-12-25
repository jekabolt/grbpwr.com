# AGENTS.md

Guidance for working in this repository. Keep changes minimal, match surrounding
code, and respect the brand's brutalist design language (see `DESIGN.md` /
`PRODUCT.md` — polish fixes defects, it never softens the visual language).

## Workspace workflow

In the shared grbpwr workspace, read the workspace `AGENTS.md` before starting work.
It governs approvals, Git, checks, worker use and releases. In a standalone checkout,
confirm the deployment target and authorization with a maintainer before any release.

## What this is

`grbpwr.com` — the grbpwr label's storefront and archive. Next.js 15 App Router,
React 19 (React Compiler enabled), TypeScript, Tailwind. Commerce flows (catalog,
product, cart, checkout, account, orders) plus an editorial timeline/archive.

## Commands

```bash
pnpm dev        # dev server (Turbopack) on :3000
pnpm build      # production build — use to verify type/build correctness
pnpm lint       # next lint (ESLint)
pnpm format     # Prettier (import sort + tailwind class sort)
make proto      # regenerate from the pinned proto submodule
```

Run `pnpm exec tsc --noEmit` and `pnpm lint`. Run `pnpm test` for the shop tests
in `src/lib/shop`. [CI](.github/workflows/check.yml) checks types and lint.
Verify build changes with `pnpm build` against a reachable backend.

## Architecture

- **Routing** — everything user-facing lives under `src/app/[locale]/`. Route
  groups: `(checkout)` (cart + checkout), `(content)` (static pages), plus
  `account/`, `catalog/`, `product/`, `timeline/`. SEO routes (`sitemap*.xml`,
  `robots.txt`) and route handlers live under `src/app/`.
- **i18n** — `next-intl`. Config in `src/i18n/` (`routing.ts`, `request.ts`).
  Locales: `en`, `de`, `fr`, `it`, `ja`, `ko`, `zh`. **All UI strings come from
  `messages/<locale>.json`** — never hardcode user-facing copy. When you add a key,
  add it to **every** locale file (`en` is the source of truth; mirror the shape).
- **API client** — `src/api/proto-http/` is **generated** from the `proto`
  submodule via `buf`. Do **not** edit it by hand; change the schema upstream and
  follow [the regeneration steps](README.md#api-client).
- **State & data** — Zustand stores in `src/lib/stores/` for client state;
  TanStack Query (provider in `src/providers/`) for server data. Domain logic
  (cart, checkout, shipment, analytics) lives in `src/lib/`.
- **UI** — shared components in `src/components/` (`ui/` primitives built on Radix +
  CVA, plus carousels and contexts). Display font is `FeatureMono`.

## Conventions

- **TypeScript everywhere.** Follow existing patterns; prefer composing the
  `src/components/ui/` primitives over new bespoke components.
- **Design tokens & rules live in `DESIGN.md`.** Monochrome black/white with two
  accents (electric blue `#311eee`, acid yellow `#cde100`); square corners, hairline
  borders, 12px functional type, no decoration. Don't introduce rounded cards,
  shadows, or gradients.
- **Accessibility matters.** Maintain visible focus, contrast, touch targets, and
  `prefers-reduced-motion` handling (see the a11y notes in `PRODUCT.md`).
- **Configuration** — `NEXT_PUBLIC_*` values are browser-visible. Keep server secrets
  such as build credentials private. See [environment setup](README.md#environment).
- Keep brand-specific behaviour in `src/brands/grbpwr`.
- **Formatting:** run `pnpm format` before committing; Prettier sorts imports and
  Tailwind classes.

## Gotchas

- `pnpm gen` pulls `main` inside the submodule and can move the pin. Use `make proto`
  for normal regeneration. Check `git status --short` before committing.
- `.agents/`, `.impeccable/`, `memory/`, and `skills-lock.json` are **local design
  tooling/artifacts** — gitignored and must not be committed.
