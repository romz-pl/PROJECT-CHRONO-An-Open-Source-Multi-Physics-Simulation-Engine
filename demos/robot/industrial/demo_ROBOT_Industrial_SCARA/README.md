# demo_ROBOT_Industrial_SCARA

This Project Chrono demo **[demo_ROBOT_Industrial_SCARA.cpp](./demo_ROBOT_Industrial_SCARA.cpp)** simulates a SCARA robot whose tool follows a closed spatial path. The mechanism is a multibody system (`ChSystemNSC`, the non-smooth contact formulation) under gravity along $-Y$, and its linear systems are solved with a sparse QR direct solver.

The prescribed trajectory is periodic, with period $T = 8$ s and phase $s = 2\pi t/T$:

$$
x = 0.50 + 0.12\cos s, \quad y = 0.28\sin s, \quad z = 0.15 + 0.09\sin 2s
$$

The tool yaw is $\psi = -1.2\sin s$ rad. These coordinates are relative to the robot base, with $Z$ up, and are then transformed into the world frame.

Analytical inverse kinematics converts each target pose into four motor setpoints, avoiding iterative root finding in the control path. Before time stepping, a position-level assembly makes the initial configuration consistent with the constraints.

The loop uses a fixed step $h = 5$ ms, giving 1600 steps per cycle. Setpoints are evaluated at $t + h$, so the motor targets correspond to the end of the step being integrated. No time integrator is selected explicitly, so Chrono's default applies.

`ChRealtimeStepTimer` paces the simulation to wall-clock time when computation is fast enough. It does not adapt the step size or control numerical error. The program also reports no tracking error or constraint violation, so accuracy is assessed only visually.

<img src="./fig_1.svg" width="100%">
