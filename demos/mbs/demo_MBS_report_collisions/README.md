# demo_MBS_report_collisions

This program **[demo_MBS_report_collisions.cpp](./demo_MBS_report_collisions.cpp)** simulates 60 rigid bodies (20 spheres, 20 cubes and 20 cylinders) falling under gravity into a fixed, open-topped box.

Contact is modelled with Chrono's non-smooth contact formulation (`ChSystemNSC`). Bodies are treated as rigid, and non-penetration and friction are imposed as complementarity constraints rather than spring-damper penalty forces. Bullet performs collision detection, while a Projected Successive Over-Relaxation (PSOR) solver, capped at 20 iterations, computes the constraint impulses. The fixed time step is $\Delta t = 0.02$ s. No integrator is selected, so Chrono's default linearised implicit Euler scheme applies.

Several choices affect accuracy. The low iteration cap favours speed over constraint convergence, so dense piles may show residual penetration or jitter. Mass ratios of roughly 60:1 between spheres and cylinders further slow PSOR convergence. Random initial positions can also make bodies overlap at startup, requiring corrective impulses to separate them.

After every step, a callback traverses the contact container and uses a hash map to count contacts per body. It prints totals for the container and one marked body of each shape. These count contact points, not distinct neighbouring bodies, since one pair may generate several points. The callback is purely diagnostic and does not alter the dynamics. Irrlicht provides real-time visualisation.

<img src="./fig_1.svg" width="100%">
