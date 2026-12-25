# demo_FSI-SPH_CouetteFlow

This C++ program **[demo_FSI-SPH_CouetteFlow.cpp](./demo_FSI-SPH_CouetteFlow)** uses Project Chrono to simulate Couette flow between coaxial cylinders, coupling a smoothed particle hydrodynamics (SPH) fluid solver with multibody dynamics. The inner cylinder (radius 3.8 mm) is fixed, while a motor spins the outer cylinder (radius 5 mm) at a constant 62/60 ≈ 1.03 rad/s. A fixed plate closes the bottom.

The fluid has the density and viscosity of water, fills the annulus to a height of 2 mm, and is subject to gravity. Solid boundaries are represented by boundary-condition-enforcing (BCE) markers. The solver uses implicit SPH with a Jacobi linear solver (200 maximum iterations), 0.15 mm particle spacing and a 0.5 ms time step, over 1 s of simulated time.

At every step, the program records time, the outer cylinder's angular velocity, motor torque, and the fluid torques on both cylinders to `results.txt`. Comparing these torques helps check momentum transfer and can be validated against the analytical Couette solution, allowing for bottom-plate effects.

Optional features include VSG real-time visualisation (showing only the half with negative x), particle data export for ParaView, snapshots and Gnuplot scripts.

One apparent bug: the fluid spans $y \in [-1, 1]$ mm, but initial pressure is $\rho g(2 - y)$. It should probably be $\rho g(1 - y)$.

<img src="./fig_1.svg" width="100%">
