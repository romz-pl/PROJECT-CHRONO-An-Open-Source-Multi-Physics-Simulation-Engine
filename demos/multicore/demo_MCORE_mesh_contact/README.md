# demo_MCORE_mesh_contact

This Project Chrono program **[demo_MCORE_mesh_contact.cpp](./demo_MCORE_mesh_contact.cpp)** simulates a coarse HMMWV tyre mesh falling under gravity ($g = 9.81$ m/s²) onto a fixed box. The tyre is a single rigid body (200 kg, principal inertias 40, 40 and 8 kg·m²), so it does not deform.

Contact uses the non-smooth contact (NSC) formulation, which treats non-penetration and Coulomb friction as constraints instead of penalty forces. The multicore module solves the resulting problem with Accelerated Projected Gradient Descent (APGD). The solver mode includes spinning friction, with 100 spinning-stage iterations and none for the normal, sliding or bilateral stages. Zero tolerance effectively disables early convergence termination. Contact recovery speed, which limits penetration correction, is 10 m/s. Friction is 0.9 for both bodies, with little or no restitution.

Time integration uses a fixed step of $\Delta t = 10^{-4}$ s. Collision detection uses Chrono's multicore system with a hybrid narrowphase, a $10 \times 10 \times 10$ broadphase grid, a 5 mm collision envelope and a 5 mm swept-sphere radius to make triangle contacts more robust. Two threads are requested.

A penalty-based (SMC) branch with a Hertz model is present but inactive because the contact method is hard-coded to NSC. Despite the window title “Mesh-mesh test”, the actual collision is mesh against box. VSG renders after every step, which will likely dominate the runtime.

<img src="./fig_1.svg" width="100%">

