# demo_MBS_mecanum

This Project Chrono demo **[demo_MBS_mecanum.cpp](./demo_MBS_mecanum.cpp)** simulates a mobile robot with three omnidirectional Mecanum wheels, spaced 120° apart, driving on a fixed floor. Irrlicht provides visualisation and keyboard control.

The multibody model comprises a circular platform, three spindles and 24 barrel-shaped rollers. Revolute joints attach the rollers, while speed-controlled motors drive the spindles. Contacts use Bullet collision detection within `ChSystemNSC`, Chrono’s non-smooth (complementarity-based) formulation, with a Coulomb friction coefficient of 0.6.

Time integration uses projected implicit Euler with a fixed 0.01 s step. Constraints and frictional contacts are solved by Projected Successive Over-Relaxation (PSOR), limited to 30 iterations, trading accuracy for interactive speed. A real-time timer prevents the simulation from running faster than wall-clock time.

After each step, inverse kinematics converts the requested translation and rotation into wheel speeds, using the platform orientation and 45° roller angle. Control is open-loop, so wheel slip is not corrected.

Two details merit checking:

- Roller inertia multiplies the gyration tensor by density rather than mass, apparently underestimating inertia about fourfold.
- The rotational term, $\omega L$, is not divided by wheel radius $r$. Dimensional consistency requires $\omega L / r$, where $L$ is the platform radius.


<img src="./fig_1.svg" width="100%">
