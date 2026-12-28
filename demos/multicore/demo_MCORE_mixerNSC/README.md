# demo_MCORE_mixerNSC

This program **[demo_MCORE_mixerNSC.cpp](./demo_MCORE_mixerNSC.cpp)** uses Project Chrono's multicore module to simulate 98 spheres (radius 0.1 m, density 2000 kg/m³) falling into a fixed bin and interacting with a motor-driven mixer blade.

Contact is modelled with the **Non-Smooth Contact (NSC)** method, which treats non-penetration and Coulomb friction (μ = 0.4) as complementarity-type constraints rather than stiff penalty forces. This formulation permits a relatively large fixed time step of 1 ms.

At each step, the constraint problem is solved iteratively using **Accelerated Projected Gradient Descent (APGD)** in sliding-friction mode. The nominal budget of 30 iterations is divided equally among normal, sliding and bilateral phases (10 each), while spinning friction receives none. The solver tolerance is 10⁻³, `alpha` is zero, and a very high contact recovery speed (10,000) leaves penetration correction practically uncapped.

Collision detection uses a multicore broadphase on a 10×10×10 spatial grid, a hybrid narrowphase and a 0.01 m collision envelope. Computation uses eight threads.

The mixer is driven by a **bilateral rotational constraint**, prescribing an angle that increases linearly at π/2 rad/s. Collision-family filtering prevents blade-bin contact.

Without visualisation, the simulation runs for about one second. Force and torque histories are recorded, with the vertical torque component optionally plotted using Gnuplot.

<img src="./fig_1.svg" width="100%">
