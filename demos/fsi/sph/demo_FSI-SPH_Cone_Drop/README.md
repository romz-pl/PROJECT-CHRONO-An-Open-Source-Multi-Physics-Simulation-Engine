# demo_FSI-SPH_Cone_Drop

This C++ program **[demo_FSI-SPH_Cone_Drop.cpp](./demo_FSI-SPH_Cone_Drop.cpp)** is a Project Chrono fluid–solid interaction benchmark that simulates a cone impacting granular soil, validating penetration depth against a University of Wisconsin technical report.

The soil, either sand or beads, is modelled as a continuum using Smoothed Particle Hydrodynamics (SPH), with a $\mu(I)$ or Modified Cam-Clay rheology. The cone, with a 30° or 60° apex angle, is a rigid body coupled to the particles through boundary markers. Rather than simulating the whole fall, the program places the cone just above the surface with the equivalent impact velocity, $v = \sqrt{2gh}$.

Command-line options control material properties, geometry, drop height, resolution, time step and numerical schemes. The program builds the soil container, initialises hydrostatic stresses, and advances the coupled system until the end time. It records penetration depth, cone position and velocity at every step, plus runtime statistics. Optional VSG visualisation displays the simulation and can save snapshots.

<img src="./fig_1.svg" width="100%">
