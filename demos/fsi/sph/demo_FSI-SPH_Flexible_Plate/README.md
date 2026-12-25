# demo_FSI-SPH_Flexible_Plate

This program **[demo_FSI-SPH_Flexible_Plate.cpp](./demo_FSI-SPH_Flexible_Plate.cpp)** simulates two-way fluid-structure interaction between a collapsing column of material and a flexible cantilever plate. It couples Smoothed Particle Hydrodynamics (SPH) with Chrono’s multibody and finite element solvers.

The default problem uses a Continuum Representation Model (CRM) of granular soil. Changing a source-level variable selects viscous fluid dynamics (CFD) instead. A 1.0 m wide SPH block starts at the left end of a 3 m container, with depth-dependent initial pressure and periodic boundaries in the y-direction.

The plate is 0.75 m high, 0.2 m wide and 0.02 m thick, clamped at its base. It is discretised with ANCF shell elements: 3833 by default, with 3423 and 3443 as alternatives. A second plate and a cylindrical post are optional.

Command-line options control duration, output, rendering, proximity-search frequency, boundary treatment and viscosity model. Time integration uses second-order Runge-Kutta. The structural solver is Pardiso MKL if available, otherwise MINRES.

The time loop advances the coupled system and records one node’s position and displacement. Optional outputs include particle data, VTK meshes, VSG snapshots and a Gnuplot graph.

**Caveat:** the comment describes monitored node 15 as a top, mid-width node. For the 3833 and 3423 meshes, it actually lies on a side edge at 0.45 m height.


<img src="./fig_1.svg" width="100%">

