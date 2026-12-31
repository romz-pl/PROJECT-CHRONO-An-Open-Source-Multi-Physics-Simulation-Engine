# demo_MBS_rev_sph

This Project Chrono demo **[demo_MBS_rev_sph.cpp](./demo_MBS_rev_sph.cpp)** simulates a single rigid-body pendulum connected to fixed ground by a composite revolute-spherical joint. The joint models a massless link of length 0.5, with a revolute joint (axis along global $z$) at the ground end and a spherical joint at the pendulum end.

The system is a `ChSystemNSC`, Chrono's complementarity-based formulation for non-smooth contact. Collision is disabled on both bodies, so only the bilateral joint constraints act. The link imposes two scalar constraints, fixed length and perpendicularity to the revolute axis, leaving the pendulum four degrees of freedom.

The pendulum has unit mass and principal inertia $\mathrm{diag}(0.2, 1, 1)$. It starts horizontally, centred at $(1.5, 0, 1)$. Gravity is deliberately skewed to $(1, -1, 1)$, with magnitude $\sqrt{3}$, which drives fully three-dimensional motion.

Time integration uses a fixed step of 0.005 s through `DoStepDynamics`. No integrator, solver or tolerance is specified, so Chrono's defaults apply (typically linearised implicit Euler with a PSOR iterative solver, depending on version). This first-order scheme introduces numerical damping, and accuracy depends on step size and solver convergence.

The loop records the spherical-joint position, retaining 1500 samples (7.5 s of simulated time). It performs no energy or constraint-drift checks, so the demo illustrates behaviour rather than verifying accuracy.

<img src="./fig_1.svg" width="100%">
