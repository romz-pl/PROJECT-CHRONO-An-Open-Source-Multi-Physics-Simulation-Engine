# demo_FSI-SPH_CylindricalTank

This Project Chrono program **[demo_FSI-SPH_CylindricalTank.cpp](./demo_FSI-SPH_CylindricalTank.cpp)** simulates fluid–solid interaction between water and a buoyant sphere, coupling Smoothed Particle Hydrodynamics (SPH) for the fluid with multibody dynamics for the solid.

The fluid fills an annular tank (inner radius 0.2 m, outer radius 0.8 m) to a height of 1 m. A sphere of radius 0.12 m and density 300 kg/m³, lighter than the fluid (1000 kg/m³), is released submerged at a height of 0.7 m, so buoyancy should drive it upwards.

The SPH configuration uses 25 mm particle spacing, second-order Runge–Kutta integration, a Tait equation of state, artificial viscosity, delta-SPH density diffusion, XSPH shifting and Adami boundary conditions. Particles are initialised with depth-dependent pressure. Boundary particles form a closed cylindrical container 1.4 m high.

The main loop advances the coupled system with a 0.1 ms time step for 3 s, writing the sphere's height at every step to `results.txt`.

Optional features depend on build flags and runtime settings. VSG provides real-time visualisation, colouring particles by velocity and hiding one quadrant to expose the interior. Snapshot and particle-data export are disabled by default. If post-processing support is available, the program also generates a Gnuplot graph of sphere height against time.

<img src="./fig_1.svg" width="100%">
