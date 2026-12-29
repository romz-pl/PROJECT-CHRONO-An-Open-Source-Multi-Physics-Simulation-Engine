# demo_MBS_cohesion

This Project Chrono demo **[demo_MBS_cohesion.cpp](./demo_MBS_cohesion.cpp)** simulates cohesive granular mixing: 400 rigid spheres (radius 0.81, density 1000) fall under gravity into a fixed box containing a paddle driven at a constant $\pi/2$ rad/s.

It uses `ChSystemNSC`, Chrono's non-smooth contact formulation. Contacts are not modelled as stiff penalty springs. Instead, non-penetration and Coulomb friction are posed as complementarity constraints, solved for impulses at each fixed time step, $\Delta t = 0.01$ s. The solver is projected successive over-relaxation (PSOR), capped at 20 iterations, which favours speed over tight convergence.

Bullet performs collision detection. A 0.3 outward envelope detects contacts before surfaces touch, which cohesion and compliance require.

A callback overrides each new contact's composite material with user-controlled friction, compliance (normal and tangential) and damping factor. Because cohesion is specified to the solver as an impulse, the chosen force is converted using

$$
J_c = F_c \, \Delta t
$$

Cohesion is disabled when the separation exceeds 0.12.

GUI sliders vary friction (0 to 1), cohesive force (0 to 200 kN) and compliance (0 to $10^{-6}$) during execution, exposing transitions from free-flowing to clumped behaviour. Each rendered frame advances exactly one step, so simulated speed depends on frame rate and computational cost.

<img src="./fig_1.svg" width="100%">
