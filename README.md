# Shared GitHub workflows

> **⚠️ View only — not open source.**
> This code is public for viewing only. Copying, modifying, deploying, redistributing or reusing any part of it (code, design, texts or branding), or using it to train AI models, is not allowed without written permission. See [LICENSE](LICENSE).

Reusable CI and deploy workflows for my repos. Each project calls them with a few lines, so a fix here reaches every repo. Because this repo is named `.github`, its `SECURITY.md` is also the default security policy for my repos that don't have their own.

| Workflow | What it does |
|---|---|
| `node-ci.yml` | `npm ci`, `pnpm install --frozen-lockfile` with a pnpm lockfile, or `npm install` with none, then each listed script that exists, in order: `typecheck lint test build` by default. Plus a gitleaks scan of the full history. |
| `dotnet-ci.yml` | `dotnet restore`, `build`, `test` on Windows by default (WPF needs it). Uses the repo's `global.json` unless `dotnet-version` is set. Plus gitleaks. |
| `deploy-worker.yml` | `npm run deploy` to Cloudflare Workers. Callers run it only after CI passes. |

Job names are fixed (`ci / Check`, `ci / Build and test`, `ci / Secret scan (gitleaks)` in a caller whose job id is `ci`), so rulesets can require them. Actions are pinned to commit SHAs. gitleaks runs from its official container image at a fixed version.

## Use it

`.github/workflows/ci.yml` in a Node project:

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
jobs:
  ci:
    uses: MiloshMilinkov/.github/.github/workflows/node-ci.yml@main
    # with:
    #   working-directory: frontend
    #   scripts: "typecheck test build"
```

A .NET project uses `dotnet-ci.yml` instead (`with: dotnet-version: 10.0.x` when there's no `global.json`, `runs-on: ubuntu-latest` when it isn't a Windows app).

### Deploy a Cloudflare Worker from CI

Add this job to the caller. It runs only on pushes to `main`, only after CI passes, and only once the repo opts in:

```yaml
  deploy:
    needs: ci
    if: github.event_name == 'push' && github.ref == 'refs/heads/main' && vars.DEPLOY_FROM_CI == 'true'
    uses: MiloshMilinkov/.github/.github/workflows/deploy-worker.yml@main
    secrets: inherit
```

To opt in, create a Cloudflare API token with the "Edit Cloudflare Workers" template, then in the repo:

```sh
gh secret set CLOUDFLARE_API_TOKEN      # paste the token when asked
gh secret set CLOUDFLARE_ACCOUNT_ID     # from the Workers dashboard sidebar
gh variable set DEPLOY_FROM_CI --body true
```

D1 migrations are not run by the deploy job; apply them by hand as each project's `CLAUDE.md` says.

## License

Copyright © 2026 Miloš Milinkov. All rights reserved.

This project is proprietary and **not** open source. No licence is granted to use, copy, modify, deploy or distribute it. See [LICENSE](LICENSE) for the full terms. For permission requests, contact milos300399@gmail.com.

Security issues: see [SECURITY.md](SECURITY.md).
