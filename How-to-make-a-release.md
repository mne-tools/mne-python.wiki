  * Fix Milestone issues

  * Write the changelog (doc/whats_new.rst):

    1. Add "Authors" section. Commit counts can be generated using:

        `git rev-list -n 1 <last_release_tag> | xargs -I commit git log commit.. | git shortlog -s -n | sed "s/^[ \t]*/    * /"`

    2. Change "Current" to "vX.XX".

  * Compile documentation, make sure all examples compile.

  * Use the GitHub feature "Releases" to make a new release, e.g. v0.10. Use v0.10 for all fields (version number, name, description), otherwise they get auto-populated with annoying things.

  * ~~This will cause Zenodo to auto-detect a new release. Update the badge in the README.~~ (Zenodo has a static link to latest release now)

  * Create a new branch maint/X.X eg. maint/0.6. Next step for both branches separately (once with -git, once without)

      * Change the version number in ``mne/__init__.py``

  * ~~check on python 2.6, 2.7~~ (Travis does this for us now)

  * then ``python setup.py sdist`` will create a .tar.gz in the dist/ directory.

  * untar and test it

  * upload to PyPi with ``python setup.py sdist register upload``
  
  * ~~hide the old version on the PyPi website~~ (This happens automatically)

  * remove all deprecated features from dev that are to be removed in the next version.

  * add new heading to ``whats_new.py``

  * email listserv

  * close milestone on GitHub

**MNE-Python as Anaconda python environment**

  * download & extract `<architecture>-mne-<version>-npXpyY.tar.bz2` from https://binstar.org/uw-ilabs/mne 

  * update conda-recipe `meta.yaml` file in `<architecture>-mne-<version>-npXpyY/info/recipe`

  * in the `meta.yaml` update `package:version`, `source:fn`, `source:url`, & `source:md5` to match current release version in PyPI index for mne-python.

  * within an existing Anaconda environment run `conda-build <architecture>-mne-<version>-npXpyY.tar.bz2/info/recipe` to create self contained conda-package

  * conda-build will create and test a self contained Anaconda python environment as per the specification in the recipe meta.yaml file

  * the resulting archive file will be written to the conda-bld/<architecture> directory in local Anaconda tree.

  * note that the build process must be done for each platform i.e., linux and OSx separately

  * upload resulting package-archives to binstar.org

**Debian packaging**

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