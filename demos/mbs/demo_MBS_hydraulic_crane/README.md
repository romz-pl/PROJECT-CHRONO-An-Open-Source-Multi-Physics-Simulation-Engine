# demo_MBS_hydraulic_crane

This Project Chrono program **[demo_MBS_hydraulic_crane.cpp](./demo_MBS_hydraulic_crane.cpp)** simulates a coupled hydraulic–multibody system: a 500 kg crane boom, hinged to ground by a revolute joint, carries a 100 kg pendulum on a spherical joint. A hydraulic actuator, comprising a cylinder and directional valve, drives the boom. Its chamber pressures and valve spool position evolve dynamically alongside the mechanical states.

Initialisation matters. A static moment balance about the pivot estimates the initial actuator load $F_0$, while chamber lengths and pressures are prescribed to limit start-up transients. The valve command is a piecewise constant/linear signal with a 10 s period.

Time integration uses implicit Euler with a fixed step $\Delta t = 5 \times 10^{-4}$ s over 20 s, about 40,000 steps. This first-order, strongly damping scheme suits stiff hydraulic dynamics, although it can also attenuate physical oscillations. Each step allows up to 50 nonlinear iterations, with separate absolute tolerances for states ($10^{-4}$) and constraint multipliers ($10^2$).

Linear systems are solved by sparse QR factorisation. The sparsity pattern is learned and then locked, reducing repeated structural-analysis and assembly overhead.

Actuator length, velocity, commanded and actual valve positions, pressures and force are sampled at 1 kHz into CSV, with optional Gnuplot scripts. The reported real-time factor is wall-clock time divided by simulated time, including rendering when enabled.

<img src="./fig_1.svg" width="100%">

