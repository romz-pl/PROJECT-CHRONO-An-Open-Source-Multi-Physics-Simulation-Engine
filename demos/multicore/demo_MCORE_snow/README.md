# demo_MCORE_snow

This program **[demo_MCORE_snow.cpp](./demo_MCORE_snow.cpp)** simulates a particle-based snowball striking a fixed box tilted by −45° about the Y axis, under gravity (Z up). It uses Project Chrono’s multicore module with non-smooth contact (NSC), treating contact as a complementarity-type problem rather than using penalty forces.

The snowball is a sphere of radius 0.2 m, filled by hexagonal close-packed sampling at 0.032 m spacing and launched downwards at 5 m/s. Each particle’s mass follows from a density of 400 kg/m³ and an estimated particle volume, giving about 10.5 g.

The compile-time switch `USE_RIGID` selects `ChParticleContainer` rather than `ChFluidContainer`, with cohesion 0.1 and zero friction within the container. Elastic constants (Young’s modulus 1.4 MPa, Poisson’s ratio 0.2), Lamé parameters and hardening coefficients are also assigned. Their presence alone does not establish that an elastoplastic snow model is active.

Time integration uses a fixed 1 ms step. A Barzilai–Borwein solver performs up to 40 sliding-mode iterations, with zero tolerance. Collision detection uses hybrid narrowphase, 2×2×2 broadphase bins and eight threads.

The centre of mass is recorded after every step. Without VSG visualisation, the run lasts about 1 s. Optional gnuplot output shows its vertical position.

A second, box-shaped particle set is prepared but never added to the system.

<img src="./fig_1.svg" width="100%">
