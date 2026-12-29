# demo_MBS_custom_collision

This Project Chrono demo **[demo_MBS_custom_collision.cpp](./demo_MBS_custom_collision.cpp)** simulates a 10 kg ball (radius 0.5 m) moving under gravity inside a walled box and striking a cylindrical obstacle.

It uses the smooth contact method (SMC), a penalty formulation in which small interpenetrations generate repulsive and dissipative forces. The NSC (complementarity-based) branch is available but inactive. Material restitution (0.9) and friction (0.4–0.5) govern energy loss and tangential response. The system advances with a fixed step of $\Delta t = 10^{-4}$ s, rendering every 100 steps (10 ms of simulated time).

Bullet handles ball–ground and ball–wall collisions. The obstacle has no collision shape, so a custom callback detects contact analytically in the horizontal $xz$-plane. With centre separation $d$, contact occurs when $d < r_b + r_o$, giving the signed gap

$$
\delta = d - (r_b + r_o) < 0
$$

The callback computes the unit normal and both surface points, then injects this contact into Chrono's contact container, so the solver treats it like any other contact.

Two simplifications matter. The collision cylinder is effectively infinite in height, although drawn 1.1 m tall. Coincident centres ($d = 0$) would cause division by zero, though this is practically unreachable here.

<img src="./fig_1.svg" width="100%">
