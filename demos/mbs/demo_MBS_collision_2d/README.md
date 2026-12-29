# demo_MBS_collision_2d

This C++ program **[demo_MBS_collision_2d.cpp](./demo_MBS_collision_2d.cpp)** simulates planar contact dynamics using `ChSystemNSC`, Chrono’s non-smooth contact formulation. Impacts and friction are treated as complementarity constraints rather than stiff penalty springs. Bullet performs collision detection on 2D paths composed of line segments and circular arcs, so curved boundaries need no user-defined tessellation.

Two scenarios share one system. In the first, a semicircular “coin” falls under gravity onto a fixed concave profile. The second models a five-station Geneva drive. A motor rotates the crank at a constant $\pi/8$ rad/s, while a revolute joint constrains the slotted wheel. Contact between pin and slots produces intermittent indexing, and a circular stopper restrains the wheel between engagements. The wheel also receives a small initial angular velocity of $-0.08$ rad/s.

Time integration advances in fixed steps of $\Delta t = 10^{-3}$ s through `DoStepDynamics`. Since no solver or integrator is selected, Chrono’s defaults apply. Collision safety margins differ: 0.1 for the first example and 0.02 for the finer Geneva geometry.

Irrlicht renders once per step and displays contact normals. No real-time synchronisation is applied despite the included header, so wall-clock speed depends on computation and rendering. Bodies retain default mass and inertia, making the demo qualitative rather than physically calibrated.

<img src="./fig_1.svg" width="100%">
