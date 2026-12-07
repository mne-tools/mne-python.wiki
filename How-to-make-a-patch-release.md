A patch release (`X.Y.Z` with `Z > 0`) is made from the `maint/X.Y` branch. The steps mirror [[How to make a major or minor release]], which has the details and the manual fallbacks.

> [!NOTE]
> `maint/1.13` was created before the release automation existed, so only the Release prep step works for a 1.13.x release. After merging the prep PR, create the GitHub release by hand (tag `v1.13.Z`, target `maint/1.13`, description from the announcement file) and do the forward-port to `main` by hand (copy `doc/changes/v1.13.rst` from the tag and delete the `doc/changes/dev/` entries it used), unless the release workflows have been backported to that branch.

# Prep

- [ ] Make sure the fixes to release are on `maint/X.Y`. PRs labeled `backport-candidate` are backported automatically when merged; see [[How to backport a change]] for the rest.
- [ ] If the most recent commit to `maint/X.Y` wasn't deployed, check [CircleCI](https://circleci.com/gh/mne-tools/mne-python) for that branch and fix any problems first.

# Cut the release

- [ ] Workflow-dispatch the [Release prep action](https://github.com/mne-tools/mne-python/actions/workflows/release_prep.yml) from `main`, choosing `patch`. It opens a PR against the newest `maint/*` branch titled "MAINT: Prepare vX.Y.Z [circle deploy]" that bumps `version` in `pyproject.toml`, adds the new section to the top of `doc/changes/vX.Y.rst` from the backported `towncrier` entries, updates `codemeta.json` and `CITATION.cff`, and writes `doc/changes/announcements/vX.Y.Z.md`.
- [ ] Edit the announcement in that PR. It only has entries if a backported fix was labeled `release-highlight`, so it usually needs a sentence or two written by hand.
- [ ] :sparkles: Squash-merge the PR, **keeping `[circle deploy]` in the title** and without `[skip actions]` or `[ci skip]`. A draft GitHub release `vX.Y.Z` targeting `maint/X.Y` appears.
- [ ] Review the [draft release](https://github.com/mne-tools/mne-python/releases) and publish it. Publishing uploads to PyPI, asks conda-forge for an update, and opens a PR to `main` titled "MAINT: Forward-port the vX.Y.Z changelog", which brings the new changelog section to `main` and removes the entries the release used.
- [ ] Merge the forward-port PR.

# After the release

- [ ] Review and merge the version-bump PR on [conda-forge/mne-feedstock](https://github.com/conda-forge/mne-feedstock/pulls).
- [ ] Update the installers and check the website as in [[How to make a major or minor release]] ("Update MNE Installers" and "Check the website").
- [ ] Announce the release on [Discourse](https://mne.discourse.group) if it is worth an announcement.
