# MNE-Python

[MNE-Python](https://mne.tools/dev/) is planning to participate in the GSOC 2022 under the 🐍 Python Software Foundation (PSF) umbrella.

> Note: If you are not currently pursuing research activities in MEG or EEG and do not use or do not plan to use MNE-Python for your own research, our GSoC might not be for you. Our projects require domain-specific interest and are not simple coding jobs.

### About MNE-Python

MNE-Python is a pure Python package for preprocessing and analysis of M/EEG data. For more information, see [our homepage](https://mne.tools/dev).

### Contact

For modes of communication see our [getting help](https://mne.tools/dev/overview/get_help.html) page. It's a good idea to introduce yourself on our [Discourse forum](https://mne.discourse.group) to get in touch with potential mentors before submitting an application.

### Getting Started

- [Installation instructions](https://mne.tools/dev/install/mne_python.html)
- [Contributing guidelines](https://mne.tools/dev/install/contributing.html)
- [Design philosophy](https://mne.tools/dev/overview/design_philosophy.html)

### Writing your GSoC application

- ⚠️"MNE-Python" must be in the title of your application for us to consider it!⚠️
- [Student application information for Python](https://python-gsoc.org/index.html#apply)

### Additional reading

- [Expectations for prospective students](http://wiki.python.org/moin/SummerOfCode/Expectations)
- https://python-gsoc.org/


# Project ideas

We list some potential project ideas below, but we welcome other ideas that could fit within the scope of the project!


## 1. Improve raw data browsing

### Difficulty

Medium

### Project length

350 hours

### Possible mentors

[Alex Gramfort](https://github.com/agramfort), [Eric Larson](https://github.com/larsoner)

### Goal

[mne-qt-browser](https://github.com/mne-tools/mne-qt-browser) is a modern eletrophysiology browser based on Qt. It offers fast visualization of raw, epochs, and ICA time courses. However, there are many UI and usability improvements that could be added.

### Subgoals

- Improve the [overview bar](https://github.com/mne-tools/mne-qt-browser/issues/27)
- Enable interactive switching between time courses and STFT/spectrogram view for individual traces, including UI elements to control various parameters (clim, cmap, n_fft, etc.)
- Add a two-control "time slider" and/or "channel slider" that allows setting the time span and channel span to show
- Optionally, add text overlays for each channel giving their value at the current time point (continuously updating)
- Add the possibility to load a file from the UI (add button or menu) or to simple drop a file in the window to view it
- Multiple other ideas [on this project page](https://github.com/mne-tools/mne-qt-browser/projects/2)

## 2. Event system for brain and evoked plots

### Difficulty

Medium

### Project length

350 hours

### Possible mentors

[Alex Gramfort](https://github.com/agramfort), [Eric Larson](https://github.com/larsoner)

### Goal

We have an excellent 3D viewer for brain activations, and multiple ways of viewing evoked data (plot_topo, plot_topomap, plot_joint, etc.). We want to integrate these so that you can, for example, click on a time point in a Brain and have the evoked.plot_topomap update. This should be done using callbacks to allow for customizability.

### Subgoals

- Design and implement a callback system for Brain and time-based viewers (plot_topo, plot_topomap, plot_joint, etc.)
- Provide a simple API for hooking 
- Possibly allow passing an `(evoked, inv)` pair to Brain to generate source time courses on the fly
- Possibly allow integrating the `evoked.plot_*` matplotlib figures into the brain viewer directly (this is a UI design problem mostly: should it use tabs, or something else?)

## 3. Improved AR connectivity

### Difficulty

Hard

### Project length

175 or 350 hours

### Possible mentors

[Alex Gramfort](https://github.com/agramfort), [Eric Larson](https://github.com/larsoner), [Adam Li](https://github.com/adam2392)

### Goal

MNE-Connectivity has some support for [AR modeling](https://mne.tools/mne-connectivity/stable/auto_examples/dynamic/mne_var_connectivity.html) of functional connectivity. This should ideally be expanded to support source-space modeling via a state-space (hidden variable) approach, and to support some graph statistical tests.

This is marked as "hard" because it requires a reasonable depth of domain-specific knowledge (autoregressive processes; some graph theory).

### Subgoals

Any of the following would be helpful:

- Add tutorials on AR/state-space modeling, including some math primer/text
- Add a tutorial/simulation showing recovery of ground-truth from a few (2-3?) connected regions
- Add support for Yang 2016 state-space modeling (that incorporates a forward model and source labels; [Yang 2016](https://www.scinapse.io/papers/2550783225); some code [here](https://github.com/YingYang/MEEG_connectivity))
- Add Hotelling T2-based graph statistics ([Ginestet 2017](https://kclpure.kcl.ac.uk/portal/files/75589563/Hypothesis_testing_for_network_GINESTET_Published1June2017_GREEN_AAM.pdf))
- Visualization functions for time-varying network directed/undirected connectivity
- Facilitate integration with [graspologic](http://www.github.com/microsoft/graspologic/) via API to convert `*Connectivity` to `networkx`-type data


## 4. Facilitate access to open EEG/MEG databases

### Project length

175 or 350 hours

### Difficulty

Medium (requires knowledge of M/EEG data)

### Possible mentors
[Denis Engemann](https://github.com/dengemann), [Alex Gramfort](https://github.com/agramfort), [Eric Larson](https://github.com/larsoner), [Daniel McCloy](https://github.com/drammock)

### Goal

The aim of this project is to improve the access to open EEG/MEG databases via the `mne.datasets` module, in other words, improve our dataset fetchers. There is physionet, but much more. Having a consistent API to access multiple data source would be great.

### Subgoals

See https://github.com/mne-tools/mne-python/issues/2852 and https://github.com/mne-tools/mne-python/issues/3585 for some ideas, or:

- MMN dataset (http://www.fil.ion.ucl.ac.uk/spm/data/eeg_mmn/ ) used for tutorial/publications applying DCM for ERP analysis using SPM. 
- Human Connectome Project Datasets (http://www.humanconnectome.org/data/ ). Over a 3-year span (2012-2015), the Human Connectome Project (HCP) scanned 1,200 healthy adult subjects. The available data includes MR structural scans, behavioral data and (on a subset of the data) resting state and/or task MEG data.
- Kymata Datasets (https://kymata-atlas.org/datasets). Current and archived EMEG measurement data, used to test hypotheses in the Kymata atlas. The participants are healthy human adults listening to the radio and/or watching films, and the data is comprised of (averaged) EEG and MEG sensor data and source current reconstructions.
- http://www.brainsignals.de/ A website that lists a number of MEG datasets available for download.
- BNCI Horizon (http://bnci-horizon-2020.eu/database/data-sets) has several BCI datasets

## 5. Source-time-frequency visualization of brain data

### Difficulty

Medium (requires visualization and time-frequency analysis knowledge)

### Project length

350 hours

### Possible mentors

[Mainak Jas](https://perso.telecom-paristech.fr/mjas/), [Britta Westner](https://github.com/britta-wstnr), [Sarang Dalal](https://cfin.au.dk/nemo), [Denis Engemann](https://github.com/dengemann), [Alex Gramfort](https://github.com/agramfort), [Eric Larson](https://github.com/larsoner)

### Goal

Implement viewer for interactive visualization of volumetric source-time-frequency (5-D) maps on MRI slices (orthogonal 2D viewer). [NutmegTrip](https://github.com/fieldtrip/fieldtrip/tree/master/contrib/nutmegtrip) (written by Sarang Dalal) provides similar functionality in Matlab in conjunction with FieldTrip.

Example of NutmegTrip's source-time-frequency mode in action (click for link to YouTube):
[![NutmegTrip source-time-frequency viewer example](https://i.ytimg.com/vi/xKdjZZphdNc/maxresdefault.jpg)](https://www.youtube.com/watch?v=xKdjZZphdNc)

### Subgoals

- extend source time series (4-D) viewer created by Mainak Jas to a time-frequency (5-D) viewer
- Allow plotting surface data in volume using cortical ribbon (see closed glass brain PR: https://github.com/mne-tools/mne-python/pull/4496)
- capability to output source map animations directly as GIFs
- ability to plot on 3D rendered brains not necessary at this stage, but would be helpful if it is written such that it can be extended in the future
- extra credit: plot corresponding EEG/MEG topography at selected time point. (Not in video, but this can be done in NutmegTrip as well – very useful as a sanity check for source results.)

## 6. Integrate OpenMEEG via improved Python bindings

### Difficulty

Medium (requires working with C++ bindings)

### Project length

350 hours

### Possible mentors

[Alex Gramfort](https://github.com/agramfort), [Eric Larson](https://github.com/larsoner)

### Goal

[OpenMEEG](http://openmeeg.github.io) is a state-of-the art solver for forward modeling in the field of brain imaging with MEG/EEG. It solves numerically partial differential equations (PDE). It is written in C++ with Python bindings written in [SWIG](https://github.com/openmeeg/openmeeg). The ambition of the project is to integrate OpenMEEG into MNE offering to MNE the ability to solve more forward problems (cortical mapping, intracranial recordings, etc.).

### Subgoals

- Revamp Python bindings (remove useless functions, check memory managements, etc.)
- Write example scripts for OpenMEEG that automatically generate web pages [as for MNE]( https://mne.tools/stable/auto_examples/index.html)
- Package OpenMEEG for Debian/Ubuntu
- Update [the continuous integration system](https://ci.inria.fr/openmeeg/)