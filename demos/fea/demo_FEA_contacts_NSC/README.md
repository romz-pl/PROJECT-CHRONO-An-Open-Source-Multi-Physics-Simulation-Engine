# demo_FEA_contacts_NSC

This program **[demo_FEA_contacts_NSC.cpp](./demo_FEA_contacts_NSC.cpp)** simulates deformable bodies falling under gravity onto a fixed floor, using finite elements coupled with non-smooth contact dynamics (`ChSystemNSC`). Contact and Coulomb friction are imposed as complementarity-type constraints rather than penalty forces, with friction coefficient $0.3$ and zero restitution.

The user selects a box or triangle-mesh floor, and either nine stacked tetrahedral beams or a tetrahedral tractor tyre. Solids use linear elasticity ($E = 2 \times 10^5$ Pa, $\nu = 0.3$, $\rho = 1000$ kg/m³) with stiffness-proportional Rayleigh damping. Chrono's mesh loaders build corotational tetrahedra, accommodating large rotations under small strains. A separate 12-element ANCF cable captures large-deflection beam behaviour.

Collision detection uses Bullet. Tetrahedral boundaries form contact triangle meshes with a $2$ mm sphere-swept layer for robustness, while the cable uses a node cloud of radius $25$ mm. Consequently, cable contact is resolved only at nodes.

Time integration uses a fixed $5$ ms step. Each step is solved by ADMM, which handles stiffness matrices together with frictional constraints, using Pardiso MKL for the inner sparse linear systems. Settings include warm starting, at most 60 iterations, primal and dual tolerances of $10^{-4}$, and balanced adaptive penalty updates. Up to four threads are used.

<img src="./fig_1.svg" width="100%">

