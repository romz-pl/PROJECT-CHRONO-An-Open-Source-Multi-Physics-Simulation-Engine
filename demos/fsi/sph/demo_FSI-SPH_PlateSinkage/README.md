# demo_FSI-SPH_PlateSinkage

This Project Chrono demo **[demo_FSI-SPH_PlateSinkage.cpp](./demo_FSI-SPH_PlateSinkage.cpp)** simulates a bevameter test: a rigid circular plate penetrates a granular soil bed at constant velocity, producing a pressure–sinkage curve.

The soil is treated as an elastoplastic continuum (CRM) discretised with Smoothed Particle Hydrodynamics on GPUs. Two constitutive models are available: $\mu(I)$ rheology with cohesion, and Modified Cam-Clay. Since static and high-inertia friction coefficients both equal $\tan\phi$, the $\mu(I)$ friction is effectively rate-independent.

Numerically, the solver uses explicit second-order Runge–Kutta integration with adaptive time stepping, a Wendland kernel, bilateral artificial viscosity, and PPST/XSPH particle shifting. Adami boundary conditions, using boundary-condition-enforcing (BCE) markers, represent the container and plate. Fluid–structure interaction couples the particles to Chrono's multibody system every $10^{-4}$ s.

Particles start on a regular lattice with hydrostatic pressure and isotropic compressive stress. The simulation then has two stages:

1. **Settling:** gravity equilibrates the bed for a minimum time, followed by up to six extensions until particle speeds fall below a tolerance. The surface datum is the 95th percentile of particle heights beneath the plate.
2. **Penetration:** a linear motor prescribes plate displacement. Bearing pressure is computed as $p = |F_z|/A$.

Command-line parameters support studies of resolution, gravity, soil properties, and loading conditions.


<img src="./fig_1.svg" width="100%">

