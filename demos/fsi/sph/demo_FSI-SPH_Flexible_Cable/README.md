# demo_FSI-SPH_Flexible_Cable

This program **[demo_FSI-SPH_Flexible_Cable.cpp](./demo_FSI-SPH_Flexible_Cable.cpp)** simulates fluid–solid interaction by coupling Smoothed Particle Hydrodynamics (SPH) with Chrono's multibody and finite element solvers. It models a dam-break-style flow: a block of material, 1.0 × 0.2 × 1.4 m, collapses at the left end of a 3 m container and strikes obstacles downstream.

By default, the material is granular soil, using the Continuum Representation Model (CRM). Changing `problem_type` in the source selects a viscous fluid (CFD) instead.

The obstacles are:

- a slender ANCF cable, clamped at its base
- a fixed cylindrical post
- a free, lightweight cylinder

A second cable is implemented but disabled.

The program configures material properties and SPH parameters, initialises depth-dependent pressure, and applies periodic boundaries in the y-direction. Multibody equations are solved with Pardiso MKL if available, otherwise MINRES.

Command-line options control duration, output, visualisation, proximity-search frequency, boundary treatment (Adami or Holmes) and viscosity model.

During time stepping, the program records the position and displacement of the cable's top node in `results.txt`. Optionally, it saves particle, solid and VTK data, renders the scene with VSG, and writes snapshots. After the simulation, it reports wall-clock time and, if postprocessing is enabled, generates a gnuplot displacement graph.


<img src="./fig_1.svg" width="100%">
