# demo_ROBOT_Curiosity_SCM_Sensor

This Project Chrono demo **[demo_ROBOT_Curiosity_SCM_Sensor.cpp](./demo_ROBOT_Curiosity_SCM_Sensor.cpp)** simulates a Curiosity rover crossing six movable rocks on soft soil. It uses a smooth-contact (penalty-based) multibody system, `ChSystemSMC`, with Bullet collision detection and a fixed time step of $5 \times 10^{-4}$ s. No time integrator is selected, so Chrono's default applies.

The terrain follows the Soil Contact Model (SCM): a $14 \times 4$ m height field with 0.01 m spacing, about 560,000 grid nodes. Normal pressure follows the Bekker law

$$
p = \left(\frac{K_c}{b} + K_\phi\right) z^n
$$

where $z$ is sinkage and $b$ a characteristic contact-patch width. Shear strength follows Mohr–Coulomb, mobilised gradually through the Janosi–Hanamoto relation. Elastic stiffness and damping terms complete the model.

To limit cost, active domains restrict soil computations to regions around the wheels and rocks. Bulldozing is disabled. The soil callback allows spatially varying parameters, but here returns constants.

Rock mass, centre of mass and principal inertia are computed from triangle meshes, assuming a density of 8000 kg/m³. A speed driver commands the wheels.

Lidar and radar sensors update at 25 Hz. Rendering is capped at 60 frames per simulated second, decoupling it from the 2000 Hz physics loop.

<img src="./fig_1.svg" width="100%">
