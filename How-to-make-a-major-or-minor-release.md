> [!IMPORTANT]
> Before releasing, ensure all milestone issues and PRs are complete, or bump milestones if needed.

Most of a release is now done by GitHub Actions: you dispatch a workflow, edit and merge the pull requests the bots open, and publish a draft. Each step below says what it triggers. For a patch release (`X.Y.Z` with `Z > 0`) see [[How to make a patch release]].

# Prep

## Automated updates

- [ ] Workflow-dispatch the [scheduled updates action](https://github.com/mne-tools/mne-python/actions/workflows/scheduled_updates.yml), then fix and merge the resulting PR.
- [ ] Workflow-dispatch the [contributor credit action](https://github.com/mne-tools/mne-python/actions/workflows/credit.yml), then fix and merge the resulting PR. It fills in `.mailmap` and `doc/changes/names.inc` so that everyone with a commit in the release has a linked name, which the changelog's author list needs.
- [ ] *Add missing authors (rarely needed).* Anyone who should be in the author list but did not (co)author a commit (e.g., someone who only contributed during review) needs an empty commit on `main`, because the author list is built from `git shortlog`:
  ```bash
  git commit --allow-empty --author="First Last <use.git.log.pipe.grep.name@to.find.email.com>" -m "Empty commit for credit"
  ```

Each contributor's own PR is now where names get settled: a check fails if the name their commits will be credited under has no `names.inc` link, and `mne-bot` asks authors of longer names whether their family name belongs in `compound_surnames` in `.extended_metadata.yaml`. Neither should need attention here, but a glance at new names in the credit PR does no harm.

## Choose the release highlights

- [ ] Go through the PRs merged since the last release and add the [`release-highlight` label](https://github.com/mne-tools/mne-python/pulls?q=is%3Apr+label%3Arelease-highlight) to the ones worth announcing (new readers, algorithms, and GUI features, changed or pending defaults, fixes for silently wrong results). Maintainers can add the label at any time, so most should have it already. The changelog entries of the labeled PRs become the announcement drafted below; dependency changes are included automatically and do not need the label. The [latest Changelog run on `main`](https://github.com/mne-tools/mne-python/actions/workflows/check_changelog.yml?query=branch%3Amain) shows the current draft in its summary.

## website repo (mne-tools/mne-tools.github.io)

- [ ] Versions more than four years old can be taken offline and archived as zips on the [`docs-archive` release of mne-data](https://github.com/mne-tools/mne-data/releases/tag/docs-archive), linked from https://mne.tools/dev/old_versions/. To retire `X.Y`, in the site clone:
  ```
  git archive --format=zip --prefix=X.Y/ -o mne-python-docs-X.Y.zip origin/main:X.Y
  gh release upload docs-archive mne-python-docs-X.Y.zip --repo mne-tools/mne-data
  python -m docstacks delete X.Y
  python -m docstacks retitle 0.20 "≤ X.Y ..." --push
  ```
  Then add the link to `doc/old_versions/index.rst`.

## Check the docs build

- [ ] Check the [dev docs](https://mne.tools/dev/) to make sure it looks OK, and check [CircleCI](https://circleci.com/gh/mne-tools/mne-python/tree/main) to make sure it was green on the latest scheduled run. If it wasn't or there are problems, fix them first.

# Cut the release

## Release prep PR

- [ ] Workflow-dispatch the [Release prep action](https://github.com/mne-tools/mne-python/actions/workflows/release_prep.yml) from `main`, choosing `minor` (the default) or `major`. It runs `tools/dev/finalize_changelog.py` and opens a PR titled "MAINT: Prepare vX.Y.0 [circle deploy]" containing:
  - `doc/changes/vX.Y.rst` (built by `towncrier`, with an `Authors` list marking first-timers with `+`) and the updated what's new toctree,
  - `doc/changes/announcements/vX.Y.0.md`, the announcement drafted from the `release-highlight` PRs,
  - `codemeta.json` and `CITATION.cff` for the new version.

  If the run fails because a commit author has no link in `doc/changes/names.inc`, add the `.mailmap` line it prints to `main` (via a PR) and dispatch again. To redo a prep, delete the `bot/release-prep-vX.Y.0` branch first: a second run will not overwrite it.
- [ ] Edit `doc/changes/announcements/vX.Y.0.md` in that PR: reorder and trim the highlights, merge related entries into themes, rewrite anything that reads like a changelog entry, drop empty sections, and include the update from the steering council.
- [ ] :sparkles: Squash-merge the PR, **keeping `[circle deploy]` in the title** and without `[skip actions]` or `[ci skip]`. The push to `main` makes the `draft-release` job of the [Build workflow](https://github.com/mne-tools/mne-python/actions/workflows/release.yml) create a draft GitHub release `vX.Y.0` targeting that commit, with the announcement as its description.

## Publish

- [ ] Review the [draft release](https://github.com/mne-tools/mne-python/releases) and publish it. Publishing creates the tag and automatically:
  - uploads to PyPI, then opens an issue titled "@conda-forge-admin, please update version" on [conda-forge/mne-feedstock](https://github.com/conda-forge/mne-feedstock/issues) as `mne-bot`,
  - creates `maint/X.Y` with `version = "X.Y.0"` in `pyproject.toml` and a `[circle deploy]` commit, which builds the `X.Y/` docs and makes them the stable website,
  - points the [`backport-candidate` label](https://github.com/mne-tools/mne-python/issues/labels) at `maint/X.Y`,
  - removes `.circleci/config.yml` from the previous `maint` branch so it stops building nightly (a later patch release of that series can restore it with `git checkout main -- .circleci/config.yml`),
  - opens a PR to `main` titled "MAINT: Restore dev.rst after vX.Y.0 [circle deploy]".
- [ ] :sparkles: Squash-merge the "Restore dev.rst" PR, keeping `[circle deploy]` in the title.

## Package for Conda

- [ ] The conda-forge bot answers the issue above with a version-bump PR on the feedstock. Check that the PR appeared, then review and merge it: at a minimum `version` and `sha256` in `recipe/meta.yaml` are updated automatically, but minimum dependency changes must be edited in by hand (e.g. [this PR](https://github.com/conda-forge/mne-feedstock/pull/105)). If no issue was opened (e.g. the bot token expired), open it manually with that exact title.

## Update MNE Installers

- [ ] In [mne-tools/mne-installers](https://github.com/mne-tools/mne-installers), merge the version-bump PR that `mne-bot` opens. It appears within 3 hours of the new version being installable from conda-forge, so the feedstock PR has to be merged first; to skip the wait, workflow-dispatch the ["MNE-Python release bump" action](https://github.com/mne-tools/mne-installers/actions/workflows/bump_mne.yml).
- [ ] Once the build on `main` of mne-installers is green, publish the draft installer release it created, with "Set as the latest release" ticked. The download buttons on the website point at the latest release, so nothing needs editing in `doc/install/installers.rst`.

# After the release

## Check the website

- [ ] Check that https://mne.tools/stable/ is the new version and the switcher dropdown on both `stable` and an old version (e.g. https://mne.tools/1.11/) lists `X.Y (stable)`. The CircleCI deploy job validates the switcher manifest against the deployed site itself. To also check the live URLs by hand (the ignored `0.20` entry is the "≤ X.Y ..." link to the archived versions page, not a deployed version):
  ```console
  $ pip install "docstacks @ git+https://github.com/larsoner/docstacks@$(grep -o 'docstacks@[0-9a-f]*' .circleci/config.yml | cut -d@ -f2)"
  $ python -m docstacks validate https://mne.tools/versions.json --check-urls --check-match --ignore 0.20
  ```

## Announce the release

- [ ] Add a post in the Announcements category on [Discourse](https://mne.discourse.group) with the text of `doc/changes/announcements/vX.Y.0.md`. After posting, close it (so no replies allowed), then pin it globally.
- [ ] Unpin the previous release announcement on Discourse.

## Close milestone

- [ ] https://github.com/mne-tools/mne-python/milestones

## Do all the deprecations

- [ ] Find all the deprecations that are slated to be removed in the now-current dev version, and open a PR to remove them with something like `make -C tools/dev dep`, which will `git grep` deprecation and `FutureWarning`-related things for you.

# If the automation fails

Each automated step can be done by hand:

- **Release prep:** on a branch off `main`, run `python tools/dev/finalize_changelog.py X.Y.0` (needs `pip install pygithub towncrier git+https://github.com/mne-tools/mne-tools` and [`pandoc`](https://pandoc.org/installing.html) on the `PATH`; set `GITHUB_TOKEN` if you hit the anonymous GitHub API rate limit) and open a PR with `[circle deploy]` in the title.
- **Draft release:** use the GitHub "Releases" feature with `vX.Y.0` as the tag and title, the release prep commit on `main` as the target, and the announcement as the description.
- **`maint/X.Y`:** create it from the tag, change `dynamic = ["version"]` to `version = "X.Y.0"` in `pyproject.toml`, and push with `[circle deploy]` in the commit message. Then on the previous branch: `git rm .circleci/config.yml && git commit -m "Retire CircleCI on maint/X.W [ci skip]"`.
- **Restore dev.rst:** `cp doc/changes/dev.rst.template doc/changes/dev.rst`, add `../changes/dev.rst` back to the `toctree::` in `doc/development/whats_new.rst`, and merge with `[circle deploy]`.

# stuff we no longer do

<details>

## package for Debian

- [ ] *Check out the repo.*
  ```bash
  # make sure your ssh key + ssh config is configured for the remote repo, then:
  git clone ssh://git.debian.org/git/debian-med/python-mne.git
  cd python-mne
  uscan --verbose --force-download
  git import-orig --pristine-tar ../mne-python_XXX.orig.tar.gz
  dch -i  # update changelog + eventually copyright is need files added
  ```
- [ ] *Remove previous builds if they exist.*
  ```bash
  rm -r build
  rm mne/html/bootstrap.min.js
  rm debian/python-mne*
  rm -r debian/python-mne
  ```
- [ ] *Build the package.* `git-buildpackage --git-verbose --git-ignore-new -uc -us --git-tag`
- [ ] *If the build fails:* make modifications, commit the patch and try building again: `dpkg-source --commit`
- [ ] *Check conformity to debian build rules.*
  ```bash
  lintian -i python-mne*.changes
  cme fix dpkg-copyright  # check formatting of copyright file
  ```
- [ ] *Commit the release.* `git push`

</details>
