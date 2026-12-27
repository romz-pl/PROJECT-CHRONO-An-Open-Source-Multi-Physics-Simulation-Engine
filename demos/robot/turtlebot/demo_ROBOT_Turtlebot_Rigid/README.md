# demo_ROBOT_Turtlebot_Rigid

This Project Chrono demo **[demo_ROBOT_Turtlebot_Rigid.cpp](./demo_ROBOT_Turtlebot_Rigid.cpp)** simulates a two-wheel-drive TurtleBot moving on a rigid floor, using multibody dynamics with frictional contact.

The physical model is a `ChSystemNSC` (non-smooth contact) system. Contacts are treated as unilateral constraints with Coulomb friction, leading to a complementarity-type problem at each step, rather than penalty forces based on surface compliance. Gravity is $9.81$ m/s² along negative $z$. The floor is a fixed $20 \times 20 \times 1$ m box. Bullet performs collision detection, with a 2.5 mm envelope and margin.

Time integration uses a fixed step $\Delta t = 0.5$ ms through `DoStepDynamics`. No integrator or solver is selected, so Chrono's defaults apply. Solver tolerance and iteration count are also left unset, and no convergence study is included.

The robot is driven by prescribed wheel motor speeds. At $t \approx 1$ s, one wheel stops while the other turns at $\pi$ rad/s; at $t \approx 2$ s, their roles swap, producing successive turns.

Time is accumulated in single precision and tested against each switching instant with a $10^{-4}$ s tolerance. This works for the present step, but is fragile: changing $\Delta t$ or extending the schedule could skip events. An integer step counter would be more robust.

Rendering occurs every physics step, which likely limits runtime performance. The custom SMC/NSC wheel-material function is never called.

<img src="./fig_1.svg" width="100%">
