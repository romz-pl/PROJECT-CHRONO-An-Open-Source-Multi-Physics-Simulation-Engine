# demo_ROBOT_Viper_CRM

This Project Chrono demo **[demo_ROBOT_Viper_CRM.cpp](./demo_ROBOT_Viper_CRM.cpp)** simulates a Viper rover driving over deformable, bumpy terrain by coupling multibody dynamics with a GPU-based Smoothed Particle Hydrodynamics (SPH) solver.

The soil follows the Continuum Representation Model (CRM), which treats granular material as an elastoplastic continuum with density $1700\ \mathrm{kg/m^3}$, Young's modulus 1 MPa, Poisson's ratio 0.3, cohesion 5 kPa and friction coefficient 0.7. Because the static and limiting friction coefficients are equal, the $\mu(I)$ friction law loses its rate dependence.

Particles are initially spaced 0.03 m apart, with kernel length $h = 1.3 \ast 0.03 = 0.039$ m. Time integration uses second-order Runge–Kutta with variable step size. Stabilisation relies on artificial bilateral viscosity, and boundaries use the Adami formulation. Consistency corrections for gradient and Laplacian operators are disabled, favouring speed over accuracy.

The rover uses Chrono's non-smooth contact (complementarity) formulation. Its four wheels carry boundary-condition-enforcing (BCE) markers, providing two-way fluid–solid interaction. The multibody and SPH solvers advance concurrently, exchanging data every 2.5 ms. Active boxes of side 0.6 m around the wheels restrict computation to nearby particles.

The $12 \times 3$ m terrain patch is generated from a heightmap and bounded only by a bottom wall. The simulation covers 30 s and records timing statistics.

<img src="./fig_1.svg" width="100%">
