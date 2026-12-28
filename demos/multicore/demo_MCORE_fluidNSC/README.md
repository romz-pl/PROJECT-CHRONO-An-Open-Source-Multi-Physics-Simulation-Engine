# demo_MCORE_fluidNSC

This program **[demo_MCORE_fluidNSC.cpp](./demo_MCORE_fluidNSC.cpp)** simulates a ball of particle fluid falling under gravity into a box container, using Project Chrono's multicore non-smooth contact (NSC) system on 8 threads.

**Discretisation.** A sphere of radius 0.2 m is filled by hexagonal close packing, with spacing $d = 0.9h$ and kernel radius $h = 0.032$ m. Each particle has three translational degrees of freedom and mass

$$
m = 0.8 \rho d^3 \approx 19.1 \text{ g}, \qquad \rho = 1000 \text{ kg/m}^3.
$$

**Fluid model.** Incompressibility is imposed through kernel-based density constraints, regularised by $\epsilon = 10^{-3}$ with relaxation time $\tau = 4\Delta t$. Artificial pressure ($k = 0.01$, $n = 4$) counteracts particle clumping. Viscosity, cohesion and fluid contact friction are inactive.

**Solver.** A Barzilai–Borwein iterative solver runs in sliding mode, with at most 40 iterations and tolerance $10^{-3}$. Container friction is 0.4.

**Collision detection.** The multicore broadphase uses $2 \times 2 \times 2$ bins, followed by hybrid narrowphase with a $0.05h$ envelope.

**Time integration.** The step is $\Delta t = 1$ ms. Headless runs cover 1 s (1000 steps); VSG runs continue until the window closes.

**Caveat.** `QuatFromAngleY(-10)` expects radians, so the container is rotated about 147° (modulo $2\pi$), not $-10^\circ$. `QuatFromAngleY(-10 * CH_DEG_TO_RAD)` is probably intended.

<img src="./fig_1.svg" width="100%">
