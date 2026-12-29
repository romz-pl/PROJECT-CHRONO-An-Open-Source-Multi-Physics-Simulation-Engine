# demo_MBS_collision_object

This program **[demo_MBS_collision_object.cpp](./demo_MBS_collision_object.cpp)** simulates a rigid body falling under gravity ($g = 9.81$ m/s²) onto a fixed box. The default object is a 1500 kg horizontal cylinder (radius 0.5 m, length 0.8 m), released 0.15 m above the ground. Sphere, capsule and triangle-mesh geometries are selectable at compile time.

Contact is handled by one of two formulations. The default, non-smooth contact (NSC), treats contacts as complementarity constraints with friction, solved by Accelerated Projected Gradient Descent (APGD) with at most 100 iterations. It uses a time step of $10^{-3}$ s, zero restitution and a maximum penetration recovery speed of 10 m/s.

The alternative, smooth contact (SMC), is a penalty method using the Hertz force law and one-step tangential displacement, with a smaller step of $10^{-4}$ s. Stiffness and damping derive from material properties, so the explicit $k_n$, $g_n$, $k_t$ and $g_t$ values are unused.

Collision detection defaults to Chrono's multicore system, with hybrid narrowphase, a 0.05 m envelope and a $1 \times 1 \times 1$ broadphase grid, effectively disabling spatial subdivision. Bullet is an alternative.

The inertia tensor, $\mathrm{diag}(40, 40, 8)$ kg·m², is prescribed independently of geometry and is far below that of a uniform cylinder of this mass, affecting rotational response.

Irrlicht renders contact forces after each integration step. Numerical contact reporting is commented out.

<img src="./fig_1.svg" width="100%">

