# s3-upload

A composite GitHub Action that uploads a file or directory to an
S3-compatible bucket — the homelab MinIO server (`provider: s3`) or
DigitalOcean Spaces (`provider: do-spaces`) — and returns its public URL.

It standardizes the **upload**, not the content: Playwright reports, static
sites and standalone HTML documents all go through the same action with
different inputs (see [Recipes](#recipes)).

Files are read straight from the runner's disk inside your job. Nothing is
stored as a GitHub Actions artifact, so there is no `upload-artifact` /
`download-artifact` round trip.

## What it does

1. Resolves endpoint, bucket, region and public URL from inputs → `S3_*` /
   `DO_SPACES_*` env vars → provider defaults, and fails loudly when
   something required is missing
2. Uploads with the aws CLI using a step-local config (job-scoped; nothing
   written to `~/.aws`, safe on persistent self-hosted runners)
   - `mode: copy` — `aws s3 cp` (overwrite, never delete)
   - `mode: sync` — `aws s3 sync --delete` (mirror a directory under a prefix)
   - `exclude` — leave sub-paths that another deploy owns untouched (neither
     uploaded nor deleted)
3. Optionally sets separate `Cache-Control` for HTML vs. other files
4. Optionally tags objects `ttl=<N>d` for a MinIO lifecycle rule (`s3` only)
5. Writes the URL to the job summary and, optionally, a sticky PR comment

## Prerequisites

Pushed by Infisical (project `homelab`, env `production`):

| Name | Type | Provider | Notes |
|---|---|---|---|
| `S3_ENDPOINT` | var | s3 | API endpoint, `https://host[:port]`, no path |
| `S3_BUCKET` | var | s3 | Bucket name |
| `S3_PUBLIC_URL` | var | s3 | Optional — base URL for links when reads go through a different host (CDN / reverse proxy). Default `<endpoint>/<bucket>` |
| `S3_REGION` | var | s3 | Optional — default `us-east-1` |
| `S3_ACCESS_KEY_ID` | secret | s3 | |
| `S3_SECRET_ACCESS_KEY` | secret | s3 | |
| `DO_SPACES_BUCKET` | var | do-spaces | Space name |
| `DO_SPACES_REGION` | var | do-spaces | e.g. `nyc3` |
| `DO_SPACES_PUBLIC_URL` | var | do-spaces | Optional — CDN or custom domain. Default `https://<space>.<region>.digitaloceanspaces.com` |
| `DO_SPACES_ACCESS_KEY_ID` | secret | do-spaces | Spaces access key |
| `DO_SPACES_SECRET_ACCESS_KEY` | secret | do-spaces | |

Composite actions cannot read `secrets` or `vars`, so pass them as inputs
(shown below) or export the vars as job/workflow `env:`.

The runner needs the aws CLI (preinstalled on GitHub-hosted Ubuntu runners).
A LAN-only MinIO endpoint also needs a self-hosted runner — see the
[root README](../../README.md#runner-note).

## Recipes

### Playwright report → MinIO, with a PR comment

Each run gets its own prefix; objects are tagged for expiry.

```yaml
jobs:
  e2e:
    runs-on: self-hosted
    permissions:
      contents: read
      pull-requests: write   # only needed for pr-comment
    steps:
      # ... checkout, install, run tests (id: e2e) ...

      - name: Publish Playwright report
        if: always()
        uses: tkottke90/ci-actions/actions/s3-upload@v1
        with:
          provider: s3
          source: e2e/playwright-report
          destination: playwright/${{ github.event.repository.name }}
          unique-suffix: true
          ttl-days: 5
          if-no-files-found: warn
          endpoint: ${{ vars.S3_ENDPOINT }}
          bucket: ${{ vars.S3_BUCKET }}
          public-url: ${{ vars.S3_PUBLIC_URL }}
          access-key-id: ${{ secrets.S3_ACCESS_KEY_ID }}
          secret-access-key: ${{ secrets.S3_SECRET_ACCESS_KEY }}
          pr-comment: Playwright E2E Report
          pr-comment-body: '**Status:** ${{ steps.e2e.outcome }}'
```

### Static website → DigitalOcean Spaces

Mirrors `public/` into a fixed prefix. HTML is revalidated on every request
so deploys show up immediately; hashed assets can be cached long-term.

`sync` deletes everything under `destination` that isn't in the source,
except paths listed in `exclude`. If other sites live under this prefix, see
[Site that hosts other sites under sub-paths](#site-that-hosts-other-sites-under-sub-paths).

```yaml
      - run: npm run build

      - name: Deploy site
        uses: tkottke90/ci-actions/actions/s3-upload@v1
        with:
          provider: do-spaces
          source: public
          destination: personal_website
          mode: sync
          html-cache-control: no-cache
          cache-control: public, max-age=86400
          bucket: ${{ vars.DO_SPACES_BUCKET }}
          region: ${{ vars.DO_SPACES_REGION }}
          public-url: ${{ vars.DO_SPACES_PUBLIC_URL }}
          access-key-id: ${{ secrets.DO_SPACES_ACCESS_KEY_ID }}
          secret-access-key: ${{ secrets.DO_SPACES_SECRET_ACCESS_KEY }}
```

To sync a site to the root of a dedicated Space, set `destination: /`
explicitly. `sync` refuses an empty destination because `--delete` would
remove everything else in the bucket.

### Site that hosts other sites under sub-paths

When one site is deployed inside another site's prefix (for example
`personal_website/themes` inside `personal_website`), the parent's `sync`
would delete the nested site on every deploy, because its build output has
no `themes/` directory. The parent excludes that sub-path:

```yaml
# parent site
- uses: tkottke90/ci-actions/actions/s3-upload@v1.2.0
  with:
    provider: do-spaces
    source: public
    destination: personal_website
    mode: sync
    exclude: |
      themes/*
    # ...bucket/region/keys as in the static-site recipe

# nested site (another repo)
- uses: tkottke90/ci-actions/actions/s3-upload@v1.2.0
  with:
    provider: do-spaces
    source: site
    destination: personal_website/themes
    mode: sync
    # ...
```

The rule: the deploy that is **higher** in the prefix tree carries the
exclude. Each new nested site adds a line to the parent's `exclude`. The
nested site needs nothing extra, since its prefix contains only its own
files.

Patterns use AWS CLI filter syntax, relative to the source directory and
`destination` (no leading `/`). `*` matches across `/`, so `themes/*` covers
everything under `themes/`. `?` and `[seq]` also work.

### A single HTML document (either provider)

```yaml
      - name: Publish coverage summary
        id: doc
        uses: tkottke90/ci-actions/actions/s3-upload@v1
        with:
          provider: s3
          source: reports/coverage.html
          destination: docs/${{ github.event.repository.name }}/${{ github.ref_name }}
          endpoint: ${{ vars.S3_ENDPOINT }}
          bucket: ${{ vars.S3_BUCKET }}
          access-key-id: ${{ secrets.S3_ACCESS_KEY_ID }}
          secret-access-key: ${{ secrets.S3_SECRET_ACCESS_KEY }}

      - run: echo "Published to ${{ steps.doc.outputs.url }}"
```

A file keeps its basename under `destination`
(`docs/my-repo/main/coverage.html`). Add `unique-suffix: true` to keep every
version instead of overwriting.

## Inputs

| Input | Default | Description |
|---|---|---|
| `provider` | `s3` | `s3` (MinIO / any S3-compatible) or `do-spaces` |
| `source` | — (required) | Local file or directory |
| `destination` | `''` | Key prefix; `/` = bucket root (explicit) |
| `unique-suffix` | `false` | Append `/<UTC timestamp>-<short sha>` |
| `mode` | `copy` | `copy` (overwrite) or `sync` (mirror, **deletes** everything under `destination` not in the source, except `exclude` paths) |
| `exclude` | `''` | One glob per line, relative to source and `destination` (e.g. `themes/*`); excluded paths are neither uploaded nor deleted. AWS CLI filter syntax: `*` matches across `/`. Ignored with a warning for a single-file source |
| `access-key-id` | — | `secrets.S3_ACCESS_KEY_ID` / `secrets.DO_SPACES_ACCESS_KEY_ID` |
| `secret-access-key` | — | `secrets.S3_SECRET_ACCESS_KEY` / `secrets.DO_SPACES_SECRET_ACCESS_KEY` |
| `bucket` | `$S3_BUCKET` / `$DO_SPACES_BUCKET` | Bucket / Space name |
| `region` | `$S3_REGION` → `us-east-1` / `$DO_SPACES_REGION` (required) | Region |
| `endpoint` | `$S3_ENDPOINT` (required) / `https://<region>.digitaloceanspaces.com` | API endpoint, no path |
| `public-url` | `$S3_PUBLIC_URL` → `<endpoint>/<bucket>` / `$DO_SPACES_PUBLIC_URL` → `https://<bucket>.<region>.digitaloceanspaces.com` | Base for the `url` outputs |
| `addressing-style` | `path` / `virtual` | `path` or `virtual` |
| `acl` | `none` / `public-read` | Canned ACL per object; `none` sends no ACL |
| `cache-control` | `''` | `Cache-Control` for all (or non-HTML) files |
| `html-cache-control` | `''` | `Cache-Control` for `*.html` / `*.htm` only |
| `entrypoint` | `index.html` | Appended to the prefix URL for directory uploads; `''` = the prefix |
| `ttl-days` | `''` | `s3` only — tag objects `<ttl-tag-key>=<N>d`; ignored with a warning for `do-spaces` |
| `ttl-tag-key` | `ttl` | Tag key the lifecycle rule matches |
| `if-no-files-found` | `error` | `error`, `warn` or `ignore` when `source` is missing/empty |
| `pr-comment` | `''` | Title of a sticky PR comment (one per title, updated each run) |
| `pr-comment-body` | `''` | Extra markdown above the link |

Where a default reads `a / b`, `a` applies to `s3` and `b` to `do-spaces`.

## Outputs

| Output | Description |
|---|---|
| `uploaded` | `true`, or `false` when skipped by `if-no-files-found` |
| `url` | Uploaded file URL, or `<prefix-url>/<entrypoint>` for a directory |
| `prefix-url` | Public URL of the destination prefix |
| `key-prefix` | Resolved key prefix (destination + unique suffix) |

## One-time bucket setup

The action never changes bucket configuration. Do this once per bucket,
outside CI.

### Expiring objects

**MinIO (`provider: s3`)** — `ttl-days: 5` tags objects `ttl=5d`. Lifecycle
rules match tag values exactly and count days from object creation, so add
one rule per TTL value you use:

```bash
mc ilm rule add --expire-days 5 --tags "ttl=5d" myminio/ci-artifacts
mc ilm rule add --expire-days 30 --tags "ttl=30d" myminio/ci-artifacts
```

Objects with no matching rule are kept indefinitely.

**DO Spaces** — Spaces lifecycle rules can't filter on tags, so `ttl-days`
is ignored. Expire a whole prefix instead:

```bash
aws s3api put-bucket-lifecycle-configuration \
  --endpoint-url https://nyc3.digitaloceanspaces.com --bucket my-space \
  --lifecycle-configuration '{"Rules":[{"ID":"expire-playwright","Status":"Enabled",
    "Filter":{"Prefix":"playwright/"},"Expiration":{"Days":5}}]}'
```

### Public reads

- **MinIO:** objects are readable only if the bucket policy allows it, e.g.
  `mc anonymous set download myminio/ci-artifacts` (or a narrower prefix).
- **DO Spaces:** objects are private by default, so this action sends
  `public-read` per object unless you set `acl`.

## Notes

- **Migrating the old `upload-playwright-report` action** (amazing-hashbrown):
  `bucket-url: https://host/bucket` becomes `endpoint: https://host` +
  `bucket: bucket`. The key layout is now `<destination>/<timestamp>-<sha>`,
  so pass `destination: playwright/<repo>` + `unique-suffix: true` to keep it.
  The tag changes from `expires-on=<date>` to `ttl=<N>d`. Lifecycle rules
  can't compare dates, so the old tag never triggered expiry on its own.
- **Migrating `BetaHuhn/do-spaces-action`** (personal_website):
  `space_name` → `bucket`, `space_region` → `region`, `source` → `source`,
  `out_dir` → `destination`. Add `mode: sync` to delete files removed from
  the site. The old action only uploaded.
- The step sets `AWS_REQUEST_CHECKSUM_CALCULATION=when_required` and
  `AWS_RESPONSE_CHECKSUM_VALIDATION=when_required`. aws CLI ≥ 2.23 sends
  checksum headers by default, and some S3-compatible servers reject them.
- `sync` skips files whose size and mtime are unchanged, so a new
  `cache-control` value only applies to files that were re-uploaded.
