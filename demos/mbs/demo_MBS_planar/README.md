# demo_MBS_planar

This Project Chrono program **[demo_MBS_planar.cpp](./demo_MBS_planar.cpp)** simulates the multibody dynamics of a box (mass 1.25 kg) sliding relative to a fixed ground body, with gravity disabled and no collision detection.

`ChLinkLockPlanar` imposes three algebraic constraints, removing translation along $z$ and rotation about $x$ and $y$. The box retains three degrees of freedom: $x$, $y$ and yaw. The initial out-of-plane angular velocity components are incompatible with the joint and are eliminated by the constraint solution.

A spring-damper connects the box centre to a ground point at $z=2$:

$$
F = -k(\ell - 1.9) - c\,\dot{\ell}
$$

with $k=100$ N/m and $c=5$ N s/m. The initial length is about 2.39 m, so the stretched spring pulls the box towards $x=y=0$. There, the length equals the rest length. Consequently, the in-plane restoring force is strongly nonlinear (approximately cubic in radial displacement), and damping weakens near equilibrium. The spring produces no torque, so yaw rate remains essentially constant.

`ChSystemNSC` supports nonsmooth, complementarity-based dynamics, although no contacts arise here. Unless the library defaults differ in your version, time integration uses first-order linearised implicit Euler with an iterative PSOR solver.

The fixed step is $\Delta t = 0.005$ s. `ChRealtimeStepTimer` only paces execution to wall-clock time; it does not adapt the step or control numerical error.

<img src="./fig_1.svg" width="100%">

