# demo_FEA_cables

This Project Chrono program **[demo_FEA_cables.cpp](./demo_FEA_cables.cpp)** simulates the transient dynamics of flexible cables using gradient-deficient ANCF (Absolute Nodal Coordinate Formulation) beam elements. Each node carries a global position and a slope vector, which captures large displacements and rotations with axial and bending deformation, but no torsion or cross-section shear.

The model is a `ChSystemSMC` under gravity along the negative $z$-axis. Geometry, material properties and constraints come from `Model3`, defined in `FEAcables.h` (not shown). Chrono may use up to four threads, while Eigen is restricted to one.

Time integration uses linearised implicit Euler with a fixed step $h = 10^{-3}$ s. Each step solves one linearised system, without Newton iterations, trading some accuracy and numerical damping for speed and robustness.

The default linear solver is sparse QR, with sparsity-pattern learning and locking to reduce repeated setup costs. The alternatives are sparse LU and MINRES. The latter uses diagonal preconditioning, warm starting, at most 200 iterations and a tight $10^{-14}$ tolerance.

The bending moment $M_y$ is visualised on a colour scale from $-0.4$ to $0.4$. Optional output, disabled by default, records time, nodal positions and slopes. The simulation has no fixed end time and runs until the visualisation stops.

<img src="./fig_1.svg" width="100%">
