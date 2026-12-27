# demo_ROBOT_Lander_CRM

This Project Chrono demo **[demo_ROBOT_Lander_CRM.cpp](./demo_ROBOT_Lander_CRM.cpp)** simulates a lunar lander touching down on deformable soil, coupling multibody dynamics with Smoothed Particle Hydrodynamics (SPH) through fluid–solid interaction.

The lander is advanced within a non-smooth contact (NSC) system, using a Barzilai–Borwein solver and linearised implicit Euler integration. The soil is treated as a continuum (CRM) with either $\mu(I)$ or Modified Cam-Clay rheology. Since static and limiting friction coefficients are both 0.6, the $\mu(I)$ option effectively has rate-independent friction.

SPH employs a Wendland kernel, second-order Runge–Kutta integration, bilateral artificial viscosity, δ-SPH and particle shifting (PPST/XSPH). Boundaries and rigid bodies are represented by Boundary Condition Enforcing (BCE) markers using the Holmes method. Footpads, legs and the main cylinder all interact with the soil.

The $6 \times 6 \times 0.3$ m bed has 10 mm particle spacing, implying roughly eleven million fluid particles. Active domains around the bodies limit computational cost. Initial stresses vary with depth, with a configurable pre-consolidation pressure.

The lander starts 50 mm above the surface, descending at 1 m/s. Gravity's magnitude and direction are configurable. The run covers 1.2 s with a nominal 0.5 ms step (variable SPH time stepping enabled), recording position, linear velocity and angular velocity at 100 Hz.


<img src="./fig_1.svg" width="100%">

