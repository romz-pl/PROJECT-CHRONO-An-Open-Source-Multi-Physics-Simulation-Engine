# demo_MBS_rev_limits

This Project Chrono demo **[demo_MBS_rev_limits.cpp](./demo_MBS_rev_limits.cpp)** simulates a rigid pendulum attached to fixed ground by a revolute joint with angular limits. The system, `ChSystemNSC`, uses the non-smooth contact formulation: joint equations are bilateral constraints, while active joint stops are unilateral constraints with complementarity conditions. Body collisions are disabled.

The pendulum has mass $1$ kg, centre of mass $1.5$ m from the pivot, and $I_{zz} = 1$ kg·m², giving $3.25$ kg·m² about the hinge. It starts horizontally at rest and accelerates under gravity. Rotation is restricted to $[0, 3\pi/4]$ radians.

Integration uses linearised implicit Euler with a fixed step of $\Delta t = 10^{-3}$ s. This first-order scheme solves one linearised constrained problem per step, without outer Newton iterations. It is robust for impacts and constraints but introduces numerical dissipation. No solver is specified, so Chrono's default iterative solver is used; its tolerance and iteration count can affect constraint accuracy.

The pendulum should reach the upper stop at roughly $2.5$ rad/s. Since no restitution behaviour is specified, a largely inelastic stop is expected, followed by gravity-driven swinging back.

Irrlicht renders each state and draws the limit directions. Rendering is coupled to stepping, one frame per step, so simulated time need not match wall-clock time. The cylinders are purely visual and do not determine inertia.

<img src="./fig_1.svg" width="100%">
