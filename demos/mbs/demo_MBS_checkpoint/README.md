# demo_MBS_checkpoint

The program **[demo_MBS_checkpoint.cpp](./demo_MBS_checkpoint.cpp)** simulates planar slider-crank mechanisms to demonstrate checkpoint and restart in multibody dynamics. Two independent `ChSystemNSC` instances receive identical topology and physical parameters: a fixed ground, a 2 kg crank and a 3 kg rod, connected by a revolute joint, a point-line constraint and a motor. Gravity acts along $-Y$, and the motor prescribes a constant angular speed of $\pi$ rad/s (one revolution every 2 s).

Mathematically, each system is a constrained dynamical problem, leading to differential-algebraic equations. NSC denotes Chrono's non-smooth, complementarity-based contact formulation, although no contact is modelled here. The code selects neither time integrator nor solver, so Chrono's defaults apply.

Integration uses a fixed step $h = 10^{-3}$ s. Until $t = 1.5$ s, only the first system advances. Its state is then written to an ASCII file, read back and loaded into the second system, which continues the simulation. The first system is frozen, apart from its clock being synchronised for display.

`ChRealtimeStepTimer` paces execution towards real time without adapting $h$. Rendering occurs every step, so graphics cost may make the simulation run slower than real time.

The demo does not verify restart accuracy. A rigorous test would compare the restarted trajectory with an uninterrupted reference, examining positions, velocities and constraint violations.

<img src="./fig_1.svg" width="100%">
