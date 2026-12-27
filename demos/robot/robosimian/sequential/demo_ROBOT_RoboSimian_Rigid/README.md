# demo_ROBOT_RoboSimian_Rigid

This Project Chrono program **[demo_ROBOT_RoboSimian_Rigid.cpp](./demo_ROBOT_RoboSimian_Rigid.cpp)** simulates the multibody dynamics of the RoboSimian quadruped on flat, rigid ground, using a fixed time step $\Delta t = 5 \times 10^{-4}$ s.

By default it uses smooth contact (SMC), a penalty-based method in which contact forces follow from local body overlap. Non-smooth, complementarity-based contact (NSC) can be selected instead. Bullet performs collision detection, and an iterative Barzilai–Borwein solver is capped at 200 iterations. No time integrator is specified, so Chrono's default applies.

Gravity is $g = 9.8$ m/s² along $-z$. Contact materials have friction coefficient $\mu = 0.8$, zero restitution and, for SMC, Young's modulus $E = 10^7$ Pa.

The run is staged. The robot first assumes its initial pose for 1 s. Terrain is then created 0.15 m below the front-right wheel centre and the chassis is released, followed by 0.5 s of settling. Prescribed motor trajectories, read from files, then drive the selected gait (walking by default).

State output is written every 20 steps (100 Hz). Rounding up gives rendering every 34 steps, about 58.8 frames per simulated second.

Two caveats: `duration_sim` is never used, so the simulation runs until the window closes, and the ray-casting update is commented out. Average speed is printed at exit.

<img src="./fig_1.svg" width="100%">

