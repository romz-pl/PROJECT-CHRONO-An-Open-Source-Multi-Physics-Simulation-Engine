# demo_ROBOT_Industrial

This Project Chrono demo **[demo_ROBOT_Industrial.cpp](./demo_ROBOT_Industrial.cpp)** simulates a six-degree-of-freedom industrial robot with a spherical wrist, following a cyclic Cartesian trajectory under gravity. The multibody model uses `ChSystemNSC`, Chrono’s non-smooth contact formulation, although no contact geometry is defined here. No integrator or solver is selected, so library defaults apply; the iterative linear solver header is unused.

Four keyframes, the last repeating the first, define a 6 s cycle. Position follows straight segments, while orientation uses a first-order B-spline. Both use a piecewise 3-4-5 polynomial time law:

$$s
(\tau) = 10\tau^3 - 15\tau^4 + 6\tau^5, \quad \tau \in [0,1]
$$

This gives zero velocity and acceleration at segment ends, avoiding abrupt actuator demands.

By default, analytical inverse kinematics converts each target pose into joint setpoints, avoiding iterative root-finding. Alternatively, `ChLinkMotionImposed` disables the motors and constrains the end effector, leaving the multibody solver to determine joint motion.

The simulation advances with a fixed 10 ms step. `ChRealtimeStepTimer` paces execution against wall-clock time but does not adapt the step or control numerical error.

One subtlety: after resetting simulation time at the cycle boundary, the local variable `t` retains its old value for that iteration. Updating it too would keep interpolation and setpoints consistent.

<img src="./fig_1.svg" width="100%">
