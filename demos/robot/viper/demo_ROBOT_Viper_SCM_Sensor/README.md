# demo_ROBOT_Viper_SCM_Sensor

This Project Chrono demo **[demo_ROBOT_Viper_SCM_Sensor.cpp](./demo_ROBOT_Viper_SCM_Sensor.cpp)** simulates NASA's Viper rover driving over deformable, lunar-like soil strewn with 20 movable rocks.

**Multibody dynamics.** Rover and rocks are rigid bodies in a `ChSystemNSC` (non-smooth, complementarity-based contact) with Bullet collision detection and Earth gravity, $9.81\ \mathrm{m/s^2}$. Time advances with a fixed step $\Delta t = 0.5\ \mathrm{ms}$. Rock mass and inertia are computed from their triangle meshes.

**Terramechanics.** The Soil Contact Model (SCM) discretises a $15 \times 15$ m patch with 2 cm spacing, about 564,000 nodes. Normal pressure follows the Bekker law

$$
p = \left(\frac{K_c}{b} + K_\phi\right) z^n
$$

Shear strength is Mohr–Coulomb, mobilised through the Janosi–Hanamoto relation

$$
\tau = (c + p \tan\varphi)\left(1 - e^{-j/K}\right)
$$

Elastic unloading and vertical damping are included. Bulldozing redistributes displaced soil through iterative erosion, forming berms beside ruts. Active domains restrict computation to regions around wheels and rocks.

The soil callback permits spatial variation, but currently returns constants everywhere.

**Sensors and output.** Lidar, radar and camera operate at 50 Hz. Rendering is limited to 60 frames per simulated second, so it distorts the real-time factor less. The loop runs until the visualisation window closes.


<img src="./fig_1.svg" width="100%">
