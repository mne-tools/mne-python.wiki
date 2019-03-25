2019 Sprint
===========

Date: Monday April 22 to Friday April 26.

Location: Facebook Office in Paris

------

People present:

- Jean-Remi King
- Alexandre Gramfort
- Denis Engemann
- Eric Larson
- Mainak Jas
- Joan Massich
- Stefan Appelhoff (depending on funding, else remote)
- David Sabbagh
- Christian Kiefer
- Britta Westner
- Quentin Bertrand
- Thomas Moreau
- Jona Sassenhagen
- Marijn van Vliet
- Kostia Maksymenko
- Stefan Repplinger
- Guillaume Dumas
- Yann Beauxis
- Teon Brooks (tentative yes)
- Guillaume Favelier
- Dan McCloy
- Samuel Deslauriers-Gauthier
- Ivana Kojcic

People remote:

- Clemens Brunner (limited availability)
- Nathalie Gayraud

Topics
------

Anything in the open issues : https://github.com/mne-tools/mne-python/issues?state=open

- Working with template anatomy with EEG data see https://github.com/mne-tools/mne-python/issues/5665#issuecomment-438348881
- Establishing a CoC (adopt SciPy's?)
- Work out eLORETA units [#6049](https://github.com/mne-tools/mne-python/issues/6049)
- BIDS related features
- visualization (e.g. [#5907](https://github.com/mne-tools/mne-python/issues/5907))
- Potentially replacing the "standard electrode position files" with unifying code, see [#5269](https://github.com/mne-tools/mne-python/issues/5269)
- Working on layouts / montages / digitizations?, see [#5472](https://github.com/mne-tools/mne-python/pull/5472),  [#3893](https://github.com/mne-tools/mne-python/issues/3893), and [#5836](https://github.com/mne-tools/mne-python/pull/5836)
- Work on plotting of MEG data relative to head, see [#5471](https://github.com/mne-tools/mne-python/issues/5471)
- Unification of beamformer and MNE rank computations [#5690](https://github.com/mne-tools/mne-python/issues/5690)
- Improve dynamic rank handling in movement compensation [#4676](https://github.com/mne-tools/mne-python/issues/4676)
- Picking channels from data without preload [taking care of #1766](https://github.com/mne-tools/mne-python/issues/1766)
- Simulation module, see [#5058](https://github.com/mne-tools/mne-python/issues/5058)
- Inverse solution validation, see [#5680](https://github.com/mne-tools/mne-python/issues/5680)
- Maybe out of scope, but if anyone is interested in adding features to [MNELAB](https://github.com/cbrnr/mnelab) I (@cbrnr) would be happy to lead this activity
- Add support for OpenMEEG
- Scale (Kubernetes/dask/joblib) and quantify scaling performance
- Pipeline unification: create flow chart, think about `mne-study-template` and `MNE-biomag`
- @drammock will mostly focus on docs: [#6030](https://github.com/mne-tools/mne-python/issues/6030), [#6000](https://github.com/mne-tools/mne-python/issues/6000), [#5961](https://github.com/mne-tools/mne-python/issues/5961), [#5937](https://github.com/mne-tools/mne-python/pull/5944), [#5944](https://github.com/mne-tools/mne-python/issues/5937)
