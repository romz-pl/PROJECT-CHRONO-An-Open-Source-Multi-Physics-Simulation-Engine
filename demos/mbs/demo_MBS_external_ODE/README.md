# demo_MBS_external_ODE

This Project Chrono demo **[demo_MBS_external_ODE.cpp](./demo_MBS_external_ODE.cpp)** integrates the van der Pol oscillator as user-defined external dynamics:

$$
\dot y_0 = y_1, \qquad \dot y_1 = \mu (1 - y_0^2)\, y_1 - y_0
$$

with $y(0) = (2, 0)$. The `VanDerPolODE` class derives from `ChExternalDynamicsODE`, supplying initial conditions, the right-hand side, a stiffness flag ($\mu > 10$) and, for stiff cases, an analytical Jacobian. Each problem is added to a `ChSystemSMC` and advanced with fixed time steps.

The non-stiff case uses $\mu = 1$, step $h = 0.01$ and final time $10$. No timestepper or solver is selected, so Chrono's defaults apply, and no Jacobian is supplied.

The stiff case uses $\mu = 300$, $h = 0.005$ and final time $300$, exercising slow relaxation phases separated by abrupt transitions. It selects the implicit HHT integrator with $\alpha = -0.2$, introducing numerical damping. Newton iterations are capped at 100, with absolute tolerance $10^{-5}$ and Jacobian updates at every iteration. Linear systems are solved by sparse QR, with sparsity-pattern learning and locking enabled.

Both runs write time histories to files, with optional Gnuplot output. No error estimate, convergence study or reference solution assesses accuracy. Also, each post-step state is recorded against the pre-step time, shifting the output by one step.

<img src="./fig_1.svg" width="100%">

