# release-workflows

Reusable GitHub Actions workflows for preparing and publishing releases across `dentech-floss` Go library repositories.

## Overview & Flow

The release process is split into two reusable workflows:

1. **`prepare-release.yml`** (manual trigger):
   - Triggered on the default branch (`master`) with a chosen version bump (`patch` or `minor`).
   - Determines the latest semver tag (`vX.Y.Z`), calculates the next version, and verifies no conflicting tag, remote branch, or open release PR exists.
   - Reads the Go module path from `go.mod` and updates the install line (`<module>@vX.Y.Z`) in `README.md`.
   - Commits the README update on a new branch `release/vX.Y.Z` as `github-actions[bot]` and pushes the branch.
   - Generates release notes and opens a release pull request targeting the default branch.
2. **`tag-release.yml`** (automated on PR merge):
   - Triggers when a pull request is merged into the default branch.
   - Verifies the PR branch starts with `release/v`, originates from the same repository (rejecting forks), and extracts/validates the semver version tag.
   - Tags the merge commit and publishes a GitHub release with automatically generated release notes.

```
Run workflow (workflow_dispatch)
         │
         ▼
PR release/vX.Y.Z opened
         │
         ▼
Review & Merge PR into master
         │
         ▼
Tag & GitHub Release created on merge commit
```

## Adoption

Copy [`examples/release.yml`](examples/release.yml) into your library repository at `.github/workflows/release.yml`:

```yaml
name: Release

on:
  workflow_dispatch:
    inputs:
      bump:
        description: "Version bump type"
        type: choice
        options:
          - patch
          - minor
        default: patch
        required: true
  pull_request:
    types:
      - closed
    branches:
      - master

permissions: {}

jobs:
  prepare:
    if: github.event_name == 'workflow_dispatch'
    permissions:
      contents: write
      pull-requests: write
    uses: dentech-floss/release-workflows/.github/workflows/prepare-release.yml@v1
    with:
      bump: ${{ inputs.bump }}

  tag:
    if: github.event_name == 'pull_request'
    permissions:
      contents: write
    uses: dentech-floss/release-workflows/.github/workflows/tag-release.yml@v1
```

### Running a Release

- **From GitHub UI:** Go to **Actions** → select **Release** → click **Run workflow**, choose `patch` or `minor`, and run.
- **From GitHub CLI:**
  ```bash
  gh workflow run release.yml -R dentech-floss/<repo> -f bump=minor
  ```

## Required Settings

1. **Allow GitHub Actions to create and approve pull requests:**
   - In repository or organization settings: **Settings** → **Actions** → **General** → **Workflow permissions**, enable **"Allow GitHub Actions to create and approve pull requests"**.
2. **Repository Visibility:**
   - This `release-workflows` repository must remain public. Public repositories cannot call reusable workflows located in private repositories.

## Limitations

- **Patch and minor bumps only:** Major version bumps are not supported because Go modules require a `/vN` module path change in `go.mod`, which is a manual process.
- **Go modules only:** Repositories must have a `go.mod` file with a `module <path>` line and a matching `<module>@vX.Y.Z` install line in `README.md`.
- **Merge commit targeting:** The release tag is created on the PR merge commit. Any commits merged into the default branch before the release PR is merged will be included in the release.

## Versioning

- Caller workflows pin to the major version ref: `@v1`.
- New releases of this repository are tagged as `v1.x.y`, and the floating `v1` tag is moved to point to the latest release.
- Breaking changes will be published under `@v2`.
