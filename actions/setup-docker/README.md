# setup-docker

A composite GitHub Action that resolves the homelab Zot registry host and
authenticates Docker against it, so consuming repos never hardcode the
registry hostname or hand-roll `docker login`.

## What it does

1. Resolves the Zot host: `registry-host` input → `ZOT_DOMAIN` env var → legacy
   `ZOT_URL` env var (with a deprecation warning) → `docker.artifacts.tdkottke.com`
2. Logs in via `docker login --password-stdin` using the Zot API key
3. Exports `ZOT_HOST` as a job-wide env var and a `host` output for later
   tag/push steps
4. Logs out automatically if the action itself fails

## Prerequisites

The repo's Actions secrets must include `ZOT_USERNAME` and `ZOT_TOKEN`
(pushed by Infisical, project `homelab`, env `production`). A repo/org
variable `ZOT_DOMAIN` is optional — the host defaults to
`docker.artifacts.tdkottke.com`. If you set it, pass it in (see Notes):
composite actions cannot read `vars` directly.

## Usage

```yaml
jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - id: zot
        uses: tkottke90/ci-actions/actions/setup-docker@v1
        with:
          username: ${{ secrets.ZOT_USERNAME }}
          api-key: ${{ secrets.ZOT_TOKEN }}

      # Later steps tag and push using the resolved host — no hardcoding:
      - run: |
          docker tag my-app:latest "${{ steps.zot.outputs.host }}/my-app:1.2.3"
          docker tag my-app:latest "${{ steps.zot.outputs.host }}/my-app:latest"
          docker push "${{ steps.zot.outputs.host }}/my-app:1.2.3"
          docker push "${{ steps.zot.outputs.host }}/my-app:latest"
```

`ZOT_HOST` (env var) is also set, so plain scripts can use `"$ZOT_HOST/my-app:latest"`.

## Inputs

| Input | Default | Description |
|---|---|---|
| `username` | — | Zot username — pass `secrets.ZOT_USERNAME` (Infisical-synced) |
| `api-key` | — | Zot API key — pass `secrets.ZOT_TOKEN` (Infisical-synced) |
| `registry-host` | `$ZOT_DOMAIN` env → legacy `$ZOT_URL` env → `docker.artifacts.tdkottke.com` | Bare host — pass `vars.ZOT_DOMAIN`; full URLs are normalized |

## Outputs

| Output | Description |
|---|---|
| `host` | Bare Zot registry host — prefix for image names in tag/push steps |

## Notes

- **Self-hosted runners:** Docker credentials persist in `~/.docker/config.json`
  between jobs on a persistent runner. On `gh-runner-01`, end any job that used
  this action with a cleanup step: `if: always()` → `docker logout "$ZOT_HOST"`.
- Composite actions cannot read the `secrets` **or `vars`** contexts, so
  credentials must be passed explicitly — this keeps each repo's usage
  self-documenting. To honor a repo/org `ZOT_DOMAIN` variable, either pass
  `registry-host: ${{ vars.ZOT_DOMAIN }}` or export it at job/workflow level
  (`env: { ZOT_DOMAIN: ${{ vars.ZOT_DOMAIN }} }`). A legacy `ZOT_URL` exported
  the same way is still honored, with a deprecation warning.
- Supersedes the `deploy-to-local-docker` action in the private
  `tkottke90/homelab-resources` repo (deprecated), which hardcoded the registry
  host and used the legacy `REGISTRY_USERNAME`/`REGISTRY_API_KEY` secret names.
