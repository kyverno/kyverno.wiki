> [!NOTE]
> The canonical release instructions live in [docs/dev/releases/create-a-release.md](https://github.com/kyverno/kyverno/blob/main/docs/dev/releases/create-a-release.md). This page provides a step-by-step walkthrough as performed for the v1.19 releases.

The release is automated with GitHub Actions. Once a release tag is pushed, the [release workflow](https://github.com/kyverno/kyverno/blob/main/.github/workflows/release.yaml) publishes the GitHub release page, container images, Helm charts, and the CLI in Krew — no further manual steps.

## Prerequisites

- Maintainer access to `kyverno/kyverno` (merge to `release-*`, push tags, edit repo Actions variables)
- The release branch exists (e.g. `release-1.19`) with all intended cherry-picks merged

## 1. Freeze the release branch

Set the repository Actions variable `FROZEN_BRANCHES` to the release branch (comma-separated list, e.g. `release-1.19`). The **Code freeze** check ([code-freeze.yaml](https://github.com/kyverno/kyverno/blob/main/.github/workflows/code-freeze.yaml)) will then fail on any PR targeting a frozen branch, blocking non-release changes.

## 2. Prepare the version-bump PR

Work on a clean branch off the release branch tip. Note that chart versions differ from app versions (e.g. chart `3.9.0` ↔ app `v1.19.0`):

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

## 6. Post-release

- Unfreeze if appropriate (clear or update `FROZEN_BRANCHES`)
- Cherry-pick release docs to the website's release branch (e.g. `release-1-19-0` — note the dashes)
- Announce the release
