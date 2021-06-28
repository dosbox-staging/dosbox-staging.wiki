# 1. Table of Contents

- [1. Table of Contents](#1-table-of-contents)
- [2. Updating Dependencies](#2-updating-dependencies)
- [3. Contributing and Reviewing PRs](#3-contributing-and-reviewing-prs)
  - [3.1. Prerequisites](#31-prerequisites)
  - [3.2. Making changes on your branch](#32-making-changes-on-your-branch)
  - [3.3. Continuous Integration](#33-continuous-integration)
  - [3.4. Pushing / Committing](#34-pushing--committing)
  - [3.5. Role as a PR Reviewer](#35-role-as-a-pr-reviewer)
- [4. Syncing Commits From Upstream](#4-syncing-commits-from-upstream)
  - [4.1. Pulling SVN Revisions](#41-pulling-svn-revisions)
  - [4.2. Merging SVN commits to Staging](#42-merging-svn-commits-to-staging)
- [5. Updating Documentation](#5-updating-documentation)
  - [5.1. Generating Language Files](#51-generating-language-files)
  - [5.2. Blog Update (for releases)](#52-blog-update-for-releases)
- [6. Releasing a New Version](#6-releasing-a-new-version)

# 2. Updating Dependencies

- PVS Studio: [Linux .deb package](https://pvs-studio.com/en/pvs-studio/download-all/), [workflow](https://github.com/dosbox-staging/dosbox-staging/blob/master/.github/workflows/pvs-studio.yml), and [license details](https://github.com/dosbox-staging/dosbox-staging/settings/secrets/actions)
- Coverity: [Linux package](https://scan.coverity.com/download), [re-packaging steps](https://github.com/dosbox-staging/dosbox-staging/blob/master/.github/workflows/coverity.md), [workflow](https://github.com/dosbox-staging/dosbox-staging/blob/master/.github/workflows/coverity.yml), and [license details](https://github.com/dosbox-staging/dosbox-staging/settings/secrets/actions).
- Track and update source dependencies:
  - [mt32emu](https://github.com/munt/munt/releases) -> update [the wrap](https://github.com/mesonbuild/mt32emu) and [request and update](https://github.com/microsoft/vcpkg/issues/17069) in vcpkg.
  - [fluidsynth](https://github.com/FluidSynth/fluidsynth/releases) -> update [the wrap](https://github.com/mesonbuild/fluidsynth) and [request and update](https://github.com/microsoft/vcpkg/issues/18521) in vcpkg.
  - [dr_libs](https://github.com/mackron/dr_libs) in `src/libs/decoders` -> update dr_wav, dr_mp3, dr_flac (every couple months)
  - [stb_vorbis](https://github.com/nothings/stb/blob/master/stb_vorbis.c) in `src/libs/decoders` -> merge only new useful fixes individually, as our version has fixes and API changes needed for Staging.
  - [residfp](https://github.com/libsidplayfp/sidplayfp) in `src/libs/residfp` -> merge only new fixes, as our copy has many c++ warning cleanups that haven't been fixed upstream yet.

# 3. Contributing and Reviewing PRs

## 3.1. Prerequisites

- Learn about the [project's goals](https://dosbox-staging.github.io/about/)
- Read our c++ [style guide](https://github.com/dosbox-staging/dosbox-staging/blob/master/CONTRIBUTING.md#coding-style)
- Read effective c++14/17 references [link]
- Create a GitHub account
- Fork the project on GitHub
- Make a branch for your change, named `<alias-or-initials>/<feature>-<version>` -> `kc/add-ps1-audio-1`
- Read [good-commit-message guide](https://chris.beams.io/posts/git-commit/)

## 3.2. Making changes on your branch

- Separate types of changes into distinct commits: for example, normalizing function and variable names versus refactoring logic
- Each commit should compile
- Each commit should cover one cohesive change
- This approach ensures bugs and regressions can be isolated to a single commit using git-bisect
- Use `./scripts/format-commits.sh` to format commits as you go (manually adjust if readability is notably harmed)

## 3.3. Continuous Integration

- When pushing to GitHub, inspect the CI results on the 'Actions' page
- New warnings or new analyzed bugs will block merges
- Some warnings are acceptable (MAYBE_UNUSED under Clang and deprecated string security warnings under VC2019), in these cases update the allowed warnings under `./github/workflow/*.yml`

## 3.4. Pushing / Committing

- Push your branch and open a PR for review
- Address comments using [`fixup!`](https://blog.sebastian-daschner.com/entries/git-commit-fixup-autosquash) or squash changes
- Request one, ideally two reviewers (depending on availability)

## 3.5. Role as a PR Reviewer

- insert tips

# 4. Syncing Commits From Upstream

## 4.1. Pulling SVN Revisions

**Note:** the import script currently supports one committer ID.  Contact @dreamer when the next upstream commit is created (so he can perform the import or can help update the script to allow other maintainers to perform the import).

1. Checkout the `po/better-import-script` branch
1. `cd ./scripts/import-from-svn`
1. `./import-from-svn.sh`
    This script creates a new mini-repo subdirectory containing an `svn/trunk` branch with new commits.
1. `cd dosbox-git-svn-r<revision>`,
1. Inspect the commits, then perform the indicated push command, as provided by the import script.

## 4.2. Merging SVN commits to Staging

(After the new commit has been pushed per steps above)

1. `git checkout svn/trunk`
1. `git reset --hard origin/svn/trunk`
1. `git checkout master`
1. `git checkout -b kc/merge-r<revision>`
1. `git merge svn/trunk`
    - resolve any conflicts
    - save and name the commit `Merge 'svn/trunk' r<revision>`
    - use `gitk` to confirm the SVN branch exists in parallel to Staging's main branch
1. Build and test
1. Push the branch upstream
1. Address any CI issues with new commits
1. `git checkout master`
1. `git reset --hard <commit-id-merge-commit above>`
1. `git push origin master`

# 5. Updating Documentation

- readme.md
- build.md
- translation files in `contrib/translations`
- packaging.md [TBD]

## 5.1. Generating Language Files

See scripts in ``contrib/translations`.

- `encode.sh` should be run when [condition? - TBD]
- `update-en.sh` should be run when [condition? - TBD]

## 5.2. Blog Update (for releases)

1. Confirm in-source-repo documentation is up-to-date (readme / build / etc..)
1. Checkout staging's IO repo
1. Create new branch (release, ie: `v0.76.0-release`)
1. Copy old release notes file to newly named MD file (ie: `./content/v0.76.0-release-notes.md`)
1. Rounds up changes:
    - look through old PRs starting from prior release date through to current date
    - insert commands to round up contributors, SVN commits, and numeric stats from repo
1. Populate new release notes
1. Udate links to new binaries [md files TBD]
1. Note: Don't merge the branch to `pages` until the release files are actually available

# 6. Releasing a New Version

1. Confirm documentation is up-to-date (above)
2. Wait until after Sunday GMT, then generate a build for testing (GitHub's CI VM's rollover weekly)
3. Test the builds for the week and make fixes if needed.
4. Update version strings in some hardcoded files, find them with: `git grep 'v0.76.0'`
5. Add new `<release>` tag in `metainfo.xml`
6. Create an annotated git-tag`example:`v0.76.0`
7. Create a release branch with updated window artifact names [exact filename TBD]
8. Sanity-check the binaries generated from the release branch
9. Create a new release from the 'releases' area of github, using the previously created tag and the generated binaries from the release branch
10. Merge the github IO branch to `pages`, which will automatically update the blog with the new release post.
