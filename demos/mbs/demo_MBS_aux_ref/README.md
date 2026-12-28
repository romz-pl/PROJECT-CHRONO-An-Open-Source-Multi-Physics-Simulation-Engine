# demo_MBS_aux_ref

This Project Chrono demo **[demo_MBS_aux_ref.cpp](./demo_MBS_aux_ref.cpp)** simulates two physically identical 3D pendulums under gravity ($g = 9.81$ m/s², along $-Y$). Each has unit mass, length 2, centroidal inertia $\mathrm{diag}(0.2, 1, 1)$, and a revolute joint about $Z$. One uses `ChBody`, referenced at its centre of mass (COM); the other uses `ChBodyAuxRef`, referenced at the pivot.

The system, `ChSystemNSC`, treats the dynamics as constrained multibody equations in Cartesian coordinates. Each revolute joint removes five degrees of freedom, leaving one per pendulum. Collisions are disabled. The code selects no integrator or solver, so Chrono’s defaults apply, typically linearised semi-implicit Euler with an iterative PSOR solver. Expect first-order accuracy, some numerical energy drift, and small constraint errors.

The fixed time step is $\Delta t = 10^{-3}$ s. One step follows each rendered frame, so simulation speed depends on frame rate rather than wall-clock time.

With $\theta$ measured from the horizontal, the analytical model is

$$
\ddot{\theta} = -\frac{mgd}{I_C + md^2}\cos\theta = -4.905\cos\theta
$$

where $d = 1$ and $I_C = 1$.

After $t > 1$ s, positions and velocities are printed once. COM results should match between pendulums, while the pivot reference velocity should be approximately zero. This checks frame transformations, not absolute integration accuracy.

<img src="./fig_1.svg" width="100%">
