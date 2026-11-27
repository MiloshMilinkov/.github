# Shared GitHub workflows (`MiloshMilinkov/.github`)

Reusable workflows called by my other repos (`uses: MiloshMilinkov/.github/.github/workflows/<file>@main`). Public, proprietary (view only). No build or tests; changes take effect in every caller on the next run.

## Layout

- `.github/workflows/node-ci.yml`, `dotnet-ci.yml`, `deploy-worker.yml`: the reusable workflows (`on: workflow_call` only)
- `SECURITY.md`: also the default security policy for my repos without one
- `README.md`: caller snippets; keep them in sync with the inputs

## Rules

- Every caller uses `@main`, so a breaking change breaks every repo at once. Add new inputs with defaults; never rename or remove one without updating the callers.
- Job names are required status checks in some repos' rulesets (`ci / Check`, `ci / Build and test`, `ci / Secret scan (gitleaks)`). Never rename a job without updating those rulesets.
- Pin third-party actions to a full commit SHA with the version in a comment. Pin the gitleaks image to a version.
- Keep `permissions: contents: read`. Secrets reach a workflow only through declared `secrets:`.
- After a change, re-run CI in one caller (`gh workflow run` or push) before calling it done.
