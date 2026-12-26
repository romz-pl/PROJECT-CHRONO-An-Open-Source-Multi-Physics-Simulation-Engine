# demo_PERI_fracture

This Project Chrono demo **[demo_PERI_fracture.cpp](./demo_PERI_fracture.cpp)** simulates a heavy sphere striking and fracturing a deformable block, coupling meshfree peridynamics with rigid-body contact.

The $3 \times 1.5 \times 3$ m block is discretised into roughly 7,800 nodes with spacing $h = 0.12$ m and density 1000 kg/m³. Nodes interact through bonds within a horizon $\delta = 1.6h = 0.192$ m. The bond-based, linear elastic material has Young’s modulus 3 GPa, a fixed Poisson ratio of 1/4 and slight damping. Bonds break when stretch exceeds 0.005, so cracks emerge without remeshing or explicit crack tracking.

The sphere (radius 0.7 m, density 23,000 kg/m³, mass about 33 t) starts with a downward velocity of 40.5 m/s under gravity. `ChSystemNSC` handles non-smooth, complementarity-based contact with friction coefficient 0.4. Bullet performs collision detection, peridynamic nodes having a collision radius of $0.4h$. An iterative solver is limited to 25 iterations.

The fixed time step is 25 µs. This is about 0.36 of the estimated wave transit time $h/\sqrt{E/\rho} \approx 69$ µs, which helps resolve stress waves and maintain stability. Results are exported to Blender every 40 steps (1 ms).

Notably, no nodes are constrained, and the block starts 2.85 m above the fixed floor, so it is initially unsupported.

<img src="./fig_1.svg" width="100%">
