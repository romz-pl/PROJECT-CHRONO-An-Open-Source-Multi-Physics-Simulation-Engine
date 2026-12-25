# demo_FSI-SPH_BaffleFlow

This Project Chrono demo **[demo_FSI-SPH_BaffleFlow.cpp](./demo_FSI-SPH_BaffleFlow.cpp)** simulates granular soil flowing past three fixed box-shaped baffles. It couples Smoothed Particle Hydrodynamics (SPH), using a continuum representation of granular material, with Chrono’s multibody dynamics. A rectangular block of particles, initially moving at 1 m/s, travels across a bottom-only container under gravity. Command-line options control duration, boundary treatment (Adami or Holmes), artificial viscosity formulation, proximity-search frequency, output, and visualisation. The program configures material and solver parameters, builds the geometry, then advances the simulation in 0.1 ms steps, by default for 0.7 s. It can optionally render with VSG, save snapshots and particle data, and reports real-time factors.

<img src="./fig_1.svg" width="100%">
