# demo_FSI-SPH_FEAdirections

This C++ program **[demo_FSI-SPH_FEAdirections.cpp](./demo_FSI-SPH_FEAdirections.cpp)** is a Project Chrono demonstration of fluid–structure interaction (FSI) between flowing granular material and a flexible, vertically mounted cantilever.

The granular soil is modelled with smoothed particle hydrodynamics (SPH) using a continuum representation (CRM). It starts as a column, 0.6 m long and 0.8 m high, against the left wall of a container. Under gravity, the column collapses, flows across the floor and strikes the flexible structure at the container’s centre.

The structure is 0.6 m high, clamped at its base and divided into four finite elements. Four formulations are available: ANCF cable (the default), ANCF 3243 beam, ANCF 3333 beam and Euler–Bernoulli beam. It is coupled to the particles through boundary markers arranged in a star pattern.

The setup specifies soil properties, SPH numerical settings, depth-dependent initial pressure and periodic boundaries in the y-direction. Time integration uses second-order Runge–Kutta for SPH, with a step of 0.25 ms up to 1.5 s.

The multibody system uses the Pardiso MKL solver when available, otherwise MINRES. Optional VSG visualisation colours particles by velocity and displays only those with positive y, giving a cutaway view. Snapshot export is supported but disabled by default. Finally, the program reports the elapsed wall-clock time.


<img src="./fig_1.svg" width="100%">

