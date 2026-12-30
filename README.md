# Portfolio CI/CD pipeline

This repository contains Valdemar Ulrikkeholm's Vite and TypeScript portfolio. It uses GitHub Actions for continuous
integration (CI) and Vercel for continuous deployment (CD).

## Pipeline overview

```mermaid
flowchart LR
    A[Push or pull request] --> B[GitHub Actions]
    B --> C[Lint and format]
    B --> D[Dependency audit]
    C --> E{Required checks pass?}
    D --> E
    E -->|Pull request| F[Optional preview deployment]
    F --> G[Review and merge]
    E -->|Push to main| G
    G --> H[Vercel production deployment]
```

### 1. Source trigger

The pipeline starts when a commit is pushed to `main` or a pull request is opened or updated.

Active workflows live in [`.github/workflows`](.github/workflows):

| Workflow | Trigger | Checks |
| --- | --- | --- |
| [`Lint and format`](.github/workflows/01-lint.yml) | Pull requests and pushes to `main` | ESLint and Prettier |
| [`Dependency audit`](.github/workflows/06-audit.yml) | Pull requests and pushes to `main` | Production dependencies with high or critical vulnerabilities |

Both workflows use Ubuntu, the Node.js version from [`.nvmrc`](.nvmrc), `npm ci`, and an isolated GitHub Actions runner.

### 2. Continuous integration

Each active check installs the locked dependencies and runs independently. A failed check produces a red status in the
pull request and prevents a merge if the branch ruleset requires that check.

Additional workflow recipes are available in [`recipes/deterministic`](recipes/deterministic) and
[`recipes/probabilistic`](recipes/probabilistic). They are intentionally inactive until copied into
`.github/workflows/`. Available checks include type checking, unit tests, builds, preview E2E tests, secret scanning,
bundle budgets, accessibility tests, AI code review, spec checking, and security review.

### 3. Preview and production deployment

Vercel deploys pull request branches to preview environments and `main` to production. A preview is useful for manual
review and for the E2E-on-preview recipe, which runs Playwright after Vercel reports a successful deployment.

The repository configuration in [`vercel.json`](vercel.json) rewrites `/projects/:path*` routes back to the SPA entry
point so client-side project routes work after deployment.

### 4. Merge gate

A passing CI result does not block a merge unless branch protection is configured. In the GitHub repository, create a
ruleset for `main` that requires a pull request and the desired status checks before merge.

## Enabling another check

1. Choose a recipe in [`docs/ci-steps.md`](docs/ci-steps.md).
2. Copy the recipe into `.github/workflows/`.
3. Commit it to a branch and open a pull request.
4. Use the pull request **Checks** tab to inspect the result.
5. Fix the application problem or configuration issue, then push again.
6. Add the workflow's status name to the `main` ruleset if it should be mandatory.

Probabilistic recipes may require `ANTHROPIC_API_KEY` or `AI_API_KEY`, plus `AI_BASE_URL` and `MODEL` variables.
Their model prompts are under [`recipes/probabilistic/prompts`](recipes/probabilistic/prompts).

## Run the pipeline locally

```sh
npm ci
npm run lint
npm run format:check
npm run typecheck
npm test
npm run build
npm run audit
```

Optional browser and performance checks:

```sh
npx playwright install chromium
npm run test:e2e
npm run a11y
npm run size
```

Start the local development server with `npm run dev`.

## Repository map

| Path | Purpose |
| --- | --- |
| `src/` | Portfolio content, application code, and unit tests |
| `tests/e2e/` | Playwright end-to-end tests |
| `tests/a11y/` | Axe accessibility tests |
| `docs/spec.md` | Portfolio behavior used by spec checks |
| `docs/ci-steps.md` | Catalog of available CI checks |
| `recipes/deterministic/` | Repeatable GitHub Actions workflow recipes |
| `recipes/probabilistic/` | AI-assisted review workflow recipes |
| `scripts/` | Bundle budget and model request helpers |
