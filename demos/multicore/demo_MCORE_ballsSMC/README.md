# demo_MCORE_ballsSMC

This program **[demo_MCORE_ballsSMC.cpp](./demo_MCORE_ballsSMC.cpp)** simulates 25 spheres ($5 \times 5$ grid, radius 0.15 m, mass 1 kg) falling into a fixed, open-topped box tilted $\pi/20$ (9°) about the Y axis.

Contact uses the smooth (penalty-based) method: bodies overlap slightly, and forces follow from the overlap and relative velocity. The Hertz model is selected, with Young's modulus $2 \times 10^6$ Pa, friction coefficient 0.4, restitution 0.4 and zero adhesion.

Collision detection uses a $10 \times 10 \times 10$ broadphase grid and the hybrid narrowphase algorithm. Eight threads are requested.

Time advances with a fixed step $\Delta t = 10^{-3}$ s. Without VSG visualisation, the run covers 10 s (about 10,000 steps); with it, the run continues until the window closes. Stiffer materials or faster impacts would require a smaller step for stability and accuracy.

The configured iteration limit and tolerance concern bilateral constraints. The model has none, so they should not affect the results.

After each step, the program computes the net contact force on the container and records time and all three components. Once the spheres settle, the vertical force magnitude should approach their total weight:

$$
F = 25 \ast 1 \ast 9.81 \approx 245\ \text{N}
$$

This provides a simple physical validation check. Optional Gnuplot post-processing plots the vertical force history.

<img src="./fig_1.svg" width="100%">

