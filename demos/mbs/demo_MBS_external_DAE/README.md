# demo_MBS_external_DAE

This Project Chrono demo **[demo_MBS_external_DAE.cpp](./demo_MBS_external_DAE.cpp)** shows how user-defined dynamics, derived from `ChExternalDynamicsDAE`, are coupled to a `ChSystemSMC` time integrator. It simulates a pendulum in three formulations:

1. **2D ODE:** a minimal-coordinate model with one unknown, $\theta$, and no constraints.
2. **2D DAE:** redundant coordinates $(x, y, \theta)$ with two algebraic constraints and an analytical Jacobian.
3. **3D DAE:** seven states (position and quaternion), six velocities and five constraints, representing a revolute joint.

Each class supplies the mass matrix, mass-vector product and generalised forces. The DAE classes add constraint residuals and Jacobians. The 3D model also defines state increment and difference operators, updating orientation through rotation vectors so that $\dim(q) \neq \dim(v)$ is handled consistently.

All cases run for 5 s with $\Delta t = 0.01$ s. No timestepper or solver is selected, so Chrono's defaults apply. Results are written to CSV, with optional Gnuplot scripts.

Numerical caveats:

- `CalculateStateIncrement` uses the $x$ difference for all three translations.
- The ODE torque omits the factor $L$, hidden because $L = 1$.
- Output times lag the states by one step.
- There is no convergence, energy or constraint-drift analysis, and no quantitative comparison between formulations.


<img src="./fig_1.svg" width="100%">
