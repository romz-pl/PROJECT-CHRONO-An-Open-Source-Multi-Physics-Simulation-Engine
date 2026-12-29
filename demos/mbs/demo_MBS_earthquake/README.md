# demo_MBS_earthquake

This Project Chrono program **[demo_MBS_earthquake.cpp](./demo_MBS_earthquake.cpp)** simulates seismic shaking of a colonnade as a three-dimensional multibody contact problem. Five columns, each built from three tapered ten-sided convex hulls, support four box lintels on a table. Mass and inertia follow from geometry and a density of $3000\ \mathrm{kg/m^3}$.

The system, `ChSystemNSC`, uses non-smooth contact dynamics: non-penetration and Coulomb friction are complementarity-type constraints rather than penalty springs. Bullet performs collision detection, and gravity acts along $-y$.

A lock joint connects the table to the fixed floor, prescribing horizontal motion:

$$
x(t) = 0.2 \sin(2\pi \cdot 0.6\, t)
$$

The peak acceleration is about $2.8\ \mathrm{m/s^2}$ $(0.29g)$. The initial table velocity is nonzero $(0.75\ \mathrm{m/s})$, so the excitation starts impulsively.

Time integration uses a fixed step $h = 0.005\ \mathrm{s}$ with Chrono's default linearised semi-implicit Euler scheme. At each step, projected successive over-relaxation (PSOR) solves the constraint problem with at most 50 iterations. This favours speed over tight convergence, so stacked bodies may show drift or slight interpenetration. Checking sensitivity to $h$ and the iteration limit is advisable before drawing quantitative conclusions.

Real-time pacing and visualisation (VSG or Irrlicht) do not alter the time step. The loop runs until the window closes.

<img src="./fig_1.svg" width="100%">

