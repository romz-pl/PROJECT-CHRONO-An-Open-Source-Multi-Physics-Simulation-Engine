# demo_FSI-SPH_AngleRepose

This program [demo_FSI-SPH_AngleRepose](./demo_FSI-SPH_AngleRepose.cpp) is a C++ demo from Project Chrono that simulates the angle of repose of granular material using Smoothed Particle Hydrodynamics (SPH) coupled with multibody dynamics. It fills a cylindrical volume with soil-like particles (density 1500, friction coefficient about 0.38, based on a published paper), places them inside a rigid box container, and lets them settle under gravity. Command-line options control the end time, output frequency, cylinder dimensions, particle spacing, and whether real-time visualization is shown. The simulation writes particle and solid data to disk and can save rendered snapshots, allowing the final pile's slope to be measured.

<img src="./fig_3.svg" width="100%">

<img src="./fig_2.svg" width="100%">

<img src="./fig_1.svg" width="100%">


