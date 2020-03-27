Preparation, PyPi, website
==========================

  1. Fix Milestone issues and PRs

  2. Check [CircleCI docs for latest dev version](https://mne-tools.github.io/dev/), make sure they look okay and that [they were built/green](https://circleci.com/gh/mne-tools/mne-python/tree/master).

  3. Update `doc/whats_new.rst`:

     1. Add "Authors" section. Committer list can be generated using:

           git rev-list -n 1 v0.19.0 | xargs -I commit git log commit.. | git shortlog -s | sed "s/^ *[0-9]* *\t*/* /"

        Ping authors with just user names to ask if they want to provide a full name and URL; when they do, update `.mailmap` and `names.rst`. Check the list and deduplicate entries for duplicate names (e.g., `Alex Gramfort` and `Alexandre Gramfort`) using `.mailmap`. Rerun the line above to generate the final list, put it in `latest.inc`.

     2. Change "Current" to "Version 0.20", and `.. _current::` to ``.. _changes_0_20:``.

     3. ``git mv doc/changes/latest.inc doc/changes/0.20.inc``

     4. Update ``doc/whats_new.rst`` to point to ``0.20.inc`` instead of ``latest.inc``

  4. Update doc versions on CircleCI (no need to wait for the previous step to finish building):

     1. squash all the commits since the last release (look at [CircleCI commits](https://github.com/mne-tools/mne-tools.github.io/commits/master) to find the right hash)
         ```sh
         $ git reset --soft 3c7b371fc5
         $ git commit -am "0.19 Squash"
         $ git push origin master -f
         ```

     2. In `mne-tools.github.io`, manually archive the current version and link the new version to stable (see [this PR](https://github.com/mne-tools/mne-tools.github.io/pull/13) to see how we transition from 0.16 to 0.17):

          ```sh
          $ mv 0.16 0.17
          $ git add 0.17 && git commit -am "create 0.17 index html"
          $ cp -a stable 0.16
          $ git add 0.16/*
          $ git commit -am "Archive 0.16"
          ```
     3. In `mne-python`, update `doc/_templates/navbar.html` to add an entry (as done [here for 0.16](https://github.com/mne-tools/mne-python/pull/5175) or [here for 0.17](https://github.com/mne-tools/mne-python/pull/5723))

         Change the version number in `mne/__init__.py` and `.circle/config.yml` to the latest release (as done [here for 0.16](https://github.com/mne-tools/mne-python/commit/ff5dd47a45daa65884ccd8351cc6ba92218b9248) or [here for 0.17](https://github.com/mne-tools/mne-python/pull/5723/commits/5a02d93cfaf133739843dc3f7a616ab6503c7dba))

        In `__init__.py` `x.xx.dev0` becomes `x.xx.0`, and in `.circle/circle.yml` we bump the version in `"maint/x.xx"` (including in the "branches" qualifier for the "deploy" job in the workflow)

  5. Commit, push to ``upstream/master``

  6. After CircleCI completes, check https://mne-tools.github.io/dev and https://mne-tools.github.io/stable

  7. Squash all commits between the last release and the current one to a single commit for https://github.com/mne-tools/mne-tools.github.io (imperative to keep repos size manageable)

  8. Use the GitHub feature "Releases" to make a new release, e.g. v0.10. Use v0.10 for all fields (version number, name, description), otherwise they get auto-populated with annoying things.

  9. Create and check out a new branch `maint/X.X` e.g. `maint/0.6`, push it like `git push upstream maint/0.6`

  10. Do `python setup.py sdist bdist_wheel` to create a wheel and source `.tar.gz` in the `dist/` directory.

  11. Test it e.g. with
    ```
    $ pip uninstall mne
    $ pip install dist/mne-0.19.0-py3-none-any.whl
    ...
    $ pushd ~; python -c "import mne; mne.sys_info()" | grep mne; popd
    mne:           0.19.0
    ```

  12. Upload to PyPi with `twine upload dist/*`

  13. Checkout `master` branch, and make the following changes:

     1. Change the version number in `mne/__init__.py` to next dev version, e.g. `0.12.dev0`

     2. Add new heading to `doc/whats_new.py`

     3. Remove all deprecated features from `master` that are to be removed in the next version.

  14. email listserv

  15. close milestone on GitHub

Anaconda
========

  * download & extract `<architecture>-mne-<version>-npXpyY.tar.bz2` from https://binstar.org/uw-ilabs/mne 

  * update conda-recipe `meta.yaml` file in `<architecture>-mne-<version>-npXpyY/info/recipe`

  * in the `meta.yaml` update `package:version`, `source:fn`, `source:url`, & `source:md5` to match current release version in PyPI index for mne-python.

  * within an existing Anaconda environment run `conda-build <architecture>-mne-<version>-npXpyY.tar.bz2/info/recipe` to create self contained conda-package

  * conda-build will create and test a self contained Anaconda python environment as per the specification in the recipe meta.yaml file

  * the resulting archive file will be written to the conda-bld/<architecture> directory in local Anaconda tree.

  * note that the build process must be done for each platform i.e., linux and OSx separately
https://github.com/conda-forge/mne-feedstock
  * upload resulting package-archives to binstar.org

Annaconda (using conda-forge)
=============================

* Wait for conda-forge's bot to open a PR in https://github.com/conda-forge/mne-feedstock based on the github's release. (see [mne 0.16.1](https://github.com/conda-forge/mne-feedstock/pull/8) and [mne 0.17.0](https://github.com/conda-forge/mne-feedstock/pull/11) PRs)
    - check [this comment](https://github.com/conda-forge/mne-feedstock/pull/11#issuecomment-440331962) to see how we tested the package before merging the PR into `mne-feedstock`. 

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