# releasebot

Reusable GitHub Actions workflows for preparing and publishing releases across `dentech-floss` Go library repositories.

## Overview & Flow

The release process is split into two reusable workflows:

1. **`prepare-release.yml`** (manual trigger):
   - Triggered on the default branch (`master`) with a chosen version bump (`patch` or `minor`).
   - Authenticates using a dedicated organization GitHub App token.
   - Determines the latest semver tag (`vX.Y.Z`), calculates the next version, and verifies no conflicting tag, remote branch, or open release PR exists.
   - Reads the Go module path from `go.mod` and updates the install line (`<module>@vX.Y.Z`) in `README.md`.
   - Commits the README update on a new branch `release/vX.Y.Z` as the GitHub App bot user and pushes the branch.
   - Generates release notes and opens a release pull request targeting the default branch. If opening the PR fails, the remote branch is automatically deleted.
2. **`tag-release.yml`** (automated on PR merge):
   - Triggers when a pull request is merged into the default branch.
   - Verifies the PR branch starts with `release/v`, originates from the same repository (rejecting forks), and extracts/validates the semver version tag.
   - Identifies the previous semver tag and passes it as `--notes-start-tag` so release notes cover only changes since the last version.
   - Tags the merge commit and publishes a GitHub release with automatically generated release notes.

```
Run workflow (workflow_dispatch)
         │
         ▼
PR release/vX.Y.Z opened by GitHub App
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
      contents: read
    uses: dentech-floss/releasebot/.github/workflows/prepare-release.yml@v1
    with:
      bump: ${{ inputs.bump }}
    secrets:
      app-private-key: ${{ secrets.RELEASE_APP_PRIVATE_KEY }}

  tag:
    if: github.event_name == 'pull_request'
    permissions:
      contents: write
    uses: dentech-floss/releasebot/.github/workflows/tag-release.yml@v1
```

### Running a Release

- **From GitHub UI:** Go to **Actions** → select **Release** → click **Run workflow**, choose `patch` or `minor`, and run.
- **From GitHub CLI:**
  ```bash
  gh workflow run release.yml -R dentech-floss/<repo> -f bump=minor
  ```

## Required Settings

### GitHub App Setup

Release PRs are created using an organization GitHub App rather than `GITHUB_TOKEN`. This avoids enabling "Allow GitHub Actions to create and approve pull requests", ensures the App cannot approve pull requests it authored itself, and ensures that PRs created by the App trigger other workflows (such as CI status checks).

1. **Create the GitHub App:**
   - In organization settings, go to **Developer settings** → **GitHub Apps** → **New GitHub App**.
   - Disable Webhooks (uncheck "Active").
   - Set Repository permissions:
     - **Contents:** Read & write
     - **Pull requests:** Read & write
     - *(Metadata: Read-only is implicit)*
   - Install the App on the organization with **"All repositories"**.

2. **Configure Secrets and Variables:**
   - Generate a private key for the App. Store the original key file in 1Password.
   - In organization settings (**Settings** → **Secrets and variables** → **Actions**):
     - Add organization secret: `RELEASE_APP_PRIVATE_KEY` (containing the private key PEM, with repository access set to **"All repositories"**).
     - Add organization variable: `RELEASE_APP_CLIENT_ID` (containing the App's Client ID, shown on the App's settings page, with repository access set to **"All repositories"**).

### Repository Visibility

This `releasebot` repository must remain public. Public repositories cannot call reusable workflows located in private repositories.

## Security Considerations

- **Shared App credentials:** Every repository can read the App private key (`RELEASE_APP_PRIVATE_KEY`), and the App is installed on all repositories. Anyone with write access to any `dentech-floss` repository could therefore mint a token for another repository or copy the key.
- **Accepted risk:** With `Contents: write` the App can push branches, create tags, and create releases on any commit, including commits on unreviewed branches, in every repository it is installed on. For a Go module, pushing a tag publishes the version permanently (`proxy.golang.org` / `sum.golang.org`). Only `master` is protected by `default-branch-review` (human approval required). This is accepted because everyone with write access can already push tags and branches; the extra risk is a leaked key that keeps working after someone leaves, covered by the residual-risk bullet below.
- **Residual risk & mitigation:** A copied key would keep working after a contributor leaves. To mitigate this, the App is part of the quarterly access review, and the private key is rotated whenever someone with write access to `dentech-floss` leaves.

## Limitations

- **Patch and minor bumps only:** Major version bumps are not supported because Go modules require a `/vN` module path change in `go.mod`, which is a manual process.
- **Go modules only:** Repositories must have a `go.mod` file with a `module <path>` line and a matching `<module>@vX.Y.Z` install line in `README.md`.
- **Merge commit targeting:** The release tag is created on the PR merge commit. Any commits merged into the default branch before the release PR is merged will be included in the release.
- **Next version only:** `tag-release.yml` only tags the next patch or minor version after the latest tag; any other `release/v*` branch fails after merge without creating a tag.
- **Untagged release guard:** The Release workflow refuses to prepare a new release while `README.md` references a version newer than the latest tag (a merged but untagged release); re-run the failed Tag Release job first.

## Versioning

- Caller workflows pin to the major version ref: `@v1`.
- New releases of this repository are tagged as `v1.x.y`, and the floating `v1` tag is moved to point to the latest release.
- `v*` tags in this repository are protected by a tag ruleset that blocks updating and deleting them; only organization admins can bypass it, so only admins can move `v1` (callers pass the App private key to the workflow at `@v1`).
- Breaking changes will be published under `@v2`.
