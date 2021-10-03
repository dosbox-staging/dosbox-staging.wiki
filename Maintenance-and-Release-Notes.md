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

- **PVS Studio**: [Linux .deb package](https://pvs-studio.com/en/pvs-studio/download-all/), [workflow](https://github.com/dosbox-staging/dosbox-staging/blob/master/.github/workflows/pvs-studio.yml), and [license details](https://github.com/dosbox-staging/dosbox-staging/settings/secrets/actions).
- **Coverity**: [Linux package](https://scan.coverity.com/download), [re-packaging steps](https://github.com/dosbox-staging/dosbox-staging/blob/master/.github/workflows/coverity.md), [workflow](https://github.com/dosbox-staging/dosbox-staging/blob/master/.github/workflows/coverity.yml), and [license details](https://github.com/dosbox-staging/dosbox-staging/settings/secrets/actions).
- Track and update source dependencies:
  - [mt32emu](https://github.com/munt/munt/releases) -> update [the wrap](https://github.com/mesonbuild/mt32emu) and [request and update](https://github.com/microsoft/vcpkg/issues/17069) in vcpkg.
  - [fluidsynth](https://github.com/FluidSynth/fluidsynth/releases) -> update [the wrap](https://github.com/mesonbuild/fluidsynth) and [request and update](https://github.com/microsoft/vcpkg/issues/18521) in vcpkg.
  - [dr_libs](https://github.com/mackron/dr_libs) in `src/libs/decoders` -> update dr_wav, dr_mp3, dr_flac (every couple months)
  - [stb_vorbis](https://github.com/nothings/stb/blob/master/stb_vorbis.c) in `src/libs/decoders` -> merge only new useful fixes individually, as our version has fixes and API changes needed for Staging.
  - [residfp](https://github.com/libsidplayfp/sidplayfp) in `src/libs/residfp` -> merge only new fixes, as our copy has many c++ warning cleanups that haven't been fixed upstream yet.

# 3. Contributing and Reviewing PRs

## 3.1. Prerequisites

- Learn about the project's [goals](https://dosbox-staging.github.io/about/)
- Read the project's [Coding Style Guide](https://github.com/dosbox-staging/dosbox-staging/blob/master/CONTRIBUTING.md#coding-style)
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

## 3.3. Continuous Integration

- When pushing to GitHub, inspect the CI results on the 'Actions' page
- New warnings or new analyzed bugs will block merges
- Some warnings are acceptable (MAYBE_UNUSED under Clang and deprecated string security warnings under VC2019), in these cases update the allowed warnings under `./github/workflow/*.yml`

## 3.4. Pushing / Committing

- Push your branch and open a PR for review
- Address comments using [`fixup!`](https://blog.sebastian-daschner.com/entries/git-commit-fixup-autosquash) or squash changes
- Request one, ideally two reviewers (depending on availability)

## 3.5. Role as a PR Reviewer

Some good reading:
- [The (written) unwritten rules about PRs](https://www.atlassian.com/blog/git/written-unwritten-guide-pull-requests)
- [5 Tips That'll Help You Become a Better Code Reviewer](https://www.themuse.com/advice/5-tips-become-better-code-reviewer)
- [PR Reviews Tips](https://thedeployguy.com/2020-04-19-pull-requests-tips/)

# 4. Syncing Commits From Upstream

## 4.1. Pulling SVN Revisions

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

**Sequential Sanity Check**

Before proceeding, confirm that the latest SVN commit number (4459 in the example above) is still sequential before the prior merged commits, without skips. An example without skips: `[4456, 4457, 4458, 4459]`. If there are no skips, then this is a "fast-import" scenario and you can skip to the procedure below.

If there are skips, ie: `[4456, 4459]`, then one of three things happened:

1. A commit was made, but it was done outside of the DOSBox project portion of the repo. For example, maybe a PHP script was updated inside the "web" project portion. If you confirm this is case, then this is a "fast-import" scenario and you can skip to the procedure below.

2. If the skip _can_ be attributed to a commit **inside** the project, for example due to an branch/tag/release (this can be assessed using `svn log -v https://svn.code.sf.net/p/dosbox/code-0/dosbox | less` or by browsing to https://sourceforge.net/p/dosbox/code-0/commit_browser)., New boundary commit IDs should be found after the new branch/tag/release, and those can be brought into the "fast-import" script. 

3.  If SVN's properties changed (TBD: add detail on how this is determined), then run the "full import" script instead. 

**Fast-import Scenario**

**Context:** the script creates a new mini-repo subdirectory containing an `svn/trunk` branch with new commits.

1. `cd dosbox-git-svn-<revision>`
1. Inspect the commits, then perform the indicated push command, as provided by the import script.

## 4.2. Merging SVN commits to Staging

(After the new commit has been pushed per steps above)

1. `git checkout svn/trunk`
1. `git reset --hard origin/svn/trunk`
1. `git checkout master`
1. `git checkout -b <your-initials>/merge-r<revision>`
1. `git merge svn/trunk`
    - resolve any conflicts
    - save and name the commit `Merge 'svn/trunk' r<revision>`
    - use `gitk` to confirm the `svn/trunk` branch exists in parallel to Staging's main branch
      ![gitk-showing-parallel-svn-trunk-branch](https://user-images.githubusercontent.com/1557255/123679575-7d5e6200-d7fc-11eb-86a2-446aaec45f2c.png)
        
      **Note:** :warning: the merged branch in the screenshot is missing the `r<revision>` notation. Please replace this screenshot with a better after merging r4460_
1. Build and test
1. `git push -u origin <your-initials>/merge-r<revision>`
1. Address any CI issues with new commits
1. `git checkout master`
1. `git reset --hard <commit-id-merge-commit above>`
1. `git push origin master`
    ``` text
    Total 0 (delta 0), reused 0 (delta 0), pack-reused 0
    To github.com:dosbox-staging/dosbox-staging
       df687daa..6d49e2b4  master -> master
    ```

# 5. Updating Documentation

- readme.md
- build.md
- translation files in `contrib/translations`
- packaging.md [TBD]

## 5.1. Generating Language Files

See scripts in `contrib/translations`.

*FIX ME*: Currently the translation sources include an architecture hotkey #define "Cmd" (or "Ctrl") depending on the architecture.  For 0.78, update the `encode.sh` and generate these on the CI platform, so the resulting release files contain the translation files with the right platform-specific define being used.
 
- `encode.sh` should be run when [condition? - TBD]
- `update-en.sh` should be run when [condition? - TBD]

## 5.2. Blog Update (for releases)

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

# 6. Releasing a New Version

1. Confirm documentation is up-to-date (above)
2. Wait until after Sunday GMT, then generate a build for testing (GitHub's CI VM's rollover weekly)
3. Test the builds for the week and make fixes if needed.
4. Create an annotated git-tag on the master branch `git tag -a v0.77.0 -m "DOSBox Staging 0.77.0 release"` and push it: `git push origin v0.77.0`
5. Create a release branch `release/0.77.x`
6. Update version strings in some hardcoded files, find them with: `git grep '0..77..0'`
    - Update version in `src/winres.rc`
7. Add a new `<release>` tag in `metainfo.xml`
8. On the release branch, change the first instance of `--abbrev=4` (or 5) to `--abbrev=0` to keep the release artifact names free from the commit postfix.
9. Push the branch and check that the binaries are nicely name (when running them, inspect the console output)
10. Download and unpack the Linux and macOS binaries (which are unecessarily zipped).
11. On GitHub, create a new release from the 'releases' area of github, using the existing tag, and drag the binaries onto the release.
12. Merge the github IO branch to `pages`, which will automatically update the blog with the new release post.