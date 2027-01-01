# demo_MBS_topmount

This Project Chrono demo **[demo_MBS_topmount.cpp](./demo_MBS_topmount.cpp)** simulates two topmount-damper assemblies, each a nonlinear damper with static friction in series with a linear spring of stiffness $k = 4 \times 10^5$ N/m. Both are driven sinusoidally at 0.5 Hz, with amplitudes of 2 mm and 20 mm, to expose friction effects at small strokes.

The spring deflection $s$ is an internal state. With total deflection $u$, force equilibrium gives

$$
\dot{s} = \dot{u} - F_d^{-1}(k s)
$$

The inverse damper characteristic $F_d^{-1}$ is an asymmetric, piecewise-linear lookup table. A zero-velocity plateau between $\pm 100$ N represents static friction: inside it, $\dot{s} = \dot{u}$.

Each link is flagged as stiff and supplies the analytical Jacobian

$$
J = -k \, \frac{dF_d^{-1}}{dF}
$$

for implicit treatment. $J$ is discontinuous at the table breakpoints.

Motion is kinematically prescribed through joint constraints, and gravity is disabled. The simulation advances one excitation period (2 s) with a 1 ms step, using a sparse QR linear solver with a learned, locked sparsity pattern. No time integrator is selected explicitly, so Chrono's default applies.

Force–deflection data are exported for hysteresis plots. Note that `if (frame % 5)` records four of every five steps; `frame % 5 == 0` was probably intended.

<img src="./fig_1.svg" width="100%">

