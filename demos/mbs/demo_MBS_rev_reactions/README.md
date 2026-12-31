# demo_MBS_rev_reactions

This Project Chrono demo **[demo_MBS_rev_reactions.cpp](./demo_MBS_rev_reactions.cpp)** simulates a rigid pendulum attached to fixed ground by a revolute joint and visualises the joint reaction forces with Irrlicht.

The model uses `ChSystemNSC`, Chrono's non-smooth (complementarity-based) formulation. Collision is disabled, so only bilateral constraints remain: the joint removes five degrees of freedom, leaving rotation about the global $Y$-axis. The body has unit mass and inertia, its centre lies $L = 1$ from the pivot, and gravity is deliberately reduced to $g = 1$. Released horizontally, it obeys

$$
(I + mL^2)\,\ddot{\theta} = mgL\cos\theta,
$$

where $\theta$ is measured downwards from horizontal.

`DoStepDynamics` advances the system with a fixed 1 ms step. No integrator or solver is selected, so Chrono's defaults apply (linearised implicit Euler with an iterative PSOR solver). This first-order scheme handles constraints through Lagrange multipliers, with stabilisation to limit drift.

Reaction forces follow from those multipliers. They are expressed in each joint frame, transformed into absolute coordinates, printed and drawn. Both magnitudes should match, ranging analytically from 0.5 at release to 2 at the lowest point, which provides a useful accuracy check.

One step is taken per rendered frame, so simulation speed depends on frame rate rather than wall-clock time.

<img src="./fig_1.svg" width="100%">
