# demo_FEA_electrostatics

This program **[demo_FEA_electrostatics.cpp](./demo_FEA_electrostatics.cpp)** uses Project Chrono's finite element module to solve a steady electrostatic problem on a tetrahedral mesh loaded from an Abaqus `.INP` file. For a charge-free dielectric, the electric potential $V$ satisfies

$$
\nabla \cdot (\varepsilon \nabla V) = 0, \qquad \mathbf{E} = -\nabla V
$$

with uniform permittivity set to $\varepsilon = 1$.

Each node carries one scalar unknown, the potential. Dirichlet conditions fix the node set `IMPV1` at 0 V and `IMPV2` at 21 V. No condition is prescribed on the remaining boundaries, which in the standard Galerkin formulation implies zero normal flux (natural Neumann condition).

Finite element discretisation yields a sparse linear system $\mathbf{K}\mathbf{V} = \mathbf{f}$, driven by the imposed potentials. A single `DoStaticLinear()` call solves it, without time integration or nonlinear iteration. The solver is MINRES with diagonal (Jacobi) preconditioning, at most 300 iterations and a tolerance of $10^{-20}$. This tolerance is extremely strict for double-precision arithmetic, so the iteration limit may well determine termination. Convergence should be checked in the verbose output.

Post-processing maps nodal potentials to a colour scale from $-0.1$ to $24$, overlays the surface wireframe and draws element-wise vector glyphs representing the field. The subsequent loop only renders the static solution.

<img src="./fig_1.svg" width="100%">

