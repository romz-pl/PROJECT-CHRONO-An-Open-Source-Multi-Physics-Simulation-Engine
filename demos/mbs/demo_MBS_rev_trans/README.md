# demo_MBS_rev_trans

This Project Chrono program **[demo_MBS_rev_trans.cpp](./demo_MBS_rev_trans.cpp)** simulates the multibody dynamics of a pendulum connected to fixed ground through a composite revolute–translational joint.

The system uses `ChSystemNSC`, Chrono’s non-smooth contact formulation, although collisions are disabled. The dynamics are therefore governed by rigid-body equations with bilateral joint constraints. The pendulum has unit mass and principal inertias $(0.2, 1, 1)$. The custom gravity vector $(0.01, -1, 1)$ acts in all three directions: $y$ drives swinging, the small $x$ component encourages sliding, and $z$ loads the out-of-plane constraints.

`ChLinkRevoluteTranslational` represents a massless link of length $L = 0.5$, with a revolute joint on the pendulum and a translational joint on the ground. This avoids modelling an intermediate body and leaves the pendulum two degrees of freedom: sliding along the guide and rotating about an axis parallel to global $z$.

The state advances with a fixed step of $10^{-3}$ s through `DoStepDynamics`. No timestepper or solver is selected, so Chrono’s defaults apply, typically linearised implicit Euler with an iterative PSOR solver. Accuracy thus depends on step size, iteration count and constraint stabilisation.

Irrlicht renders every step and draws the virtual link. The loop is not synchronised with wall-clock time, and the program records no energy, constraint violation or convergence data for verification.

<img src="./fig_1.svg" width="100%">
