# demo_ROBOT_RoboSimian_Granular

This Project Chrono program **[demo_ROBOT_RoboSimian_Granular.cpp](./demo_ROBOT_RoboSimian_Granular.cpp)** simulates the RoboSimian robot moving over a bed of discrete, cohesive particles, coupling multibody dynamics with a discrete element model on the OpenMP-based `ChSystemMulticore` solver.

Two contact formulations are selectable. The default, non-smooth contact (NSC), treats contact as a constrained complementarity problem, solved by Accelerated Projected Gradient Descent (APGD) in sliding mode, with at most 100 sliding iterations and a tolerance of $10^{-3}$. The alternative, smooth contact (SMC), uses penalty-based Hertzian forces with a one-step tangential displacement model. Collision detection uses the multicore system with a hybrid narrowphase.

Particles have radius 7.5 mm, density 2000 kg/m³, friction coefficient 0.4 and a cohesion parameter of $40 \times 10^3$. The patch measures 3 m × 2.5 m, with five layers.

The default time step is $\Delta t = 10^{-4}$ s. The simulation proceeds in stages: the robot assumes its pose (0.05 s), particles settle (1 s), the robot is repositioned and released, settles (0.5 s), then moves for 10 s. This totals about 115,500 steps, unless it stops earlier near the patch edge.

Motors follow prescribed angle trajectories for walking, sculling, inchworming or driving. Results and POV-Ray data are written periodically, with optional real-time VSG visualisation.

<img src="./fig_1.svg" width="100%">

