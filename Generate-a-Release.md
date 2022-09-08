The release is automated with GitHub Action. Once a new tag is pushed, it will trigger the job to publish the release page, the docker images, the Helm Release, and CLI in Krew. 

## Generate a Release through Automated Jobs
Follow these steps to generate a release:

- create a release branch on your forked repo
- update `version` and `appVersion` in both [charts/kyverno/Chart.yaml](charts/kyverno/Chart.yaml) and [charts/kyverno-policies/Chart.yaml](charts/kyverno-policies/Chart.yaml), `appVersion` represents the default image tag
- update label `app.kubernetes.io/version` in [config/release/labels.yaml](config/release/labels.yaml)
- update image tag in [config/release/kustomization.yaml](config/release/kustomization.yaml)
- run `make codegen-helm-crds`, it updates Kyverno CRDs schema definitions to the Helm chart
- run `make release`, it writes the install.yaml to `config/install.yaml` and `config/release/install.yaml`
- update release note in [CHANGELOG.md](https://github.com/kyverno/kyverno/blob/main/CHANGELOG.md) (optional)
- check-in the changes and create a PR to merge to the upstream release branch
- collaborate with maintainers to merge the PR
- tag the merged commit with `v1.2.3`, for example, to trigger the release process

## Publish Helm Chart

### Publish Helm Chart Automatically
Tag a particular commit with tag `helm-chart-v*`, for example, `helm-chart-v1.2.3`.

### Publish Helm Release Manually

On the `main` branch, run:
- `helm package ./charts/kyverno`, this will generate file `kyverno-<version>.tgz`
- create a copy of [index.yaml](https://raw.githubusercontent.com/kyverno/kyverno/gh-pages/index.yaml), add it to the current main branch
- `helm repo index --url https://kyverno.github.io/kyverno/ ./ --merge index.yaml`, this will merge new index to index.yaml

Finally, add `kyverno-<version>.tgz` and `index.yaml` to branch `gh-page`, then push to upstream.


