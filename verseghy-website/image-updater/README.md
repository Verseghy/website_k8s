# Argo CD Image Updater

Auto-promotes container images into this repo via pull requests, run by the
`verseghy/argocd` instance.

## Managed images

| App | Image | Strategy |
|-----|-------|----------|
| frontend, backend, backend2, backend3 | `ghcr.io/verseghy/website_*` | newest-build (commit-SHA tags) |
| mysql | `mysql` | semver, 8.4 patch line |
| postgres | `postgres` | semver, 18 minor releases |
| backend2-redis | `redis` | semver, 6.2-alpine patch line |
| staging-data (staging's throwaway MySQL) | `mysql` | semver, 8.4 patch line |
| staging-backend3 (the nightly rehearsal's clients) | `mysql`, `postgres` | semver, 8.4 patch line and 18 minor releases |

Each managed app has a `kustomization.yaml` holding the `images:` entry that
Image Updater rewrites.

## Credentials

- Registry read: `ghcr-pull-secret`
- Git push + PR: `image-updater-git-creds` (Prow GitHub App), from
  `../eso-in-cluster/image-updater-externalsecret.yaml`

## Not managed

`static`, Prow CronJob images, and the PostgreSQL metrics exporter in
`../postgres/deployment.yaml` (pinned by digest, bumped by hand).
