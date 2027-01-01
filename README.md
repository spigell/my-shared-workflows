# Shared GitHub Workflows

Reusable GitHub Actions workflows and composite actions for Go (Golang), NodeJS/TypeScript, and Python projects.

## 📁 Structure
```
.github/
├── workflows/
│   ├── golang-*.yaml    # Go reusable workflows
│   ├── nodejs-*.yaml    # Node.js reusable workflows
│   ├── python-*.yaml    # Python reusable workflows
├── actions/
│   ├── setup-*-env      # Composite setup actions
└── testdata             # Project samples for integration testing
```

## 🚀 Usage Example

All workflows follow a similar pattern. Here is how to use the Go test and linting workflow:

```yaml
jobs:
  test:
    uses: your-org/shared-workflows/.github/workflows/golang-test-lint.yaml@main
    with:
      working-directory: '.'
      test-flags: '-v'
```

For other languages (Node.js, Python) or actions, refer to the files in `.github/workflows/` and `.github/actions/`.

### Docker image build and release

The [Docker build release workflow](.github/workflows/docker-build-release.yaml) builds and pushes images to GHCR (`ghcr.io/<owner>/<image-name>`). With `dry-run: true`, the image is built but nothing is pushed.

- **Optional `build-number` input** (string, default empty): pass a positive whole number such as `${{ github.run_number }}` to publish an ordered build tag alongside the existing tags. Any non-empty value that is not a positive whole number (e.g. `0`, negative numbers, non-digits) is rejected.
- **Tags**:
  - Always: `<version>-<short-sha>` and `<version>-latest`.
  - When `build-number` is set: also `<version>-r<build-number>` (for example, `2.1.332-r187`). When `build-number` is empty, only the two existing tags are produced.
- **Outputs**:
  - `version`: the `version` input.
  - `sha-tag`: `<version>-<short-sha>`.
  - `build-tag`: `<version>-r<build-number>` when `build-number` is set, otherwise empty.
  - `digest`: digest of the built image.
- **OCI labels** (added on every build by `docker/build-push-action`, not by the Dockerfile):
  - `org.opencontainers.image.source`: `https://github.com/<owner>/<repo>` (`${{ github.server_url }}/${{ github.repository }}`, no subdirectory).
  - `org.opencontainers.image.revision`: full commit SHA (`${{ github.sha }}`).
  - `org.opencontainers.image.version`: `<version>-r<build-number>` when `build-number` is set, otherwise `<version>`.
  - `docker/build-push-action` passes `labels` as Buildx `--label` flags, which BuildKit applies after Dockerfile `LABEL` instructions, so these action-supplied labels override matching `LABEL` keys in the Dockerfile while leaving other Dockerfile labels intact.
- **Re-runs**: re-running a finished workflow run keeps its original `github.run_number` and will overwrite the `<version>-r<build-number>` tag in the registry. The workflow intentionally does not guard against this.

### npm package release from an existing tag

The [Node.js package release workflow](.github/workflows/nodejs-package-release.yaml)
accepts an optional `ref` input. Leave it empty for tag-push callers; the
workflow validates and checks out the triggering tag as before. For a manual
dispatch, pass an existing tag name such as `v0.5.1` (or
`refs/tags/v0.5.1`) to the reusable workflow. It checks out that tag and
requires its commit to be on the repository's default branch. Other ref
types are rejected. The caller still needs only `contents: read` and
`id-token: write` when using trusted publishing.

The optional `version` input exports `VERSION` throughout the release job,
including the Pulumi setup action's `make generate_schema`, the build command,
and publishing steps. For a manual dispatch, callers can pass
`version: ${{ inputs.tag || github.ref_name }}` alongside `ref`. When omitted
or empty, `VERSION` is not exported and existing version detection applies.

### npm trusted publishing

The [Node.js package release workflow](.github/workflows/nodejs-package-release.yaml) accepts
`trusted-publishing: true` for direct, token-free publishing to the public npm
registry. It defaults to `false`, so existing token-based and staged callers
keep their current behavior. This mode requires `platform: npm` (the default)
and `staged: false` (the default). `dry-run: true` passes `--dry-run` to npm.
The workflow uses Node 24 and npm 11.15.0; npm requires Node >= 22.14.0 and
npm CLI >= 11.5.1 for trusted publishing. The publish command includes
`--provenance`; npm also generates provenance automatically for public packages
in public repositories when OIDC publishing succeeds.

The calling job must grant `contents: read` and `id-token: write`. Configure a
GitHub Actions trusted publisher in the package settings on npmjs.com with the
**calling repository and workflow filename**, not this reusable workflow's
filename. For `spigell/pulumi-talos-cluster`, enter organization/user `spigell`,
repository `pulumi-talos-cluster`, workflow filename
`tags-release-npm-package.yaml`, and no environment name unless the caller
uses a GitHub environment. Enable the **npm publish** allowed action so the
publish happens immediately without staged approval. The caller should omit
the `token` secret and set `trusted-publishing: true` instead of `staged: true`.
See [npm's trusted publishing documentation](https://docs.npmjs.com/trusted-publishers/),
including its reusable workflow troubleshooting note. npm checks the caller's
workflow filename, and `id-token: write` is required in both workflows.

🧪 Integration Testing

Integration tests run automatically on push/PR using `testdata/`.

Local testing with `act`:
```bash
act -W ./.github/workflows/nodejs-test-lint-call.yaml --input working-directory=testdata/nodejs
```
