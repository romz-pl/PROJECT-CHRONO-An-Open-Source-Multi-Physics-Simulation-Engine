# demo_PERI_elastic

This Project Chrono demo **[demo_PERI_elastic.cpp](./demo_PERI_elastic.cpp)** simulates a deformable block struck by a rigid sphere using **peridynamics**, a meshfree, nonlocal formulation. Instead of evaluating spatial derivatives on a finite element mesh, it sums pairwise bond forces between nodes lying within a finite horizon, which makes discontinuities such as cracks natural to represent.

The $3 \times 1.5 \times 3$ m block is filled with nodes at spacing $h = 4/15$ m and density 1000 kg/m³. The horizon is $1.7h$, and a collision radius of $0.4h$ lets interface nodes take part in contact. The material is linear bond-based elastic, with Young's modulus 45 MPa, Poisson's ratio fixed at $1/4$, and Rayleigh damping coefficient $\beta = 10^{-4}$. Nodes with $x < -1.3$ are fixed, providing a Dirichlet-type constraint.

A sphere of radius 0.7 m and density 7000 kg/m³ starts with a downward velocity of 5.5 m/s, under gravity. Contact uses Chrono's non-smooth (complementarity-based) formulation with Bullet collision detection, a friction coefficient of 0.2, and 0.2 mm collision margins. Iterative solvers are capped at 25 iterations.

Initial bonds are generated once, then the system advances with a fixed 0.5 ms time step. State is exported to Blender every 20 steps (10 ms). No bond failure threshold is set explicitly, so fracture behaviour depends on the material class defaults.


<img src="./fig_1.svg" width="100%">
