# 1. Table of contents

- [1. Table of contents](#1-table-of-contents)
- [2. Updating dependencies](#2-updating-dependencies)
- [3. Contributing and reviewing PRs](#3-contributing-and-reviewing-prs)
  - [3.1. Prerequisites](#31-prerequisites)
  - [3.2. Making changes on your branch](#32-making-changes-on-your-branch)
  - [3.3. Continuous integration](#33-continuous-integration)
  - [3.4. Pushing / committing](#34-pushing--committing)
  - [3.5. Role as a PR reviewer](#35-role-as-a-pr-reviewer)
- [4. Syncing commits from upstream](#4-syncing-commits-from-upstream)
  - [4.1. Pulling SVN revisions](#41-pulling-svn-revisions)
  - [4.2. Merging SVN commits to Staging](#42-merging-svn-commits-to-staging)
- [5. Updating documentation](#5-updating-documentation)
  - [5.1. Generating language files](#51-generating-language-files)
  - [5.2. Update copyright dates](#52-update-copyright-dates)
  - [5.3. Blog update (for releases)](#53-blog-update-for-releases)
- [6. Releasing a new version](#6-releasing-a-new-version)

# 2. Updating dependencies

- **PVS Studio**: [Linux .deb package](https://pvs-studio.com/en/pvs-studio/download-all/), [workflow](https://github.com/dosbox-staging/dosbox-staging/blob/main/.github/workflows/pvs-studio.yml), and [license details](https://github.com/dosbox-staging/dosbox-staging/settings/secrets/actions).
- **Coverity**: [Linux package](https://scan.coverity.com/download), [re-packaging steps](https://github.com/dosbox-staging/dosbox-staging/blob/main/.github/workflows/coverity.md), [workflow](https://github.com/dosbox-staging/dosbox-staging/blob/main/.github/workflows/coverity.yml), and [license details](https://github.com/dosbox-staging/dosbox-staging/settings/secrets/actions).
- Track and update source dependencies:
  - [mt32emu](https://github.com/munt/munt/releases) -> update [the wrap](https://github.com/mesonbuild/mt32emu) and [request and update](https://github.com/microsoft/vcpkg/issues/17069) in vcpkg.
  - [fluidsynth](https://github.com/FluidSynth/fluidsynth/releases) -> update [the wrap](https://github.com/mesonbuild/fluidsynth) and [request and update](https://github.com/microsoft/vcpkg/issues/18521) in vcpkg.
  - [dr_libs](https://github.com/mackron/dr_libs) in `src/libs/decoders` -> update dr_wav, dr_mp3, dr_flac (every couple months)
  - [stb_vorbis](https://github.com/nothings/stb/blob/main/stb_vorbis.c) in `src/libs/decoders` -> merge only new useful fixes individually, as our version has fixes and API changes needed for Staging.
  - [residfp](https://github.com/libsidplayfp/sidplayfp) in `src/libs/residfp` -> merge only new fixes, as our copy has many c++ warning cleanups that haven't been fixed upstream yet.

# 3. Contributing and reviewing PRs

## 3.1. Prerequisites

- Learn about the project's [goals](https://dosbox-staging.github.io/about/)
- Read the project's [Coding Style Guide](https://github.com/dosbox-staging/dosbox-staging/blob/main/CONTRIBUTING.md#coding-style)
- Read effective C++14/17 references [link]
- Create a GitHub account
- Fork the project on GitHub
- Make a branch for your change, named `<alias-or-initials>/<feature>-<version>` -> `kc/add-ps1-audio-1`
- Read [good-commit-message guide](https://chris.beams.io/posts/git-commit/)

## 3.2. Making changes on your branch

- If you'd like to help improve Staging (and join the maintenance team), then your work will ultimately become a pull request (PR) in need of review before merging.  Before diving into the code, please read [The (written) unwritten rules about PRs](https://www.atlassian.com/blog/git/written-unwritten-guide-pull-requests) which will maximize your use of time and maximize the chance of a successful PR.
- Separate types of changes into distinct commits: for example, normalizing function and variable names versus refactoring logic
- Each commit should compile
- Each commit should cover one cohesive change
- This approach ensures bugs and regressions can be isolated to a single commit using git-bisect
- Use `./scripts/format-commits.sh` to format commits as you go (manually adjust if readability is notably harmed)

## 3.3. Continuous integration

- When pushing to GitHub, inspect the CI results on the 'Actions' page
- New warnings or new analyzed bugs will block merges
- Some warnings are acceptable (MAYBE_UNUSED under Clang and deprecated string security warnings under VC2019), in these cases update the allowed warnings under `./github/workflow/*.yml`

## 3.4. Pushing / committing

- Push your branch and open a PR for review
- Address comments using [`fixup!`](https://blog.sebastian-daschner.com/entries/git-commit-fixup-autosquash) or squash changes
- Request one, ideally two reviewers (depending on availability)

## 3.5. Role as a PR reviewer

Some good reading:
- [The (written) unwritten rules about PRs](https://www.atlassian.com/blog/git/written-unwritten-guide-pull-requests)
- [5 Tips That'll Help You Become a Better Code Reviewer](https://www.themuse.com/advice/5-tips-become-better-code-reviewer)
- [PR Reviews Tips](https://thedeployguy.com/2020-04-19-pull-requests-tips/)

# 4. Syncing commits from upstream

## 4.1. Pulling SVN revisions

1. Checkout the `po/better-import-script` branch
1. `cd ./scripts/import-from-svn`
1. `./import-from-svn.sh`

    ``` text
     ...
     * [new tag]           svn/RELEASE_0_72                -> svn/RELEASE_0_72
     * [new tag]           svn/RELEASE_0_73                -> svn/RELEASE_0_73
     * [new tag]           svn/RELEASE_0_74                -> svn/RELEASE_0_74
     * [new tag]           svn/RELEASE_0_74_2              -> svn/RELEASE_0_74_2
     * [new tag]           v0.75.0                         -> v0.75.0
     * [new tag]           v0.75.0-pre                     -> v0.75.0-pre
     * [new tag]           v0.75.0-rc1                     -> v0.75.0-rc1
     * [new tag]           v0.75.1                         -> v0.75.1
     * [new tag]           v0.76.0                         -> v0.76.0
     * [new tag]           v0.76.0-alpha                   -> v0.76.0-alpha
     * [new tag]           v0.77.0-alpha                   -> v0.77.0-alpha
    Rebasing (22/74)
    
    Rewrite e1af839420cf0f607fc164139257117e0ec82ae3 (63/74) (1 seconds passed, remaining 0 predicted)    
    Ref 'refs/heads/svn/trunk' was rewritten
    
    Tip of svn/trunk in dosbox-git-svn-4459:
    
    1e7fd30c (HEAD -> svn/trunk, dosbox-staging/svn/trunk) Remove unused class template.
    
    Inspect new commits in dosbox-git-svn-4459 in detail.
    If the import looks good, invoke:
    
        $ git -C dosbox-git-svn-4459 push dosbox-staging svn/trunk:svn/trunk
    ```

**Sequential sanity check**

Before proceeding, confirm that the latest SVN commit number (4459 in the example above) is still sequential before the prior merged commits, without skips. An example without skips: `[4456, 4457, 4458, 4459]`. If there are no skips, then this is a "fast-import" scenario and you can skip to the procedure below.

If there are skips, ie: `[4456, 4459]`, then one of three things happened:

1. A commit was made, but it was done outside of the DOSBox project portion of the repo. For example, maybe a PHP script was updated inside the "web" project portion. If you confirm this is case, then this is a "fast-import" scenario and you can skip to the procedure below.

2. If the skip _can_ be attributed to a commit **inside** the project, for example due to an branch/tag/release (this can be assessed using `svn log -v https://svn.code.sf.net/p/dosbox/code-0/dosbox | less` or by browsing to https://sourceforge.net/p/dosbox/code-0/commit_browser)., New boundary commit IDs should be found after the new branch/tag/release, and those can be brought into the "fast-import" script. 

3.  If SVN's properties changed (TBD: add detail on how this is determined), then run the "full import" script instead. 

**Fast-import scenario**

**Context:** the script creates a new mini-repo subdirectory containing an `svn/trunk` branch with new commits.

1. `cd dosbox-git-svn-<revision>`, Inspect the commit(s).
1. `cd .. `
1. Perform the indicated push command, as provided by the import script.

## 4.2. Merging SVN commits to Staging

(After the new commit has been pushed per steps above)

1. `git fetch`
1. `git checkout svn/trunk`
1. `git reset --hard origin/svn/trunk`
1. `git checkout main`
1. `git checkout -b <your-initials>/merge-r<revision>`, example used in the follow)
    `git checkout -b kc/merge-4468`
1. `git merge svn/trunk`
1. Update the commit comment to be exactly: **"Merge 'svn/trunk' rREVISION"**


    After resolving conflicts (possibly adding new commits), use `gitk` to confirm the `svn/trunk` branch exists in parallel to Staging's main branch:

    ![gitk-showing-parallel-svn-trunk-branch](https://user-images.githubusercontent.com/1557255/141696552-9687829c-282b-412d-a686-8ee8a78180f5.png)

1. `git push -u origin kc/merge-4468`
1. Address any CI issues with new commits, and reconfirm svn/trunk still appears like in the screenshot.
1. `git checkout main`
1. `git reset --hard 6d49e2b492cb2978ca8c4220d703d7537d1c6465` <- where this is the last commit on `kc/merge-4468`
1. `gitk` (to confirm that everything's ok)
1. and if it's ok: `git push origin main`

# 5. Updating documentation

- readme.md
- build.md
- translation files in `contrib/translations`
- packaging.md [TBD]

## 5.1. Generating language files

See scripts in `contrib/translations`.

*FIX ME*: Currently the translation sources include an architecture hotkey #define "Cmd" (or "Ctrl") depending on the architecture.  For 0.78, update the `encode.sh` and generate these on the CI platform, so the resulting release files contain the translation files with the right platform-specific define being used.
 
- `encode.sh` should be run when [condition? - TBD]
- `update-en.sh` should be run when [condition? - TBD]

## 5.2 Update copyright dates

Staging stamps copyrights on files spanning the dates of actual changes: starting with creation to the last modification date.  We don't carte-blanche bump dates until the content has changes. See discussion: https://github.com/dosbox-staging/dosbox-staging/pull/1668#issuecomment-1126794872

In general, `scripts/update-copyright-date.sh` should be run before year-end to catch all files that were touched but author forgot to update the copyright line.

Before a release:
 - update the dates on any metadata files and "--version" messages, which inform about copyright of whole package or binary
 - run `scripts/update-copyright-date.sh` to update metadata and prepare for any releases in the incoming year

## 5.3. Blog update (for releases)

1. Confirm in-source-repo documentation is up-to-date (readme / build / etc..)
1. Cross-check dependency version changes (Meson/SDL/GCC/Clang/MT32/FluidSynth/etc..) against documentation (README.md, BUILD.md, PACKAGERS.md, Fedora build spec) 
1. Checkout staging's documentation IO repo: github.com/dosbox-staging/dosbox-staging.github.io
1. Checkout (or create) a new branch for the release (release, ie: `v0.76.0-release`)
1. Copy old release notes file to newly named MD file (ie: `./content/v0.76.0.md`)
1. Rounds up changes:
    - look through old PRs starting from prior release date through to current date
    - insert commands to round up contributors, SVN commits, and numeric stats from repo
1. Populate new release notes
1. Update the platform-specific download pages (`content/downloads/*/index.md`) with new links, sha256 sums, and old download links
1. **Note**: Don't merge the branch to `pages` until the release files are actually available

# 6. Releasing a new version

1. Test the tentative release for some weeks, update documentation, get translations finished up.
1. Create a new release branch off main `release/0.80.x` or backport fixes from `main` (if doing a maintenance release)
1. Update the blog's download URLs with the new release versions (above), but leave the `sha256 sums empty.
1. On the release branch, update all metadata on the branch: find them with: `git grep '0..80..0'`
    - Update the version in `src/winres.rc`
    - Add the new `<release>` to `contrib/linux/dosbox-staging.metainfo.xml` (date cannot be in the future!)
1. On the release branch, change the first instance of `--abbrev=4` (or 5) to `--abbrev=0` to keep the release artifact names free from the commit postfix.
1. On the release branch, create an annotated git-tag `git tag -a v0.80.0 -m "DOSBox Staging 0.80.0 release"` and push it: `git push origin v0.80.0`
1. Push the branch and check that the binaries are nicely name (when running them, inspect the console output)
1. Download and unpack the Linux, macOS, and Windows setup zips (which are unnecessarily zipped).
1. Run them and ensure the package shows the version tag without the commit behind it.
1. Re-zip the windows portable zip with a parent directory (because the zip doesn't contain a directory; look at the 0.79.1 release zip for an example)
1. Run `sha256sum` against all the tentative release packages, and update the blog's download sha checksums.
1. On GitHub, create a new release from the 'releases' area of github, using the existing tag, and drag the binaries onto the release.
1. Merge the github IO branch to `pages`, which will automatically update the blog with the new release post.