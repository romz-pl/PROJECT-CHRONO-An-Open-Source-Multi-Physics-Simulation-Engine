# demo_FEA_cables_curved

This Project Chrono program **[demo_FEA_cables_curved.cpp](./demo_FEA_cables_curved.cpp)** simulates the transient dynamics of a flexible open ring spinning freely without gravity. The ring, of radius $0.5$ m and spanning $280^\circ$, is discretised with 14 Absolute Nodal Coordinate Formulation (ANCF) cable elements. Each of the 15 nodes carries a position and a slope vector, giving 90 degrees of freedom and naturally accommodating large displacements and rotations.

The curved initial configuration is stress-free. Initial conditions prescribe a rigid-body rotation at $\omega = 4$ rad/s about the centre of mass:

$$
\mathbf{v}_i = \boldsymbol{\omega} \times (\mathbf{r}_i - \mathbf{r}_c), \qquad \dot{\mathbf{s}}_i = \boldsymbol{\omega} \times \mathbf{s}_i
$$

where $\mathbf{r}_i$ and $\mathbf{s}_i$ are the nodal position and slope. Inertial loading opens the ring and excites vibrations, which Rayleigh damping (coefficient $0.04$) dissipates until a steadily rotating, constant shape emerges.

Time integration uses the implicit Hilber–Hughes–Taylor (HHT) scheme with $\alpha = -0.1$, a fixed step of $10^{-3}$ s, at most 20 nonlinear iterations and an absolute tolerance of $10^{-5}$. According to the source comments, HHT preserves angular momentum much better than implicit Euler. Linear systems are solved by sparse LU factorisation, with the sparsity pattern learned once and locked for efficiency.

The distance between the free ends is reported every $0.5$ s, while colour mapping visualises the bending moment $M_y$.

<img src="./fig_1.svg" width="100%">

