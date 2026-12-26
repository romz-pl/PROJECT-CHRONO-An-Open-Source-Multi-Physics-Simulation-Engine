# demo_ROBOT_LittleHexy

This Project Chrono demo **[demo_ROBOT_LittleHexy.cpp](./demo_ROBOT_LittleHexy.cpp)** simulates a controllable hexacopter as a multibody dynamics system under gravity ($g = 9.81$ m/s² along $-z$). It uses `ChSystemNSC`, Chrono’s non-smooth contact formulation, which treats contacts and friction as complementarity constraints rather than stiff penalty forces. A fixed box provides the ground, with a friction coefficient of 0.5, while the `Little_Hexy` model supplies the vehicle’s bodies, collision shapes and actuation.

Time integration uses the projected implicit Euler scheme (`EULER_IMPLICIT_PROJECTED`), a first-order method with a projection stage that limits constraint drift. The resulting constraint problems are solved by Projected Successive Over-Relaxation (PSOR), capped at 30 iterations. This favours speed and robustness over high accuracy.

The physics step is fixed at $\Delta t = 0.005$ s. Each loop iteration renders the scene, updates the copter model and advances the dynamics. `ChRealtimeStepTimer` prevents the simulation from running faster than wall-clock time, but cannot compensate if computation and rendering exceed the step budget.

All six rotors start with a control value of 0.6, and keyboard events adjust pitch, roll, yaw and throttle incrementally.

One inconsistency deserves attention: `myhexy.Update(0.01)` receives twice the physics time step. If the model integrates actuator or controller states using this argument, those states will evolve at twice the intended rate.

<img src="./fig_1.svg" width="100%">
