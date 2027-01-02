# demo_FEA_contacts_SMC

This program **[demo_FEA_contacts_SMC.cpp](./demo_FEA_contacts_SMC.cpp)** simulates deformable and rigid bodies falling under gravity onto a fixed box floor, using Project Chrono's smooth-contact (SMC) formulation. Contacts are treated with a penalty method: Bullet detects collisions, and contact forces follow from local interpenetration and material properties (Young's modulus $10^5$ Pa, friction 0.3, restitution 0.2).

Two finite element models are used. Four instances of a tetrahedral beam mesh, randomly rotated about the vertical axis and stacked, use four-node corotational elements, which accommodate large rotations while assuming small strains. The material is linear elastic ($E = 10$ MPa, $\nu = 0.3$, $\rho = 1000$ kg/m³) with Rayleigh stiffness damping. A separate cable is discretised into ten ANCF (Absolute Nodal Coordinate Formulation) elements, suited to large deflections.

Contact representations differ: tetrahedral bodies expose boundary triangles with a 2 mm swept-sphere layer, while the cable uses a node cloud of radius 25 mm. A rigid cube and sphere also participate.

Time integration advances in 0.5 ms steps using Chrono's default linearised implicit Euler scheme. Each linear system is solved by MINRES with diagonal preconditioning and warm starting, capped at 40 iterations. The requested tolerance of $10^{-12}$ is very tight, so the iteration cap will probably often govern accuracy.

<img src="./fig_1.svg" width="100%">

