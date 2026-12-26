# demo_FSI-TDPF_sphere_irreg_waves

This Project Chrono program **[demo_FSI-TDPF_sphere_irreg_waves.cpp](./demo_FSI-TDPF_sphere_irreg_waves.cpp)** simulates a floating sphere heaving in irregular waves. It couples multibody dynamics with time-domain potential flow (TDPF), using precomputed hydrodynamic coefficients from an HDF5 file rather than solving the fluid field at run time.

The 261.8-tonne sphere starts at $z = -2$ m. A prismatic joint restricts it to vertical motion. A spring-damper is included, but both coefficients are zero, so it applies no force.

The sea state follows a Pierson–Moskowitz spectrum with significant wave height $H_s = 4$ m and peak period $T_p = 8$ s. It is configured with 1000 frequencies spanning 0.001–1 Hz. A 60-second ramp limits start-up transients.

Both fluid and multibody solvers use a fixed step $\Delta t = 0.015$ s, giving roughly 6,700 steps over the default 100 s. This leaves only about 40 s of fully ramped response, too short for reliable wave statistics.

Chrono's non-smooth contact system (`ChSystemNSC`) handles the mechanics, although collision is disabled for the sphere. Linear systems are solved by GMRES with diagonal preconditioning and at most 300 iterations. No time integrator is selected explicitly, so Chrono's default applies.

At every step, the program records time and heave position, then advances the coupled system. The history is written to a text file, with optional visualisation, snapshots and plotting.

<img src="./fig_1.svg" width="100%">

