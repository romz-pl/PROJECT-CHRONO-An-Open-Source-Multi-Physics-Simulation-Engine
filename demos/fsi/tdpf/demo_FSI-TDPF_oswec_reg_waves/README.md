# demo_FSI-TDPF_oswec_reg_waves

This Project Chrono program **[demo_FSI-TDPF_oswec_reg_waves.cpp](./demo_FSI-TDPF_oswec_reg_waves.cpp)** simulates an Oscillating Surge Wave Energy Converter (OSWEC): a bottom-hinged flap excited by regular waves. It couples multibody dynamics with a Time-Domain Potential Flow (TDPF) fluid model, which reads precomputed hydrodynamic data from an HDF5 file instead of resolving the flow on a CFD mesh.

The mechanical model uses `ChSystemSMC` with two rigid bodies, a flap and a base, with prescribed masses and inertias. The base is welded to the ground, and a revolute joint lets the flap pitch about the $y$-axis. Collisions are disabled.

The incident wave has amplitude $A = 0.1$ m and period $T = 6$ s, giving $\omega = 2\pi/T \approx 1.047$ rad/s. Gravity is 9.81 m/s².

Fluid and multibody solvers share a fixed time step of 0.01 s, covering 100 s by default (about 10,000 steps). Linear systems are solved with sparse QR factorisation, with a conditioning factor of $10^{-3}$ applied to generalised masses and forces to improve matrix conditioning. The iteration limit and diagonal preconditioner apply only if an iterative solver, such as GMRES, is selected.

The main output is flap rotation, in degrees, against time. Note that the CSV header incorrectly describes heave and drift columns. Optional real-time pacing and visualisation do not change the time step.

<img src="./fig_1.svg" width="100%">
