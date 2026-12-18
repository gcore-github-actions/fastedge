# FastEdge release workflow

A public reusable workflow, **`fastedge-release.yaml`**, that turns a repository
into versions for the Gcore portal's **Deployments** tab. Builds run in the
repository's own GitHub Actions; the portal fetches the asset and deploys it. No
Gcore credentials are stored in GitHub, unlike the deploy actions in this
repository.

## Use it

Copy the caller below to `.github/workflows/fastedge.yaml` (the portal pre-fills
it for you), keep the triggers you want, open a PR.

```yaml
# FastEdge: builds this repo's .wasm into versions for the Gcore portal's
# Deployments tab. The portal deploys; this workflow holds no Gcore credentials.
# Uncomment a trigger to change how versions are made.
name: FastEdge

on:
  # A — "Create release" in GitHub: assets attached to that Release.
  release:
    types: [published]
  # B and C share one push: block — uncomment push: plus the line(s) you want.
  # push:
  #   tags: ["v*"]        # B — pushing a v* tag creates the Release.
  #   branches: [main]    # C — every merge to main becomes a pre-release "main-<sha7>".
  # D — pull requests build a preview (not for PRs from forks).
  pull_request:

permissions:
  contents: write

jobs:
  fastedge:
    uses: gcore-github-actions/fastedge/.github/workflows/fastedge-release.yaml@v1
    # with:
    #   build-command: npm ci && npm run build:wasm
    #   output: dist/app.wasm
    #   test-command: npm test
    #   run-tests: false
```

| Mode                                     | Caller trigger           | Produces                                                        |
| ---------------------------------------- | ------------------------ | --------------------------------------------------------------- |
| A — Create release in GitHub _(default)_ | `release: published`     | assets on that Release                                          |
| B — version tags                         | `push: tags: ["v*"]`     | a Release for the tag + assets                                  |
| C — every merge to `main`                | `push: branches: [main]` | pre-release `main-<sha7>` + assets                              |
| D — PR previews _(default)_              | `pull_request`           | artifact `fastedge-preview-pr-<n>` (14 days); none for fork PRs |

## Contract (what the portal relies on)

- Each version is a GitHub Release with **exactly one `<name>.wasm`** and
  **`<name>.wasm.sha256`** (`sha256sum` format). Assets are never replaced.
- Previews are workflow artifacts with the same two files.
- Detection: the portal treats a repo as set up when a workflow under
  `.github/workflows/` contains
  `uses: gcore-github-actions/fastedge/.github/workflows/fastedge-release.yaml@`.

## Defaults (override with inputs)

|        | Rust (`Cargo.toml`)                                                                                | JS / TS (`package.json`)                                 |
| ------ | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Build  | `cargo build --release --target <target>` (target from `.cargo/config.toml`, else `wasm32-wasip1`) | `build` script via pnpm / yarn / npm (from the lockfile) |
| Tests  | `fastedge-test/` suite when present                                                                | `test` script when present                               |
| Output | the one `.wasm` the build produced (`output` input otherwise)                                      | same                                                     |

Inputs: `build-command`, `output`, `test-command`, `run-tests`. `build-command`
replaces the default install and build, so include the dependency installation
(for example `npm ci && npm run build:wasm`).
