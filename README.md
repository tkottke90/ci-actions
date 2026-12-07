# ci-actions

Reusable GitHub Actions for the tkottke90 homelab: private registries
(Verdaccio for npm, Zot for OCI images) and Infisical-managed secrets,
normalized so every repo sets up its environment the same way.

Consumer repos define the *task*. This repo owns the *environment*.

## Actions

| Path | What it does |
|---|---|
| [`actions/setup-npm`](actions/setup-npm/README.md) | Node install + Verdaccio auth (job-scoped npmrc, `npm whoami` verify, `npm ci`) |
| [`actions/setup-docker`](actions/setup-docker/README.md) | Zot host resolution + `docker login` (exports `ZOT_HOST` and a `host` output) |
| [`.github/workflows/node-task.yml`](.github/workflows/node-task.yml) | Whole CI job for one npm script (lint / test / build / format) |

## Quick start

Composite actions (compose inside your own job):

```yaml
      - uses: tkottke90/ci-actions/actions/setup-npm@v1
        with:
          npm-token: ${{ secrets.NPM_TOKEN }}
      - run: npm test
```

Reusable workflow (zero boilerplate):

```yaml
jobs:
  test:
    uses: tkottke90/ci-actions/.github/workflows/node-task.yml@v1
    with:
      task: test
    secrets: inherit
```

Pin `@v1` (moving major tag) or a full 40-char SHA for strict pinning.

## Naming contract

Secrets are pushed into each repo by Infisical (project `homelab`, env
`production`) with these canonical names. The actions fail loudly — with
remediation instructions — when one is missing.

Composite actions cannot read the `secrets` or `vars` contexts, so consumers
pass them as inputs (e.g. `registry-host: ${{ vars.NPM_DOMAIN }}`) or export
the vars as job/workflow `env:`. The `node-task.yml` workflow does this itself.

| Name | Type | Notes |
|---|---|---|
| `NPM_DOMAIN` | var | Verdaccio host, bare host form (optional — default is built in) |
| `NPM_TOKEN` | secret | Verdaccio token |
| `ZOT_DOMAIN` | var | Zot host, bare host form (optional — default is built in; replaces legacy `ZOT_URL`) |
| `ZOT_USERNAME` | secret | Zot username |
| `ZOT_TOKEN` | secret | Zot API key |

## Runner note

Both registries are LAN-internal names (`*.tdkottke.com`, resolved by dnsmasq).
Use self-hosted runners (e.g. `gh-runner-01`) unless the hosts are publicly
resolvable from GitHub-hosted runners.
