# BrandLink AI — Frontend

A complete, interactive frontend for BrandLink AI: an AI-powered marketplace
connecting brands with influencers and creators. Built with React 18,
TypeScript, Tailwind CSS, and lucide-react icons.

## What's included

13 fully interactive screens, all wired together with working navigation,
forms, filters, and state:

- **Public marketing**: Home, Features, Pricing
- **Auth**: Login (with role-based demo shortcuts), Signup (2-step wizard)
- **Brand side**: Dashboard, Campaign list/detail, Campaign creation wizard
  (3-step, with a live AI-match estimate), Discover (creator search with
  filters), Creator profile view with full match-score breakdown
- **Creator side**: Dashboard, Discover, own editable profile
- **Admin**: Platform overview, user management (search/filter/suspend),
  campaign moderation queue
- **Shared**: Messaging (multi-thread, real-time-style send), Notifications
  (dropdown panel, mark-as-read), Settings (toggles, billing, danger zone)

The signature visual element is the **match-score gauge** — a radial
indicator used consistently across creator cards, campaign applicant lists,
and profile pages, backed by a real 8-dimension score breakdown (niche
relevance, audience fit, engagement quality, follower range, platform
alignment, past performance, content style, pricing alignment) matching the
AI matching architecture described in the product blueprint.

All data is realistic mock data defined in `src/App.tsx` — there is no real
backend wired up. Every button, filter, modal, and form is functional against
this mock data (state updates, navigation, and visual feedback all work),
but nothing persists across a page reload and no network requests are made.

## Running it locally

Requires Node.js 18+.

```bash
npm install
npm run dev
```

Then open the URL Vite prints (typically `http://localhost:5173`).

To try each role, go to the login page and use one of the three demo
shortcuts ("Try as brand" / "Try as creator" / "Try as admin"), then click
"Log in" with any password.

## Building for production

```bash
npm run build
```

Outputs static files to `dist/`, deployable to any static host (Vercel,
Netlify, S3 + CloudFront, etc).

## Project structure

```
src/
  App.tsx       — the entire application: mock data, shared UI primitives
                  (MatchGauge, modals, toasts), and all 13 page components,
                  tied together by a view-state router at the bottom
  main.tsx      — React entry point
  index.css     — Tailwind directives + Google Fonts + the one custom
                  keyframe animation used by the toast component
tailwind.config.js  — defines the font-display / font-mono utility classes
                       and the ink/paper/signal brand colors used throughout
```

## What this is not

This is a frontend prototype with realistic interactivity, not a connected
product. To make this real, you'd wire it to the backend described in the
companion architecture document (Fastify API, PostgreSQL + pgvector,
the actual AI matching pipeline, Stripe Connect for payments) — replacing
the mock arrays in `App.tsx` with real API calls, most likely introducing
a data-fetching layer (e.g. React Query) and a proper router (e.g.
React Router or Next.js) in place of the current view-state switch.
