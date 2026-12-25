# demo_FSI-SPH_DamBreak

This program **[demo_FSI-SPH_DamBreak.cpp](./demo_FSI-SPH_DamBreak.cpp)** simulates a classic dam break using Project Chrono’s fluid–structure interaction module, with the fluid modelled by Smoothed Particle Hydrodynamics (SPH).

A column of liquid, 4 m long, 1 m wide and 4 m high (nominally), is placed at one end of a 12 m × 1 m × 8 m container. When the simulation starts, gravity makes the column collapse and surge across the floor. The fluid has density 1000 kg/m³ and viscosity 5 Pa·s, far more viscous than water. Particles are spaced 0.1 m apart and initialised with hydrostatic pressure and correspondingly adjusted density.

The numerical scheme combines second-order Runge–Kutta integration, the Tait equation of state, artificial viscosity, delta-SPH density diffusion, XSPH particle shifting and Adami boundary conditions. The domain is periodic in the y-direction, while boundary particles represent the container’s x and z faces. The only multibody object is this fixed ground, so no moving structures interact with the fluid.

Command-line options control simulation duration (10 s by default), verbosity, data output, visualisation, snapshots and neighbour-search frequency. If Chrono is built with VSG support, particles are rendered live and coloured by velocity.

The main loop periodically saves data and renders frames, advances the solver with a 0.1 ms time step, and finally reports the elapsed wall-clock time.

<img src="./fig_1.svg" width="100%">
