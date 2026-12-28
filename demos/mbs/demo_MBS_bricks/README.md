# demo_MBS_bricks

This Project Chrono demo **[demo_MBS_bricks.cpp](./demo_MBS_bricks.cpp)** simulates a heavy sphere striking a wall of 150 rigid bricks resting on a fixed floor. An alternative Jenga-tower scene is defined but not called.

Contact is modelled with the **non-smooth contact** (NSC) formulation: impenetrability and Coulomb friction are imposed as complementarity constraints rather than stiff penalty forces. All bodies share one material with friction coefficient 0.4 and zero normal and tangential compliance, representing hard contact. Bullet performs collision detection.

Time advances with a fixed step $\Delta t = 0.02$, using Chrono’s default linearised implicit Euler scheme. Each step is solved by **Projected Successive Over-Relaxation** (PSOR), limited to 40 iterations and warm-started from previous multipliers. Penetration recovery speed is capped at 1.0, preventing violent corrective impulses.

Numerically, the case is demanding. The sphere (radius 4, density 8000) is roughly 677 times heavier than a brick. Such mass ratios, together with long contact chains, slow PSOR convergence, so residual penetration or jitter may occur. At its initial speed of 16, the sphere travels 0.32 per step.

The sphere also starts overlapping the floor by one length unit, introducing an initial constraint violation.

Simulation and rendering are coupled, one step per frame, so apparent playback speed depends on frame rate. No convergence diagnostics are recorded.

<img src="./fig_1.svg" width="100%">
