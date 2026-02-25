# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start dev server with Turbopack (http://localhost:3000)
npm run build     # Production build
npm run lint      # ESLint
npm run test      # Run all tests with Vitest
npm run test:ui   # Run tests with Vitest UI
```

To run a single test file:
```bash
npx vitest src/components/ui/Button/Button.test.tsx
```

## Environment

The blog requires a `HYGRAPH_ENDPOINT` environment variable pointing to the Hygraph GraphQL API. Without it, the `/blog` route will fail to fetch posts.

## Architecture

This is a **Next.js 15 App Router** project. Blog content is fetched server-side from **Hygraph** (headless CMS) via GraphQL.

**Data flow for blog pages:**
- `src/lib/queries.ts` — GraphQL query strings (`GET_BLOG_POSTS`, `GET_SINGLE_POST`)
- `src/lib/types.ts` — `BlogPost` TypeScript interface
- `src/app/blog/page.tsx` — fetches all posts; revalidates every 3600s
- `src/app/blog/[slug]/page.tsx` — fetches a single post by slug; renders HTML via `dangerouslySetInnerHTML` after sanitizing with `src/lib/sanitize.ts` (DOMPurify + JSDOM)

**Design system** (`src/components/ui/`): Button, Avatar, Card, Icon, and Modal components each live in their own subdirectory. All support `variant` props (`primary`, `secondary`, `success`, `warning`, `danger`) and `size` props. The `/preview` route showcases all of them.

**Theming**: CSS custom properties are defined in `src/app/globals.css` under `:root` (light) and `:root.dark` (dark). Dark mode is toggled by adding/removing the `dark` class on `<html>`. The `useTheme` hook (`src/hooks/useTheme.ts`) manages this, persisting preference to `localStorage` and respecting `prefers-color-scheme`. Tailwind v4 maps the custom properties to theme tokens via `@theme inline`.

**Testing**: Vitest + jsdom + React Testing Library. Setup file is `src/test/setup.ts` (extends `jest-dom` matchers). Tests are co-located with components (e.g., `Button.test.tsx` next to `Button.tsx`).

## GitHub Integration

A GitHub Actions workflow (`.github/workflows/claude.yml`) runs Claude Code when `@claude` is mentioned in issues or PR comments. A second workflow (`.github/workflows/claude-code-review.yml`) handles automated PR reviews.

## Custom Slash Commands

- `/merged` — cleans up after a PR merge: switches to `main`, pulls latest changes, and deletes the merged branch.
