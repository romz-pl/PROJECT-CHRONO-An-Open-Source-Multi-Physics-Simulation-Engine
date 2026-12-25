# demo_FSI-SPH_ObjectDrop

This Project Chrono program **[demo_FSI-SPH_ObjectDrop.cpp](./demo_FSI-SPH_ObjectDrop.cpp)** simulates a rigid body dropped into a water tank, coupling Smoothed Particle Hydrodynamics (SPH) for the fluid with multibody dynamics for the solid.

The tank measures $0.8 \times 0.8 \times 1.0$ m and is open at the top. It is discretised with particle spacing $\Delta x = 0.025$ m, giving roughly 41,000 fluid particles. By default, a horizontal cylinder of density 500 kg/m³, half that of water, starts 5 cm above the surface.

The fluid is weakly compressible, with pressure given by the Tait equation of state and initialised according to depth. Time integration uses second-order Runge-Kutta with adaptive step size, starting at $10^{-4}$ s. Fluid and solid exchange data every $5 \times 10^{-4}$ s.

Stabilisation combines $\delta$-SPH density diffusion (coefficient 0.1), XSPH particle shifting (0.5) and unilateral artificial viscosity (0.03). Walls and the body are represented by boundary condition enforcing (BCE) markers, using four layers and the Adami formulation. Holmes boundaries and other viscosity models are selectable from the command line. Consistent gradient and Laplacian corrections are disabled, favouring speed over discretisation accuracy.

The program records body height over time and the real-time factor (wall-clock time divided by simulated time). Optionally, it exports particle data, renders the flow coloured by pressure, and reconstructs the free surface.


<img src="./fig_1.svg" width="100%">

