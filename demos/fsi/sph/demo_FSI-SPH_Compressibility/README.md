# demo_FSI-SPH_Compressibility

This Project Chrono example **[demo_FSI-SPH_Compressibility.cpp](./demo_FSI-SPH_Compressibility.cpp)** simulates water-like fluid settling in an open-topped box using weakly compressible Smoothed Particle Hydrodynamics (WCSPH). The box measures about 1 × 1 × 1.4 units, filled to a depth of 1, under reduced gravity (magnitude 1). It configures fluid properties, boundary particles and second-order Runge–Kutta integration, then advances for two simulated seconds in 0.1 ms steps, optionally visualising particle velocities with VSG. Particle data are saved at 20 frames per second, while mean density and a “kinetic energy” measure are logged every step to test compressibility. Note that the latter uses speed rather than speed squared, so it is incorrect.

<img src="./fig_1.svg" width="100%">
