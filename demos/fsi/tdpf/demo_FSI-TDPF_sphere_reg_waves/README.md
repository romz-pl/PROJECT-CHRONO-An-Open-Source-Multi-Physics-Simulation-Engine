# demo_FSI-TDPF_sphere_reg_waves

This program **[demo_FSI-TDPF_sphere_reg_waves.cpp](./demo_FSI-TDPF_sphere_reg_waves.cpp)** simulates a floating sphere in regular waves, coupling Chrono’s multibody dynamics with a time-domain potential-flow (TDPF) fluid model. Instead of discretising the fluid, it reads precomputed hydrodynamic data for the body from an HDF5 file, making it far cheaper than volume-resolving CFD.

The 261.8 t sphere is constrained to heave by a prismatic joint and connected to ground through a linear damper ($10^5$ N·s/m, zero spring stiffness), resembling an idealised wave-energy power take-off. Waves have amplitude 2.5 m and period 5 s, giving $\omega = 2\pi/T \approx 1.26$ rad/s. The sphere starts at $z=-2$ m, so an initial transient is expected if equilibrium lies at $z=0$, as its mass suggests.

The fluid and multibody solvers share a fixed 0.015 s step (about 333 steps per wave period) over a default 100 s. The multibody system uses non-smooth contact formulation (`ChSystemNSC`), although collisions are disabled. Its constraints are solved by the iterative Barzilai–Borwein method with diagonal preconditioning and at most 300 iterations.

Heave displacement is recorded at every step and optionally plotted. Real-time pacing and visualisation affect execution, not the time step.

Note that the 5 m wave height is large relative to the apparent 5 m radius, straining linear potential-flow assumptions.


<img src="./fig_1.svg" width="100%">
