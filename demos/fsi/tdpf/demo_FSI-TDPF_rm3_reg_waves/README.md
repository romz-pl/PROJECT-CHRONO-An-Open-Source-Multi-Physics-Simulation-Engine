# demo_FSI-TDPF_rm3_reg_waves

This Project Chrono program **[demo_FSI-TDPF_rm3_reg_waves.cpp](./demo_FSI-TDPF_rm3_reg_waves.cpp)** simulates the RM3 two-body configuration in regular waves, coupling multibody dynamics with a time-domain potential flow (TDPF) fluid model. Hydrodynamic data are read from `rm3.h5`, so no flow field is meshed or solved at run time. The incident wave has amplitude 1 m and period 3 s:

$$
\omega = \frac{2\pi}{T} \approx 2.09\ \text{rad/s}
$$

The mechanical model comprises a float (about 726 t) and a submerged plate (about 887 t), with prescribed masses and inertias. A prismatic joint constrains their relative motion to vertical translation. A power take-off spring-damper connects them, but its damping is set to zero and no stiffness is specified, so no power extraction is modelled. A spherical top body, attached to the plate by a revolute joint, receives no hydrodynamic loading.

Time integration uses the implicit HHT scheme with a fixed step of 0.01 s, shared by the fluid and multibody solvers. Linear systems are solved by GMRES with diagonal preconditioning and at most 300 iterations. The default end time is 100 s, roughly 10,000 steps or 33 wave periods.

Each step records float heave, plate heave and float drift. Results are written after the loop, and optionally plotted with Gnuplot. VSG rendering at 30 frames per second and soft real-time pacing do not alter the time step.

<img src="./fig_1.svg" width="100%">

