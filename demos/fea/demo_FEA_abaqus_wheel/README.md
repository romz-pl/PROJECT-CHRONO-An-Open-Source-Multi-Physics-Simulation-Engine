# demo_FEA_abaqus_wheel

This Project Chrono demo **[demo_FEA_abaqus_wheel.cpp](./demo_FEA_abaqus_wheel.cpp)** simulates a deformable tractor tyre rolling over a floor strewn with 150 loose rigid blocks, coupling nonlinear multibody dynamics with finite element analysis.

The tyre is a tetrahedral mesh imported from an Abaqus file, with quadratic elements reduced to linear ones. Its rubber-like elastic material has Young’s modulus $E = 16$ MPa, Poisson ratio $\nu = 0.4$, density 1000 kg/m³ and stiffness-proportional Rayleigh damping $\beta = 0.004$. Selected nodes are constrained to an 80 kg rigid rim, while a 10 kPa pressure load on designated faces represents inflation.

Contact uses Chrono’s smooth (penalty-based) method, with Bullet collision detection. The tyre’s contact surface is a node cloud, which is inexpensive but can miss penetration through element faces. Initial nodal velocities combine translation at 3 m/s with rotation satisfying $\omega = v/r$.

Time integration uses linearised implicit Euler with a 1 ms step, trading accuracy and some numerical dissipation for speed. Each step solves a sparse system using the PARDISO direct solver from Intel MKL, with the sparsity pattern locked to reduce repeated analysis. The HHT settings are inactive because that integrator is not selected.

One apparent bug: the intended settings for `mysurfmaterial2` overwrite `mysurfmaterial`. Consequently, the floor and tyre use $E = 300$ kPa, while the blocks retain default material properties.

<img src="./fig_1.svg" width="100%">
