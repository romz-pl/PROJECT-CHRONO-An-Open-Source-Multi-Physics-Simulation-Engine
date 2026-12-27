# demo_ROBOT_Viper_WheelSlope_CRM

This Project Chrono demo **[demo_ROBOT_Viper_WheelSlope_CRM.cpp](./demo_ROBOT_Viper_WheelSlope_CRM.cpp)** simulates a VIPER rover wheel on sloped, deformable granular terrain in a single-wheel test rig. It couples multibody dynamics two-way with GPU-based Smoothed Particle Hydrodynamics (SPH).

The soil is treated as a continuum (CRM) with density $1760\ \mathrm{kg/m^3}$, Young's modulus $1$ MPa, Poisson ratio $0.3$ and friction coefficient $0.793$. Because the static and limiting friction coefficients are equal, the $\mu(I)$ friction law is effectively rate-independent.

The default discretisation uses particle spacing $\Delta x = 10$ mm (roughly 750,000 soil particles), smoothing length $h = 1.2\,\Delta x$, a cubic spline kernel, second-order Runge–Kutta integration and time step $\Delta t = 2 \times 10^{-4}$ s. The solvers exchange data every $5\,\Delta t$.

Stabilisation relies on bilateral artificial viscosity and PPST/XSPH particle shifting. Container walls and wheel carry boundary-condition-enforcing (BCE) markers, using the Adami formulation by default. The lateral direction is periodic, initial stresses reflect self-weight, and an active domain limits computation to the wheel's vicinity.

Tilting the gravity vector represents the slope. A motor imposes angular velocity, while prismatic joints permit longitudinal and vertical motion. The program records kinematics, slip, torque and runtime performance.

**Caveat:** the linear actuator is never initialised or added to the system, so the reported drawbar pull is meaningless.


<img src="./fig_1.svg" width="100%">

