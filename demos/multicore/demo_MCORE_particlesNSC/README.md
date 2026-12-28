# demo_MCORE_particlesNSC

This program **[demo_MCORE_particlesNSC.cpp](./demo_MCORE_particlesNSC.cpp)** simulates a granular drop: particles with three translational degrees of freedom fall under gravity ($g = 9.81$ m/s²) inside a closed, fixed box.

Roughly 1,000 particles are sampled on a regular grid (spacing 0.016 m) within a sphere of radius 0.1 m, centred at $z = -0.2$ m. They start at rest, each with mass 0.1 kg.

Contact uses the non-smooth contact (NSC) method. Instead of deriving penalty forces from overlap, it enforces non-penetration through complementarity, conceptually

$$
0 \le \gamma_n \perp \Phi \ge 0,
$$

where $\gamma_n$ is the normal contact impulse and $\Phi$ the gap. A small compliance ($10^{-6}$) regularises the particle constraints.

Each 1 ms time step performs collision detection (multicore broadphase with $2 \times 2 \times 2$ bins and hybrid narrowphase), then solves the contact problem iteratively using the Barzilai–Borwein method: sliding mode, at most 40 iterations, tolerance $10^{-3}$, on 8 threads. Particle friction and cohesion are zero.

Without VSG visualisation, the code advances 1,000 steps (1 s of physical time). It records no results, so accuracy, penetration and solver convergence cannot be assessed from its output.

One caveat: `QuatFromAngleY(-10)` expects radians. The box is therefore rotated by about $147^\circ$ (modulo $2\pi$), probably not the intended $-10^\circ$ tilt.

<img src="./fig_1.svg" width="100%">
