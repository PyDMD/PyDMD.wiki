In this page we provide an high level overview of future plans for PyDMD, namely the general direction for the project, next core features to be implemented and scheduled implementation of new PyDMD variants. Note that this does not take into account small features/bugfixes and spontaneous contributions from new developers. Please consult our [issues](https://github.com/PyDMD/PyDMD/issues) page to have a deeper look on what we're working on at the moment.

## DMD variants and features

The PyDMD team continuously tracks the latest research contributions in the field to discover new interesting variants and features to be introduced in PyDMD. Our pipeline at the moment is:

|Variant/Feature|Description and Motivation|
|---------------|--------------------------|
|Optimized DMD with constraints [1]|Although Optimized DMD with bagging is the current state-of-the-art when it comes to applying DMD to noisy measurements, the method can be further enhanced by the option to constrain the DMD eigenvalue spectra. In particular, since the Optimized DMD algorithm leverages variable projection in order to solve the DMD optimization, the learned eigenvalues can be "pushed" towards desired regimes of the complex plane at each iteration of variable projection, such as the left-half plane or the imaginary axis. This functionality can be added as a new argument to the `BOPDMD` class, which will allow users to specify desired constraints for the eigenvalues of their `BOPDMD` models. This will then allow PyDMD users to leverage the robustness of Optimized DMD while also ensuring qualities such as stability in the learned eigenvalues.|
|DMD with centering [2]|It has recently been shown that performing mean-subtraction to one's data prior to applying DMD improves the modeling capabilities of the algorithm. This is most notably true in the event that one's data has full effective rank. This is a simple data preprocessing step that can be incorporated into the `DMDBase` module, where users can tick the argument `centering=True` in order to center their data before fitting their PyDMD models.|
|Extended DMD with kernels [3]|Since DMD seeks a best-fit linear model, the method often struggles to model nonlinear systems. This is quite problematic, especially considering the fact that very few real-world dynamical systems are purely linear. An alternative approach to using DMD is the utilization of Extended DMD, which instead seeks to fit a linear model to nonlinear feature transformations of the original data. This approach can additionally be expedited by the use of kernels, which allow us to avoid explicitly computing the nonlinear features. This functionality can be implemented in a new module `EDMD`, where users may pass the module their original data along with a desired kernel function in order to execute the kernelized Extended DMD pipeline.|
|Linear and nonlinear disambiguation optimization (LANDO) [4]|The LANDO algorithm is a generalization of the DMD algorithm that seeks to model dynamical system data as a combination of both linear and nonlinear contributions. The method leverages kernel regression and sparse dictionary learning during model training, which allows the method to handle dynamical systems that are both nonlinear and high-dimensional. This is a huge advantage when analysing dynamical system data, especially because nonlinear, high-dimensional systems are ubiquitous across the sciences, and because these are data characteristics that often disrupt commonly-used methods like DMD and SINDy. This functionality can be incorporated into a new `LANDO` module.|
|Coherent spatio-temporal scale separation (COSTS) with DMD [5]|COSTS with DMD is an extension of multi-resolution DMD and the current state-of-the-art approach when applying DMD to multiscale systems. The method examines windowed subsets of the data and utilizes spectral clustering in order to identify dominant timescales. This paired with BOP-DMD and the examination of fast timescales before large timescales allows for data smoothing and what is currently the most noise-robust alternative to the classical multi-resolution DMD algorithm. Such a pipeline can be incorporated into a new PyDMD module, which will draw upon the interface of the current `MrDMD` class while also utilizing `BOPDMD` under the hood.|

### References

[1] T. Askham and J. N. Kutz, Variable projection methods for an optimized dynamic mode decomposition, SIAM J. Appl. Dyn. Syst., 17 (2018), pp. 380-416, https://doi.org/10.1137/M1124176

[2] S. M. Hirsh, K. D. Harris, J. N. Kutz, and B. W. Brunton, Centering data improves the dynamic mode decomposition, SIAM J. Appl. Dyn. Syst., 19 (2020), pp. 1920-1955, https://doi.org/10.1137/19M1289881

[3] M. O. Williams, C. W. Rowley, and I. G. Kevrekidis, A kernel approach to data-driven Koopman spectral analysis, J. Comput. Dynam., 2 (2015), pp. 247-265. https://doi.org/10.3934/jcd.2015005

[4] Baddoo Peter J., Herrmann Benjamin, McKeon Beverley J. and Brunton Steven L. 2022 Kernel learning for robust dynamic mode decomposition: linear and nonlinear disambiguation optimization. Proc. R. Soc. A. 478: 20210830. 20210830. http://doi.org/10.1098/rspa.2021.0830

[5] D. Dylewsky, M. Tao, and J. N. Kutz, Dynamic mode decomposition for multiscale nonlinear physics. Phys. Rev. E 99 (2019), 063311. https://doi.org/10.1103/PhysRevE.99.063311

## GPU support

All DMD variants involve many linear algebra operations, therefore the possibility to benefit from GPUs in PyDMD could provide huge throughput improvements. PyDMD support for GPUs aims at opening the PyDMD API to NumPy-like frameworks (e.g. PyTorch, JAX, CuPy), therefore delegating to those mature libraries the heavy lifting to interact with the accelerator.

This item is in now in the validation phase.

## Support for NumPy-like linear algebra frameworks ([GLAPPO](https://github.com/PyDMD/glappo))

This is an extension of the GPU support, which also brings in features like backpropagation (inheriting from PyTorch or JAX). Development in this direction is now focused on stabilisation of the results.

## Changes in the PyDMD API

After receiving a few remarks from our users about possible improvements in the PyDMD API, we aim at reworking our interface to provide the best possible experience. We are discussing how to incorporate two separate snapshot matrices instead of assuming all the snapshots are provided together.
