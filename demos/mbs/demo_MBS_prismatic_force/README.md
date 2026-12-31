# demo_MBS_prismatic_force

This Project Chrono demo **[demo_MBS_prismatic_force.cpp](./demo_MBS_prismatic_force.cpp)** simulates two 1 kg sliders, each constrained by a prismatic joint to translate along the global $X$ axis relative to a fixed ground. The multibody system is a `ChSystemNSC` (non-smooth contact formulation), although collisions are disabled, so only bilateral joint constraints matter. Gravity is set to zero, despite the header comment stating that it acts along negative $Y$.

Both sliders are driven by the same sinusoidal force, with amplitude 4 N and frequency 1 Hz:

$$
F(t) = 4\sin(2\pi t)
$$

The first receives it through the joint's internal `ForceZ` actuator (local $Z$ is rotated onto global $X$). The second receives it as an external body force. This contrasts two actuation methods that should produce equivalent motion, up to sign convention.

Starting from rest at $x_0 = -4$, with $\omega = 2\pi$, the expected magnitude of the response follows from

$$
x(t) = x_0 + \frac{4}{\omega}\left(t - \frac{\sin \omega t}{\omega}\right)
$$

The velocity is never negative, so each slider drifts in one direction while its speed oscillates.

Integration uses a fixed 1 ms step through `DoStepDynamics`, with Chrono's default time stepper and solver. A real-time timer paces execution while Irrlicht renders every step. The analytical comparison is commented out, so accuracy is not verified.

One quirk: `01` is an octal literal equal to 1, giving the second slider a different $I_{zz}$, without affecting its constrained translation.

<img src="./fig_1.svg" width="100%">
