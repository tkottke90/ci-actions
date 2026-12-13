# ci-actions

Reusable GitHub Actions for the tkottke90 homelab: private registries
(Verdaccio for npm, Zot for OCI images), artifact storage (MinIO and
DigitalOcean Spaces) and Infisical-managed secrets, normalized so every repo
sets up its environment the same way.

Consumer repos define the *task*. This repo owns the *environment*.

## Actions

| Path | What it does |
|---|---|
| [`actions/setup-npm`](actions/setup-npm/README.md) | Node install + Verdaccio auth (job-scoped npmrc, `npm whoami` verify, `npm ci`) |
| [`actions/setup-docker`](actions/setup-docker/README.md) | Zot host resolution + `docker login` (exports `ZOT_HOST` and a `host` output) |
| [`actions/s3-upload`](actions/s3-upload/README.md) | Upload a file/directory (Playwright report, static site, HTML doc) to MinIO or DO Spaces; returns its public URL, optional sticky PR comment |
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
| `S3_ENDPOINT` | var | S3-compatible API endpoint (MinIO), `https://host[:port]` |
| `S3_BUCKET` | var | Bucket name |
| `S3_PUBLIC_URL` | var | Optional — base URL for public links when reads go through another host |
| `S3_REGION` | var | Optional — default `us-east-1` |
| `S3_ACCESS_KEY_ID` | secret | S3 access key |
| `S3_SECRET_ACCESS_KEY` | secret | S3 secret key |
| `DO_SPACES_BUCKET` | var | Space name |
| `DO_SPACES_REGION` | var | Space region, e.g. `nyc3` |
| `DO_SPACES_PUBLIC_URL` | var | Optional — CDN or custom domain for public links |
| `DO_SPACES_ACCESS_KEY_ID` | secret | Spaces access key (replaces legacy `DIGITAL_OCEAN_STORAGE_ID`) |
| `DO_SPACES_SECRET_ACCESS_KEY` | secret | Spaces secret key (replaces legacy `DIGITAL_OCEAN_STORAGE_KEY`) |

The `S3_*` names cover MinIO and any other S3-compatible server.

## Runner note

The registries and MinIO are LAN-internal names (`*.tdkottke.com`, resolved
by dnsmasq). Use self-hosted runners (e.g. `gh-runner-01`) unless the hosts
are publicly resolvable from GitHub-hosted runners. DigitalOcean Spaces is
public, so `s3-upload` with `provider: do-spaces` works on any runner.
