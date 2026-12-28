# demo_MCORE_mixerSMC

This Project Chrono program **[demo_MCORE_mixerSMC.cpp](./demo_MCORE_mixerSMC.pp)** uses the Chrono::Multicore module to simulate 98 spheres (radius 0.1 m, density 2000 kg/m³) falling into a fixed bin containing a motor-driven mixer blade.

Contact is modelled with the smooth contact (SMC), or penalty, method: small overlaps between bodies generate repulsive and frictional forces. All surfaces share a Young's modulus of $2 \times 10^5$ Pa, friction coefficient 0.4 and restitution coefficient 0.1. The low stiffness permits a relatively large time step of $\Delta t = 10^{-3}$ s.

Collision detection has two stages. The broad phase sorts bodies into a $10 \times 10 \times 10$ grid of spatial bins, and a hybrid narrow phase computes contact geometry. Collision families prevent the blade and bin from colliding with each other.

A rotational motor imposes a constant blade speed of $\pi/2$ rad/s. Its bilateral constraints are solved iteratively, with at most 50 iterations and a tolerance of $10^{-3}$. Computation uses eight threads under gravity of 9.81 m/s².

Without VSG visualisation, the simulation covers about one second; otherwise it runs until the window closes. Each step records the blade's applied force and torque, optionally plotting the vertical torque with Gnuplot. Verify that these values include contact reactions before interpreting them as mixing loads.

<img src="./fig_1.svg" width="100%">
