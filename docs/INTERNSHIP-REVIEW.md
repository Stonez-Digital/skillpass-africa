# Internship Reviewer Guide — SkillPass Africa

## Project summary

SkillPass Africa is a digital skills passport for learners to demonstrate practical abilities through assessments, evidence submissions, mentor review, and shareable skill verification. The application is built with TypeScript/React using a Next.js-based application structure and Supabase for authentication, PostgreSQL data, Row Level Security (RLS), and private evidence storage.

This is a collaborative codebase. The contribution links below identify representative changes authored by the GitHub account `Onoja217`; they are not a claim of sole authorship of the whole product.

## What to assess

A reviewer can focus on these engineering areas:

1. **Role-based workflows:** learner, mentor/verifier, employer, and administrator experiences.
2. **Evidence and verification lifecycle:** submission states, mentor decisions, public verification IDs, and QR-based verification.
3. **Authorization boundaries:** server-side role checks and Supabase RLS policies.
4. **Data modelling:** the relationship between profiles, skills, assessments, submissions, evidence, portfolios, and verifications.
5. **Operational quality:** linting, TypeScript validation, production build, and CI.

Useful code locations include:
- `src/app/dashboard/` — role dashboards and workflows.
- `src/app/dashboard/mentor/reviews/` — mentor review experience.
- `src/app/verify/[verificationId]/` — public verification route.
- `src/components/verification/` — QR verification UI.
- `src/lib/` — application and authorization logic.
- `supabase/migrations/` — schema, constraints, and RLS-related changes.

## Representative contributions by Onoja217

These commit records show specific files changed under the `Onoja217` GitHub author identity:

- [Administrator permissions and enforcement](https://github.com/Stonez-Digital/skillpass-africa/commit/b160650fd664fdeb9111adad932cea4073f1d6a7) — administrator permission UI/actions, database types, and Supabase migrations.
- [Administrator reports and export](https://github.com/Stonez-Digital/skillpass-africa/commit/7ea7828c76512c4def9b30dc9da98471978c6d3c) — reporting pages, export route, database types, and analytics migration.
- [Administrator verification management](https://github.com/Stonez-Digital/skillpass-africa/commit/b3add65bf1938507c68fad86604c0294b9e5f247) — verification management center and server actions.
- [Administrator user and role management](https://github.com/Stonez-Digital/skillpass-africa/commit/75bb1941948f9a3ad1d6261c81c8e316fd15ab39) — user management UI/actions, auth logic, types, and migration.
- [Administrator audit view](https://github.com/Stonez-Digital/skillpass-africa/commit/e40524352c705671063b0cfcc75b230e6587c9a2) — audit page implementation.

Reviewers should open the diffs, not rely on commit titles alone, and distinguish these contributions from work authored by other contributors.

## Run locally

Requirements: Node.js 22 and npm.

1. Clone the repository and install dependencies:

   ```bash
   npm ci
   ```

2. Create a local environment file:

   ```bash
   cp .env.example .env.local
   ```

3. Set the local Supabase project URL and anon/publishable key in `.env.local`. The example file documents the required variables:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `NEXT_PUBLIC_SITE_URL`

4. Configure the local Supabase project and apply the migrations in `supabase/migrations/`. Use a disposable development project only; do not point a reviewer setup at production or customer data.

5. Start the application:

   ```bash
   npm run dev
   ```

## Automated checks

The current `package.json` exposes these checks:

```bash
npm run check
npm run build
```

- `npm run check` runs ESLint and TypeScript type checking.
- `npm run build` runs the configured Next.js production build.
- The current GitHub Actions workflow `.github/workflows/ci.yml` runs `npm ci`, `npm run check`, and `npm run build` for pull requests targeting `main` and pushes to `main`.

**Testing limitation:** the current root `package.json` does not define a dedicated `test` or `test:e2e` script. CI therefore verifies linting, types, and build output; it should not be described as a comprehensive automated feature-test suite.

## Reviewer checklist

- [ ] Trace one learner submission from assessment to evidence submission.
- [ ] Inspect mentor authorization and confirm that a learner cannot perform mentor verification.
- [ ] Review the RLS policies and storage policies for private evidence.
- [ ] Inspect how public verification avoids exposing private learner evidence.
- [ ] Run `npm run check` and `npm run build` with local configuration.
- [ ] Review the linked contribution diffs and identify the exact scope of the candidate's work.

## Scope and safety

Use synthetic accounts and disposable development data for review. Never commit secrets, service-role keys, real learner evidence, or production database exports. Do not run schema changes against a live project as part of an internship assessment.
