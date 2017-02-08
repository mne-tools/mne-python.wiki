**Important**: [Expectations for prospective students](http://wiki.python.org/moin/SummerOfCode/Expectations)

and from PSF: http://python-gsoc.org/

MNE-Python is planning to participate in the GSOC 2017 under the  Python Software Foundation (PSF) umbrella. Here is our list of potential projects.

# 1. Facilitate access to open EEG/MEG databases via the mne.datasets module

Difficulty: medium

Possible Mentor: [Denis Engemann](https://github.com/dengemann), [Alex Gramfort](https://github.com/agramfort), [Eric Larson](https://github.com/Eric89GXL), [Jaakko Leppakangas](https://github.com/jaeilepp)

**Goal:** The aim of this project is to improve the access to open EEG/MEG databases via the mne.datasets module, in other works improve our dataset fetchers. There is physionet, but much more. Having a consistent API to access multiple data source would be great.

### Subgoals: 

See https://github.com/mne-tools/mne-python/issues/2852 and https://github.com/mne-tools/mne-python/issues/3585 for some ideas, or:

- MMN dataset (http://www.fil.ion.ucl.ac.uk/spm/data/eeg_mmn/ ) used for tutorial/publications applying DCM for ERP analysis using SPM. 
- Human Connectome Project Datasets (http://www.humanconnectome.org/data/ ). Over a 3-year span (2012-2015), the Human Connectome Project (HCP) scanned 1,200 healthy adult subjects. The available data includes MR structural scans, behavioral data and (on a subset of the data) resting state and/or task MEG data.
- Kymata Datasets (https://kymata-atlas.org/datasets). Current and archived EMEG measurement data, used to test hypotheses in the Kymata atlas. The participants are healthy human adults listening to the radio and/or watching films, and the data is comprised of (averaged) EEG and MEG sensor data and source current reconstructions.
- http://www.brainsignals.de/ A website that lists a number of MEG datasets available for download.


# 1. Facilitate access to open EEG/MEG databases via the mne.datasets module

Difficulty: medium

Possible Mentor: [Denis Engemann](https://github.com/dengemann), [Alex Gramfort](https://github.com/agramfort), [Eric Larson](https://github.com/Eric89GXL), [Jaakko Leppakangas](https://github.com/jaeilepp)

**Goal:** The aim of this project is to improve the access to open EEG/MEG databases via the mne.datasets module, in other works improve our dataset fetchers. There is physionet, but much more. Having a consistent API to access multiple data source would be great.

### Subgoals: 

See https://github.com/mne-tools/mne-python/issues/2852 and https://github.com/mne-tools/mne-python/issues/3585 for some ideas, or:

- MMN dataset (http://www.fil.ion.ucl.ac.uk/spm/data/eeg_mmn/ ) used for tutorial/publications applying DCM for ERP analysis using SPM. 
- Human Connectome Project Datasets (http://www.humanconnectome.org/data/ ). Over a 3-year span (2012-2015), the Human Connectome Project (HCP) scanned 1,200 healthy adult subjects. The available data includes MR structural scans, behavioral data and (on a subset of the data) resting state and/or task MEG data.
- Kymata Datasets (https://kymata-atlas.org/datasets). Current and archived EMEG measurement data, used to test hypotheses in the Kymata atlas. The participants are healthy human adults listening to the radio and/or watching films, and the data is comprised of (averaged) EEG and MEG sensor data and source current reconstructions.
- http://www.br

# 3. Improve integration with jupyter notebook interactive widgets

Difficulty: Medium

Possible Mentor: [Denis Engemann](https://github.com/dengemann), [Alex Gramfort](https://github.com/agramfort), [Mainak Jas](https://github.com/jasmainak), [Jaakko Leppakangas](https://github.com/jaeilepp)

IPython notebooks are very useful for interactive analyses. [Jupyter widgets](https://github.com/ipython/ipywidgets) can facilitate this process. Most MNE vizualizations could be connected to such widgets for improved functionality.

# 4. Improve the decoding module

Difficulty: medium to difficult

Possible Mentors: [Mainak Jas](https://github.com/jasmainak), [Denis Engemann](https://github.com/dengemann), [Alex Gramfort](https://github.com/agramfort)

We added the `decoding` module in GSoC 2013. It has received a steady stream of contributions since then, including a CSP module which [won a Kaggle contest](http://blog.kaggle.com/2015/08/12/july-2015-scripts-of-the-week/). Now, it's time for some maintenance efforts.

**Goal:** Implement consistent API across objects in the decoding module. 

Ensure that the objects follow the [scikit-learn API](http://scikit-learn.org/stable/developers/contributing.html#apis-of-scikit-learn-objects) with a `fit` and `transform` method, and work flawlessly with cross-validation and grid-search objects in scikit-learn. It will require rethinking the decoding objects and refactoring them, especially GAT and EMS. At the same time, the objects should work smoothly for multi-class problems when applicable. The user interface should also be simplified. Decoding objects should internally call `EpochsVectorizer` to reshape the epochs data to 2D before running the algorithm. In summary, this project will involve a series of usability improvements for the decoding module and extend its functionality.

Related issues: [#2176](https://github.com/mne-tools/mne-python/issues/2176), [#2596](https://github.com/mne-tools/mne-python/issues/2596)