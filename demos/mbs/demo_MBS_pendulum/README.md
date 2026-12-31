# demo_MBS_pendulum

This Project Chrono demo **[demo_MBS_pendulum.cpp](./demo_MBS_pendulum.cpp)** simulates the multibody dynamics of five independent pendulum chains in a moving wind stream. Each chain has a fixed support and three rigid boxes under gravity along $-y$. The first moving box is attached by a point-on-line joint with sliding limits of $\pm 1$; spherical joints connect the others.

`ChSystemNSC` uses a non-smooth, complementarity-based formulation: joints impose bilateral constraints, while the sliding limits are unilateral. Collision detection is disabled. The code keeps Chrono's default time integrator and solver.

Time advances with a fixed step $\Delta t = 0.01$ s. Before each step, a linear drag force is evaluated for bodies whose centre of mass lies inside the semi-infinite wind cylinder:

$$
\mathbf{F} = \rho\,(\mathbf{v} _ {\mathrm{wind}} - \mathbf{v} _ {\mathrm{body}})
$$

Outside it, $\mathbf{v}_{\mathrm{wind}} = 0$, giving pure damping. The force is held constant during the step (explicit coupling) and ignores body area and orientation. The fan axis rotates at $0.5$ rad/s. `ChRealtimeStepTimer` only paces execution against wall-clock time.

**Caveat:** the wind direction is computed with `TransformPointLocalToParent`, which adds the fan's position to the unit axis. The resulting wind has the wrong direction and magnitude. Use `TransformDirectionLocalToParent` instead.

<img src="./fig_1.svg" width="100%">

