# demo_MBS_motors

This program **[demo_MBS_motors.cpp](./demo_MBS_motors.cpp)** simulates a multibody system containing rotational and linear motors, coupled to rigid bodies and, in two cases, to one-dimensional shaft drivelines.

Contact is non-smooth (NSC) by default, treating impacts and friction through complementarity constraints; a penalty-based smooth formulation (SMC) is selectable. Bullet performs collision detection. Time advances with a linearised implicit Euler scheme, first-order accurate, using a fixed 1 ms step. A Barzilai–Borwein iterative solver handles the resulting constrained problem.

The motors represent two modelling approaches. Position, angle and speed motors impose time-dependent (rheonomic) constraints, so prescribed motion can conflict with contacts and cause oscillation or divergence. Force and torque motors apply loads, allowing compliant behaviour. Speed motors integrate their setpoints and enforce the result at position level, suppressing drift.

Custom functions supply a slip-dependent induction-motor torque and a discrete PD position controller (described in the code as PID), which estimates the error derivative by backward difference. Another actuator follows a setpoint updated each step and differentiated numerically.

The loop couples rendering, integration and real-time pacing. It reports no error measures or convergence checks.

**Possible bug:** `3.0 / 2 * CH_PI * ns` multiplies by $\pi n_s$. The standard induction-torque expression divides: $3 / (2 \pi n_s)$.


<img src="./fig_1.svg" width="100%">


