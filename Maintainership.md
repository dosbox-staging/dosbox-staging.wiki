# Maintenance and Release Notes

work-in-progress (rough notes right now)

## Ongoing Maintenance / Project Health
 - PVS Studio version and license
 - Coverty package updates (roughly one a year)
 - Track and update source dependencies
   - mt32emu -> update the wrap and request vspkg to stay in-sync
   - fluidsynth -> update the wrap and request vspkg to stay in-sync 
   - dr_libs -> update dr_wav, dr_mp3, dr_flac (every couple months)
   - stb_vorbis -> merge only new useful fixes individually (our copy has fixes and API changes needed for Staging)
   - residfp -> merge only new fixes (if possible, our copy has c++ warning cleanups)

## Contributing

### Prerequisites
 - Learn about the [project's goals](https://dosbox-staging.github.io/about/)
 - Read our coding style guide [link]
 - Read effective c++14/17 references [link]
 - Create a GitHub account
 - Fork the project on GitHub
 - Make a branch for your change, named `<alias-or-initials>/<feature>-<version>` -> `kc/add-ps1-audio-1`
 - Read good-commit-message guide [link]

### Making changes on your branch
 - Separate types of changes into distinct commits: for example, normalizing function and variable names versus refactoring logic
 - Each commit should compile
 - Each commit should cover one cohesive change
 - This approach ensures bugs and regressions can be isolated to a single commit using git-bisect
 - Use ./scripts/format-commits.sh to format commits as you go (manually adjust if readability is notably harmed)

### Continuous Integration
 - When pushing to GitHub, inspect the CI results on the 'Actions' page
 - New warnings or new analyzed bugs will block merges
 - Some warnings are acceptable (MAYBE_UNUSED under Clang and deprecated string security warnings under VC2019), in these cases update the allowed warnings under ./github/workflow/*.yml 

### Pushing / Committing
 - Push your branch and open a PR for review
 - Address comments using `fixup!` commits or squash changes
 - Request one, ideally two reviewers

### Review
 - insert tips for reviewers

## Syncing from upstream

### Pulling SVN revisions

Note: this currently can only be run by one committer ID. It won't work for now. 

1. Checkout the `po/better-import-script` branch
1. `cd ./scripts/import-from-svn`
1. `./import-from-svn.sh`
1. `cd dosbox-git-svn-r<rev-number>`, this is a new mini-repo with only a `svn/trunk` branch
1. Inspect the commits, then perform the indicated push from the import script.

### Merging SVN commits to Staging
(After the new commit has been pushed per steps above)
1. `git checkout svn/trunk`
1. `git reset --hard origin/svn/trunk`
1. `git checkout master`
1. `git checkout -b kc/merge-revnumber`
1. `git merge svn/trunk`
    - resolve any conflicts
    - save and name the commit `Merge 'svn/trunk' rNUMBER`
    - use `gitk` to confirm the SVN branch exists in parallel to Staging's main branch
1. Push the branch upstream [TBD get commands]
1. Merge the change to master [TBD get commands]
1. [maybe switch to master branch.. TBD get command]
1. `git reset --hard <latest-commit-from-svn`

## Updating Documentation
 - readme.md
 - build.md
 - translation files in ./contrib
 - packaging.md [TBD]

## Generating Language Files

TBD

## Preparing for a Release

### Documentation updates
1. Confirm in-source-repo documentation is up-to-date (readme / build / etc..)
1. Checkout staging's IO repo
1. Create new release branch (v0.76.0-release)
1. Copy old release notes file to newly named MD file (ie: `./content/v0.76.0-release-notes.md`
1. Rounds up changes: 
    - look through old PRs starting from prior release date through to current date
    - insert commands to round up contributors, SVN commits, and numeric stats from repo
1. Populate new release notes
1. Udate links to new binaries [md files TBD]
1. Note: Don't merge the branch to `pages` until the release files are actually available

### Release Process
1. Wait until after Sunday GMT, then generate a build for testing (GitHub's CI VM's rollover weekly)
1. Test the builds for the week and make fixes if needed.
1. Update version strings in some hardcoded files, find them with: `git grep 'v0.76.0'`
1. Add new `<release>` tag in `metainfo.xml`
1. Create an annotated git-tag`  example: `v0.76.0`
1. Create a release branch with updated window artifact names [exact filename TBD]
1. Sanity-check the binaries generated from the release branch
1. Create a new release from the 'releases' area of github, using the previously created tag and the generated binaries from the release branch
1. Merge the github IO branch to `pages`, which will automatically update the blog with the new release post.

### Notify repository maintainer groups (optional)
 - list of maintainers (TBD)
