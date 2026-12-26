# demo_PERI_fluid

This Project Chrono program **[demo_PERI_fluid.cpp](./demo_PERI_fluid.cpp)** is intended to simulate a block of viscous, compressible liquid falling under gravity into a container. It uses peridynamics, a meshless, nonlocal method in which each particle interacts with neighbours inside a finite horizon. The behaviour resembles Smoothed Particle Hydrodynamics. The header comment, which mentions deformable solids and fracture, does not match this fluid case.

The liquid has density 1000 kg/m³, viscosity 0.01 and pressure stiffness 80. A 2.6 × 1.8 × 2.6 m box is filled with a cubic lattice of spacing 0.135 m, giving roughly 5,000 particles. The horizon is 1.8 spacings (0.243 m), and the collision radius is 0.1 spacing. Boundary flags are manually cleared as a workaround.

Rigid bodies use non-smooth contact (complementarity) dynamics with Bullet collision detection. Contacts are frictionless, and iterative solvers are limited to 25 iterations. Time advances with a fixed 2 ms step. Particle states are exported to Blender every 10 steps (20 ms of simulated time), while Irrlicht renders each step.

Important caveats:

- `assert(false)` and `return 0` prevent any simulation from running; the feature is marked untested.
- Only the floor is fixed. The walls are heavy, movable bodies.
- One shorter, offset wall leaves a gap.
- No stability or convergence checks are performed.

<img src="./fig_1.svg" width="100%">
