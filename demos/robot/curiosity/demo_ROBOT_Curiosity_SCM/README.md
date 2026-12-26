# demo_ROBOT_Curiosity_SCM

This Project Chrono demo **[demo_ROBOT_Curiosity_SCM.cpp](./demo_ROBOT_Curiosity_SCM.cpp)** simulates NASA's Curiosity rover crossing six rocks on deformable soil. It couples multibody dynamics with a terramechanics model, using a `ChSystemSMC` (penalty-based smooth contact) and Bullet collision detection.

The terrain uses the Soil Contact Model (SCM) on a $14 \times 4$ m regular grid with 2 cm spacing, about 140,000 cells. Normal pressure follows the Bekker law

$$p = \left(\frac{K_c}{b} + K_\phi\right) z^n$$

with $n = 1$. Shear combines a Mohr-Coulomb limit with Janosi-Hanamoto mobilisation. Elastic stiffness and damping govern the response before yield and during sinking. Optional bulldozing redistributes displaced soil to rut borders, with five erosion refinements per step. Active domains around wheels and rocks restrict computation to relevant regions.

Rocks are triangle meshes. Volume, centre of mass and inertia are computed from their geometry, scaled by a density of 8000 kg/m³, and expressed in principal axes.

The simulation advances with a fixed step of $5 \times 10^{-4}$ s up to 14 s (about 28,000 steps), while rendering runs at 120 frames per simulated second. A speed driver ramps the wheels to $\pi$ rad/s over one second. The code selects no integrator or solver, so Chrono's defaults apply. Optional output records the six wheel traction torques.

<img src="./fig_1.svg" width="100%">
