# demo_MBS_collisionSMC

This program **[demo_MBS_collisionSMC.cpp](./demo_MBS_collisionSMC.cpp)** simulates granular mixing with Project Chrono’s smooth contact (SMC), or penalty, method. Bodies may overlap slightly, and contact forces are computed from the overlap and relative velocity using compliant, damped laws with friction. Bullet handles collision detection.

Fifty bodies (25 spheres and 25 cubes, each of unit mass) fall under gravity along $-Y$ into a fixed five-walled container. A rectangular blade stirs them, driven by a motor constraint at a constant angular speed $\omega = \pi/2$ rad/s about the vertical axis. The model therefore couples rigid-body dynamics, a kinematic constraint and many transient contacts.

Time integration uses a fixed step $\Delta t = 10^{-4}$ s. Rendering occurs every 0.05 s, roughly every 500 steps. No integrator, solver or contact material parameters are specified, so library defaults apply. A small step is important because stiff contacts can cause excessive penetration or instability.

Sphere inertia is set correctly, $I = \frac{2}{5}mr^2$. Cube inertia is not set, so the default unit tensor is used instead of $I = ma^2/6 = 0.375$ kg·m², making the cubes' rotation artificially sluggish.

The simulation runs until the visualisation window closes. No convergence study, energy monitoring or quantitative output is included; force and torque reporting is commented out.

<img src="./fig_1.svg" width="100%">
