# demo_FSI-SPH_Flexible_Toroidal_Tire

This Project Chrono program **[demo_FSI-SPH_Flexible_Toroidal_Tire.cpp](./demo_FSI-SPH_Flexible_Toroidal_Tire.cpp)** simulates a flexible toroidal tyre rolling on deformable, cohesive soil by coupling multibody dynamics, finite elements and smoothed particle hydrodynamics (SPH).

The soil is treated as a continuum (CRM-SPH) with density $1700\ \mathrm{kg/m^3}$, Young’s modulus $1\ \mathrm{MPa}$, Poisson ratio $0.3$, cohesion $2\ \mathrm{kPa}$ and a $\mu(I)$ friction law. Since $\mu_s = \mu_2 = 0.5$, friction is effectively rate-independent. Discretisation uses $10\ \mathrm{mm}$ particle spacing, a cubic spline kernel, second-order Runge–Kutta integration, PPST/XSPH particle shifting, artificial viscosity and Adami boundary conditions. The domain is periodic laterally, particles start with depth-dependent pressure, and active domains restrict computation to the tyre’s vicinity.

The tyre comprises $30 \times 6 = 180$ ANCF shell elements (210 nodes) with $E = 10\ \mathrm{MPa}$, thickness $14\ \mathrm{mm}$ and structural damping. Its edge nodes are constrained to the rim. Prismatic joints permit longitudinal and vertical motion, while a motor prescribes rotation at $1\ \mathrm{rad/s}$. Forward motion, sinkage and slip therefore emerge from tyre–soil interaction.

Fluid and multibody solvers share a fixed $0.25\ \mathrm{ms}$ step, giving 40,000 steps over $10\ \mathrm{s}$. The multibody system uses Pardiso MKL, when available, or diagonally preconditioned MINRES. Outputs include particle data, solid data and VTK meshes at 20 frames per second.


<img src="./fig_1.svg" width="100%">
