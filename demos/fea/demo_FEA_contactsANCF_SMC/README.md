# demo_FEA_contactsANCF_SMC

This Project Chrono program **[demo_FEA_contactsANCF_SMC.cpp](./demo_FEA_contactsANCF_SMC.cpp)** simulates the transient dynamics and contact of flexible bodies under gravity ($g = 9.8$ m/s²). A shell mesh, loaded from `Plate.mesh`, and a cable of eight elements interact with each other and with a fixed rigid ground box.

Both flexible bodies use the Absolute Nodal Coordinate Formulation (ANCF), which handles large rotations and deformations. The shells are single-layer `ChElementShellANCF_3423` elements (thickness 0.01 m, $E = 10^8$ Pa, $\nu = 0.3$) with structural damping. The cable ($E = 10^7$ Pa, diameter 0.02 m) uses Rayleigh damping.

Contact follows the penalty-based Smooth Contact (SMC) method, with friction 0.3 and restitution 0.5. Bullet performs collision detection. Both meshes are represented as node clouds, each node carrying a small contact radius. This is inexpensive, but may miss penetration between nodes on coarse meshes.

Time integration uses the implicit HHT scheme ($\alpha = -0.2$), which adds controlled numerical damping of high frequencies. The time step is $5 \times 10^{-4}$ s, with up to 200 nonlinear iterations. Each linear system is solved by MINRES with diagonal preconditioning and warm starting, limited to 150 iterations. A PardisoMKL direct solver is provided but commented out.

The loop advances until the visualisation window closes, printing cable node heights and contact point elevations.

<img src="./fig_1.svg" width="100%">

