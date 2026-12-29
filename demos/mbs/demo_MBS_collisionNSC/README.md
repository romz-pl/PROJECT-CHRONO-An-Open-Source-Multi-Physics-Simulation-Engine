# demo_MBS_collisionNSC

This Project Chrono program **[demo_MBS_collisionNSC.cpp](./demo_MBS_collisionNSC.cpp)** simulates rigid-body granular mixing: 87 spheres, boxes and cylinders fall under gravity into a five-walled container, where a box-shaped blade rotates about the vertical axis at a prescribed $\pi/4$ rad/s.

Contact is modelled by `ChSystemNSC`, a non-smooth contact formulation. Rather than using penalty springs, it imposes non-penetration and Coulomb friction as complementarity-type constraints, with impulses as unknowns. The blade's motor adds a kinematic constraint to the same system.

Each step of $\Delta t = 0.003$ s involves collision detection with Bullet, assembly of the constraints and an iterative solve using projected successive over-relaxation (PSOR), capped at 50 iterations. Because no time stepper is selected, Chrono's default linearised implicit Euler scheme applies. This first-order method favours robustness over accuracy.

The iteration cap bounds solver cost but may leave residual penetration, particularly in dense piles. Initial positions are randomised and allow substantial overlap, so early transients are numerical artefacts rather than physical behaviour.

An alternative multicore collision configuration (broadphase grid, contact envelope, four threads) is included but inactive. `ChRealtimeStepTimer` merely paces fast runs to wall-clock time; it leaves $\Delta t$ unchanged. No convergence study, energy monitoring or quantitative output is performed, although commented code shows how to report forces and torques on the blade.

<img src="./fig_1.svg" width="100%">
