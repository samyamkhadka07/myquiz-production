# MyQuiz — MEC CEE Preparation Platform

This repository contains a Next.js App Router application for MEC CEE preparation. Its declared runtime stack is Next.js 16, React 19, TypeScript, and Supabase for PostgreSQL, authentication, and storage integrations.

## Requirements
- Node.js 22 or newer.
- npm.
- A Supabase project and the environment values required by the application.

## Local setup

```bash
npm ci
```

Copy the example environment file to the local Next.js environment file and fill in the values for your own Supabase project:

```bash
# macOS/Linux
cp .env.example .env.local

# Windows PowerShell
Copy-Item .env.example .env.local
```

Apply the SQL migrations in `supabase/migrations/` to the intended Supabase project in their filename order. Then start the development server:

```bash
npm run dev
```

Open http://localhost:3000.

## Quality checks

```bash
npm run typecheck
npm run lint
npm test
npm run build
```

The combined `npm run check` script runs type checking, linting, tests, and the production build. Browser tests are available through `npm run test:e2e` when the Playwright browser prerequisites are installed.

## Deployment

The repository is structured for Next.js deployment on Vercel with Supabase as the managed data/auth layer. Configure the same required environment variables in the deployment environment and apply database migrations before routing production traffic.

Never expose a Supabase service-role key through a `NEXT_PUBLIC_*` variable. Keep local secrets in `.env.local`; do not commit them.

## Scope

This is the Next.js/Supabase line of MyQuiz. It is distinct from the older Flask/JSON MEC CEE applications and the Cloudflare Worker prototype. Confirm the exact repository and migration lineage before moving data or features between those codebases.
