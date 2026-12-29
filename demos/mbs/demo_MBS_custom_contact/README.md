# demo_MBS_custom_contact

This Project Chrono demo **[demo_MBS_custom_contact.cpp](./demo_MBS_custom_contact.cpp)** simulates a 600 kg dumbbell (two triangle-meshed spheres) falling onto a fixed plate inside a container. It uses smooth contact (SMC), a penalty method permitting small interpenetrations, with Bullet collision detection and a time step of $10^{-5}$ s.

A narrowphase callback intercepts dumbbell–plate contact points, replacing Chrono's forces with custom ones; other contacts are handled normally. By default, each penetrating point receives a Hertz-type normal force with damping:

$$
F_n = \frac{4}{3}E\sqrt{R\delta}\,\delta - \gamma_n v_n
$$

Here, $\delta$ is penetration depth, $v_n$ is normal relative velocity, and $\gamma_n$ depends on restitution, stiffness and effective mass. Tangential friction is capped by Coulomb's law. The forces enter the system as external loads, held constant over each step.

Numerical caveats:

- Tangential displacement is computed as $|v_t|\,t$, using total simulation time instead of accumulated contact history.
- A negative normal force triggers `return`, skipping the remaining points in that set; `continue` is intended.
- Forces are summed over contact points, so stiffness depends on mesh resolution.
- The fixed plate's mass still enters the effective mass. If left at Chrono's default of 1 kg, damping is greatly underestimated.
- Hard-coded contact parameters override the material settings.


<img src="./fig_1.svg" width="100%">
