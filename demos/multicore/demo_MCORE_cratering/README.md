# demo_MCORE_cratering

This Project Chrono program **[demo_MCORE_cratering.cpp](./demo_MCORE_cratering.cpp)** uses the Discrete Element Method to simulate a spherical projectile (radius $12.7$ mm, density $700$ kg/m³) striking a bed of $1$ mm-radius grains (density $2500$ kg/m³) in a $4 \times 4 \times 15$ cm open box.

By default, it uses smooth (penalty-based) contact: Hookean normal forces with friction, damping set through restitution, and multi-step tangential displacement history. The time step is $\Delta t = 10^{-5}$ s. A compile-time alternative uses non-smooth, complementarity-based contact with an APGD solver and $\Delta t = 10^{-4}$ s.

Grains are initialised in five layers by Poisson disk sampling, which prevents initial overlap. Collision detection uses a $20^3$ broadphase grid, and computation is parallelised with up to 20 OpenMP threads.

The simulation has two phases:

1. **Settling:** grains fall under gravity until $t > 0.1$ s and every speed is at most $10^{-4}$ m/s, or until $t = 0.5$ s. The state is then checkpointed.
2. **Dropping:** the projectile starts at the bed surface with the free-fall velocity for a $10$ cm drop, $v = \sqrt{2gh} \approx 1.40$ m/s, and is simulated for $0.06$ s.

Outputs include projectile height, final contact forces and torques, and optional POV-Ray data. The phase is hard-coded, so running the impact requires changing `problem` and recompiling.

<img src="./fig_1.svg" width="100%">
