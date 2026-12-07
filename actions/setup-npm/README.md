# setup-npm

A composite GitHub Action that sets up the Node/npm environment against the
homelab Verdaccio registry, so consuming repos only define the task (build,
lint, test, format) — never the environment.

## What it does

1. Installs Node via `actions/setup-node` (default v24, npm cache enabled)
2. Writes a job-scoped npmrc (`$RUNNER_TEMP/.npmrc`) pointing at Verdaccio with
   the repo's `NPM_TOKEN`, and exports `NPM_CONFIG_USERCONFIG` so npm uses it
3. Verifies the token with `npm whoami` (fails fast with an actionable error)
4. Runs `npm ci`

## Prerequisites

The repo's Actions secrets must include `NPM_TOKEN` (pushed by Infisical,
project `homelab`, env `production`). A repo/org variable `NPM_DOMAIN` is
optional — the registry host defaults to `npm.artifacts.tdkottke.com`. If you
set it, pass it in (see Notes): composite actions cannot read `vars` directly.

## Usage

```yaml
# .github/workflows/ci.yml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: tkottke90/ci-actions/actions/setup-npm@v1
        with:
          npm-token: ${{ secrets.NPM_TOKEN }}

      - run: npm test
```

Or use the zero-boiler wrapper, which does checkout + setup + the task:

```yaml
jobs:
  test:
    uses: tkottke90/ci-actions/.github/workflows/node-task.yml@v1
    with:
      task: test
    secrets: inherit
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `npm-token` | — | Verdaccio token — pass `secrets.NPM_TOKEN` (Infisical-synced) |
| `node-version` | `24` | Node.js version |
| `registry-host` | `$NPM_DOMAIN` env → `npm.artifacts.tdkottke.com` | Bare registry host — pass `vars.NPM_DOMAIN`; full URLs are normalized |
| `cache` | `npm` | setup-node cache strategy; set to empty string if the repo has no lockfile |
| `verify` | `true` | Run `npm whoami` before installing |
| `install` | `true` | Run `npm ci` after setup |

## Notes

- Composite actions cannot read the `secrets` **or `vars`** contexts, so the
  token must be passed explicitly — this keeps each repo's usage one line and
  self-documenting. To honor a repo/org `NPM_DOMAIN` variable, either pass
  `registry-host: ${{ vars.NPM_DOMAIN }}` or export it at job/workflow level
  (`env: { NPM_DOMAIN: ${{ vars.NPM_DOMAIN }} }`). The `node-task.yml`
  reusable workflow does this for you.
- The npmrc lives in `$RUNNER_TEMP` and `NPM_CONFIG_USERCONFIG` is exported via
  `$GITHUB_ENV`, so every subsequent step in the job (including `npm publish`)
  uses it. `$RUNNER_TEMP` is wiped when the job ends, so the token never
  persists on self-hosted runners. A project-level `.npmrc` in the repo is
  still honored as usual.
- The action errors loudly (with instructions) when `NPM_TOKEN` is missing —
  that is the enforcement of the naming contract, not a bug.
