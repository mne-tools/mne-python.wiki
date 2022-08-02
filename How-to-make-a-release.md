Preparation, PyPi, website
==========================

  1. [Update website theme pin](https://github.com/mne-tools/mne-python/issues/10977).

  2. Fix other Milestone issues and PRs, then check [CircleCI docs for latest dev version](https://mne-tools.github.io/dev/), make sure they still look okay and that [they were built/green](https://circleci.com/gh/mne-tools/mne-python/tree/main). **NOTE**: If any PRs were merged since the most recent overnight run of `build-dev-docs`, you may need to run a `[circle deploy]` to get the docs up-to-date with the desired state of the code at release time.

  3. Manually update `doc/cited.rst`

  4. Update doc versions on CircleCI (no need to wait for the previous step to finish building):

     1. squash all the commits since the last release (look at [CircleCI commits](https://github.com/mne-tools/mne-tools.github.io/commits/main) to find the right hash)
         ```sh
         $ git reset --soft 3c7b371fc5
         $ git commit -am "0.19 Squash"
         $ git push origin main -f
         ```

     2. In `mne-tools.github.io`, manually archive the current version and link the new version to stable (see [this PR](https://github.com/mne-tools/mne-tools.github.io/pull/13)):

          ```sh
          $ cp -a stable 0.19
          $ git add 0.19/*
          $ git commit -am "Archive 0.19"
          $ git push origin main
          ```

  5. Update `doc/changes/latest.inc`:

     1. Add "Authors" section. Committer list can be generated using (note there is a version number in this command, be sure to update it):

            git shortlog -s --group=author --group=trailer:co-authored-by HEAD...v0.21.0 | sed "s/^ *[0-9]* *\t*/* /"

        Using the `--group` option in `git shortlog` is important to capture "co-authored-by", and requires `git` 2.29+ (there is an official git PPA for debian-like systems, see [here](https://git-scm.com/download/linux)). If there are authors that are missing here (e.g., first-time contributors who did not push any actual commits but contributed during review/iteration) then you can use this to add names to the commit list (make sure things are clean / not in process before doing this):

            git commit --allow-empty --author="First last <use.git.log.pipe.grep.name@to.find.email.com>" -m "Empty commit for credit"

        If there are authors without full names, use the `--email` option in the `git shortlog` command above to get their email address. If they already exist in `names.inc`, update `.mailmap`. If they do not, ping them to ask if they want to provide a full name and URL; when they do, update `.mailmap` and `names.rst`. Check the list and deduplicate entries for duplicate names (e.g., `Alex Gramfort` and `Alexandre Gramfort`) using `.mailmap`. Rerun the line above to generate the final list, put it in `latest.inc`. Run `make codespell` and add any violating names to `ignore_words.txt`.

     2. Manually add `+` symbols next to new contributors in the list, and make sure their entries are properly formatted. Some users will not be associated with a given pull request / have a `.. | |_` entry -- `git grep <name>` can tell you if it's their first time contributing.

     3. Change "Current" to "Version 0.20.0 (YYYY-MM-DD)", replacing YYYY-MM-DD with the release date, and change `.. _current::` to ``.. _changes_0_20_0:``.

     4. ``git mv doc/changes/latest.inc doc/changes/0.20.inc``

     5. Update ``doc/whats_new.rst`` to point to ``0.20.inc`` instead of ``latest.inc``

  6. Update version in various places:

         i. In `mne-python`, update `doc/_static/versions.json` to add an entry and updated stable/devel.

         ii. Update the supported version table in `SECURITY.md`

         iii. In `_version.py` `x.xx.dev0` becomes `x.xx.0`

         iv. in `.circleci/config.yml` bump the version in `"maint/x.xx"`

         v. in `tools/circleci_download.sh` we bump the version in `"maint/x.xx"`

  7. Edit `tools/generate_codemeta.py` to update the `compound_surnames` variable (if needed, based on new contributors from the changelog). Then from the `tools` folder run `python generate_codemeta.py` to update the codemeta metadata and CITATION.cff files for this release. Then `git add codemeta.json CITATION.cff`. (Note that `CITATION.cff` might need to be added to the exclude or include list of the manifest the first time it is generated).

  8. Commit, push to ``upstream/master``. After CircleCI completes, check https://mne.tools/dev

  9. Use the GitHub feature "Releases" to make a new release, e.g. v0.20.0. Use v0.20.0 for all fields (version number, name, description), otherwise they get auto-populated with annoying things.

  10. Create and check out a new branch `maint/X.X` e.g. `maint/0.20`, change the workflow "main" to be "stable" (and names "build_docs_main" to "build_docs_stable"), push it like `git push upstream maint/0.20`

  11. Check out and remove the "stable" workflow from `.circleci/config.yml` from the *previously* released `maint/0.xx-1` version, if it exists.

  12. Create a wheel and source `.tar.gz` in the `dist/` directory:

      ```console
      python setup.py sdist bdist_wheel
      ```

  13. Test it e.g. with
      ```console
      pip uninstall mne
      pip install dist/mne-*-py3-none-any.whl
      ...
      pushd ~; python -c "import mne; mne.sys_info()" | grep mne; popd
      ```

  14. Try to upload to TestPyPi with `twine upload dist/*  --repository testpypi --verbose`

  15. Upload to PyPi with `twine upload dist/* --verbose`

  16. Update [`conda-forge/mne-feedstock` manually](https://github.com/conda-forge/mne-feedstock/pull/87) (faster than waiting for the tickbot)

  17. [Update mne-installers](https://github.com/mne-tools/mne-installers/pull/105) and update links in the installer docs to point to the correct versions in `maint/X.X` and in `main`

  18. Checkout `main` branch, and make the following changes:

      1. Change the version number in `mne/_version.py` to next dev version, e.g. `0.21.dev0`

      2. `cp doc/changes/latest.inc.template doc/changes/latest.inc`, `git add doc/changes/latest.inc`, edit it, and add it (back) to `doc/whats_new.py`

  19. Email listserv and post to Discourse

  20. Remove all deprecated features from `main` that are to be removed in the next version.

  21. Bump requirements in README.rst to those that will be 2 years old before the next major release; update `fixes.py` to remove shims that are no longer needed; update the `old` CI run to have new minimums; create conda env from them; `make pytest` on the old requirements to make sure everything works; and make a PR with these changes.

  22. Close milestone on GitHub

Anaconda (using conda-forge)
============================

* Wait for conda-forge's bot to open a PR in https://github.com/conda-forge/mne-feedstock based on the github's release. (see [mne 0.16.1](https://github.com/conda-forge/mne-feedstock/pull/8) and [mne 0.17.0](https://github.com/conda-forge/mne-feedstock/pull/11) PRs)
    - check [this comment](https://github.com/conda-forge/mne-feedstock/pull/11#issuecomment-440331962) to see how we tested the package before merging the PR into `mne-feedstock`. Typically just the dependencies need to be updated.

Debian
======

```
git clone ssh://git.debian.org/git/debian-med/python-mne.git # make sure your ssh key + ssh config is configured
cd python-mne
uscan --verbose --force-download
git import-orig --pristine-tar ../mne-python_XXX.orig.tar.gz
dch -i  # update changelog + eventually copyright is need files added
```
Remove the folders and files from previous builds if they exist and build:
```
rm -r build; rm mne/html/bootstrap.min.js; rm debian/python-mne*; rm -r debian/python-mne
git-buildpackage --git-verbose --git-ignore-new -uc -us --git-tag
```
If the build fails, make modifications, commit the patch and try building again:
```
dpkg-source --commit
```
Check if everything conforms to debian build rules:
```
lintian -i python-mne*.changes
cme fix dpkg-copyright  # to check formatting of copyright file
git push
```