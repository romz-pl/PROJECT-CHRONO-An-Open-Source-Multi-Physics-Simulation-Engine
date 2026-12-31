# demo_MBS_object_drop

This Project Chrono demo **[demo_MBS_object_drop.cpp](./demo_MBS_object_drop.cpp)** simulates a rigid body falling under gravity ($g = 9.81$ m/s², along $-y$) onto a fixed square plate. By default, the body is a 2000 kg sphere of radius 0.75 m, released from rest at a height of 2 m. Other supported shapes are boxes, cylinders, cones, rounded boxes and rounded cylinders. Inertia tensors are computed from shape-specific gyration formulas (rounded shapes use their sharp-edged equivalents).

Contact uses the smooth (penalty-based SMC) method, in which forces arise from local overlap between bodies. Bullet performs collision detection. The shared material has Young's modulus $2 \times 10^7$ Pa, friction coefficient 1.0 and restitution 0.01, giving a strongly dissipative impact. The effective contact curvature radius is set to one tenth of the body radius.

Time advances in fixed steps through `DoStepDynamics`, using Chrono's default time integrator. SMC uses $\Delta t = 10^{-5}$ s to resolve stiff contact forces. Switching to complementarity-based NSC, which enforces contact through constraints, raises this to $10^{-3}$ s.

Visualisation is decoupled from integration: VSG renders at 100 frames per simulated second, about once every 1000 SMC steps. A real-time timer prevents the simulation from running faster than wall-clock time, although it cannot accelerate slow computations. The loop runs until the window closes.

<img src="./fig_1.svg" width="100%">

