# demo_MBS_rot_spring

This Project Chrono demo **[demo_MBS_rot_spring.cpp](./demo_MBS_rot_spring.cpp)** simulates a rigid-body pendulum connected to fixed ground by a revolute joint and a rotational spring-damper (`ChLinkRSDA`). Gravity and collisions are disabled, isolating the joint and spring-damper dynamics. The hinge axis is tilted 30° from the global $z$-axis.

The body has unit mass and isotropic unit inertia, with its centre of mass 1.5 units from the axis, giving a moment of inertia about the hinge of

$$
I = 1 + 1 \cdot 1.5^2 = 3.25
$$

The initial angular speed is 5 rad/s, and the linear velocity $\mathbf{v} = \boldsymbol{\omega} \times \mathbf{r}$ is set consistently with the joint constraint.

A custom functor supplies the torque. **Its coefficients are swapped:** the value 2 multiplies the angle and 40 multiplies the velocity. The effective equation is therefore

$$
3.25\,\ddot{\theta} + 40\,\dot{\theta} + 2\,(\theta - \theta_0) = 0
$$

This is heavily overdamped (time constants of about 0.08 s and 20 s), instead of the intended lightly damped oscillation ($\zeta \approx 0.09$). The fix is:

```cpp
double torque = -m_k * (angle - rest_angle) - m_c * vel;
```

The system uses Chrono's non-smooth contact formulation (`ChSystemNSC`). No integrator or solver is specified, so library defaults apply. Each rendered frame advances one fixed 1 ms step, and the body state, spring angle, velocity and torque are printed every 50 steps.

<img src="./fig_1.svg" width="100%">

