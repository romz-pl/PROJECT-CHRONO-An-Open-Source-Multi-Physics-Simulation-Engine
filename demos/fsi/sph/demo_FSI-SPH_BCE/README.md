# demo_FSI-SPH_BCE

This is a C++ demo program [demo_FSI-SPH_BCE.cpp](./demo_FSI-SPH_BCE.cpp) from Project Chrono, an open-source multiphysics simulation library, written by Radu Serban. It visualizes boundary condition enforcement (BCE) markers used in fluid-structure interaction simulations with smoothed particle hydrodynamics (SPH). The main function generates markers for boxes, spheres, cylinders, thin cylinders, cones, and a box container, each in interior (solid) and exterior (boundary) variants, using Cartesian or polar coordinate generation where applicable. Each shape's marker points are written to text files and displayed in an interactive VSG window, with a visibility callback that hides markers below y = 0.

<img src="./fig_1.svg" width="100%">

<img src="./fig_2.svg" width="100%">
