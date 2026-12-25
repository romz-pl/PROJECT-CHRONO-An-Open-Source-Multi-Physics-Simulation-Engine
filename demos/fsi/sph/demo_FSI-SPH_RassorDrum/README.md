# demo_FSI-SPH_RassorDrum

This Project Chrono demo **[demo_FSI-SPH_RassorDrum.cpp](./demo_FSI-SPH_RassorDrum.cpp)** simulates a RASSOR excavator drum driving over deformable granular soil, coupling multibody dynamics with Smoothed Particle Hydrodynamics (SPH).

The soil uses a continuum representation: an elastoplastic material with $\mu(I)$ rheology, density 1700 kg/m³, Young’s modulus 1 MPa, Poisson ratio 0.3 and no cohesion. Equal static and limiting friction coefficients (0.7) make the friction effectively rate-independent. Self-weight initialises the pressure field.

The default discretisation uses 5 mm particle spacing, a cubic spline kernel, RK2 integration, bilateral artificial viscosity and PPST/XSPH particle shifting. Adami boundary conditions act through boundary particles on the walls and drum. The domain is periodic laterally, and an active domain limits computational work.

The drum, chassis and axle are connected by prismatic joints and a rotational motor. Prescribed translation (0.15 m/s) and rotation (2.09 rad/s) impose a slip of about 64%, while the axle remains free to sink vertically under gravity.

Time stepping is adaptive by default, starting from $10^{-4}$ s, with a $5 \times 10^{-4}$ s communication interval. The run ends after 20 s or when the drum reaches the container’s end.

Outputs include wheel motion, actuator forces (including drawbar pull), motor torque, optional particle data and the real-time factor.


<img src="./fig_1.svg" width="100%">
