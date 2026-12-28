# demo_MBS_callbackSMC

This Project Chrono demo **[demo_MBS_callbackSMC.cpp](./demo_MBS_callbackSMC.cpp)** simulates two 10 kg boxes sliding on a fixed floor using smooth, penalty-based contact (SMC). Both start at 5 m/s along $x$, under $g = 10$ m/s². Bullet detects collisions, and the system advances with a fixed 1 ms step.

A custom callback replaces the default force law with a linear spring-dashpot:

$$
F_n = k_n \delta - m_{\mathrm{eff}} g_n v_n
$$

$$
F_t = \min\left(k_t \lVert \mathbf{v}_t \rVert \Delta t + m_{\mathrm{eff}} g_t \lVert \mathbf{v}_t \rVert,\ \mu \lvert F_n \rvert\right)
$$

Here $\delta$ is overlap, $v_n$ and $\mathbf{v} _ t$ are relative velocity components, and $m _ {\mathrm{eff}} = m_1 m_2 / (m_1 + m_2)$. Friction opposes slip above a velocity threshold. No rolling or spinning torques are modelled.

A second callback sets $\mu = 0.8$ for $z \le 0$ and $0.3$ for $z > 0$. Box 1 should therefore stop much sooner than Box 2 (ideally after about 1.6 m versus 4.2 m). Contact data and resultant forces are printed every step.

Numerical caveats:

- Tangential displacement uses only the current step, with no accumulated history, so static friction is poorly represented.
- $F_n$ is not clamped at zero, permitting artificial adhesion.
- The floor's mass affects $m_{\mathrm{eff}}$, despite the floor being fixed. Its unset mass weakens damping.
- `CompsiteMaterial` is defined but never used; the base strategy is registered instead.

<img src="./fig_1.svg" width="100%">
