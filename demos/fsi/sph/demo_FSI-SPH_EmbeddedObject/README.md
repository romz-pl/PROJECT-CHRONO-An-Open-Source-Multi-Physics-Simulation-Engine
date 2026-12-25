# demo_FSI-SPH_EmbeddedObject

This C++ program **[demo_FSI-SPH_EmbeddedObject.cpp](./demo_FSI-SPH_EmbeddedObject.cpp)** is a Project Chrono demonstration of fluid–solid interaction: a rigid object embedded in deformable soil. It couples Chrono’s multibody dynamics with Smoothed Particle Hydrodynamics (SPH), treating the soil as a granular continuum (the CRM approach) with specified density, stiffness, friction and cohesion.

The object can be a sphere (primitive or mesh), box, cylinder or box frame. The default is a frame assembled from four boxes, rotated 45° about the vertical axis. It is free to move under gravity. Its mass and inertia are deliberately approximate, being computed from only one of the boxes. Ordinary collision detection is disabled for the body; it interacts with the soil through boundary markers.

The soil bed measures 2 m by 1 m and is generated from a height-map image, with bumps of up to 0.3 m. The solver uses second-order Runge–Kutta integration, a 0.02 m particle spacing, a 0.1 ms time step, particle shifting and artificial viscosity.

If Chrono’s VSG module is available, the program renders the simulation live, colouring particles by height and hiding one quadrant to give a cutaway view. Saving snapshots and particle data is supported but disabled by default. The simulation runs for 200 seconds of physical time (two million steps), then reports the elapsed wall-clock time.

<img src="./fig_1.svg" width="100%">
