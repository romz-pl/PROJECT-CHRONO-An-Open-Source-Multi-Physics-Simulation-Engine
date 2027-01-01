# demo_MBS_ujoint

This Project Chrono program **[demo_MBS_ujoint.cpp](./demo_MBS_ujoint.cpp)** simulates the multibody dynamics of two rigid shafts coupled by a universal (Cardan) joint, with a bend angle $\beta = \pi/6$.

The model lives in a `ChSystemNSC`, with gravity and collisions disabled, so the motion is governed by joint constraints and inertia. Each shaft has unit mass and principal inertias $(1, 1, 0.2)$.

Three connections constrain the system. A rotation-angle motor drives the first shaft with the ramp $\theta_1(t) = t$, giving 1 rad/s. A cylindrical joint supports the second shaft while avoiding redundant constraints, and the universal joint keeps the two arms of the cross orthogonal.

Time integration advances with a fixed step $\Delta t = 0.005$ s through `DoStepDynamics`. No integrator or solver is selected, so Chrono's defaults apply (typically linearised implicit Euler with an iterative PSOR solver). These are first-order and approximate, so some numerical error is expected.

Every 20 steps (0.1 s), the program prints time and both axial angular velocities. These can be checked against the analytical relation:

$$
\omega_2 = \frac{\omega_1 \cos\beta}{1 - \sin^2\beta \, \sin^2\theta_1}
$$

Thus $\omega_2$ oscillates between about 0.866 and 1.155 rad/s, twice per revolution.

Irrlicht provides visualisation, while `ChRealtimeStepTimer` paces execution to wall-clock time without changing the integration step.

<img src="./fig_1.svg" width="100%">

