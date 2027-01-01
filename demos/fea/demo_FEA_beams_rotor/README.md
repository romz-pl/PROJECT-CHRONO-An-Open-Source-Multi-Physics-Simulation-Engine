# demo_FEA_beams_rotor

This Project Chrono program **[demo_FEA_beams_rotor.cpp](./demo_FEA_beams_rotor.cpp)** simulates a simplified rotor blade with nonlinear finite elements, combining a steady-state rotating analysis with a transient one.

The blade spans radii 0.2 to 6.2 and is divided into six beam elements. Tapered Timoshenko elements are the default (with identical end sections, so effectively uniform), while Euler–Bernoulli and isogeometric Cosserat formulations are compile-time alternatives. A motor drives the hub at $\omega = 3$ rad/s, gravity is disabled, and a constant out-of-plane force loads the tip. Linear systems are solved with the sparse direct solver Intel MKL PARDISO.

First, a rheonomic nonlinear static analysis (at most 25 iterations) finds the deformed equilibrium under rotation. Before each iteration, a callback prescribes nodal velocities and centripetal accelerations from the current positions:

$$
v_x = -\omega y, \qquad a_y = -\omega^2 y
$$

This captures inertial loading and centrifugal stiffening as the geometry changes. Computed values are plotted against analytical expressions.

Second, the implicit HHT integrator, with step-size control disabled and $\Delta t = 0.01$ s, advances the dynamics from this state. Edgewise and flapwise tip displacements are recorded in the blade-root frame and plotted after the visualisation window closes.

A preliminary console test also compares Chrono's rotating-frame acceleration with a hand-written formula; it is independent of the blade model.

<img src="./fig_1.svg" width="100%">
