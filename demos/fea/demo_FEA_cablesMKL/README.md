# demo_FEA_cablesMKL

This Project Chrono program **[demo_FEA_cablesMKL.cpp](./demo_FEA_cablesMKL.cpp)** performs a transient finite element simulation of flexible cables under gravity along $-Z$. It uses gradient-deficient ANCF (Absolute Nodal Coordinate Formulation) beam elements, whose nodes carry global positions and direction gradients. This representation handles large displacements and rotations, capturing axial and bending deformation while neglecting shear and torsion. The mesh, material properties and constraints are defined by `Model3` in `FEAcables.h`, which is not shown.

Time integration uses the linearised implicit Euler scheme with a fixed step $h = 0.01$ s. Each step performs one linearisation and solve instead of iterating Newton's method to convergence. Schematically, the system matrix is

$$
H = M - h \frac{\partial f}{\partial v} - h^2 \frac{\partial f}{\partial x},
$$

augmented by constraint Jacobians where constraints exist. The method is first-order accurate and numerically dissipative, favouring robustness over accurate preservation of high-frequency dynamics.

The sparse linear system is solved directly by Intel MKL PARDISO using one thread. Sparsity-pattern learning and locking are disabled. Chrono itself may use up to four threads, while Eigen uses one.

Although `ChSystemSMC` supports penalty-based contact, this listing configures no contact behaviour. Visualisation shows nodal positions and the bending moment $M_y$, mapped over $[-0.4, 0.4]$. Rendering and time stepping alternate until the window closes.

<img src="./fig_1.svg" width="100%">
