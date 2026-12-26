# demo_ROBOT_Lander

This Project Chrono program **[demo_ROBOT_Lander.cpp](./demo_ROBOT_Lander.cpp)** simulates a lander, comprising a cylindrical body and four legs, striking a fixed 10 × 10 × 0.5 m platform under lunar gravity ($g = 1.62$ m/s²).

Contact is modelled with `ChSystemNSC`, a non-smooth, complementarity-based formulation that treats bodies as rigid and resolves impacts through constraints rather than penalty stiffness. Bullet performs collision detection. The material has friction 0.7 and restitution 0.05, giving strongly inelastic impacts.

Time integration uses linearised implicit Euler with a fixed step $\Delta t = 10^{-4}$ s. The constrained problem at each step is solved iteratively with the Barzilai–Borwein method. The code does not show its iteration limit or tolerance, which are presumably set in `SetChronoSolver`.

Rather than simulating the whole fall, the program places the lander 0.01 m above the platform and imposes the impact velocity

$$
v = \sqrt{2gh} \approx 2.55 \text{ m/s}, \quad h = 2 \text{ m}.
$$

Touchdown therefore occurs after about 4 ms.

Two implementation points merit attention. Rendering occurs at every integration step, or 10,000 frames per simulated second, which probably limits throughput. Status printing relies on `fmod` of accumulated floating-point time, so reports may occasionally be skipped or duplicated.

The program performs no convergence study, energy diagnostics or contact-force validation.

<img src="./fig_1.svg" width="100%">
