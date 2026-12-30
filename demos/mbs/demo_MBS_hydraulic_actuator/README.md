# demo_MBS_hydraulic_actuator

This Project Chrono program **[demo_MBS_hydraulic_actuator.cpp](./demo_MBS_hydraulic_actuator.cpp)** simulates the internal dynamics of a hydraulic actuator, modelled by `ChHydraulicActuator3` as an external physics item governed by first-order ordinary differential equations:

$$
\dot{y} = f(t, y, u(t))
$$

The state $y$ covers the valve spool position and the two cylinder chamber pressures. The spool is driven by a sinusoidal input (amplitude 1, frequency 5 Hz). Initial conditions specify a closed spool, chamber lengths of 0.221 m and pressures of about 4.16 and 3.46 MPa. The actuator length is held at 0.5 m with zero velocity, so the test isolates hydraulic behaviour from mechanical motion.

Time integration uses implicit (backward) Euler with a fixed step $h = 10^{-3}$ over 2 s:

$$
y_{n+1} = y_n + h \ast f(t_{n+1}, y_{n+1}, u(t_{n+1}))
$$

This first-order, L-stable scheme suits the stiffness typical of pressure dynamics, although its numerical damping can attenuate fast transients. Each step allows up to 50 nonlinear iterations, with absolute tolerances of $10^{-4}$ (states) and $10^{2}$ (Lagrange multipliers).

Linear systems are solved by sparse QR factorisation. The sparsity pattern is learned and then locked, avoiding repeated structural setup.

Time, actuator force and states are written to a file, with optional Gnuplot plots of the input response and force.

<img src="./fig_1.svg" width="100%">
