---
name: release
description: Releases deps-finder to npm and GitHub. Use when cutting a version, when the Release workflow fails, when checking whether a version is live, or when an old version must be deprecated.
---

# Releasing deps-finder

A release is a tag on `main`. Pushing the tag runs `.github/workflows/release.yml`, which checks the tag against `package.json`, validates, builds, publishes to npm, and creates the GitHub Release. Steps 1–3 and 5 are here because skipping them cost a release before; step 4 checks what CI cannot.

1. **Release PR first.** Bump `version` in `package.json`, add the `CHANGELOG.md` section, and move `SECURITY.md`'s supported line on a minor or major bump. The tag must name a commit already on `main`, so the PR merges before the tag exists.
2. **Tag the merged commit and push only the tag.** The workflow stops on a tag that differs from `package.json#version`. On the first release after the one-time setup below, ask the owner whether that setup is done before pushing the tag: without it the publish fails.
3. **Wait for the run to finish before deciding whether the version is live.** A check made while the job still runs reads as a failure that is not one. Read the registry past the local cache (`npm view … --prefer-online`), since a cached answer can predate the publish.
4. **Check what a user gets.** Run the Fresh install workflow by hand once the version is live. CI installs from `bun.lock`; that workflow installs from the registry with no lockfile, the way 1.0.1 broke.
5. **Deprecate a broken version only on the owner's word.** A deprecation is shown to every user who installs it. Its message names what fails and the version to move to.

## When publish fails

- `E404` on the publish `PUT` means npm refused the credential, not that the package is missing. Publishing uses npm trusted publishing (OIDC): check that the trusted publisher on npmjs.com names this repository and `release.yml`, and that the job still has `id-token: write`.
- `E403` "cannot publish over" means the credential worked and that version is already on npm.
- After fixing the cause, rerun the failed run instead of moving the tag: the tag already names the right commit.

## One-time setup (owner)

Trusted publishing needs a trusted publisher on npmjs.com for this package (user, repository, workflow file `release.yml`). After one release has gone through it, the `NPM_TOKEN` repository secret is no longer read and can be deleted, and the package's publishing access can disallow tokens.

GitHub disables scheduled workflows in a public repository after 60 days without repository activity, so the weekly Fresh install run stops in exactly the quiet stretch it watches. When the Actions tab shows it disabled, enable it again (`gh workflow enable fresh-install.yml`).
