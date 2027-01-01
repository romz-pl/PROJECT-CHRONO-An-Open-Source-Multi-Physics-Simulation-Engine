# demo_FEA_basic

This program **[demo_FEA_basic.cpp](./demo_FEA_basic.cpp)** demonstrates linear static finite element analysis in Project Chrono. Each test builds a system containing one element, assigns nodal forces, constrains selected nodes to a fixed body, and calls `DoStaticLinear()`.

Four corotational solid elements are exercised: 4-node and 10-node tetrahedra, and 8-node and 20-node hexahedra. All use isotropic linear elasticity with Poisson's ratio 0.3, while Young's modulus and geometry vary between tests. The 20-node brick selects reduced integration (8 Gauss points instead of 27), which lowers cost and can alleviate locking, but may introduce spurious zero-energy modes.

The resulting sparse system, including constraints, is solved iteratively using MINRES, suited to symmetric indefinite matrices, with diagonal preconditioning, at most 100 iterations and tolerances of $10^{-10}$ or $10^{-12}$. Positions, displacements, reactions or volume are printed. The spring test is disabled as not working.

The tests illustrate API usage rather than verify accuracy: there are no analytical comparisons or mesh-convergence studies. Quadratic elements leave mid-edge nodes on the supported face unconstrained. Equal forces on the 20-node brick's corner and mid-edge nodes do not represent a uniform traction. Finally, the 8-node case implies roughly 19% nominal compressive strain, beyond the usual small-strain assumption.

<img src="./fig_1.svg" width="100%">
