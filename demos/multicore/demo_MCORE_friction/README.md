# demo_MCORE_friction

This Project Chrono program **[demo_MCORE_friction.cpp](./demo_MCORE_friction.cpp)** simulates sliding, rolling and spinning friction among rigid spheres in a walled container, using the multicore engine and the Non-Smooth Contact (NSC) method. NSC treats contacts as complementarity constraints solved for impulses, rather than as stiff penalty springs, permitting a relatively large time step of $\Delta t = 0.01$ s.

The constrained problem is solved by Accelerated Projected Gradient Descent (APGD) in `SPINNING` mode, which includes normal, sliding, rolling and spinning components. Zero tolerance with a 100-iteration limit favours a fixed iteration budget. A very large contact recovery speed ($10^{32}$) effectively removes the cap on penetration correction.

Collision detection uses the hybrid narrowphase, a $10 \times 10 \times 10$ broadphase grid and a 0.05 m envelope. Execution is restricted to one thread.

Twenty spheres ($r = 0.5$ m, $\rho = 1000$ kg/m³) form two experiments:

- Ten start in pure rolling ($v = \omega r = 5$ m/s), with rolling friction from 0 to 0.045.
- Ten spin at 20 rad/s about the vertical axis, with spinning friction from 0 to 0.018. They start 1 m above the floor, so they fall before frictional decay begins.

Gravity acts along $-Y$, contradicting the header's "Z up" comment. Real-time pacing and VSG rendering support visual inspection; no quantitative validation is performed.

<img src="./fig_1.svg" width="100%">
