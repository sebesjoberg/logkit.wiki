Releases are automated in CI. A maintainer starts one from the Actions tab; nothing is published from a laptop.

## Steps

1. In the Actions tab, run **Prepare release** and pick `patch`, `minor` or `major`. It raises the version on a
   branch `release/vX.Y.Z`, opens a pull request `Release vX.Y.Z` with the notes since the previous release, and
   starts the `build` check on it.
2. Review and merge the pull request.
3. The merge changes `package.json` on `main`, which starts the **Release** workflow. It reads the version from
   `package.json`, runs the checks, publishes to npm with trusted publishing, tags the merged commit `vX.Y.Z` and
   creates the GitHub release. A step that is already done is skipped, so a run that finds nothing to do does
   nothing.
4. Release can also be run by hand from the Actions tab. It publishes and tags only from `main`; with `dry_run`
   it runs the checks only.

To prepare a release without the first workflow, run `npm version <patch|minor|major> --no-git-tag-version` on a
branch and open the pull request yourself.

## Versioning

Versions follow [Semantic Versioning](https://semver.org/). While the version is `0.x`, a breaking change raises the minor and
everything else the patch. From 1.0, a breaking change raises the major, a feature the minor and a fix the patch.

## One-time setup

- In the repository's Actions settings, allow GitHub Actions to create pull requests. Prepare release opens its
  pull request with the workflow token.
- On npmjs.com, add a trusted publisher to the package: GitHub Actions, repository `sebesjoberg/logkit`, workflow
  `release.yml`, no environment.
