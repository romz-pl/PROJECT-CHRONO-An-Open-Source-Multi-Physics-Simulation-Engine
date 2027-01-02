# demo_FEA_cablesMUMPS

This program **[demo_FEA_cablesMUMPS.cpp](./demo_FEA_cablesMUMPS.cpp)** simulates the transient dynamics of flexible cables with Project Chrono's finite element module. The cables are discretised with gradient-deficient ANCF (Absolute Nodal Coordinate Formulation) beam elements. Each node carries a global position and one slope vector, which captures large displacements, large rotations, stretching and bending, but neglects shear and torsion. Geometry, material properties and boundary conditions come from `Model3` in `FEAcables.h`, which is not shown.

The system is a `ChSystemSMC` with gravity along the negative $z$ axis. Time integration uses linearised implicit Euler with a fixed step $h = 0.01$ s, solving one linearised system per step instead of iterating Newton's method to convergence:

$$
\left(M - h\frac{\partial f}{\partial v} - h^2\frac{\partial f}{\partial x}\right)\Delta v = h f + h^2\frac{\partial f}{\partial x}v
$$

Constraints enter through Lagrange multipliers. The scheme is first-order accurate and well suited to stiff problems, but its numerical damping can artificially reduce oscillation amplitudes.

The MUMPS sparse direct solver, configured with one thread, handles each linear system. Its sparsity pattern is learned and then locked, reducing repeated setup cost while the topology remains unchanged.

The loop runs until the window closes, visualising bending moment $M_y$ over the range $[-0.4, 0.4]$ and marking nodes with dots.


<img src="./fig_1.svg" width="100%">
