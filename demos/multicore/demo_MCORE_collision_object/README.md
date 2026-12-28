# demo_MCORE_collision_object

This Project Chrono program **[demo_MCORE_collision_object.cpp](./demo_MCORE_collision_object.cpp)** simulates a rigid body falling under gravity ($9.81$ m/s²) onto a fixed box. The default object is a cylinder (radius 0.5 m, half-length 0.1 m, mass 1500 kg), released from a height of 0.65 m with a 30° roll. Spheres, capsules and triangle meshes are selectable at compile time.

The default contact method is SMC, a penalty (soft-contact) formulation using the Hertz model with one-step tangential displacement. Since material properties are enabled, forces derive from Young’s modulus ($2 \times 10^7$ Pa), Poisson’s ratio (0.3), friction and restitution (zero). The explicitly assigned stiffness and damping coefficients are therefore unused.

Time integration uses a fixed step of $10^{-4}$ s. The alternative NSC branch treats contact as a complementarity problem, using a $10^{-3}$ s step, a 0.05 m collision envelope and an APGD solver with up to 100 spinning-mode iterations.

Collision detection uses the hybrid narrowphase, combining analytical primitive tests with a general convex fallback. A single broadphase bin provides no spatial partitioning, which is acceptable for two bodies. Computation uses two threads.

Note that the prescribed inertia, $(40, 40, 8)$ kg·m², is far below that of a uniform 1500 kg cylinder of these dimensions (about $(99, 188, 99)$ in the body frame), so rotational response is not physically representative.

<img src="./fig_1.svg" width="100%">
