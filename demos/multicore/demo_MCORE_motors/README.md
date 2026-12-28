# demo_MCORE_motors

This Project Chrono demo **[demo_MCORE_motors.cpp](./demo_MCORE_motors.cpp)** simulates eight motor-driven mechanisms (four rotational, four linear) using `ChSystemMulticore`, the shared-memory parallel multibody dynamics engine, with VSG visualisation.

Contact is treated with the non-smooth (NSC) formulation: unilateral and frictional contacts form a complementarity-type problem, solved iteratively by a Barzilai–Borwein solver with tolerance $10^{-5}$. Time advances with a fixed step $\Delta t = 10^{-3}$ s under gravity of $-9.8$ m/s². Collision detection uses the multicore system, with a 0.005 envelope and a single broad-phase bin. A penalty-based (SMC) Hertzian branch with $\Delta t = 10^{-4}$ s is coded but unreachable, since the method is hard-coded to NSC.

The motors illustrate two numerical approaches. Angle, speed and position motors impose rheonomic kinematic constraints, which can produce oscillation or divergence when motion conflicts with hard contact. Speed motors also integrate their setpoint to limit positional drift. Torque and force motors apply loads instead, allowing the dynamics to determine motion.

Two examples add state-dependent actuation: an induction-motor torque–slip curve with viscous damping, and a PID-labelled position controller that is actually PD, using a backward-difference error derivative.

Note that the torque prefactor evaluates to $3\pi n_s/2$, whereas the standard induction-motor expression has $3/(2\pi n_s)$.

<img src="./fig_1.svg" width="100%">
