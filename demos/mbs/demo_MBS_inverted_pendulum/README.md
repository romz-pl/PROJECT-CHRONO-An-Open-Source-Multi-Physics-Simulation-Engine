# demo_MBS_inverted_pendulum

This Project Chrono demo **[demo_MBS_inverted_pendulum.cpp](./demo_MBS_inverted_pendulum.cpp)** simulates an inverted pendulum on a sliding cart, stabilised by a cascade-style PID controller. The mechanics form a constrained multibody system: rigid bodies joined by prismatic and revolute joints, leading to differential-algebraic equations. Although `ChSystemSMC` is used, no contact is modelled.

Time integration uses a fixed step $\Delta t = 10^{-3}\ \text{s}$. By default (`use_directLS = false`), Chrono applies linearised implicit Euler, a first-order scheme, with an iterative PSOR solver. The alternative branch selects implicit Euler with a sparse QR direct solver, learning and then locking the sparsity pattern to reduce repeated setup costs.

The controller is explicitly coupled to the dynamics. Each iteration applies the previously computed force, advances the mechanics, then updates the controller. The force is therefore held constant over each step (zero-order hold).

Position and angle errors are integrated using the trapezoidal rule:

$$
I_{n+1} = I_n + \frac{\Delta t}{2}\left(e_n + e_{n+1}\right)
$$

Derivative terms come directly from body velocities, avoiding noisy finite differencing. The pendulum angle is evaluated with `atan2`, and the two PID outputs are summed. The cart target alternates between $\pm 2$ every 20 s.

`ChRealtimeStepTimer` only paces execution against wall-clock time; it does not adapt the integration step.

<img src="./fig_1.svg" width="100%">
