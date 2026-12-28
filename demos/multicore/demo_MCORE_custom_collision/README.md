# demo_MCORE_custom_collision

This Project Chrono demo **[demo_MCORE_custom_collision.cpp](./demo_MCORE_custom_collision.cpp)** simulates a ball moving inside a walled box and colliding with a cylindrical obstacle, using the parallel Chrono::Multicore engine.

The hard-coded contact method is SMC (smooth contact), a penalty-based approach in which small overlaps between bodies generate contact forces. An alternative NSC (non-smooth, complementarity-based) branch is provided but inactive. SMC uses a time step of $\Delta t = 10^{-4}$ s; NSC would use $10^{-3}$ s.

The ball has mass 10, radius 0.5 and initial horizontal velocity $(5, 0, 5)$. Its inertia of 1 about each axis matches a uniform solid sphere. Gravity acts along negative $y$, and contact materials specify restitution and friction.

Box collisions use Chrono's standard detection, whereas the obstacle exists only visually and in a custom callback. The callback projects both objects onto the $xz$-plane and computes the signed gap

$$
d = \lVert \mathbf{c}_o - \mathbf{c}_b \rVert - (r_b + r_o).
$$

When $d < 0$, it supplies contact points, normal and penetration to the contact container. The obstacle is therefore effectively an infinitely tall cylinder.

The loop advances the dynamics and limits execution to real time. However, `frame` is never incremented, so every step is rendered instead of every hundredth, probably making the simulation much slower than real time.

<img src="./fig_1.svg" width="100%">

