# MNE-Python

[MNE-Python](https://mne.tools/dev/) regularly participates in GSoC (as a sub-org under the 🐍 Python Software Foundation (PSF) umbrella organization).

> Note: If you are not currently pursuing research activities in MEG or EEG and do not use or do not plan to use MNE-Python for your own research, our GSoC might not be for you. Our projects require domain-specific interest and are not simple coding jobs.

### About MNE-Python

MNE-Python is a pure Python package for preprocessing and analysis of M/EEG data. For more information, see [our homepage](https://mne.tools/dev).

### Contact

For modes of communication see our [getting help](https://mne.tools/dev/overview/get_help.html) page. It's a good idea to introduce yourself on our [Discourse forum](https://mne.discourse.group) to get in touch with potential mentors before submitting an application.

### Getting Started

- [Installation instructions](https://mne.tools/dev/install/index.html)
- [Contributing guidelines](https://mne.tools/dev/install/contributing.html)
- [Design philosophy](https://mne.tools/dev/overview/design_philosophy.html)

### Writing your GSoC application

- ⚠️"MNE-Python" must be in the title of your application for us to consider it!⚠️
- [Student application information for Python](https://python-gsoc.org/index.html#apply)

### Additional reading

- [Expectations for prospective students](http://wiki.python.org/moin/SummerOfCode/Expectations)
- https://python-gsoc.org/

Additionally, we expect GSoC participants to be pro-active about communicating with mentors frequently.
We typically schedule weekly meetings on Discord, but you should also expect to check in with your mentors at least 1-2 other times per week to make sure things stay on track.
These are not necessarily meetings (though they might be) --- it could be an `@username` ping on GitHub to say "hey mentor, this test is failing and I don't know why", or an email or Discord message saying "I've finished A and B, but won't get to C before our next meeting because I'm busy the next 2 days", or it could be a full-blown pair programming session.
Regardless of the form it takes (which you'll work out with your mentors, and might change from week to week), expect to be communicating regularly throughout the project period.

# Project ideas

We list some potential project ideas below, but we welcome other ideas that could fit within the scope of the project!


## 1a. Improve raw data browsing (pyqtgraph)

### Difficulty

Medium

### Project length

350 hours

### Possible mentors

[Alex Gramfort](https://github.com/agramfort), [Eric Larson](https://github.com/larsoner), [Dan McCloy](https://github.com/drammock)

### Goal

[mne-qt-browser](https://github.com/mne-tools/mne-qt-browser) is a modern eletrophysiology browser based on Qt. It offers fast visualization of raw, epochs, and ICA time courses. However, there are many UI and usability improvements that could be added.

### Subgoals

- Improve the [overview bar](https://github.com/mne-tools/mne-qt-browser/issues/27)
- Enable interactive switching between time courses and STFT/spectrogram view for individual traces, including UI elements to control various parameters (clim, cmap, n_fft, etc.)
- Add a two-control "time slider" and/or "channel slider" that allows setting the time span and channel span to show
- Optionally, add text overlays for each channel giving their value at the current time point (continuously updating)
- Add the possibility to load a file from the UI (add button or menu) or to simple drop a file in the window to view it
- Multiple other ideas [on this project page](https://github.com/mne-tools/mne-qt-browser/projects/2)

## 1b. Improve raw data browsing (matplotlib)

### Difficulty

Medium

### Project length

350 hours

### Possible mentors

[Alex Gramfort](https://github.com/agramfort), [Eric Larson](https://github.com/larsoner), [Dan McCloy](https://github.com/drammock)

### Goal

The newer `pyqtgraph`-based data browser in 1a is modeled on our original Matplotlib-based browser. The Matplotlib data browser is better tested and more feature-complete, but less performant than its `pyqtgraph`-based counterpart. The main goal is to improve rendering speed. Secondary goals include re-working some of the dialog windows to leverage modern matplotlib capabilities, and adding a zoom-to-rectangle feature.

### Subgoals

- Speed up rendering, both when scrolling (through time or through channels) and when toggling projections on and off (see [visualizing how projectors affect the signal](https://mne.tools/dev/auto_tutorials/preprocessing/50_artifact_correction_ssp.html#visualizing-how-projectors-affect-the-signal)). This may involve some or all of the following: [blitting](https://matplotlib.org/stable/tutorials/advanced/blitting.html), [multiprocessing](https://docs.python.org/3/library/multiprocessing.html#module-multiprocessing) (to precompute projected data), working with [SubFigures](https://matplotlib.org/stable/gallery/subplots_axes_and_figures/subfigures.html), [LineCollections](https://matplotlib.org/stable/gallery/shapes_and_collections/line_collection.html), [clipping](https://matplotlib.org/stable/gallery/images_contours_and_fields/image_clip_path.html).
- Add zoom-to-rectangle (click-drag-release, or fixed ratio zoom-to-pointer; [#7006](https://github.com/mne-tools/mne-python/issues/7006))
- Rework the [MNEAnnotationFigure](https://github.com/mne-tools/mne-python/blob/2bd0c3ee25606fc1e755fe589b0cc6bf409d3f84/mne/viz/_mpl_figure.py#L178) and [MNESelectionFigure](https://github.com/mne-tools/mne-python/blob/2bd0c3ee25606fc1e755fe589b0cc6bf409d3f84/mne/viz/_mpl_figure.py#L271) to address recent changes in the Matplotlib API (see partial progress in [#11417](https://github.com/mne-tools/mne-python/pull/11417) and [#11409](https://github.com/mne-tools/mne-python/pull/11409)).
- Improve interaction with annotations (e.g., [#9133](https://github.com/mne-tools/mne-python/issues/9133), [#8946](https://github.com/mne-tools/mne-python/issues/8946), [#9199](https://github.com/mne-tools/mne-python/issues/9199))

## 2. Utilize event system for brain and evoked plots

### Difficulty

Medium

### Project length

175 hours, 350 hours

### Possible mentors

[Eric Larson](https://github.com/larsoner), [Marijn van Vliet](https://github.com/wmvanvliet)

### Goal

We have an excellent 3D viewer for brain activations, and multiple ways of viewing evoked data (plot_topo, plot_topomap, plot_joint, etc.), and an event system for linking them. We want to integrate these so that you can, for example, click on a time point in a Brain and have the evoked.plot_topomap update. This should be done using callbacks to allow for customizability.

### Subgoals

Create missing functionality such as:

- Build an Xfit replacement: https://github.com/mne-tools/mne-python/pull/12071, https://github.com/mne-tools/mne-python/pull/12070, etc.
- Improve inverse interactivity, e.g., allow `(evoked, inv)` pair to Brain to generate source time courses on the fly
- Integrate the `evoked.plot_*` matplotlib figures into the brain viewer directly (this is a UI design problem mostly: should it use tabs, or something else?)

## 3. Refactor EGIMFF to use mffpy

### Difficulty

Medium

### Project length

175 hours

### Possible mentors

[Eric Larson](https://github.com/larsoner), [Dan McCloy](https://github.com/drammock)

### Goal

MNE-Python uses internal code for reading EGI-MFF files, but we should leverage mffpy instead. See for example:

- https://github.com/mne-tools/mne-python/issues/6937
- https://github.com/mne-tools/mne-python/issues/8038
- https://github.com/mne-tools/mne-python/issues/11380
- https://github.com/mne-tools/mne-python/issues/12262

## 4. Improve interoperability with braindecode

### Difficulty

Hard

### Project length

175 hours, 350 hours

### Possible mentors

[Eric Larson](https://github.com/larsoner), [Dan McCloy](https://github.com/drammock)

### Goal

Quoting [braindecode](https://braindecode.org/stable/index.html):

> Braindecode is an open-source Python toolbox for decoding raw electrophysiological brain data with deep learning models. It includes dataset fetchers, data preprocessing and visualization tools, as well as implementations of several deep learning architectures and data augmentations for analysis of EEG, ECoG and MEG.

It could benefit MNE-Python, [MNE-BIDS-Pipeline](https://mne.tools/mne-bids-pipeline/), and `braindecode` to work on elements of joint interest, such as how to configure, consume, and preprocess M/EEG-BIDS datasets appropriately. The goal of the GSoC project would be to find these points of commonality and work on refactoring and improving these projects.