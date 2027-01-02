# demo_FEA_checkpoint


This Project Chrono program **[demo_FEA_checkpoint.cpp](./demo_FEA_checkpoint.cpp)** tests checkpoint and restart of a transient, nonlinear finite element simulation. The model is a 5 m cantilever beam with a $0.1 \times 0.1$ m cross-section ($E = 400$ MPa, $\nu = 0$, $\rho = 8000$ kg/m³), discretised with eight ANCF 3243 beam elements. Each node carries a position and three gradient vectors (12 degrees of freedom), and the root node is fixed.

A tip force along $Z$ is ramped smoothly over $t_c = 2$ s:

$$
F_z(t) = \frac{F_{\max}}{2}\left(1 - \cos\frac{\pi t}{t_c}\right), \quad F_{\max} = -500\ \text{N}
$$

It then stays constant. Although gravity is set on the system, automatic gravity is disabled for the mesh, so the beam has no self-weight.

Time integration uses the implicit HHT scheme ($\alpha = -0.2$) with a 1 ms step, up to 100 nonlinear iterations, a $10^{-5}$ absolute tolerance and a Jacobian update every step. Material damping is zero, so HHT provides numerical dissipation. Linear systems are solved by Pardiso MKL, with sparsity-pattern learning and locking.

At $t = 7$ s, the state of the first system is written to an ASCII checkpoint and loaded into an identically constructed second system, which continues the simulation. Continuity is judged only visually: no quantitative comparison with an uninterrupted reference run is performed.

<img src="./fig_1.svg" width="100%">

