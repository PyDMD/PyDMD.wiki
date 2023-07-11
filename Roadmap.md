# Roadmap

In this page we provide an high level overview of future plans for PyDMD, namely the general direction for the project, next core features to be implemented and scheduled implementation of new PyDMD variants. Note that this does not take into account small features/bugfixes and spontaneous contributions from new developers. Please consult our [issues](https://github.com/PyDMD/PyDMD/issues) page to have a deeper look on what we're working on at the moment.

## PyDMD variants

The PyDMD teams tracks continuosly the latest research contributions in the field to discover new interesting variants to be introduced in PyDMD. Our pipeline at the moment is:

@sara could you please put here what you're working on and your plans?

## GPU support

All PyDMD variants involve many linear algebra operations, therefore the possibility to benefit from GPUs in PyDMD could provide huge throughput improvements. PyDMD support for GPUs aims at opening the PyDMD API to NumPy-like frameworks (e.g. PyTorch, JAX, CuPy), therefore delegating to those mature libraries the heavy lifting to interact with the accelerator.

This item is in now in the validation phase.

## Support for NumPy-like linear algebra frameworks ([GLAPPO](https://github.com/PyDMD/glappo))

This is an extension of the GPU support, which also brings in features like backpropagation (inheriting from PyTorch or JAX). Development in this direction is now focused on stabilisation of the results.

## Changes in the PyDMD API

After receiving a few remarks from our users about possible improvements in the PyDMD API, we aim at reworking our interface to provide the best possible experience.

@nicola @marco @sara maybe you could tell something more here (if needed)