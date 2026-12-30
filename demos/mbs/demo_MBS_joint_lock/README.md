# demo_MBS_joint_lock

This program **[demo_MBS_joint_lock.cpp](./demo_MBS_joint_lock.cpp)** simulates a single rigid-body pendulum connected to fixed ground through a link-lock joint. It uses `ChSystemNSC`, Chrono’s non-smooth contact formulation, although collisions are disabled, so only joint constraints matter.

The pendulum has unit mass, principal inertia $(0.2, 1, 1)$, and its centre of mass starts at $(1, 0, 0)$, one unit from the joint. Gravity is deliberately skewed to $(0, 1, -1)$, with magnitude $\sqrt{2}$, producing three-dimensional motion. The default joint is spherical: translations are constrained and rotations remain free. Revolute and prismatic variants are also available.

Time advances with a fixed step $\Delta t = 0.01$ through `DoStepDynamics`. No integrator or solver is specified, so Chrono’s defaults apply, normally linearised implicit Euler with a projected iterative (PSOR) solver. This first-order scheme is robust but numerically dissipative, and iterative solution can leave small constraint errors.

Approximately every two seconds, the joint toggles between locked and unlocked. The event test, $|\mathrm{remainder}(t, 2)| < \Delta t/2$, tolerates floating-point time accumulation. Locking abruptly constrains all relative motion, removing kinetic energy impulsively; unlocking lets gravity accelerate the pendulum again.

`ChRealtimeStepTimer` merely paces execution against wall-clock time. It does not adapt the step or control numerical error.

<img src="./fig_1.svg" width="100%">
