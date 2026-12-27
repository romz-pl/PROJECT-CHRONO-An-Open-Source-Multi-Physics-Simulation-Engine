# demo_MCORE_ballsNSC

This program **[demo_MCORE_ballsNSC.cpp](./demo_MCORE_ballsNSC.cpp)** simulates 25 identical spheres (mass 1 kg, radius 0.15 m) falling under gravity into a fixed, open box tilted 9° about the global Y axis. It uses Project Chrono’s multicore module with eight threads.

Contact is modelled by the Non-Smooth Contact (NSC) method: impenetrability and Coulomb friction (coefficient 0.4) are imposed as complementarity constraints, rather than through penalty springs. The system advances with a fixed time step of 1 ms.

At each step, an APGD (accelerated projected gradient descent) solver resolves the constraints in `SLIDING` mode, accounting for normal and tangential forces but not spinning friction. Normal, sliding and bilateral phases are each capped at 100 iterations, with a tolerance of $10^{-3}$. The regularisation parameter `alpha` is zero, and the very large contact recovery speed effectively leaves penetration correction unclamped.

Collision detection combines a $10 \times 10 \times 10$ broadphase grid with a hybrid narrowphase and a 0.01 m collision envelope.

The container’s reaction force is computed every step and written to CSV. Once the spheres settle, its vertical magnitude should approach their total weight, about 245 N, providing a useful physical check.

Headless runs stop after 10 simulated seconds; VSG-enabled runs continue until the window closes. Optional Gnuplot post-processing plots the vertical force history.

<img src="./fig_1.svg" width="100%">

