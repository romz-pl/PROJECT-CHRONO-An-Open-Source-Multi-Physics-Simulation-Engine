# demo_FSI-SPH_TankTrailer

This program **[demo_FSI-SPH_TankTrailer..cpp](./demo_FSI-SPH_TankTrailer..cpp)** simulates water sloshing in a half-filled horizontal cylindrical tank, coupling multibody dynamics with Smoothed Particle Hydrodynamics (SPH) through Chrono::FSI-SPH. The tank either rides on a towed trailer or follows prescribed acceleration pulses.

The fluid is modelled as weakly compressible, using the Tait equation of state and explicit second-order Runge–Kutta integration. Stabilisation comes from δ-SPH density diffusion, unilateral artificial viscosity and diffusion-based particle shifting. Walls are represented by five layers of boundary markers with the Adami condition. Defaults are a 20 mm particle spacing and a $10^{-4}$ s time step. Pressure is initialised hydrostatically.

The key numerical device is a translating, non-rotating reference frame. A fixed "mirror" body copies the tank's rotation, while translation enters through an effective gravity:

$$
\mathbf{g} _ {\mathrm{eff}} = \mathbf{g} - \mathbf{a} _ {\mathrm{tank}}
$$

This keeps the computational domain small and fixed, however far the vehicle travels.

Coupling is partitioned and explicit: fluid forces and torques act on the tank, the multibody system advances, and the mirror state is updated. The acceleration is deliberately unfiltered, because filter delay destabilises the coupling.

Outputs include fluid force, centre of mass and real-time factor. An escaped-particle count is printed in verbose mode.

<img src="./fig_1.svg" width="100%">

