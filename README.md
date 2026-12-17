# MyQuiz — MEC CEE Preparation Platform

MyQuiz is a Next.js application for MEC CEE preparation. It provides a public entry point for students to create an account or sign in, with authenticated study experiences routed according to the user's account role and onboarding state.

<details>
<summary>Login page preview</summary>

![MyQuiz login page](docs/images/login-preview.png)

</details>

**Live deployment:** https://myquiz-production.vercel.app

## Technology

- Next.js 16 App Router, React 19, and TypeScript
- Supabase for PostgreSQL-backed data and authentication
- Tailwind CSS 4
- Vitest for unit tests and Playwright for browser-level tests

## Requirements

- Node.js 22 or newer
- npm
- A Supabase project with the required environment values

## Local setup

Install the locked dependencies:

```bash
npm ci
```

Copy the example environment file and configure the values for your own Supabase project:

```bash
# macOS/Linux
cp .env.example .env.local

# Windows PowerShell
Copy-Item .env.example .env.local
```

Apply the SQL migrations in `supabase/migrations/` to the intended Supabase project in filename order. Then run the development server:

```bash
npm run dev
```

Open http://localhost:3000.

## Available routes

The public landing page links to the sign-in and registration flows. The application also includes a plans route. Authenticated users are redirected according to their profile role, onboarding completion, and any pending administrator-role request. Protected study and administration routes depend on valid Supabase configuration and database state.

## Quality checks

```bash
npm run typecheck
npm run lint
npm test
npm run build
```

The combined `npm run check` script runs type checking, linting, unit tests, and a production build. Browser tests can be run with `npm run test:e2e` after installing the Playwright browser prerequisites.

## Deployment

The repository is configured for Next.js deployment on Vercel with Supabase as the managed data and authentication layer. Set the required environment variables in the Vercel project and apply database migrations before directing production traffic to the deployment.

Never expose a Supabase service-role key through a `NEXT_PUBLIC_*` variable. Keep local secrets in `.env.local` and do not commit them.

## Project lineage

This is the Next.js/Supabase implementation of MyQuiz. It is separate from the older Flask/JSON MEC CEE applications and the Cloudflare Worker prototype. Confirm repository and migration lineage before transferring data or features between those codebases.
