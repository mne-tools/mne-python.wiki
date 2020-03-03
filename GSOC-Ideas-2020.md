**Important**: [Expectations for prospective students](http://wiki.python.org/moin/SummerOfCode/Expectations)

and from PSF: http://python-gsoc.org/

MNE-Python is planning to participate in the GSOC 2019 under the  Python Software Foundation (PSF) umbrella. Here is so-far our list of potential projects.


***

**NOTE.** **If you are not currently pursuing research activities in MEG or EEG and do not use or do not plan to use MNE-Python for your own research our GSOC might not be for you. Our projects all require domain-specific interest and are not simple coding jobs.**

***


# 0. Write a BIDS application for standard ERP/ERF analysis from sensor analysis to source space

**in progress, see: https://github.com/sappelhoff/gsoc2019**

Difficulty:
- Medium (provided you know even MEG/EEG data analysis)

Possible mentors:
- [Denis Engemann](https://github.com/dengemann)
- [Alex Gramfort](https://github.com/agramfort)
- [Eric Larson](https://github.com/larsoner)
- [Mainak Jas](https://perso.telecom-paristech.fr/mjas/)

## Goal

The aim of this project is to automate as much as possible processing of MEG datasets exposed in the newly created [MEG-BIDS format](https://www.biorxiv.org/content/early/2017/08/08/172684).

BIDS is a new standard for naming neuroimaging files and describing associated metadata in plaintext files. Adopting this format will facilitate interoperability with other software packages and lower the barrier for sharing data publicly and between labs.

Some MEG data available in BIDS format are available on OpenNeuro such as [MNE sample data](https://openfmri.org/dataset/ds000248/) or [ds000117](https://openneuro.org/datasets/ds000117). [mne-bids](https://github.com/mne-tools/mne-bids) already converts existing datasets into BIDS format for MEG/EEG/iEEG data. See also [biscuit](https://github.com/Macquarie-MEG-Research/Biscuit) for a GUI. However, there is only minimal support for processing the data already in BIDS format.

### Subgoals:

- read BIDS data into raw object, convert to evoked and compute grand average
- query data using the BIDS filenames and sidecar files (see also [pybids](https://github.com/bids-standard/pybids))
- automatic report generation and summary statistics of a BIDS folder using MNE report
- integration of [mne-bids](https://github.com/mne-tools/mne-bids) I/O into MNE 
- convert and upload MNE sample data to be BIDS compatible

# 1. Facilitate access to open EEG/MEG databases via the mne.datasets module

Difficulty:
- Medium

Possible mentors:
- [Denis Engemann](https://github.com/dengemann)
- [Alex Gramfort](https://github.com/agramfort)
- [Eric Larson](https://github.com/larsoner)

## Goal:

The aim of this project is to improve the access to open EEG/MEG databases via the mne.datasets module, in other works improve our dataset fetchers. There is physionet, but much more. Having a consistent API to access multiple data source would be great.

### Subgoals

See https://github.com/mne-tools/mne-python/issues/2852 and https://github.com/mne-tools/mne-python/issues/3585 for some ideas, or:

- MMN dataset (http://www.fil.ion.ucl.ac.uk/spm/data/eeg_mmn/ ) used for tutorial/publications applying DCM for ERP analysis using SPM. 
- Human Connectome Project Datasets (http://www.humanconnectome.org/data/ ). Over a 3-year span (2012-2015), the Human Connectome Project (HCP) scanned 1,200 healthy adult subjects. The available data includes MR structural scans, behavioral data and (on a subset of the data) resting state and/or task MEG data.
- Kymata Datasets (https://kymata-atlas.org/datasets). Current and archived EMEG measurement data, used to test hypotheses in the Kymata atlas. The participants are healthy human adults listening to the radio and/or watching films, and the data is comprised of (averaged) EEG and MEG sensor data and source current reconstructions.
- http://www.brainsignals.de/ A website that lists a number of MEG datasets available for download.

# 2. Enhance statistical inference using linear regression in MNE

Possible Mentors:
- [Denis Engemann](www.denis-engemann.de)
- [Jona Sassenhagen](https://jona-sassenhagen.github.io/cv/)
- [Mikolaj Magnuski](https://github.com/mmagnuski)
- [Alex Gramfort](https://github.com/agramfort)
- [Jean-Remi King](https://sites.google.com/site/jeanremiking/)

## Goal

The aim of this GSOC is to extend the [linear regression](https://mne-tools.github.io/0.13/generated/mne.stats.linear_regression.html) functionality in MNE-Python. Currently the function is capable of handling flexible designs for encoding models. However documentation with examples for common designs in cognitive neuroscience, auxiliary code for easily creating designs, inspecting models, as well as extended inference options are missing.

### Subgoals

- Regression models with complex designs can break assumptions of exchangeabilty. Simulation-based uncertainty estimation of model parameters, therefore, requires special care. We therefore shall implement options such as residual bootstrap and parametric bootstrap that both do not require to resample the data.
- These strategies should be extended to work with spatiotemporal permutation tests.
- Increasingly popular multi-level modeling allows one to combine predictors at different levels of observations (trials, subjects, sites, etc.). When no custom probability models are used and no regularizing priors have to be injected, this can often be implemented through interaction effects with categorical indicators and (weighted) least square regression. This would have the advantage of providing fast simultaneous computation of thousands of models. Hence, one major outcome will be to implement several common models for multi-level problems using tools currently available in NumPy, SciPy and MNE.
- For more custom models, throughout this GSOC we want to provide examples of multi-level models with Bayesian Inference using probabilistic programming tools such as [Pymc3](https://pymc3.readthedocs.io/en/latest/) that can be easily compared to common reference models provided by the [lme4 R package](https://cran.r-project.org/web/packages/lme4/index.html).
- A final element consists in tools that facilitate the restructuring of the MEG data to fit into the long table format commonly used with complex regression designs and multi-level modeling as well as visual inspection of model parameters and model predictions.
- Validation should be performed against the LIMO dataset https://datashare.is.ed.ac.uk/handle/10283/2189?show=full which exposes hierarchical effects.


# 3. Implement source-time-frequency visualization of brain activation data

Difficulty:
- Medium (requires visualization and time-frequency analysis knowledge)

Possible mentors:
- [Mainak Jas](https://perso.telecom-paristech.fr/mjas/)
- [Britta Westner](https://github.com/britta-wstnr)
- [Sarang Dalal](https://cfin.au.dk/nemo)
- [Denis Engemann](https://github.com/dengemann)
- [Alex Gramfort](https://github.com/agramfort)
- [Eric Larson](https://github.com/larsoner)

## Goal

Implement viewer for interactive visualization of volumetric source-time-frequency (5-D) maps on MRI slices (orthogonal 2D viewer). [NutmegTrip](https://github.com/fieldtrip/fieldtrip/tree/master/contrib/nutmegtrip) (written by Sarang Dalal) provides similar functionality in Matlab in conjunction with FieldTrip.

Example of NutmegTrip's source-time-frequency mode in action (click for link to YouTube):
[![NutmegTrip source-time-frequency viewer example](https://i.ytimg.com/vi/xKdjZZphdNc/maxresdefault.jpg)](https://www.youtube.com/watch?v=xKdjZZphdNc)

### Subgoals

- extend source time series (4-D) viewer created by Mainak Jas to a time-frequency (5-D) viewer
- Allow plotting surface data in volume using cortical ribbon (see closed glass brain PR: https://github.com/mne-tools/mne-python/pull/4496)
- capability to output source map animations directly as GIFs
- ability to plot on 3D rendered brains not necessary at this stage, but would be helpful if it is written such that it can be extended in the future
- extra credit: plot corresponding EEG/MEG topography at selected time point. (Not in video, but this can be done in NutmegTrip as well – very useful as a sanity check for source results.)

# 4. Facilitate cloud computing

Possible mentors:
- [Alex Gramfort](https://github.com/agramfort)
- [Eric Larson](https://github.com/larsoner)

Difficulty:
- Hard (requires cloud computing and Python knowledge)

## Goal

Currently, cloud computing with M/EEG data requires multiple manual steps, including remote environment setup, data transfer, monitoring of remote jobs, and retrieval of output data/results. These steps are usually not specific to the analysis of interest, and thus should be something that can be taken care of by MNE.

### Subgoals

- Leverage `dask` and `joblib` or other libs to allow simple integration with MNE processing steps. Ideally this would be achieved in practice by:
  - One-time (or per-project) setup steps, setting up host keys, access tokens, etc.
  - In code, switch to cloud computing rather than local computing via a simple change of `n_jobs` parameter, and/or context manager like `with use_dask(...): ...`.
- Develop a (short as possible) example that shows people how to run a minimal task remotely, including setting up access, cluster, nodes, etc.
- Adapt MNE-biomag-group-demo code to use cloud computing (optionally, based on config) rather than local resources.