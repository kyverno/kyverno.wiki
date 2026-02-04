> [!WARNING]
> This page is deprecated. For the latest release instructions, please refer to [release.md](https://github.com/nirmata/go-llm-apps/pull/712/changes#diff-1549f8d8c409de908d342190060c75ea78e222e437bc77c5b34229a291fd822eR123).


The release is automated with GitHub Action. Once a new tag is pushed, it will trigger the job to publish the release page, the docker images, the Helm Release, and CLI in Krew. 

## Generate a Release through Automated Jobs
Follow these steps to generate a release (1.8.0+):

- create a release branch on your forked repo
- Update the Kyverno APP version and the Chart version in this command `APP_CHART_VERSION=v1.12.1-rc.1 KYVERNO_CHART_VERSION=3.2.1-rc.1 POLICIES_CHART_VERSION=3.2.1-rc.1 make codegen-helm-update-versions`
- run `make codegen-manifest-install`, it writes the install.yaml to `config/install.yaml`
- run `make codegen-helm-all`, it updates Helm charts docs and CRDs
- update release note in [CHANGELOG.md](https://github.com/kyverno/kyverno/blob/main/CHANGELOG.md) (optional)
- check-in the changes and create a PR to merge to the upstream release branch
- collaborate with maintainers to merge the PR
- tag the merged commit with `v1.2.3`, for example, to trigger the release process

## Publish Helm Chart

### Publish Helm Chart Automatically
1. Release the kyverno chart, tag a particular commit with the tag `kyverno-chart-*`, for example, `kyverno-chart-2.6.0`.
1. Release the kyverno-policies chart, tag a particular commit with the tag `kyverno-policies-chart-*`, for example, `kyverno-policies-chart-2.6.0`.

```
git tag kyverno-chart-2.6.0 -m "tag kyverno-chart-2.6.0" -a
```

### Publish Helm Release Manually

On the `main` branch, run:
- `helm package ./charts/kyverno`, this will generate file `kyverno-<version>.tgz`
- create a copy of [index.yaml](https://raw.githubusercontent.com/kyverno/kyverno/gh-pages/index.yaml), add it to the current main branch
- `helm repo index --url https://kyverno.github.io/kyverno/ ./ --merge index.yaml`, this will merge new index to index.yaml

Finally, add `kyverno-<version>.tgz` and `index.yaml` to branch `gh-page`, then push to upstream.


### Push and sign install manifests to GHCR
```
# download install.yaml
mkdir -p deploy
curl -sL https://github.com/kyverno/kyverno/releases/download/v1.8.0/install.yaml > ./deploy/install.yaml

# push the artifact
flux push artifact oci://ghcr.io/kyverno/manifests/kyverno:v1.8.0 --path ./deploy/ --source=https://github.com/kyverno/kyverno --revision=v1.8.0 --creds flux:${GH_TOKEN}

# go to Kyverno GItHub packages and make the repo public (REQUIRED by Cosgin)

# sign the artifact
COSIGN_EXPERIMENTAL=1 cosign sign ghcr.io/kyverno/manifests/kyverno:v1.8.0

# you will be promoted to login, chose GitHub
```

Refer [here](https://github.com/kyverno/kyverno/pull/4895#issuecomment-1276056442) for details.
