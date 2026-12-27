# demo_ROBOT_Viper_Rigid

This Project Chrono demo **[demo_ROBOT_Viper_Rigid.cpp](./demo_ROBOT_Viper_Rigid.cpp)** simulates the multibody dynamics of the VIPER rover driving on a flat, fixed box. It uses `ChSystemNSC`, the non-smooth contact formulation, in which contact and friction are treated as complementarity constraints rather than penalty forces. Gravity is $9.81\ \mathrm{m/s^2}$ along $-z$, Earth's value despite VIPER being a lunar rover.

Collision detection uses Bullet, with envelope and margin both set to $2.5$ mm before any bodies are created. Time integration advances with a fixed step $\Delta t = 1$ ms. No integrator or solver is selected, so Chrono's defaults apply.

A DC motor driver controls the wheels. The steering command $\delta(t)$ ramps linearly from zero at $t = 2$ s to $\pi/6$ at $t = 7$ s, then back to zero at $t = 12$ s. The strict inequalities leave $\delta = 0$ if $t$ equals exactly $7$ s.

Each iteration applies the steering input, updates the rover and calls `DoStepDynamics`. Rendering is limited to 60 frames per simulated second, roughly one frame per 17 steps, so the reported real-time factor better reflects solver cost.

The custom wheel material is disabled by default. Its SMC branch is never used, because the call explicitly requests NSC. The loop has no end time and stops when the window closes.

<img src="./fig_1.svg" width="100%">
