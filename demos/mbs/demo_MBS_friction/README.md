# demo_MBS_friction

This Project Chrono demo **[demo_MBS_friction.cpp](./demo_MBS_friction.cpp)** simulates rigid-body contact dynamics, showing how rolling and spinning friction affect motion. The system, `ChSystemNSC`, uses Non-Smooth Contact: contacts are treated as unilateral constraints with Coulomb-type friction, not as stiff spring-damper penalties. Each step therefore solves a complementarity problem for contact impulses, formulated in Chrono as a cone complementarity problem. Bullet performs collision detection.

The model contains twenty spheres (radius 0.5, density 1000) and a fixed box-shaped bin under gravity. Ten spheres start rolling without slip ($v = \omega R$, with $\omega$ = 10 rad/s), and their rolling friction coefficient increases from 0 to 0.045. Ten others spin about the vertical axis at 20 rad/s, with spinning friction from 0 to 0.018. All have sliding friction 0.4. Although the bin's rolling and spinning coefficients are 1, the composite material takes the minimum of each contacting pair, so the sphere values govern sphere-floor contacts.

The solver is APGD (Accelerated Projected Gradient Descent), limited to 100 iterations per step. It projects impulses onto the admissible friction cones, trading accuracy against cost. The time step is fixed at 5 ms. A real-time timer paces the loop to wall-clock time without altering the step size. Source comments warn that rolling or spinning friction roughly doubles per-contact CPU cost.

<img src="./fig_1.svg" width="100%">

