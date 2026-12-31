# demo_MBS_prismatic_limits


This program **[demo_MBS_prismatic_limits.cpp](./demo_MBS_prismatic_limits.cpp)** simulates two 1 kg sliders in a `ChSystemNSC`, Chrono’s non-smooth (complementarity-based) multibody formulation. A prismatic joint leaves each slider one translational degree of freedom along the global $x$-axis, so joint reactions cancel gravity.

Each slider is attached to an undamped linear spring with zero rest length. Away from the limits, the motion is that of a harmonic oscillator:

$$
m\ddot{x} + kx = 0, \qquad k = 10\ \text{N/m}, \quad \omega = \sqrt{k/m} \approx 3.16\ \text{rad/s}
$$

Both start at rest at $x=-4$. The second slider oscillates freely between $\pm 4$, with a period of about 2 s.

The first has unilateral joint limits. Initially it cannot pass $x=2$. Once it crosses $x=0$, a second limit is activated, preventing it from going below $x=-1$. This demonstrates changing constraints at runtime.

Assuming perfectly inelastic stops, each impact removes kinetic energy. The first slider should therefore settle into free oscillation between approximately $\pm 1$.

Integration uses a fixed step of 1 ms, roughly 2000 steps per period, with Chrono’s default time stepper and solver. `ChRealtimeStepTimer` only paces execution against wall-clock time; it does not adapt the step.

One typo: inertia component `01` equals 1, not 0.1. It has no dynamic effect here because rotation is constrained.

<img src="./fig_1.svg" width="100%">

