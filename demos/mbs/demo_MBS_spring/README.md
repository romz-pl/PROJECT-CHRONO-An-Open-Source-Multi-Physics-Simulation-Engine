# demo_MBS_spring

This Project Chrono demo **[demo_MBS_spring.cpp](./demo_MBS_spring.cpp)** compares two ways of modelling a linear translational spring-damper (`ChLinkTSDA`): built-in coefficients and a user-defined force functor.

The system is a `ChSystemNSC` with gravity switched off. Two bodies of unit mass and unit principal inertia are each connected to a fixed ground body, with collisions disabled. Both springs have stiffness $k = 50$, damping $c = 1$ and rest length $L_0 = 1.5$. The force is

$$
F = -k(L - L_0) - c\dot{L}
$$

Each spring starts at length 3, so the bodies are released from rest with an extension of 1.5. By symmetry, each behaves as a one-dimensional damped oscillator with natural frequency $\omega_n \approx 7.07$ rad/s, damping ratio $\zeta \approx 0.071$ and damped period of about 0.89 s.

Time integration uses a fixed step of 0.001 s through `DoStepDynamics`. No integrator is selected, so Chrono's default, linearised implicit Euler, applies. Because these links are not marked as stiff, the spring forces contribute no Jacobians and are effectively treated semi-implicitly.

Every 50 steps, the program prints time, lengths, velocities and forces. The two result sets should match, which verifies the functor implementation. `ChRealtimeStepTimer` only paces execution to wall-clock time and does not affect the computed solution.

<img src="./fig_1.svg" width="100%">
