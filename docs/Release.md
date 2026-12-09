# Release process

Shipping is triggered by **pushing a version tag**, such as `v1.0.0`. Updating the npm version is a manual maintainer task; CI never bumps or commits it. The workflow builds and publishes the images, then automatically creates a GitHub Release with generated release notes.

Merging a pull request or committing a version bump without pushing a tag does not ship release images. Creating or publishing a GitHub Release manually is not the trigger. Pull requests still publish development images tagged `:dev` and `:pr-<number>`.

## 1. Prepare the version

From the repository root, run:

```powershell
Set-Location src\OneDollar.ReactFrontend
npm version 1.0.0 --no-git-tag-version
```

Replace `1.0.0` with the intended version. For a pre-release, use a version such as `1.1.0-rc.1`.

Commit both `package.json` and `package-lock.json`, for example with `chore(release): v1.0.0`, and merge the version bump into `main` before publishing. The commit message is a convention, not a workflow trigger. The command updates both version files without creating a commit or tag.

The release tag must exactly match `v<package.json version>`, and both the top-level and root-package versions in `package-lock.json` must match `package.json`. Use semantic version tags such as `v1.0.0` or `v1.1.0-rc.1`, at most 128 characters long and without `+build` metadata. Numeric version components and numeric pre-release identifiers must not have leading zeroes.

## 2. Tag and push the release

After the version bump is merged, return to the repository root and check out the intended release commit on `main`. Ensure it contains both the release workflow and the version bump. For example, from the frontend directory used above:

```powershell
Set-Location ..\..
git switch main
git pull --ff-only
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

Replace `v1.0.0` with the version prepared in step 1. Creating a local tag alone does not start the workflow; pushing it to GitHub does. Push only the intended release tag, rather than all local tags.

For a pre-release, use a tag such as `v1.1.0-rc.1`. The workflow detects the suffix automatically and marks the generated GitHub Release as a pre-release. Do not draft or publish the release manually before this workflow runs.

## 3. Wait for images and the GitHub Release

Wait for the **Release** workflow in **Actions** to succeed. The [release workflow](../.github/workflows/release.yaml) validates the version files, builds the tagged revision, calls the [Docker publishing workflow](../.github/workflows/publish-docker.yaml), and only then creates the GitHub Release. Later commits on `main` do not change the source being released.

Both images are published:

- `ghcr.io/mr-woodapple/onedollar-frontend`
- `ghcr.io/mr-woodapple/onedollar-backend`

Both images receive the exact release tag, such as `:v1.0.0`. Stable versions also update `:release`; pre-release versions publish only the version tag and never update that alias.

Pushing a tag for an older stable version also updates `:release`, independently of GitHub's latest-release selection. Use an explicit version tag when you want to pin a deployment.

## Automatically generated release notes

The workflow uses GitHub's native `gh release create --verify-tag --generate-notes` command. It creates a release titled, for example, `One Dollar v1.0.0`, using the existing pushed tag. You do not need to click **Generate release notes** or **Publish release**.

The [release-note configuration](../.github/release.yml) groups pull requests by their labels:

| Label | Category |
| --- | --- |
| `enhancement` | Features |
| `bug` | Fixes |
| `documentation` | Documentation |
| Any unmatched pull request | Other changes |

No authors or pull requests are excluded. Label pull requests before releasing so GitHub can categorize them. Review the generated pull requests, contributors, and full-changelog link after the release is created; the first release may include the repository's initial history. You can edit the release notes on GitHub afterward.

## Recovering from a failed release

For a transient build, image-publishing, or release-creation failure, rerun the failed workflow jobs from **Actions**. If only release creation fails, the images may already exist; rerunning that failed job does not need to rebuild them.

Version/tag validation errors stop the workflow before builds, registry writes, or GitHub Release creation. Correct and commit the version files, then push a new matching version tag at the corrected revision. Rerunning the old tag still uses the old files; do not expect a later merge into `main` to change that release's source.

The release-creation job does not overwrite an existing GitHub Release. If a release already exists for the tag, inspect it before rerunning; do not delete or move published tags to retry.
