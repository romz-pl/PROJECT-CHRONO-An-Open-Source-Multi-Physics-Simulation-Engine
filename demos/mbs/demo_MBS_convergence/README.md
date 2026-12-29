# demo_MBS_convergence

This Project Chrono demo **[demo_MBS_convergence.cpp](./demo_MBS_convergence.cpp)** tests contact-solver convergence on deliberately ill-conditioned problems. It uses `ChSystemNSC`, a non-smooth contact formulation in which contact and friction form a complementarity-type problem, with Bullet handling collision detection.

The main test is a vertical stack of 15 spheres. The top sphere is 100 times heavier than each of the others, a high mass ratio that typically slows iterative solvers. A separate dense sphere, dropped onto the floor, provides a single-contact reference for compliance.

The contact material has friction $\mu = 0.4$, zero restitution, damping factor 0.1, and equal normal and tangential compliance:

$$
C = \frac{0.001}{1200} \approx 8.3 \times 10^{-7}\ \mathrm{m/N}
$$

The program prints the expected bottom contact force (about 37.5 kN in magnitude) and the side sphere's static deformation (about 27 mm).

Time integration uses a fixed 5 ms step. The Barzilai–Borwein solver is limited to 120 iterations with tolerance $10^{-6}$. The maximum penetration recovery speed is set to $10^6$, effectively removing the cap so it cannot distort compliant reaction forces.

Before each step, stack spheres are reset to a common vertical axis with identity rotation. This suppresses toppling and isolates vertical convergence, although velocities are not reset. Irrlicht displays the motion and a live convergence plot.

<img src="./fig_1.svg" width="100%">
