> [!NOTE]
> The canonical release instructions live in [docs/dev/releases/create-a-release.md](https://github.com/kyverno/kyverno/blob/main/docs/dev/releases/create-a-release.md). This page provides the complete end-to-end walkthrough, as performed for the v1.19 releases, including the steps required in the `kyverno/website` and `kyverno/policies` repositories.

The release is automated with GitHub Actions. Once a release tag is pushed, the [release workflow](https://github.com/kyverno/kyverno/blob/main/.github/workflows/release.yaml) publishes the GitHub release page, container images, Helm charts, and the CLI in Krew — no further manual steps.

A full release touches **three repositories**:

| Repository | Branch name pattern | Purpose |
|---|---|---|
| [kyverno/kyverno](https://github.com/kyverno/kyverno) | `release-1.19` (dots) | Code, images, Helm charts, CLI |
| [kyverno/policies](https://github.com/kyverno/policies) | `release-1.19` (dots) | Sample policies matching the release; rendered by the versioned website |
| [kyverno/website](https://github.com/kyverno/website) | `release-1-19-0` (dashes) | Versioned docs snapshot, served by Netlify at `https://release-1-19-0.kyverno.io` |

> [!IMPORTANT]
> The branch naming differs between repos: `kyverno/kyverno` and `kyverno/policies` use dots (`release-1.19`), while `kyverno/website` uses dashes (`release-1-19-0`). The website's [`render-policies.ts`](https://github.com/kyverno/website/blob/main/scripts/render-policies.ts) automatically maps a website branch `release-1-19-0` to the policies branch `release-1.19`, so both branches must exist with these exact names.

## Prerequisites

- Maintainer access to `kyverno/kyverno` (merge to `release-*`, push tags, edit repo Actions variables)
- Write access to `kyverno/policies` and `kyverno/website` (create branches, merge PRs)

## Release timeline at a glance

1. **Branch cut** (start of release candidates for a new minor): create `release-1.X` in `kyverno/kyverno` **and** `kyverno/policies`
2. **RCs**: repeat the version-bump + tag flow with `-rc.N` versions on the release branch
3. **GA**: freeze the branch, version-bump PR, tag, verify
4. **Post-GA**: create the website `release-1-X-0` branch, update the website version dropdown, unfreeze, announce

## 0. Cut the release branches (new minor release only)

Skip this section for patch releases and subsequent RCs — the branches already exist.

### 0.1 kyverno/kyverno

Create the release branch from `main` (requires push access to upstream):

```bash
git fetch upstream main
git push upstream upstream/main:refs/heads/release-1.19
```

Then, on `main`, update the branches scanned by the periodic Trivy workflow ([periodic-trivy.yaml](https://github.com/kyverno/kyverno/blob/main/.github/workflows/periodic-trivy.yaml)) so the two currently supported release branches are covered (e.g. drop the oldest, add the new one).

### 0.2 kyverno/policies

Create the matching branch (same dotted name) from `main`:

```bash
git -C policies fetch upstream main
git -C policies push upstream upstream/main:refs/heads/release-1.19
```

This branch:
- is rendered into the policies section of the versioned docs site (the website branch `release-1-19-0` pulls policies from `release-1.19`)
- is a valid target for the policies repo's `/cherry-pick release-1.19` comment automation ([cherry-pick-on-merge.yaml](https://github.com/kyverno/policies/blob/main/.github/workflows/cherry-pick-on-merge.yaml))
- gets CI runs on PRs targeting it ([test.yml](https://github.com/kyverno/policies/blob/main/.github/workflows/test.yml) triggers on `release-*`)

New or updated sample policies for the release should be merged to `main` and cherry-picked to `release-1.19`.

## 1. Freeze the release branch

Set the `kyverno/kyverno` repository Actions variable `FROZEN_BRANCHES` to the release branch (comma-separated list, e.g. `release-1.19`). The **Code freeze** check ([code-freeze.yaml](https://github.com/kyverno/kyverno/blob/main/.github/workflows/code-freeze.yaml)) will then fail on any PR targeting a frozen branch, blocking non-release changes.

## 2. Prepare the version-bump PR

Work on a clean branch off the release branch tip. Note that chart versions differ from app versions (e.g. chart `3.9.0` ↔ app `v1.19.0`; for RCs use e.g. chart `3.9.0-rc.4` ↔ app `v1.19.0-rc.4`):

```bash
git worktree add .worktrees/cut-1.19.0 -b cut-1.19.0 upstream/release-1.19
cd .worktrees/cut-1.19.0

# Bump all chart versions
make codegen-helm-update-versions \
  KYVERNO_CHART_VERSION=3.9.0 \
  POLICIES_CHART_VERSION=3.9.0 \
  APP_CHART_VERSION=v1.19.0

# Regenerate chart READMEs
make codegen-helm-docs
```

Create **commit 1** — `chore: cut release v1.19.0` (Chart.yaml + README changes; use `git commit -s` for DCO).

```bash
# Regenerate Chart.lock (updates subchart dependency versions + digest)
make helm-setup-dependency-charts
```

Create **commit 2** — `chore: update Chart.lock for v1.19.0`.

## 3. Open the release PR

Open a PR from your fork against the upstream release branch (examples: [#17209](https://github.com/kyverno/kyverno/pull/17209) for v1.19.0-rc.4, [#17238](https://github.com/kyverno/kyverno/pull/17238) for v1.19.0).

Expected files changed: `charts/*/Chart.yaml`, `charts/*/README.md`, `charts/kyverno/Chart.lock`.

> [!IMPORTANT]
> The **Code freeze** check will fail on this PR by design. Merge as admin, or temporarily lift `FROZEN_BRANCHES`.

## 4. Tag the release

After the PR merges, tag the **release branch tip** and push all three tags. The `v*` tag triggers the release workflow; the `kyverno-chart-*` and `kyverno-policies-chart-*` tags trigger the [helm-release workflow](https://github.com/kyverno/kyverno/blob/main/.github/workflows/helm-release.yaml) (chart tag pushes are serialized via a concurrency group, so both can be pushed together):

```bash
git fetch upstream release-1.19
git tag v1.19.0 upstream/release-1.19
git tag kyverno-chart-3.9.0 upstream/release-1.19
git tag kyverno-policies-chart-3.9.0 upstream/release-1.19
git push upstream v1.19.0 kyverno-chart-3.9.0 kyverno-policies-chart-3.9.0
```

For RCs the tags are e.g. `v1.19.0-rc.4`, `kyverno-chart-3.9.0-rc.4`, `kyverno-policies-chart-3.9.0-rc.4` (the workflow marks `-rc.*` tags as pre-releases).

## 5. Verify

- Release workflow run is green; GitHub release created with artifacts, SBOMs, and signatures
- Chart appears in the Helm repo:
  ```bash
  helm repo update
  helm search repo kyverno --versions | head
  ```
- Smoke-test an upgrade from the previous minor on a KinD cluster: fresh install of the old chart, `helm upgrade` to the new one, then check that all controllers roll, the CRD stored-version migration hook completes, and existing policies still enforce

### Recovering a failed chart publish

If a chart tag exists but the package is missing from the [Helm repo index](https://kyverno.github.io/kyverno/index.yaml):

1. **Re-run the failed workflow** from the GitHub Actions UI (`helm-release` workflow, failed `create-release` job), or
2. **Use workflow dispatch** (Actions → helm-release → Run workflow) with `chart`, `version`, and `ref` (the release tag), or
3. **Manual publish** (last resort): see [create-a-release.md](https://github.com/kyverno/kyverno/blob/main/docs/dev/releases/create-a-release.md#publish-helm-release-manually)

## 6. Website release branch and version dropdown (GA only)

The website (`kyverno/website`) keeps the **latest stable docs on `main`** (served at `https://kyverno.io`) and archives each previous minor on a `release-1-X-0` branch, served by Netlify branch deploys at `https://release-1-X-0.kyverno.io`.

When a new minor GA ships (e.g. v1.19.0):

1. **Create the website release branch** `release-1-19-0` (dashes!) from `main` once all 1.19 docs are merged to `main`:
   ```bash
   git -C website fetch upstream main
   git -C website push upstream upstream/main:refs/heads/release-1-19-0
   ```
2. **Update the version dropdown** on `main` in [`src/constants/version.ts`](https://github.com/kyverno/website/blob/main/src/constants/version.ts) (single source of truth; see [website#1984](https://github.com/kyverno/website/pull/1984) for an example):
   - set `latestStableVersion` to the new version (e.g. `v1.19`)
   - update `documentationVersions`: the new version points at `https://kyverno.io`, the previous version moves to its branch deploy URL (e.g. `https://release-1-18-0.kyverno.io`), keep the `main` entry, and drop versions that fall out of support
   - update `compatibilityMatrix` with the supported Kubernetes versions for the new release
3. **Verify the Netlify branch deploy** is published and reachable at `https://release-1-19-0.kyverno.io` (branch deploys are configured via [`netlify.toml`](https://github.com/kyverno/website/blob/main/netlify.toml) `[context.branch-deploy]`; the subdomain must resolve in DNS — check an older release subdomain as reference)
4. Going forward, docs fixes for the released version are merged to `main` and **cherry-picked to `release-1-19-0`** so the versioned site stays accurate

## 7. Post-release

- Unfreeze if appropriate (clear or update `FROZEN_BRANCHES` in `kyverno/kyverno` Actions variables)
- Publish/cherry-pick the release blog post and release notes on the website
- Verify the versioned website renders the policies section from the matching `kyverno/policies` branch (`release-1-19-0` site ↔ `release-1.19` policies)
- Announce the release (Slack `#kyverno`, mailing list, social)
