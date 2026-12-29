# demo_MBS_crank

This Project Chrono demo **[demo_MBS_crank.cpp](./demo_MBS_crank.cpp)** simulates a slider-crank mechanism as a constrained multibody system. A `ChSystemNSC` object holds three rigid bodies: a fixed truss, a 2 kg crank and a 3 kg rod. Inertia tensors are left at their defaults. The crank length is 2 and the connecting rod length is 4.

Three joints impose algebraic constraints. A speed motor pins the crank to ground and prescribes $\omega = \pi$ rad/s, a revolute joint connects crank and rod, and a point-line joint keeps the rod's end on the horizontal axis. The motion is therefore kinematically driven, while the dynamics determine the reaction forces and motor torque under gravity. Modelling this planar mechanism in 3D introduces a redundant constraint.

`DoStepDynamics` advances the state with a fixed step $\Delta t = 0.01$ s, giving 200 steps per crank revolution. The code selects neither integrator nor solver, so Chrono's defaults apply: typically linearized implicit Euler (first order) with an iterative projected SOR solver. Expect some numerical damping and small constraint errors that depend on step size and solver convergence. Although NSC supports complementarity-based contact, no collision geometry is defined here.

`ChRealtimeStepTimer` only throttles execution to wall-clock time and does not adapt the integration step. Irrlicht visualizes the computed joint positions each frame.

<img src="./fig_1.svg" width="100%">
