# demo_MCORE_callbackNSC

This Chrono::Multicore demo **[demo_MCORE_callbackNSC.cpp](./demo_MCORE_callbackNSC.cpp)** simulates frictional rigid-body contact using the non-smooth contact (NSC) method. Contacts are complementarity constraints rather than penalty springs, giving a cone-constrained problem solved at each $\Delta t = 10^{-3}$ s step by a Barzilai–Borwein (BB) iterative solver.

The solver runs in `SLIDING` mode (normal and tangential friction, without rolling or spinning resistance), with at most 500 sliding iterations. A 5 mm collision envelope detects imminent contacts. Zero contact recovery speed suppresses velocity-based correction of existing penetration, avoiding artificial separation impulses at the risk of persistent overlap.

Two 10 kg capsules, each with initial velocity 5 m/s along $x$, meet a fixed box under gravity $g = 10$ m/s². A callback overrides the nominal friction coefficient of 0.6: $\mu = 0.8$ for contacts at $z > 0$, otherwise $\mu = 0.3$.

Assuming Chrono's current Z-aligned capsule convention, the $z$-rotation leaves each axis transverse to the motion. The capsules therefore slip, then roll. Theory predicts a common rolling speed of

$$
v = \frac{v_0}{1 + I/(mr^2)} \approx 1.43 \text{ m/s},
$$

reached sooner on the high-friction side.

After each step, contact forces are computed, and per-contact data and resultant forces and torques are printed. The reported "penetration" is signed distance.

<img src="./fig_1.svg" width="100%">

