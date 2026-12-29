# demo_MBS_cam

This Project Chrono demo **[demo_MBS_cam.cpp](./demo_MBS_cam.cpp)** simulates five planar cam–follower mechanisms within one `ChSystemNSC`, Chrono’s non-smooth contact formulation. The variants are translating followers (inline roller, offset roller, flat-faced) and oscillating followers (roller, flat-faced).

Each follower law follows a rise–dwell–return–dwell cycle of period $T = 4$ s. Translating cases use constant-jerk segments with 0.1 displacement; oscillating cases use 3-4-5 polynomials with a 10° swing. Both choices give continuous acceleration, avoiding impulsive inertial loads. A lambda reparameterises each law from time to cam angle $\theta = \omega t$, where $\omega = 2\pi/T$, and `ChLineCam` classes use it to synthesise the profile.

Numerically, the system advances through `DoStepDynamics` with a fixed step $\Delta t = 0.01$ s, giving 400 steps per cycle. No integrator or solver is selected, so library defaults apply. `ChRealtimeStepTimer` paces the loop to wall-clock time without affecting accuracy.

Crucially, cam and follower are **independently driven** by motor constraints: cams rotate at $-\omega$, while followers receive prescribed positions or angles. No collision geometry or cam–follower contact is defined. The simulation is therefore essentially kinematic: it visually verifies profile synthesis, but does not predict contact forces, follower jump, or friction. Gravity is enabled, yet cannot alter the prescribed motions.

<img src="./fig_1.svg" width="100%">
