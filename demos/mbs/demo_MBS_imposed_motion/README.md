# demo_MBS_imposed_motion

This Project Chrono demo **[demo_MBS_imposed_motion.cpp](./demo_MBS_imposed_motion.cpp)** prescribes rigid-body motion through time-dependent kinematic constraints. A `ChSystemNSC` system, with gravity along $-Y$, contains a fixed floor and five mesh bodies (density 1000). Collision is disabled, so no contact dynamics arise.

Each body is linked to the floor by `ChLinkMotionImposed`, a rheonomic constraint enforcing position and orientation trajectories. Motion therefore follows the prescribed functions, while gravity and inertia mainly affect constraint reaction forces.

Five trajectory representations are compared:

1. Sinusoidal $y$ and $z$ translation with sinusoidal rotation about a fixed axis.
2. A closed cubic B-spline path with first-order (SLERP-like) quaternion spline rotation.
3. Externally supplied setpoints with first-order-hold reconstruction.
4. Time-dependent Cardan angles.
5. SQUAD quaternion interpolation, which smoothly passes through the control orientations.

Spline parameters advance as $s = 0.2t$, giving a five-second period.

The loop advances the constrained system with a fixed step $\Delta t = 0.01$ s, using Chrono's default integrator and solver. Every ten steps, example 3 receives a new point on a circle of radius 0.2 with angular frequency 12 rad/s. This gives only about five updates per revolution, so visible approximation error is expected. Its rotational setpoint is never updated.

A real-time timer paces execution against wall-clock time; it does not control numerical accuracy.

<img src="./fig_1.svg" width="100%">

