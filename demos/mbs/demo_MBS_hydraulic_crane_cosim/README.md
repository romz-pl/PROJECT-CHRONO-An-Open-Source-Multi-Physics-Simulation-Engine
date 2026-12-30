# demo_MBS_hydraulic_crane_cosim

This Project Chrono demo **[demo_MBS_hydraulic_crane_cosim.cpp](./demo_MBS_hydraulic_crane_cosim.cpp)** co-simulates a crane-pendulum multibody system and a hydraulic actuator, each held in a separate `ChSystemSMC`. The mechanical model has a revolute-jointed boom and a spherically suspended mass. The actuator model evolves chamber pressures and valve spool position.

Coupling is explicit and partitioned. At each macro step, the crane supplies actuator length $s$ and rate $\dot{s}$, while the hydraulic system supplies force $F$. Both then advance independently, with exchanged values held constant (zero-order hold). There is no coupling iteration within a step, so splitting error and stability depend on the step size.

Both systems use implicit Euler, with up to 50 nonlinear iterations, and a sparse QR solver with a learned, locked sparsity pattern. The macro step and internal step are both $5 \times 10^{-4}$ s, giving about 40,000 steps over 20 s. Implicit integration suits the potentially stiff hydraulic equations, although it does not make the explicit coupling implicit.

Initialisation uses a static moment balance to estimate the actuator load, plus prescribed chamber pressures. The valve command is a repeating 10 s sequence of constants and ramps.

Results are sampled at 1 kHz and written to CSV. The reported real-time factor includes output buffering and, when enabled, rendering.

<img src="./fig_1.svg" width="100%">
