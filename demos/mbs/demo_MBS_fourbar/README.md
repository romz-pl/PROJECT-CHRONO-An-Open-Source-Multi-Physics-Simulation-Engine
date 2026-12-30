# demo_MBS_fourbar

This Project Chrono demo **[demo_MBS_fourbar.cpp](./demo_MBS_fourbar.cpp)** simulates a planar four-bar crank-rocker mechanism as a constrained multibody system, with Irrlicht providing real-time visualisation.

The model, a `ChSystemNSC` under gravity, contains a fixed truss and three moving rigid bodies: flywheel, rod and rocker. Three revolute joints and a rotational speed motor impose algebraic constraints, producing a differential-algebraic system. The motor prescribes angular velocity, initially $\pi$ rad/s, adjustable from 0 to 10 rad/s by a slider. Because a planar linkage is modelled with three-dimensional joints, some constraints are redundant.

Time integration uses `EULER_IMPLICIT_LINEARIZED`, a first-order, semi-implicit scheme. Each step solves a linearised problem for velocities and constraint impulses, then updates positions. Constraint stabilisation limits drift but does not enforce positions exactly. The source comments suggest `EULER_IMPLICIT_PROJECTED` as a slower alternative with smaller joint gaps. No solver is specified, so Chrono's default applies.

The fixed step is $\Delta t = 0.001$ s, with one step per rendered frame. Simulation speed therefore depends on frame rate and is not synchronised with wall-clock time. There is no adaptive stepping, error estimation or convergence monitoring.

A point attached to the rod is recorded after geometry drawing each frame. Retaining 150 samples displays roughly 0.15 s of simulated trajectory.


<img src="./fig_1.svg" width="100%">

