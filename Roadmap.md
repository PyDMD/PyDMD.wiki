# PyDMD Roadmap

In this page we provide an high level overview of future plans for PyDMD, namely the general direction for the project, next core features to be implemented and scheduled implementation of new PyDMD variants. Note that this does not take into account small features/bugfixes and spontaneous contributions from new developers. Please consult our [issues](https://github.com/PyDMD/PyDMD/issues) page to have a deeper look on what we're working on at the moment.

## DMD variants and features

The PyDMD team continuously tracks the latest research contributions in the field to discover new interesting variants and features to be introduced in PyDMD. Our pipeline at the moment is:

|Variant/Feature|Description and Motivation|References|
|---------------|--------------------------|----------|
|Optimized DMD with constraints|Although Optimized DMD with bagging (currently implemented in PyDMD under the `BOPDMD` module) is the current state-of-the-art |
|DMD with centering|Since the DMD algorithm|
|Extended DMD||
|LANDO|The linear and nonlinear disambiguation optimization (LANDO) algorithm is a generalization of the DMD algorithm that seeks to model dynamical system data as a combination of both linear and nonlinear contributions. The method leverages kernel regression and sparse dictionary learning during model training, which allows the method to handle dynamical systems that are both nonlinear and high-dimensional. This is a huge advantage when analysing dynamical system data, especially because nonlinear, high-dimensional systems are ubiquitous across the sciences, and because these are data characteristics that often disrupt commonly-used methods like DMD and SINDy.|Baddoo Peter J., Herrmann Benjamin, McKeon Beverley J. and Brunton Steven L. 2022 Kernel learning for robust dynamic mode decomposition: linear and nonlinear disambiguation optimization. Proc. R. Soc. A. 478: 20210830. 20210830. http://doi.org/10.1098/rspa.2021.0830|
|COSTS|Coherent spatio-temporal scale separation (COSTS) with DMD||

## GPU support

All DMD variants involve many linear algebra operations, therefore the possibility to benefit from GPUs in PyDMD could provide huge throughput improvements. PyDMD support for GPUs aims at opening the PyDMD API to NumPy-like frameworks (e.g. PyTorch, JAX, CuPy), therefore delegating to those mature libraries the heavy lifting to interact with the accelerator.

This item is in now in the validation phase.

## Support for NumPy-like linear algebra frameworks ([GLAPPO](https://github.com/PyDMD/glappo))

This is an extension of the GPU support, which also brings in features like backpropagation (inheriting from PyTorch or JAX). Development in this direction is now focused on stabilisation of the results.

## Changes in the PyDMD API

After receiving a few remarks from our users about possible improvements in the PyDMD API, we aim at reworking our interface to provide the best possible experience. We are discussing how to incorporate two separate snapshot matrices instead of assuming all the snapshots are provided together.
