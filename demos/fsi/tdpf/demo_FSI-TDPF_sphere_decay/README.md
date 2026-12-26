# demo_FSI-TDPF_sphere_decay

This Project Chrono program **[demo_FSI-TDPF_sphere_decay.cpp](./demo_FSI-TDPF_sphere_decay.cpp)** simulates the free heave decay of a floating sphere, a standard hydrodynamic validation case. It couples a multibody dynamics system (`ChSystemNSC`) with a time-domain potential flow (TDPF) fluid model through `ChFsiSystemTDPF`.

Instead of discretising the water and solving Navier–Stokes equations, the fluid solver reads precomputed hydrodynamic data for the sphere from an HDF5 file. Such data are typically produced by a frequency-domain boundary element method.

The sphere, of mass 261.8 tonnes, starts with its centre at $z=-1$ m under gravity of $9.81$ m/s². Presumably this is below equilibrium, so it oscillates while radiating waves, and its amplitude decays.

Multibody and fluid solvers share a fixed step, $\Delta t = 0.015$ s, up to a default end time of 100 s (about 6,700 steps). The algebraic solver is the iterative Barzilai–Borwein method, limited to 300 iterations with diagonal preconditioning. The code does not select a time integrator, so Chrono's default applies. Collision is disabled, and an optional weld, off by default, can lock the sphere to ground.

Each iteration records time and heave position, then advances the coupled system. Results are written to a text file and optionally plotted. Real-time pacing and visualisation affect execution and presentation, not the numerical formulation.

<img src="./fig_1.svg" width="100%">
