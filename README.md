# FastEdge GitHub Actions

[![GitHub Super-Linter](https://github.com/gcore-github-actions/fastedge/actions/workflows/linter.yaml/badge.svg)](https://github.com/gcore-github-actions/fastedge/actions/workflows/linter.yaml)
[![CI](https://github.com/gcore-github-actions/fastedge/actions/workflows/ci.yaml/badge.svg)](https://github.com/gcore-github-actions/fastedge/actions/workflows/ci.yaml)
[![Check dist/](https://github.com/gcore-github-actions/fastedge/actions/workflows/check-dist.yaml/badge.svg)](https://github.com/gcore-github-actions/fastedge/actions/workflows/check-dist.yaml)
[![CodeQL](https://github.com/gcore-github-actions/fastedge/actions/workflows/codeql-analysis.yml/badge.svg)](https://github.com/gcore-github-actions/fastedge/actions/workflows/codeql-analysis.yml)
[![Coverage](./badges/coverage.svg)](./badges/coverage.svg)

These FastEdge GitHub Actions are used for deploying Secrets and FastEdge
applications in CI/CD workflows.

## Usage

> [!IMPORTANT]
>
> A Gcore
> [permanent API token](https://gcore.com/docs/account-settings/create-use-or-delete-a-permanent-api-token)
> is required to authorize access to the Gcore API.

Please see the individual readme's for usage of each action:

- [Secrets Action](./secrets/SECRETS.md)
- [Deploy-app Action](./deploy-app/DEPLOY-APP.md)
- [Deploy-template Action](./deploy-template/DEPLOY-TEMPLATE.md)
- [Release workflow](./RELEASE.md) (reusable workflow: builds the `.wasm` and
  attaches it to a GitHub Release for the portal's Deployments tab)

#### For more examples

Please see our
[FastEdge-examples](https://github.com/G-Core/FastEdge-examples/blob/main/github-actions/README.md)
repository.
