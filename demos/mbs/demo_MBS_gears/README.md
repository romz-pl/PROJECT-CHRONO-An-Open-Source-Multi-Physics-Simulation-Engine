# demo_MBS_gears

This program **[demo_MBS_gears.cpp](./demo_MBS_gears.cpp)** runs two sequential multibody simulations using `ChSystemNSC`. Gears and pulleys are modelled as kinematic constraints between rigid bodies. Collision is disabled, so no tooth contact is computed.

**Test 1** simulates an epicyclic train, a bevel gear and a synchronous belt under gravity. Joints, transmission ratios and a constant-speed motor (6 rad/s) form an algebraically constrained system. It is solved with projected SOR (`PSOR`, at most 250 iterations). Phase enforcement on selected links limits accumulated angular drift.

**Test 2** models a zero-gravity planetary reducer with three satellites. Rigid constraints would make this arrangement redundant (hyperstatic). Gear teeth are therefore compliant, with stiffness $k = 4 \times 10^7$ and damping $0.01k$ (sun) or $0.001k$ (ring). The motor follows a constant-acceleration profile: $4\pi$ rad in 2 s, accelerating over the first 15% and braking over the final 5%. This abrupt stop excites residual oscillations. The solver is `GMRES`, limited to 150 iterations, which can handle the stiffness and damping terms.

Both tests use a fixed step $\Delta t = 0.002$ s and leave the timestepper at its default, linearised implicit Euler. This scheme is robust but first-order, adding numerical damping that can affect the observed oscillation decay. A real-time timer only paces the visualisation.

<img src="./fig_1.svg" width="100%">
