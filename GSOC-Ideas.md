**Important**: [Expectations for prospective students](http://wiki.python.org/moin/SummerOfCode/Expectations)

and from PSF: http://python-gsoc.org/

MNE-Python is planning to participate in the GSOC 2019 under the  Python Software Foundation (PSF) umbrella. Here is so-far our list of potential projects.


***

**NOTE.** **If you are not currently pursuing research activities in MEG or EEG and do not use or do not plan to use MNE-Python for your own research our GSOC might not be for you. Our projects all require domain-specific interest and are not simple coding jobs.**

***


# 0. Write a BIDS application for standard ERP/ERF analysis from sensor analysis to source space

Difficulty: medium (provided you know even MEG/EEG data analysis)

Possible Mentor: [Denis Engemann](https://github.com/dengemann), [Alex Gramfort](https://github.com/agramfort), [Eric Larson](https://github.com/larsoner), [Mainak Jas](https://perso.telecom-paristech.fr/mjas/)

**Goal:** The aim of this project is to automate as much as possible processing of MEG datasets exposed in the newly created [MEG-BIDS format](https://www.biorxiv.org/content/early/2017/08/08/172684).

BIDS is a new standard for naming neuroimaging files and describing associated metadata in plaintext files. Adopting this format will facilitate interoperability with other software packages and lower the barrier for sharing data publicly and between labs.

Some MEG data available in BIDS format are available on OpenNeuro such as [MNE sample data](https://openfmri.org/dataset/ds000248/) or [ds000117](https://openneuro.org/datasets/ds000117). [mne-bids](https://github.com/mne-tools/mne-bids) already converts existing datasets into BIDS format for MEG/EEG/iEEG data. However, there is only minimal support for processing the data already in BIDS format.

### Subgoals:

- read BIDS data into raw object, convert to evoked and compute grand average
- query data using the BIDS filenames and sidecar files (see also [pybids](https://github.com/bids-standard/pybids))
- automatic report generation and summary statistics of a BIDS folder using MNE report
- integration of [mne-bids](https://github.com/mne-tools/mne-bids) I/O into MNE 
- convert and upload MNE sample data to be BIDS compatible

# 1. Facilitate access to open EEG/MEG databases via the mne.datasets module

Difficulty: medium

Possible Mentor: [Denis Engemann](https://github.com/dengemann), [Alex Gramfort](https://github.com/agramfort), [Eric Larson](https://github.com/Eric89GXL),

**Goal:** The aim of this project is to improve the access to open EEG/MEG databases via the mne.datasets module, in other works improve our dataset fetchers. There is physionet, but much more. Having a consistent API to access multiple data source would be great.

### Subgoals: 

See https://github.com/mne-tools/mne-python/issues/2852 and https://github.com/mne-tools/mne-python/issues/3585 for some ideas, or:

- MMN dataset (http://www.fil.ion.ucl.ac.uk/spm/data/eeg_mmn/ ) used for tutorial/publications applying DCM for ERP analysis using SPM. 
- Human Connectome Project Datasets (http://www.humanconnectome.org/data/ ). Over a 3-year span (2012-2015), the Human Connectome Project (HCP) scanned 1,200 healthy adult subjects. The available data includes MR structural scans, behavioral data and (on a subset of the data) resting state and/or task MEG data.
- Kymata Datasets (https://kymata-atlas.org/datasets). Current and archived EMEG measurement data, used to test hypotheses in the Kymata atlas. The participants are healthy human adults listening to the radio and/or watching films, and the data is comprised of (averaged) EEG and MEG sensor data and source current reconstructions.
- http://www.brainsignals.de/ A website that lists a number of MEG datasets available for download.

# 2. Improve API for statistical analysis in MNE

Possible Mentor: [Mikolaj Magnuski](https://github.com/mmagnuski), [Alex Gramfort](https://github.com/agramfort), [Jean-Remi King](https://sites.google.com/site/jeanremiking/), [Denis Engemann](www.denis-engemann.de), [Jona Sassenhagen]()

Related issue: https://github.com/mne-tools/mne-python/issues/4859