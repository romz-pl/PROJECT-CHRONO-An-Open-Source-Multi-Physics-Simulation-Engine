# demo_ROBOT_RoboSimian_SCM

This Project Chrono program **[demo_ROBOT_RoboSimian_SCM.cpp](./demo_ROBOT_RoboSimian_SCM.cpp)** simulates the RoboSimian robot walking, sculling, inchworming or driving on soft soil, to measure its drawbar-pull performance.

**Dynamics.** A `ChSystemSMC` multibody system uses penalty-based (smooth) contact, Bullet collision detection and a Barzilai–Borwein iterative solver (at most 200 iterations). Time integration uses a fixed step, by default $\Delta t = 5 \times 10^{-4}$ s.

**Terrain.** The Soil Contact Model (SCM) discretises the ground on a 1/64 m grid. Normal pressure follows Bekker's law, and shear follows Janosi–Hanamoto with a Mohr–Coulomb limit:

$$
p = \left(\frac{K_c}{b} + K_\phi\right) z^n
$$

$$
\tau = (c + p \tan\phi)\left(1 - e^{-j/K}\right)
$$

An active domain attached to the chassis restricts terrain computation to the robot's vicinity.

**Procedure.** The robot first assumes its initial pose. After 1 s the terrain is created beneath the wheels and the chassis is released, followed by a 0.5 s settling phase.

**Loading.** A horizontal force opposing motion, expressed as a fraction of robot weight, starts at zero and increases by 0.04 every two locomotion cycles (default values). Average speed is recorded for each load level, giving a speed versus drawbar-pull curve.

**Termination.** The run stops when average speed turns negative, the robot nears the terrain's end, or the visualisation window closes.

<img src="./fig_1.svg" width="100%">
