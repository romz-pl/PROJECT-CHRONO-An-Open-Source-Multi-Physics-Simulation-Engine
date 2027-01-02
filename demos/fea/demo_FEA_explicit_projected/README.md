# demo_FEA_explicit_projected

This program **[demo_FEA_explicit_projected.cpp](./demo_FEA_explicit_projected.cpp)** simulates a coupled multibody and finite element system: twenty stacked rigid bricks, a sphere, a motor-driven arm and three unsupported flexible beams falling under gravity. Each beam has seven Euler beam elements with a soft material ($E = 10$ MPa) and light Rayleigh damping.

Time integration is explicit, using a second-order Heun scheme with step $\Delta t = 10^{-3}$ s. With a lumped (diagonal) mass matrix, no global linear system has to be solved. This makes each step cheap, although stability restricts the step size.

Constraints and contacts are handled by wrapping Heun in `ChTimestepperExplicitProjected`, paired with `ChSolverLumpedPSOR`. A projected Gauss-Seidel correction enforces motor constraints and frictional, non-smooth contact (NSC) without penalty parameters. Only one iteration is performed per solve, with warm starting disabled, so accuracy relies on corrections accumulating over many small steps.

Drift is controlled by a stabilisation factor of 0.8, and penetration recovery is capped at 0.1 units per second. Contact uses a friction coefficient of 0.4, restitution of 0.3 and a minimum bounce speed of 0.1.

Bullet performs collision detection. Rigid bodies use box or sphere shapes, whereas beams are represented by a node cloud with radius 0.5. This approximation can miss contacts between nodes.

<img src="./fig_1.svg" width="100%">

