# Unified Likvido github action for building and releasing apps

## v4: build once, released by Likvido.Releases

On a push to `main` or a `hotfix/**` branch (or a `workflow_dispatch` on one), v4 builds the image once and pushes it
as `likvido.azurecr.io/<app-name>:<commit sha>`, the ACR repository that also holds the app's `buildcache`. It writes
nothing to Likvido.Kubernetes and reports nothing to Hubble: Likvido.Releases decides where the image runs, and reports
production deployments itself. Pull requests get the same build check as in v3.

Each build reports its image to Likvido.Releases (`POST /reports/images` on `releases-webhooks.likvido.com`): the app,
the tag and success or failure. A failed build is reported too. The report is authenticated by the job's GitHub Actions
OIDC token (audience `likvido-releases`), and Likvido.Releases takes the repository, commit, branch and workflow run from
the token, so the job needs `id-token: write`. A report that cannot be delivered fails the job; re-run it.

```
name: "App Name"

on:
  push:
    branches:
      - main
      - hotfix/**
    paths:
    - "<add all of the paths>"
  pull_request:
    branches:
      - main
    paths:
    - "<add all of the paths again>"

jobs:
  build:
    runs-on: staging-arm64-runners
    permissions:
      contents: read
      id-token: write
    steps:
    - name: Build once
      uses: likvido/action-deployment-pipeline@v4.0.0
      with:
        pull-request-dockerfile-target: build
        docker-working-directory: src
        dockerfile-relative-path: Likvido.AccountingDebtorDeletedProcessor/Dockerfile
        app-name: accounting-debtor-deleted-processor
        azure-service-principal-id: ${{ secrets.AZURE_SERVICE_PRINCIPAL_ID }}
        azure-service-principal-password: ${{ secrets.AZURE_SERVICE_PRINCIPAL_PASSWORD }}
        use-registry-cache: 'true'
```

A repository moves to v4 on the day it moves to Likvido.Releases (epic Likvido/Likvido.App#30551), together with its
switch to a single `main` branch, and drops `staging-branch-name`, `production-branch-name`, `kubernetes-namespace`,
the `github-app-*` inputs, `gitops-deployment-file` and the Hubble inputs. v4 tags have three numbers (`v4.0.0`), so the
dependency-updates workflow never offers them to a workflow pinned to a two-number v3 tag.

## v3: builds per environment and writes the GitOps repository

v3 is kept for repositories not yet on Likvido.Releases; it is maintained on the `release/v3` branch.

```
name: "App Name"

on:
  push:
    branches:
      - develop
      - master
    paths:
    - "<add all of the paths>"
  pull_request:
    branches:
      - develop
      - master
    paths:
    - "<add all of the paths again>"

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - name: Unified Build & Deploy
      uses: likvido/action-deployment-pipeline@v3.28
      with:
        staging-branch-name: develop
        production-branch-name: master
        pull-request-dockerfile-target: build
        docker-working-directory: src
        dockerfile-relative-path: Likvido.AccountingDebtorDeletedProcessor/Dockerfile
        deployment-path: src/Likvido.AccountingDebtorDeletedProcessor/deployment.yml
        app-name: accounting-debtor-deleted-processor
        kubernetes-namespace: default
        azure-service-principal-id: ${{ secrets.AZURE_SERVICE_PRINCIPAL_ID }}
        azure-service-principal-password: ${{ secrets.AZURE_SERVICE_PRINCIPAL_PASSWORD }}
        hubble-client-id: ${{ vars.HUBBLE_CLIENT_ID }}
        hubble-client-secret: ${{ secrets.HUBBLE_CLIENT_SECRET }}
```

Pass `hubble-client-id` and `hubble-client-secret` to report every production deploy to Visma's Engineering Performance v2 in Hubble (DORA metrics) via [likvido/action-sdop-reporter](https://github.com/Likvido/action-sdop-reporter). Omit them to skip reporting.


# Releasing new version

Either create the new release + new version tag directly in the Github UI, or create it like this:

1. Commit and push your changes
2. Create a new tag: `git tag -a -m "Description of this release" <version>`
3. Push the tag: `git push --follow-tags`

v4 is released from `main` as `v4.x.y`. A fix for v3 is made on the `release/v3` branch and tagged there as the next
`v3.x`. The dependency-updates workflow tags a merge into `main` one number above the newest tag, so once v4 is on
`main` the newest tag must be a v4 one: tag the merge of a v4 change before anything else merges.

## Example

```
git tag -a -m "First version" v1
git push --follow-tags
```
