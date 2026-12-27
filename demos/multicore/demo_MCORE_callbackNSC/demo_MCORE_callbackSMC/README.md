# demo_MCORE_callbackSMC

This Chrono::Multicore demonstration **[demo_MCORE_callbackSMC.cpp](./demo_MCORE_callbackSMC.cpp)** simulates two 10 kg capsules moving over a fixed box under gravity ($g = 10$ m/s², along $-Y$). Both start just above the surface with an initial velocity of 5 m/s along $+X$.

Contact uses the smooth, penalty-based (SMC) formulation: bodies may overlap slightly, and contact forces are computed from the penetration and relative motion, using the composite material properties. This avoids solving a complementarity problem, but contact stiffness restricts the stable time step. The simulation advances with a fixed step of $\Delta t = 10^{-3}$ s.

A contact-creation callback overrides the nominal friction coefficient (0.6) according to position: $\mu = 0.3$ where $z > 0$, otherwise $\mu = 0.8$. The two otherwise identical capsules therefore experience different tangential forces, allowing their trajectories to be compared.

After each step, a reporting callback prints contact points, normals, forces, torques, penetration distance and effective radius. The program also prints each capsule’s resultant contact force and torque at its centre of mass.

Two modelling caveats apply. The inertia ($I_{xx} = I_{yy} = I_{zz} = 1$ kg·m²) is prescribed rather than derived from the capsule geometry. Also, in recent Chrono versions capsules are aligned with $Z$, so the rotation about $Z$ would not change their axis; they could roll instead of sliding lengthwise.

<img src="./fig_1.svg" width="100%">
