# demo_FSI-SPH_Poiseuille_flow

This program **[demo_FSI-SPH_Poiseuille_flow.cpp](./demo_FSI-SPH_Poiseuille_flow.cpp)** uses Smoothed Particle Hydrodynamics (SPH) to simulate laminar flow between two parallel plates. The domain measures $0.2 \times 0.1 \times 0.2$ m, with initial particle spacing $\Delta x = 0.01$ m. The top and bottom walls use three layers of boundary-condition-enforcing particles, while periodicity represents an unbounded channel in the streamwise and spanwise directions.

A body force $f_x = 0.01$ m/s² drives the flow, with gravity disabled. With $\rho = 1000$ kg/m³ and $\mu = 1$ Pa·s, the kinematic viscosity is $\nu = 10^{-3}$ m²/s. The expected steady profile is parabolic:

$$
u(z) = \frac{f_x}{2\nu} z (H - z),
$$

where $z$ is measured from the lower wall and $H$ is the effective channel height.

Time integration uses second-order Runge–Kutta with $\Delta t = 2$ ms over 10 s (about 5,000 steps). The fluid is weakly compressible, using an isothermal equation of state. Consistent gradient and Laplacian discretisations improve operator accuracy. Particle shifting and δ-SPH are disabled, and the density reinitialisation interval of 10,000 steps is never reached.

Particle data are saved at 20 frames per simulated second. The code performs no analytical error calculation or convergence study. Since the viscous time scale is several seconds, the final state may still be slightly short of steady.


<img src="./fig_1.svg" width="100%">

