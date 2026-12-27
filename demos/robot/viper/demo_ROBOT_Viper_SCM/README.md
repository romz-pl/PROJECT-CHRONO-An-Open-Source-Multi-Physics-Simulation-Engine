# demo_ROBOT_Viper_SCM

This Project Chrono **[demo_ROBOT_Viper_SCM.cpp](./demo_ROBOT_Viper_SCM.cpp)** benchmark simulates NASA's four-wheeled Viper rover driving over deformable soil. Rigid multibody dynamics are advanced by a `ChSystemSMC` (penalty-based contact) with a fixed step of $5 \times 10^{-4}$ s, using Bullet collision detection.

Terrain follows the Soil Contact Model (SCM): a 14 m × 4 m height-field grid with 0.02 m default spacing, roughly 141,000 nodes. Rays cast from the grid detect penetration. Normal pressure follows a Bekker pressure-sinkage law, while shear combines the Mohr-Coulomb limit with Janosi-Hanamoto mobilisation. Elastic stiffness and damping terms govern unloading and rate effects.

Bulldozing redistributes displaced soil into rut borders through iterative erosion (five refinements per step, 55° erosion angle). Active domains restrict computation to regions around the wheels and optional rocks. Rock mass and inertia tensors are computed from triangle meshes.

Ray casting and contact forces can run on CPU or GPU; GPU ray casting supports single or double precision, and a CPU reference implementation aids correctness checks.

Headless runs simulate 2 s (about 4,000 steps). The program reports milliseconds per step and real-time factor (wall time divided by simulated time), excluding 400 warm-up steps from steady-state timing. Wheel sinkage, rut depth and rock heights provide physical sanity checks.

<img src="./fig_1.svg" width="100%">
