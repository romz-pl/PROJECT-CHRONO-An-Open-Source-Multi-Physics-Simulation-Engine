# demo_FEA_beamsANCF

This Project Chrono program **[demo_FEA_beamsANCF.cpp](./demo_FEA_beamsANCF.cpp)** simulates the transient response of a square cantilever beam using the Absolute Nodal Coordinate Formulation (ANCF). The beam is 5 m long with a 0.1 m × 0.1 m cross-section, $\rho = 8000$ kg/m³, $E = 400$ MPa and $\nu = 0$.

The user selects one of two discretisations, each with eight elements:

- **ANCF 3243:** two-node elements whose nodes carry position and three gradient vectors.
- **ANCF 3333:** three-node elements whose nodes carry position and two cross-sectional gradients.

The root node is fully fixed. A tip force along $-Z$ ramps smoothly to 500 N over $t_c = 2$ s, then remains constant:

$$
F_z(t) = -250\left(1 - \cos\frac{\pi t}{t_c}\right), \quad t < t_c
$$

Time integration uses the implicit HHT scheme ($\alpha = -0.2$) with a 10 ms step, up to 100 nonlinear iterations, and an absolute tolerance of $10^{-5}$. The Jacobian is updated every step. Linear systems are solved with Intel MKL PARDISO, reusing a locked sparsity pattern. Element damping is zero, so dissipation is primarily numerical.

Although gravity is set on the system, it is disabled for the mesh.

Despite the "small displacement" header, linear Euler–Bernoulli theory predicts a static tip deflection of 6.25 m, exceeding the beam length. The response is therefore strongly geometrically nonlinear. The program provides visualisation only, without quantitative validation or a fixed end time.

<img src="./fig_1.svg" width="100%">

