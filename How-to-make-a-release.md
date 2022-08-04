# How to make a new MNE-Python release

## update pinned website theme commit

[Detailed instructions here](https://github.com/mne-tools/mne-python/issues/10977) but the basic steps are:

- [ ] Using an editable install of [the website theme](https://github.com/pydata/pydata-sphinx-theme), build docs locally against current `HEAD` of the theme, and find the newest commit that still looks good with our site
- [ ] update the website theme pin in our `requirements_doc.txt`.

## fix milestone issues / pending PRs.

- [ ] Fix other [milestone issues and PRs](https://github.com/mne-tools/mne-python/milestones).
- [ ] Check [dev-docs build](https://mne-tools.github.io/dev/) to make sure they look OK, and check [CircleCI](https://circleci.com/gh/mne-tools/mne-python/tree/main) to make sure the most recent build was green. **NOTE:** If any PRs were merged since the most recent overnight run of `build-dev-docs`, you may need to run a `[circle deploy]` to get the docs up-to-date with the desired state of the code at release time.

## update website repo (mne-tools/mne-tools.github.io)

- [ ] *Squash all website commits since the last release.* Probably easiest just to [browse the commit history](https://github.com/mne-tools/mne-tools.github.io/commits/main) and find the most recent pair of commits of the form "Archive X.V" and "X.W squash", and squash everything after them:
  ```bash
  git reset --soft 3c7b371fc5  # find the appropriate hash
  git commit -am "X.Y Squash"
  git push origin main -f
  ```
- [ ] Manually archive the current version and link the new version to stable (see [this example PR](https://github.com/mne-tools/mne-tools.github.io/pull/13)): 
  ```bash
  cp -a stable X.W  # the previous stable version
  git add X.W/*
  git commit -am "Archive X.W"
  git push origin main
  ```

## update changelog

- [ ] *Generate author list.* **NOTE:** there is a version number in this command, be sure to update it:
  ```bash
  git shortlog -s --group=author --group=trailer:co-authored-by HEAD...v0.21.0 | sed "s/^ *[0-9]* *\t*/* /"
  ```
  Using the `--group` option in `git shortlog` is important to capture "co-authored-by", and requires git 2.29+ (if your git is older than that, there is [an official git PPA for debian-like systems](https://git-scm.com/download/linux)).

- [ ] *Add missing authors.* Add anyone missing from the author list (e.g., first-time contributors who did not (co)author any commits but contributed during review/iteration). **NOTE:** make sure things are clean / not in process before doing this:
  ```bash
  git commit --allow-empty --author="First last <use.git.log.pipe.grep.name@to.find.email.com>" -m "Empty commit for credit"
  ```
- [ ] *Ensure full names for all authors.* If there are authors without full names, check if they already exist in `doc/changes/names.inc`; if so, update `.mailmap` to map their full name to their alias. If they're not yet in `doc/changes/names.inc`, use the `--email` option in the `git shortlog` command above to get their email address and ping them to ask if they want to provide a full name and URL; when they do, update `.mailmap` and `doc/changes/names.inc`.
- [ ] *Deduplicate authors.* Check the list for duplicate names (e.g., Alex Gramfort and Alexandre Gramfort) and deduplicate by adding more `.mailmap` entries.
- [ ] *Add "authors" section to `doc/changes/latest.inc`.* Rerun the `git shortlog` command above to generate the final list. Look at previous files (e.g., `doc/changes/1.0.inc`) for formatting example. Run make codespell and add any violating names to `ignore_words.txt`.
- [ ] *Highlight new contributors.* Manually add `+` symbols next to new contributors in the list, and make sure their entries are properly formatted. Some users will not be associated with a given pull request / have a `:newcontrib:` entry -- `git grep <name>` can tell you if it's their first time contributing.
- [ ] *Update changelog title and shortcut.* At the top of `doc/changes/latest.inc` Change "Current" to "Version X.Y.Z (YYYY-MM-DD)", replacing X.Y.Z with the release version being prepared, and YYYY-MM-DD with the release date. Also change `.. _current::` to `.. _changes_X_Y_Z:`.
- [ ] *Rename changelog file.* `git mv doc/changes/latest.inc doc/changes/X.Y.inc`
- [ ] Update `doc/whats_new.rst` to point to `X.Y.inc` instead of `latest.inc`

## update the version string

- [ ] In mne-python, update `doc/_static/versions.json` to add an entry and updated stable/devel.
- [ ] Update the supported version table in `SECURITY.md`
- [ ] In `_version.py` change `X.Y.dev0` to `X.Y.0`
- [ ] In `.circleci/config.yml` bump the version in "maint/X.Y"
- [ ] In `tools/circleci_download.sh` bump the version in `"$CIRCLE_BRANCH" == "maint/X.Y"`

## update codemeta and citation info

- [ ] Edit `tools/generate_codemeta.py` to update the `compound_surnames` variable (if needed, based on new contributors from the changelog).
- [ ] Then run `cd tools/ && python generate_codemeta.py` to update the codemeta metadata and `CITATION.cff` files for this release, and stage them:
  ```bash
  git add codemeta.json CITATION.cff
  ```
- [ ] Manually update counts in `docs/cited.rst`

## commit and push

- [ ] Do one of these three things:
  - (*Preferred method*) If you have been committing along the way and have a PR open, make sure everything is pushed and the CIs are green, then squash-merge your PR.
  - If you have been committing along the way *only locally*, squash your commits and push to `upstream main`.
  - If you haven't made any commits yet, add and commit all the changes so far, and push to `upstream main`.

## make a release tag

- [ ] Use the GitHub feature "Releases" to make a new release. Use `vX.Y.Z` for all fields (version number, name, description), otherwise they get auto-populated with annoying things. The "target" of the release should be `main`.

## create new stable branch

- [ ] Create and check out a new branch `maint/X.Y`
- [ ] Edit `.circleci/config.yml` to change names "build_docs_main" to "build_docs_stable" ([example commit](https://github.com/mne-tools/mne-python/commit/cdab4766a78a462b57cb703fce6941a592a4ecbc)), and change the workflow name from "main" to "stable". Commit and push this change (`git push upstream maint/X.Y`).
- [ ] Check out the *previous* stable branch (`maint/X.Y-1` or `maint/X-1.Y`) and remove the "stable" workflow from `.circleci/config.yml`

## package for PyPI

- [ ] *create wheel and source dist.* `python setup.py sdist bdist_wheel`
- [ ] *test the wheel.* 
  ```bash
  pip uninstall mne
  pip install dist/mne-*-py3-none-any.whl
  # [output omitted]
  pushd ~; python -c "import mne; mne.sys_info()" | grep mne; popd
  ```
- [ ] *upload to TestPyPI.* You must have an account.
  ```bash
  twine upload dist/* --repository testpypi --verbose
  ```
- [ ] *upload to Real PyPI.* You must have an account, and must be affiliated with the PyPI `mne` project.
  ```bash
  twine upload dist/* --verbose
  ```

## package for Conda

- [ ] *Update conda-forge/mne-feedstock.* This will eventually happen automatically ([example here](https://github.com/conda-forge/mne-feedstock/pull/11)), but you can speed things up by [opening a manual pull request](https://github.com/conda-forge/mne-feedstock/pull/105). At a minimum, you must update `version` and `sha256` in `recipe/meta.yaml`; other additions will depend on what has changed for the project (e.g., minimum dependency versions).

## update version numbers (again)

- [ ] Change the version number in `mne/_version.py` to next dev version, e.g. `X.Y+1.dev0`
- [ ] *Restore latest.inc.*
  ```bash
  cp doc/changes/latest.inc.template doc/changes/latest.inc
  git add doc/changes/latest.inc
  ```
  Now edit the version number in it, and add it (back) to the list of `include`s in `doc/whats_new.py`
- [ ] Commit and push these changes to `main`

## update MNE Installers

- [ ] *Update MNE Installers.* Here is an [example PR](https://github.com/mne-tools/mne-installers/pull/105).
- [ ] *Update documentation links to installers.* Change button links `doc/install/installers.rst` to point to the new installer files. Make sure to update links for all 4 platforms (Linux, Windows, Mac/Intel and Mac/M1). Push this change to both `maint/X.Y` and `main`, **with commit message `[circle deploy]`**.

## announce the release

- [ ] email mne_analysis@nmr.mgh.harvard.edu
- [ ] add a post in the Announcements category on [Discourse](https://mne.discourse.group)
- [ ] announce on [Discord](https://discord.gg/rKfvxTuATa)

## Do pending deprecations

- [ ] *Search for pending deprecations.* Probably easiest is
  ```bash
  git grep -i deprecat
  ```
  which will have some false positives but ought to catch all the real ones.
- [ ] *Remove deprecated API items.* Parameters, methods, functions, classes, and any associated implementation code and tests.
- [ ] *Make a PR* that removes all the deprecated stuff. When it's green and merged, you're done!

## Close milestone

- [ ] https://github.com/mne-tools/mne-python/milestones

<!--
## Release on Debian

- [ ] Clone the repo.
  ```
  git clone ssh://git.debian.org/git/debian-med/python-mne.git # make sure your ssh key + ssh config is configured
  cd python-mne
  uscan --verbose --force-download
  git import-orig --pristine-tar ../mne-python_XXX.orig.tar.gz
  dch -i  # update changelog + eventually copyright is need files added
  ```
- [ ] Remove the folders and files from previous builds if they exist and build:
  ```
  rm -r build; rm mne/html/bootstrap.min.js; rm debian/python-mne*; rm -r debian/python-mne
  git-buildpackage --git-verbose --git-ignore-new -uc -us --git-tag
  ```
- [ ] If the build fails, make modifications, commit the patch and try building again:
  ```
  dpkg-source --commit
  ```
- [ ] Check if everything conforms to debian build rules:
  ```
  lintian -i python-mne*.changes
  cme fix dpkg-copyright  # to check formatting of copyright file
  git push
  ```
-->