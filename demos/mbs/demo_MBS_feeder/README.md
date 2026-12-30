# demo_MBS_feeder

This program **[demo_MBS_feeder.cpp](./demo_MBS_feeder.cpp)** simulates small rigid parts falling into a vibratory bowl feeder. It uses `ChSystemNSC`, Chrono's non-smooth contact formulation, in which impacts and Coulomb friction are treated as complementarity constraints rather than stiff penalty springs. This permits a relatively large fixed time step, $\Delta t = 5$ ms. No solver or time stepper is specified, so Chrono's defaults apply.

Bullet performs collision detection on triangle meshes. A 2 mm envelope, safety margin and mesh inflation radius improve contact robustness. Friction coefficients are 0.3 for parts and 0.2 for the bowl. Mass, centre of gravity and inertia are computed from mesh geometry at a density of 1000 kg/m³.

The key technique is `ChFeeder`. The bowl remains fixed, while contacts with it are modified to mimic the drift caused by high-frequency vibration. The prescribed virtual mode combines vertical translation with rotation about the vertical axis. This avoids resolving the actual oscillations, which would demand far smaller time steps.

Particles are injected at a mean rate of 100 per second, or 0.5 per step. Stochastic rounding handles the fraction. Because the limit test uses `>`, up to 31 particles can be created, not 30.

A real-time timer paces the loop but does not adapt $\Delta t$. Rendering and simulation alternate once per step.

<img src="./fig_1.svg" width="100%">

