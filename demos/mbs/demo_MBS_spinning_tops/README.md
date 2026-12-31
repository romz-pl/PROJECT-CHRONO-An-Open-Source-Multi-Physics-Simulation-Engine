# demo_MBS_spinning_tops


This Project Chrono program **[demo_MBS_spinning_tops.cpp](./demo_MBS_spinning_tops.cpp)** simulates the rigid-body dynamics of two spinning tops interacting with a fixed platform under gravity ($g = 9.8\ \text{m/s}^2$, along $-z$).

It uses `ChSystemNSC`, Chrono's non-smooth contact formulation, in which contacts are imposed as complementarity constraints rather than penalty forces. Bullet performs collision detection on triangle meshes, with a 2.5 mm envelope and margin and a 5 mm swept-sphere thickness. The contact material has a restitution coefficient of 0.4 and zero static friction, so tangential dissipation is intended to be negligible.

Each top's mass, centre of mass and inertia tensor are computed from its mesh, assuming a uniform density of $7000\ \text{kg/m}^3$. Both start with $\omega = 50\ \text{rad/s}$ about their symmetry axes. Because the centroidal frame may be rotated relative to the mesh frame, angular velocity is specified in global coordinates. Precession and nutation are not prescribed; any such motion emerges from the equations of motion, gravity and contact reactions.

Time integration uses a fixed step $\Delta t = 5 \times 10^{-4}\ \text{s}$, giving 0.025 rad of initial spin per step. The code keeps Chrono's default integrator and solver settings.

The loop renders every step, while `ChRealtimeStepTimer` prevents the simulation from running faster than real time. Rendering may make it run slower. No energy diagnostics or convergence checks are performed.

<img src="./fig_1.svg" width="100%">
