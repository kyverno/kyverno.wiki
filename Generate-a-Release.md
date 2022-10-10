The release is automated with GitHub Action. Once a new tag is pushed, it will trigger the job to publish the release page, the docker images, the Helm Release, and CLI in Krew. 

## Generate a Release through Automated Jobs
Follow these steps to generate a release (1.8.0+):

- create a release branch on your forked repo
- update `version` and `appVersion` in both [charts/kyverno/Chart.yaml](charts/kyverno/Chart.yaml) and [charts/kyverno-policies/Chart.yaml](charts/kyverno-policies/Chart.yaml), `appVersion` represents the default image tag
- run `make codegen-install`, it writes the install.yaml to `config/install.yaml`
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


